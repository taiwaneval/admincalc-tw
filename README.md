# AdminCalc-TW

AdminCalc-TW is a benchmark of Taiwan administrative calculations. Each question gives a short task in Traditional Chinese, such as checking a business ID number (統一編號) or converting a Minguo (ROC) year, and asks for a single integer. Code-based rules, rather than human labeling, determine the correct answers. Every question traces back to the official government document that defines its rule.

This repository holds release **admincalc-2026Q4**: the rule code, the public question sets, the scores, and everything needed to rebuild them from the source documents.

- Dataset (questions and per-question results): https://huggingface.co/datasets/taiwaneval/AdminCalc-TW. For each model, it includes the parsed answer, score, and error attribution for every question. Raw model outputs are not published.
- License: code Apache-2.0; data CC BY 4.0 (see [Licenses](#licenses)).

![AdminCalc-TW admincalc-2026Q4: score by model. Mean accuracy across rule families on the public split.](figures/scores.svg)

## Reproduce

```bash
make reproduce
```

This command clones the current commit into a temporary directory, creates a fresh virtual environment from `requirements.txt` alone, rebuilds every layer from its committed inputs, and compares the result byte for byte against the committed files. Raw evaluation logs contain model output text and are not published. The command therefore rebuilds the index from the score table in `eval/scores/<release>/`, which was extracted from those logs. Reproduction takes about one minute and requires Python 3.12, Node.js 22 (to run the JavaScript rule implementations), and git. If any layer differs, the command prints the layer, the file, and the first difference, then exits with status 1.

`make reproduce` only verifies the published release—it does **not** call any model. To run the benchmark on your own model, follow [Evaluate your own model](#evaluate-your-own-model) below.

## Evaluate your own model

Use this flow to score your own model against the public question sets in `gold/releases/admincalc-2026Q4/public/`. Everything runs locally and does not upload your prompts, answers, or scores anywhere.

| Command | Purpose | Calls a model? | Uses bundled `eval/scores/admincalc-2026Q4/`? |
| --- | --- | --- | --- |
| `make reproduce` | Rebuild and verify the published admincalc-2026Q4 release byte for byte | No | Yes (input for rebuilding the index) |
| `inspect eval ...` + `eval/aggregate.py --source logs` | Score a new model on `gold/releases/admincalc-2026Q4/public/` | Yes | No (reads only your `eval/logs/admincalc-2026Q4/*.eval`) |

### 1. Install

Requires Python 3.12 and `git` (Node.js 22 is needed only for `make reproduce` and the JavaScript rule-agreement tests).

```bash
python3.12 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
```

### 2. Connect an OpenAI-compatible endpoint

`eval/tasks/rules_registry.py` uses Inspect AI's `openai-api/<service>/<model>` provider, which works with any standard OpenAI-compatible `/chat/completions` endpoint (such as vLLM, Ollama, LM Studio, SGLang, or hosted APIs—it is not tied to OpenRouter).

Pick a lowercase service prefix (for example `myapi`, `vllm`, or `ollama`) and export **both** `<SERVICE>_BASE_URL` and `<SERVICE>_API_KEY`:

```bash
export MYAPI_BASE_URL="http://127.0.0.1:8000/v1"
export MYAPI_API_KEY="EMPTY"
```

- Inspect AI fails immediately if `<SERVICE>_API_KEY` is unset, even for local servers without authentication; any non-empty placeholder such as `EMPTY` works locally.
- The prefix is arbitrary as long as the env var names match the `--model` string (`MYAPI_*` ↔ `openai-api/myapi/<model-id>`).
- Model IDs containing `/` (for example `vendor/model-name`) work after `<service>/`: `openai-api/myapi/vendor/model-name`.

### 3. Run both rule families

Set `MODEL` and `TARGET` once so both families are grouped under the same `evaluation_target` (convention: `<model>@<quantization>@<hardware>@<mode>`).

```bash
export MODEL="openai-api/myapi/<model-id>"
export TARGET="<model-name>@<quant>@<hardware>@direct"

inspect eval eval/tasks/rules_registry.py@rules_registry \
  --model "$MODEL" --temperature 0 \
  -T release=admincalc-2026Q4 -T split=public -T family=ban_checksum \
  -T evaluation_target="$TARGET" -T answer_mode=direct -T thinking=default \
  --log-dir eval/logs/admincalc-2026Q4

inspect eval eval/tasks/rules_registry.py@rules_registry \
  --model "$MODEL" --temperature 0 \
  -T release=admincalc-2026Q4 -T split=public -T family=minguo_year \
  -T evaluation_target="$TARGET" -T answer_mode=direct -T thinking=default \
  --log-dir eval/logs/admincalc-2026Q4
```

Useful flags:

- Pass `-T thinking=default` for standard OpenAI-compatible endpoints. The task's default (`thinking=disable`) injects `chat_template_kwargs.enable_thinking=false`, which strict OpenAI-compatible servers reject with HTTP 400.
- Optional `--limit 5` runs a quick smoke test before evaluating all 100 public questions per family.
- To enable chain-of-thought prompting, pass `-T answer_mode=cot`, change the target suffix to `@cot`, and add `--max-tokens 1024` (or `4096` to match the published `@cot` runs). Both families use the default `COT_INSTRUCTION` in `eval/tasks/rules_registry.py` ("可以列出計算過程，最後一行請以「答案：<整數>」作結，整數不含單位。").
- If your endpoint supports the standard `reasoning_effort` parameter, add `--reasoning-effort max` and omit `--temperature` (some reasoning models reject `temperature=0`). For reasoning models, raise `--max-tokens` (published `@max` runs use `32768` locally and `65536` on hosted APIs) so thinking tokens do not truncate the answer.
- Provider-specific `thinking` presets are also built into `eval/tasks/rules_registry.py`: `enable` / `disable` (`chat_template_kwargs.enable_thinking`, e.g., vLLM or oMLX), `enable_dashscope` / `disable_dashscope` (Alibaba Cloud Bailian), and `max_openrouter` / `disable_openrouter` (OpenRouter).

### 4. Aggregate scores and check output paths

```bash
python eval/aggregate.py --release admincalc-2026Q4 --source logs --mode preview
```

Why `--source logs` is required: the default `--source auto` compares `eval/logs/admincalc-2026Q4/` against the bundled `eval/scores/admincalc-2026Q4/` and exits with an error when new logs are present.

| Output path | What it holds | Overwrites bundled files? |
| --- | --- | --- |
| `eval/logs/admincalc-2026Q4/*.eval` | Raw Inspect AI logs (model outputs and local paths; do not commit or publish) | No (new files added here) |
| `index/admincalc-2026Q4/index.json` | Aggregated scores, per-family/per-branch breakdowns, and `release_blockers` | **Yes** — replaced with only the runs in `eval/logs/admincalc-2026Q4/` |
| `index/admincalc-2026Q4/items.csv` | Per-question parsed integer answers and correctness | **Yes** — replaced with only the runs in `eval/logs/admincalc-2026Q4/` |

- The aggregation reads **only** `eval/logs/admincalc-2026Q4/*.eval`; it does **not** merge your results into the published targets in `eval/scores/admincalc-2026Q4/`, and it does **not** update `index/admincalc-2026Q4/site-data/`.
- Weights come from `datasets.yaml` (equal weight across families). In `--mode preview`, `eval/aggregate.py` prints one summary line per target and still writes `index/admincalc-2026Q4/` even when `release_blockers` is non-empty (for example, if only one family or a `--limit` subset was run).
- To keep the bundled leaderboard intact, run this in a separate copy of the repository—or restore afterward with `git checkout -- index/admincalc-2026Q4/` and remove `eval/logs/admincalc-2026Q4/`. Do **not** run `eval/score_table.py --release admincalc-2026Q4` unless you intend to overwrite the bundled `eval/scores/admincalc-2026Q4/`.
- To inspect error attributions on a single raw log, run `python eval/attribute_errors.py eval/logs/admincalc-2026Q4/<log-file>.eval` (see [Scoring](#scoring) for attribution caveats).

### Comparability caveats

- **Inference settings:** Published `@max` targets enable maximum reasoning (via provider-specific settings or `--reasoning-effort max`), omit `--temperature` (using the provider default), and set large `--max-tokens` (`32768` locally, `65536` on hosted APIs). Published `@cot` targets (`breeze2-8b`, `taide-12b-2602`) use `-T answer_mode=cot -T thinking=default --temperature 0 --max-tokens 4096`. Results run with different `thinking`, `reasoning_effort`, `temperature`, or `max_tokens` settings are not directly comparable.
- **`answer_mode`:** `direct` and `cot` send different prompt instructions and are recorded as separate targets (never merged).
- **Deployment conditions:** Quantization, hardware, serving stack, and API provider all affect outputs. The same model served under different conditions is a separate target.
- **Single run per target:** Each published target ran once per family, so no run-to-run variance estimates are reported.
- **Public split only:** The private split is sealed and not published. Self-evaluation runs only on `public`, and a model exposed to the public questions during training could score artificially high.
- **Errors and refusals:** Timed-out, errored, content-filtered, or unparseable responses remain in the denominator and count as wrong. Neither family in admincalc-2026Q4 has control questions.


## What is in a release

| Family | Version | Public questions |
| --- | --- | --- |
| `ban_checksum` | 0.1.1 | 100 |
| `minguo_year` | 0.1.1 | 100 |

- `ban_checksum` covers the check-digit rule for the 8-digit business ID number (營利事業統一編號), as revised by the Ministry of Finance: the weighted digit sum must be divisible by 5 (previously 10). Questions ask whether a number is valid, the smallest valid last digit for a 7-digit prefix, or how many numbers in a list are valid. About half the questions have a different answer under the old rule.
- `minguo_year` covers conversion between Minguo (ROC) years and Gregorian years (ROC year N = AD N + 1911) for ROC years 1 to 120: ROC to AD, AD to ROC, and the AD year of an ROC date.

The admincalc-2026Q4 results cover 18 model targets. A target pairs a model with its serving setup (`model@quantization@hardware@mode`). For example, a 4-bit build on a local Mac is a different target from the same model served through an API.

Notes on the targets in this release:

- `qwen3.8-flash@api@bailian@max` and `qwen3.8-27b@api@bailian@max` are served through Alibaba Cloud Bailian. They are the same models as the LaborCalc-TW targets `qwen3.8-flash@api@opencode@max` and `qwen3.8-27b@optiq4-mlx@mac-studio-applem1ultra@max`, but with a different provider and settings, so their scores are not directly comparable across the two datasets.
- For `qwen3.8-27b@api@bailian@max`, Bailian's content filter rejected one `minguo_year` question (`0050`) on every retry, and no answer was produced. Under the scoring rules, it counts as wrong.

![How AdminCalc-TW is built: an official source document is encoded into signed rules, the rules generate the questions, model runs fill a per-question score table, and the leaderboard is aggregated from it.](figures/pipeline.svg)

The work is organized in layers, and each layer is built only from the one before it:

| Layer | Path | What it holds |
| --- | --- | --- |
| bronze | `bronze/<source_id>/` | The provenance record of each official source document: publisher, URL, retrieval time, license, and the sha256 of the file as fetched. |
| silver | `silver/families/<id>/` | A rule family: `spec.yaml` (the rule in prose, with its source and scope), two independent implementations (`rule.py` and `rule.js`, cross-checked by `test_agreement.py`), question templates, the parameter sampler, and `hypotheses.py` (wrong rules that models are likely to apply, such as the pre-revision check-digit rule). |
| gold | `gold/releases/<release>/public/` | Generated questions (`*.jsonl`) and a per-family manifest recording the sha256 of the spec, rule, templates, and sampler, the generator version, and the date the questions were generated for. |
| gold | `gold/releases/<release>/sealed/` | Manifests of the private split: the sha256 of the questions, the public manifest they were checked against, and the overlap with the public split (zero). No salt and no questions. |
| eval | `eval/tasks/rules_registry.py` | The [Inspect AI](https://inspect.aisi.org.uk/) task that runs a model on a question set and scores it. |
| eval | `eval/scores/<release>/` | The score table: one row per target and question (`items.jsonl`) with the parsed integer answer, whether it was correct, and error attribution, plus one record per evaluation run (`runs.json`). It contains no model output text. The index is computed from this table. |
| index | `index/<release>/` | Scores per target and family (`index.json`), per-question results (`items.csv`), and a data bundle for the website (`site-data/`). |

## How questions are made

1. A person reads the official source document and writes the rule in `spec.yaml`, specifying which parts of the document it encodes, the procedure, and what it leaves out.
2. The rule is implemented twice, independently, in Python and in JavaScript. A family is accepted only when both implementations agree on every golden case and on random inputs.
3. A sampler draws parameters to cover every branch of the rule, including cases where the old and the current rule disagree.
4. Templates render the parameters into natural Traditional Chinese, varying the wording, the numeral style, and irrelevant details. Some questions come in pairs that ask the same thing in different words, to measure whether rewording changes the answer.
5. A named reviewer signs off on a family by recording the sha256 of its spec, rule, templates, and sampler in `reviews.yaml`. Changing even a single character in any of these files voids the sign-off. A release can only be built from signed families.

## Scoring

Each answer is a single integer. The scorer takes the integer after "答案：" if present, or otherwise the last integer in the response, and compares it with the gold answer. Questions that time out or fail count as wrong and stay in the denominator. A target's headline score is the unweighted mean of its family accuracies. The weights are in `datasets.yaml`, and `eval/aggregate.py` can be rerun with different ones.

Both `eval/attribute_errors.py` (for raw logs) and `eval/score_table.py` (for the published score table) compare each wrong answer with the outputs that the wrong rules in `hypotheses.py` would produce. A match shows only that the numbers agree. It does not prove that the model applied that rule.

## Limitations

- This release has 2 rule families. It measures a narrow procedural skill, not general knowledge of Taiwan's administration.
- Only the public split is released. A private split, generated with a secret salt and sharing no parameters with the public split, is kept to detect overfitting and is not published. It was sealed on 2026-11-29, after the public release; `gold/releases/admincalc-2026Q4/sealed/` holds its manifests, including the sha256 of each family's private questions. No private-split scores are published yet.
- The private split of `minguo_year` has no year-only questions on the anchor years the public split asks (ROC years 1, 38, 78, 89, 99, 100, and 120), because those questions would repeat public ones. Date questions on those years remain, with different dates.
- Each target ran once per family, so this release has no figures for run-to-run variance.
- Error attribution reflects numerical agreement with a wrong rule, not the model's reasoning.
- The rules model the source documents for evaluation purposes only. A correct score does not mean a model's answers are reliable for real filings.

## Licenses

- Code: Apache-2.0 (`LICENSE`).
- Question sets, scores, and other data: CC BY 4.0 (`LICENSE-DATA.md`).
- The source documents are published by the Ministry of Finance Fiscal Information Agency and the Ministry of the Interior Department of Household Registration under the Open Government Data License, version 1.0. Each `bronze/<source_id>/provenance.json` records the publisher and URL.

## Citation

See `CITATION.cff`, or:

```bibtex
@misc{admincalc_tw_admincalc-2026Q4,
  title  = {AdminCalc-TW: a benchmark of Taiwan administrative calculations},
  author = {Ku, Calvin},
  year   = {2026},
  note   = {Release admincalc-2026Q4},
  url    = {https://github.com/taiwaneval/admincalc-tw}
}
```

---

## 中文說明

AdminCalc-TW 是一套台灣行政計算的評測。每一題用一段正體中文給出一項任務，例如檢查營利事業統一編號，或是換算民國年，請模型回答一個整數。正確答案由寫成程式的規則算出，不靠人工標註；每一題都能回溯到定義該規則的政府文件。

本儲存庫收錄 **admincalc-2026Q4** 這個 release 的完整內容，包含規則程式、公開題集、分數，以及從來源文件重建這些資料所需的一切。執行 `make reproduce` 後，程式會把目前的 commit clone 到暫存目錄，逐層重建所有檔案，再與已提交的檔案逐 byte 比對。

### 用自己的模型評測

`make reproduce` 只會從既有的逐題得分表重建已發布的結果，**不會**呼叫模型。若要用自己的模型跑公開題集（`gold/releases/admincalc-2026Q4/public/`），請照以下步驟操作。整個流程都在本機執行，不會上傳提問、作答或分數。

1. **安裝環境**（需要 Python 3.12 與 `git`；Node.js 22 只有在跑 `make reproduce` 或 JavaScript 規則一致性測試時需要）：

```bash
python3.12 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
```

2. **接上 OpenAI 相容端點**（支援任何標準 `/chat/completions` 端點，如 vLLM、Ollama、LM Studio、SGLang 或其他託管 API，不綁定 OpenRouter）。`openai-api/<service>/<model>` 中的 `<service>` 可自訂為小寫前綴（例如 `myapi`、`vllm`、`ollama`），但對應的 `<SERVICE>_BASE_URL` 與 `<SERVICE>_API_KEY` **兩個**環境變數都要設定；本機免金鑰伺服器也必須給任意非空值（如 `EMPTY`），否則 Inspect AI 會直接失敗：

```bash
export MYAPI_BASE_URL="http://127.0.0.1:8000/v1"
export MYAPI_API_KEY="EMPTY"
```

3. **執行兩個規則 family**（模型名稱含 `/` 也可直接接在 `<service>/` 後面；先設好 `MODEL` 與 `TARGET`，避免兩次評測的 `evaluation_target` 不一致）：

```bash
export MODEL="openai-api/myapi/<model-id>"
export TARGET="<model-name>@<quant>@<hardware>@direct"

inspect eval eval/tasks/rules_registry.py@rules_registry \
  --model "$MODEL" --temperature 0 \
  -T release=admincalc-2026Q4 -T split=public -T family=ban_checksum \
  -T evaluation_target="$TARGET" -T answer_mode=direct -T thinking=default \
  --log-dir eval/logs/admincalc-2026Q4

inspect eval eval/tasks/rules_registry.py@rules_registry \
  --model "$MODEL" --temperature 0 \
  -T release=admincalc-2026Q4 -T split=public -T family=minguo_year \
  -T evaluation_target="$TARGET" -T answer_mode=direct -T thinking=default \
  --log-dir eval/logs/admincalc-2026Q4
```

- 接標準 OpenAI 相容端點請務必帶 `-T thinking=default`；task 預設的 `thinking=disable` 會送出 `chat_template_kwargs.enable_thinking=false`，嚴格的 OpenAI 相容端點會回 400。
- 想先做冒煙測試，可加 `--limit 5`。改用逐步推理提示可設 `-T answer_mode=cot`、把 target 後綴改成 `@cot`，並加 `--max-tokens 1024`（對齊已發布的 `@cot` 紀錄則用 `4096`）；兩個 family 都會使用 `eval/tasks/rules_registry.py` 預設的 `COT_INSTRUCTION`。
- 若端點支援標準 `reasoning_effort` 參數，可加 `--reasoning-effort max` 並拿掉 `--temperature`（部分推理模型會拒絕 `temperature=0`），同時調高 `--max-tokens`（已發布的 `@max` 紀錄：本機 `32768`、API `65536`）。`rules_registry.py` 也內建 `enable`／`disable`（vLLM、oMLX）、`enable_dashscope`／`disable_dashscope`（阿里百鍊）、`max_openrouter`／`disable_openrouter`（OpenRouter）等 `thinking` 預設值。

4. **彙總分數與產出檔位置**：

```bash
python eval/aggregate.py --release admincalc-2026Q4 --source logs --mode preview
```

- 必須加 `--source logs`：預設的 `--source auto` 會把 `eval/logs/admincalc-2026Q4/` 與內附的 `eval/scores/admincalc-2026Q4/` 比對，出現新 log 時會直接報錯。
- 原始評測紀錄寫入 `eval/logs/admincalc-2026Q4/*.eval`（含本機路徑與模型作答原文，請勿提交或公開）。
- 彙總結果寫入 `index/admincalc-2026Q4/index.json` 與 `index/admincalc-2026Q4/items.csv`，**會直接覆蓋**儲存庫內附的同名檔案，且內容**只包含** `eval/logs/admincalc-2026Q4/` 裡的 run，不會合併 `eval/scores/admincalc-2026Q4/` 的已發布成績，也不會更新 `index/admincalc-2026Q4/site-data/`。權重取自 `datasets.yaml`（各 family 等權）。
- 若想保留內附榜單，建議另複製一份工作目錄來跑，或事後執行 `git checkout -- index/admincalc-2026Q4/` 並刪除 `eval/logs/admincalc-2026Q4/`；除非確定要覆蓋內附逐題得分表，請勿執行 `eval/score_table.py --release admincalc-2026Q4`。
- 如需查看單份 log 的錯誤歸因，可執行 `python eval/attribute_errors.py eval/logs/admincalc-2026Q4/<log-file>.eval`（僅代表數字吻合）。

5. **與公開分數比較的前提與限制**：

- **推理設定：** 已發布的 `@max` 目標皆開啟最高推理、不帶 `--temperature`（用供應商預設）並放大 `--max-tokens`（本機 `32768`、API `65536`）；`@cot` 目標（`breeze2-8b`、`taide-12b-2602`）則採 `-T answer_mode=cot -T thinking=default --temperature 0 --max-tokens 4096`。設定不同時分數無法直接比較。
- **`answer_mode`：** `direct` 與 `cot` 的提示不同，會被記成不同的評測目標、不會合併。
- **部署條件：** 量化方式、硬體、推論服務與 API 供應商都會影響結果，同模型在不同條件下視為不同目標。
- **單次執行：** 已發布的每個目標在每個 family 都只跑過一次，沒有多次執行的變異數據。
- **僅公開 `public` 題集：** `private` 題集封存未公開；自測只能跑 `public`，無法單靠此分數排除訓練資料污染。
- **錯誤與拒答：** 逾時、錯誤、內容審查擋下或無法擷取整數的題目仍留在分母並計為答錯。admincalc-2026Q4 的兩個 family 皆沒有對照題。

這一版有兩個規則 family：

- `ban_checksum`：營利事業統一編號的檢查碼，依財政部修正後的現行邏輯（加權和能被 5 整除，修正前是 10）。題型有判斷號碼是否符合邏輯、前 7 碼可配的最小有效第 8 碼，以及清單中符合邏輯的號碼個數。約一半題目照修正前規則作答會得到不同答案。
- `minguo_year`：民國年與西元年換算（民國 N 年 = 西元 N + 1911 年），範圍是民國 1–120 年。題型有民國年換西元年、西元年換民國年，以及從民國日期取出西元年份。

模型作答的原始紀錄不公開。`eval/scores/<release>/` 下的逐題得分表記錄了每個評測目標在各題擷取出的整數答案、對錯與錯誤歸因，分數也由這張表重算。

資料按層級組織：bronze 存放來源文件的來源紀錄（發布機關、網址、取得時間、授權與原檔 sha256）；silver 是各規則 family（規格、Python 與 JavaScript 兩份獨立實作、題目模板、抽樣器與常見錯誤規則）；gold 收錄產生的題集，以及記錄各檔案 sha256 的 manifest；index 彙整各評測目標的分數。

使用與解讀時要注意幾項限制：本 release 只有 2 個規則 family；只釋出 public 題集，private 題集不公開；每個評測目標在每個 family 都只跑過一次，所以沒有多次執行的變異數據；錯誤歸因只代表數字與某個錯誤規則相同，不代表模型真的這樣推理。這些規則是為評測而設計的模型，答對不代表模型的答案可直接用於實際申報。

來源文件由財政部財政資訊中心與內政部戶政司依政府資料開放授權條款－第 1 版提供。
