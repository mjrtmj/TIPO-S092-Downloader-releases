# TIPO 審查歷程下載器 — AI 操作指南（tipo-s092-cli）

版本: v0.4.1

本文件是給 **AI 代理**（Claude、ChatGPT、Codex、Copilot…）讀的操作合約。
使用者只要把這份文件整份交給 AI，AI 就能透過命令列下載台灣專利案在智慧財產局的
審查歷程公文 PDF（申請書、審查意見通知函、申復書、審定書…收文與發文全卷）。
人類使用者請看 `使用說明.md`。

---

## 1. 你（AI）在操作什麼

- `tipo-s092-cli.exe` 與視窗版 `TIPO審查歷程下載器.exe` 在同一個資料夾，
  共用同一份 `config.json`（S092 API 帳號密碼）與預設輸出資料夾 `output\`。
- 安裝版預設位置：`%LOCALAPPDATA%\Programs\TIPO審查歷程下載器\tipo-s092-cli.exe`。
  安裝時若勾選「加入 PATH」，任何目錄直接打 `tipo-s092-cli` 即可。
- 免安裝版：解壓資料夾內的 `tipo-s092-cli.exe`。
- 資料來源是智慧局「專利公開資訊 API」（S092），需要使用者自己申請的 S092 API 帳號與密碼。
  帳密由使用者先在視窗版「設定」填好，或設環境變數 `S092_USER`／`S092_PASSWORD`。
  **你不需要也不應該知道帳密**：不要要求使用者把帳密貼給你，也不要自己猜或產生。
  所有輸出、log、錯誤訊息都已遮蔽帳密（見第 9 節）。
- S092 的流量配額官方沒有公布，帳號被擋就要等人處理：**這個 API 絕不能重試硬打**（見第 7 節）。

## 2. 一律加 `--json`

```
tipo-s092-cli --json <子命令> [參數]
```

- `--json` 放在子命令前或後都可以（`tipo-s092-cli download 104142817 --json` 同義）。
- stdout **只有一個 JSON 物件**（一行、UTF-8）；進度與記錄訊息全部走 stderr，可忽略。
  這條合約涵蓋一切：用法錯誤（`kind: usage`）、`--version`、`--help`、非預期例外（`kind: internal`）。
- 每個物件都有 `ok`（布林）、`cmd`（子命令名；用法錯誤且無法判定時為 `null`）、`version`（工具版本）。
- 失敗時另有 `kind`（錯誤類別）、`error`（說明文字）、`retry`（重試政策，見第 5 節）。
- exit code：
  - `0` 成功（`ok: true`）
  - `1` 遠端或執行失敗：`auth` / `rate_limited` / `not_found` / `not_public` / `network` / `download_incomplete` / `merge_failed` / `io` / `s092` / `partial` / `internal`
  - `2` 本機就能判定、可修正後再試：`usage` / `config` / `invalid_number` / `input_file`

## 3. 子命令

| 子命令 | 用途 | 打 API | 寫檔 |
|---|---|---|---|
| `reference` | 印出全部參數、預設值、狀態值、錯誤類別與對應動作、規則、exit code | 否（離線） | 否 |
| `normalize <號碼>` | 只做案號正規化（看工具怎麼判讀你給的號碼） | 否（離線） | 否 |
| `list <號碼>` | 解析案號並列出公文與檔案清單，不下載 | 是（2–3 次） | 否 |
| `download <號碼>` | 下載單案審查歷程全部公文 PDF | 是（2–3 次＋每個檔案 1 次） | 是 |
| `batch <清單檔>` | 批次下載多案（清單檔一行一筆） | 是 | 是 |
| `relations <號碼>` | 查關聯案（分割／改請的母案、子案，以及訴願、訴訟等），不下載 | 是（1–3 次） | 否 |

**建議流程：先 `reference` 一次記住合約 → `list` 看檔案數 → 依檔案數估時間（第 7 節）再 `download`。**

### 號碼格式（大小寫、全形字、`TW` 前綴、號碼內的空白與逗號都容忍）

| 類型 | 例子 | 說明 |
|---|---|---|
| 申請案號 | `104142817`、`TW104142817`、8 碼舊制申請案號 | 9 碼且不是 `19`／`20` 開頭；直接查歷程 |
| 衍生設計申請案號 | `109304756D01` | 母案號＋`D`＋2 碼序號；直接查歷程 |
| 公開號 | `201637458`、`TW201637458` | 9 碼且 `19`／`20` 開頭（西元年）；自動查詢換成申請案號 |
| 公告號 | `I642307`、`M512345`、`D201234`、`TWI642307B` | `I`／`M`／`D` 開頭（結尾 kind code 自動略去）；自動查詢換成申請案號 |
| 舊制公告號 | 6–7 碼純數字 | 視為舊制公告號；這類舊案多半不在 S092 涵蓋範圍（見第 10 節） |

不確定工具怎麼判讀時，先跑 `normalize`（離線、不需要帳密），看 `number_type` 與 `notes`。

### 參數

| 參數 | 適用 | 預設 | 說明 |
|---|---|---|---|
| `--merge` | `download`／`batch` | 不合併 | 下載後另外合併成一份帶兩層書籤（公文 → 檔案）的 `{案件資料夾名}_全卷.pdf` |
| `--with-relations` | `download` | 不下載關聯案 | 主案成功後，連同**直接的**分割／改請母案、子案一併下載（只展開一層） |
| `--out DIR` | `download`／`batch` | 程式資料夾旁的 `output\` | 輸出根目錄；每案在其下建子資料夾。相對路徑以**你執行指令時的目前目錄**為準 |
| `--config PATH` | `list`／`download`／`batch`／`relations` | 程式資料夾的 `config.json` | 一般不需要；相對路徑同上；指到不存在的檔 → `kind: config` |
| `-v`／`--verbose` | `list`／`download`／`batch`／`relations` | 關 | 詳細記錄（走 stderr） |

- 號碼格式在讀設定之前就先檢查：格式錯一律回 `invalid_number`（不需要帳密），不會先報 `config`。
- 參數名不接受縮寫（`--jso`、`--mer` 都是用法錯誤），請照全名打。
- `list`、`relations` 不寫檔，所以**沒有** `--out`。
- 強烈建議 `download`／`batch` 都給 `--out`，指到使用者指定的工作資料夾，事後才找得到檔案。
- 輸出根目錄的優先序：`--out` ＞ 環境變數 `S092_DL_OUTPUT_DIR` ＞ `config.json` 的 `output_dir` ＞ 程式資料夾旁的 `output\`。

### batch 清單檔

- UTF-8 文字檔（記事本存的 UTF-8 BOM 也可以），**請一行一筆**；`#` 開頭為註解行，空行略過。
- 每行會以逗號、頓號、分號、空白**切成多筆**再逐筆解讀。因此**號碼內不可有空白或逗號**：
  `I 642307` 會被切成 `I`（無效）與 `642307`（被當成另一個號碼：舊制公告號）；
  `104,142,817` 會被切成三個無效片段；`TW I642307` 的 `TW` 會成為無效片段。
  請寫成 `I642307`、`104142817`、`TWI642307`。
- 某一行有無法辨識的片段時，從同一行切出的有效號碼會在該案 `notes` 帶警示，請檢查那一行。
- 四種號碼可混貼；重複的號碼（以正規化後的值判斷）自動略過。
- 無法辨識的片段不會中止批次，會列在 `invalid_lines`（每個有問題的行一筆，只給行號，不回聲原文，見第 9 節）。

## 4. 輸出 JSON 形狀

`--version`
```json
{"ok": true, "cmd": "version", "version": "0.4.1"}
```

`--help`（`for` 是子命令名，頂層說明時為 `null`；`usage` 是給人看的文字）
```json
{"ok": true, "cmd": "help", "version": "0.4.1", "for": "download", "usage": "…", "hint": "…"}
```

`normalize`
```json
{"ok": true, "cmd": "normalize", "version": "0.4.1",
 "raw": "TW 201637458", "value": "201637458", "number_type": "publication",
 "needs_lookup": true, "notes": []}
```
`number_type`：`application`（申請案號，含衍生設計）／`publication`（公開號）／`announcement`（公告號）。
`needs_lookup: true` 表示下載前要先查詢換成申請案號（工具自動做，多 1 次 API 呼叫）。

`list`
```json
{"ok": true, "cmd": "list", "version": "0.4.1",
 "input_raw": "I642307", "app_no": "104142817", "status": "success",
 "case_info": {"app_no": "104142817", "title": "聽取裝置", "classification": "發明",
               "case_status": "…", "application_date": "20151218",
               "publish_no": "…", "announcement_no": "I642307",
               "applicants": ["…"], "twis_flag": false},
 "notes": [], "n_documents": 3, "n_files": 3,
 "documents": [{"category": "RECEIVE", "direction": "收", "case_reason_name": "申請發明專利",
                "document_number": "1042071383-0", "document_date": "20151218",
                "n_files": 2, "files": [{"show_name": "申請書", "length": 123456}]}]}
```
- `direction`：`收`（申請人送件）／`發`（智慧局發文）／`文`（類別不明）。
- `files[].length` 是官方給的**近似**大小（實測可差數倍），只能粗估，不可用來核對完整性。
- 不含下載連結：官方連結是限時的，工具下載時一律重新查詢，你不需要也不應該自己下載。
- 沒有檔案的公文（如「繳納申請費」）也會列出，`n_files` 為 0。
- `case_info.twis_flag: true` 表示本案有「一案兩請」聲明；官方 API 不提供另一案的號碼，`notes` 會提醒。

`download`（`ok` 為 true 當且僅當：`status` 為 `success`；給了 `--merge` 時全卷有產出；
給了 `--with-relations` 時關聯案查詢成功且每個關聯案也都 `ok`）
```json
{"ok": true, "cmd": "download", "version": "0.4.1",
 "input_raw": "104142817", "app_no": "104142817", "status": "success",
 "case_info": {"…": "同 list"}, "notes": [], "n_documents": 3,
 "counts": {"success": 2, "skipped": 1},
 "output_dir": "D:\\work\\tipo\\104142817_聽取裝置",
 "files": [{"app_no": "104142817", "document_number": "1042071383-0", "show_name": "申請書",
            "status": "success",
            "output_file": "D:\\work\\tipo\\104142817_聽取裝置\\20151218_1042071383-0_收_申請書.pdf",
            "file_size": 123456, "elapsed_seconds": 1.8, "url_refreshed": false,
            "error_reason": null}],
 "error_reason": null,
 "merge_report": null, "merge_error": null,
 "with_relations": false, "relations_error": null, "related": []}
```
- `merge_report`／`merge_error` 只在給了 `--merge` 時有意義：合併成功時 `merge_report` 為
  `{"output_file", "n_files", "n_pages", "skipped"}`、`merge_error` 為 `null`；全卷沒產出時
  `merge_error` 說明原因（合併失敗、沒有可合併的檔案、或案件本身沒下載完）。
  案件下載成功但全卷沒產出 → `ok: false`、`kind: "merge_failed"`（個別 PDF 都在）。
  沒給 `--merge` 時兩者皆為 `null`。`skipped` 是合併時因 PDF 損毀而略過的檔案說明。
- `--with-relations` 時 `with_relations: true`，`related` 每項為
  `{"relation": {"case_id", "role", "reason", "title"}, …與 batch cases[] 相同的案件欄位}`；
  每個關聯案的完整檔案明細在它自己 `output_dir` 下的 `case_info.json`。
  只有主案 `success` 才會去查關聯案；查詢本身失敗時 `relations_error` 說明原因、`related` 為空。
  關聯案遇 `auth` 或 `rate_limited` 會停下，其後的關聯案 `kind` 為 `not_run`。
- 失敗時（`ok: false`）形狀相同，另加 `kind`、`error`、`retry`；已下載的部分照樣列在 `files`。
  頂層 `kind` 依序取第一個成立的：(1) 主案下載本身的 `kind`（不含 `merge_failed`）；
  (2) 關聯案查詢失敗的 `kind`；(3) 關聯案中途因 `auth`／`rate_limited` 停下 → 該值；
  (4) 主案 `merge_failed`；(5) 其他關聯案未成功 → `partial`。
  也就是「不可重試的停止類錯誤」一定排在合併失敗之前。

`batch`
```json
{"ok": false, "cmd": "batch", "version": "0.4.1",
 "kind": "partial", "retry": "per_case", "error": "…",
 "list_file": "D:\\work\\cases.txt",
 "summary": {"cases": 3, "by_status": {"success": 2, "not_found": 1}, "invalid_lines": 1},
 "stopped": null,
 "cases": [{"input_raw": "I642307", "app_no": "104142817", "status": "success",
            "kind": null, "retry": null, "error": null,
            "output_dir": "…", "n_documents": 3, "counts": {"success": 3},
            "notes": [], "merge_report": null, "merge_error": null}],
 "invalid_lines": [{"line": 4, "error": "…"}]}
```
- 全部案件 `success`（給了 `--merge` 時全卷也都有產出）且沒有 `invalid_lines` 時 `ok: true`（無 `kind`）。
  案件下載成功但全卷沒產出的，該案 `kind` 為 `merge_failed`、`merge_error` 說明原因。
- `stopped` 為 `"auth"` 或 `"rate_limited"` 時表示批次中途被停下，後面的案件 `status` 為
  `cancelled`、`kind` 為 `not_run`；此時頂層 `kind` 就是 `stopped` 的值。
- 每案的完整檔案明細不在 batch 輸出裡，請讀該案 `output_dir` 下的 `case_info.json`。
- 清單檔讀不到或不是 UTF-8 時回 `kind: input_file`，此時 `list_file` 為 `null`（不回聲你給的參數，見第 9 節）；
  讀得到但沒有任何有效號碼時 `list_file` 照常給路徑。

`relations`
```json
{"ok": true, "cmd": "relations", "version": "0.4.1",
 "input_raw": "I642307", "app_no": "104142817", "notes": [], "n_relations": 1,
 "relations": [{"case_id": "106123456", "role": "子案", "reason": "申請分割",
                "title": "…", "is_family": true}]}
```
- 沒有任何關聯是正常結果：`ok: true`、`n_relations: 0`。
- `role` 常見值：`母案`、`子案`（分割、分割改請、改請新型都以這兩種角色出現，`is_family: true`）；
  其他關聯（訴願、訴訟等）`is_family: false`，`download --with-relations` 不會下載它們。
- 給公開號／公告號時工具先查詢換成申請案號（多 1 次 API 呼叫），`app_no` 是換得的申請案號。

`reference`：`ok`、`cmd`、`version`，以及 `commands`（每個子命令的參數、預設值、是否打 API／寫檔）、
`number_formats`、`defaults`、`error_kinds`（每個 kind 的 `exit`、`retry`、`action`）、
`retry_values`、`exit_codes`、`case_status`、`file_status`、`rules`、`output_layout`、`env`、`masking`。

錯誤物件（任何子命令）：`ok: false`、`cmd`、`version`、`kind`、`error`、`retry`；
`usage` 類另有 `usage` 文字；`list`／`download`／`relations` 的案件層失敗另帶該子命令的其餘欄位
（`invalid_number` 時 `input_raw` 為 `null`，不回聲你輸入的原文）。

## 5. 錯誤 `kind` 與你該怎麼做

`retry` 欄位的值：`never`（不要重試，回報使用者）、`after_fix`（修正指令或輸入後可再試）、
`later`（稍後重跑同一指令；下載會自動續傳）、`per_case`（看各案的 `kind`）。

| kind | exit | retry | 意思 | 你該做的事 |
|---|---|---|---|---|
| `usage` | 2 | `after_fix` | 子命令或參數不對；或 `--out` 路徑含帳密或疑似金鑰字串 | 看 `error` 與 `usage` 修正後再試 |
| `config` | 2 | `never` | 沒有帳密、`config.json` 壞掉、`--config` 指到不存在的檔、設定檔的 `base_url` 不是官方主機（帳密只送 `https://tiponet.tipo.gov.tw`），或設定檔／`S092_DL_OUTPUT_DIR` 指定的輸出資料夾含帳密或疑似金鑰字串 | 停下來請使用者在視窗版「設定」填入 S092 API 帳號密碼並按「測試連線」（或設環境變數 `S092_USER`／`S092_PASSWORD`）、或改輸出資料夾；`base_url` 的問題請使用者刪除 `config.json` 的 `base_url` 欄位。**不要**猜、產生或索取帳密，也不要自己改設定檔 |
| `invalid_number` | 2 | `after_fix` | 號碼格式無法辨識 | 修正格式；不確定時先用 `normalize` 確認 |
| `input_file` | 2 | `after_fix` | batch 清單檔讀不到、不是 UTF-8、或沒有任何有效號碼 | 修正清單檔 |
| `auth` | 1 | `never` | S092 帳號或密碼遭拒（打錯、尚未核發或已失效） | **立刻停止，絕對不要重試**；batch 與關聯案下載會自動中止。回報使用者到視窗版「設定」按「測試連線」確認帳密 |
| `rate_limited` | 1 | `never` | 官方回 429／403（疑似限流或被擋）；工具已立刻暫停，已完成的進度保留 | **立刻停止，不要自行重跑，也不要換指令、換號碼繞過**。回報使用者，由使用者決定何時再試（建議至少隔 10 分鐘；重跑會跳過已完成的檔案） |
| `not_found` | 1 | `after_fix` | 案號不存在（官方回「案號不存在」） | 同一輸入不要重試。檢查號碼，用 `normalize` 確認工具的判讀 |
| `not_public` | 1 | `never` | 官方回「案號不公開」：申請未滿 18 個月尚未公開，或約 2008 年（民國 97 年）以前申請的早期案件（S092 不涵蓋） | 不要重試；回報使用者此案目前無法經 S092 取得 |
| `network` | 1 | `later` | 連線失敗、逾時、官方端 5xx 或回應格式異常 | 等 1 分鐘後重跑同一指令一次；仍失敗就回報 |
| `download_incomplete` | 1 | `later` | 案件解析成功，但有部分檔案因網路或官方回應異常而下載失敗（其餘已存檔） | 重跑同一指令一次（只補缺的）；同樣的檔仍失敗就把 `files[].error_reason` 回報使用者 |
| `merge_failed` | 1 | `later` | 給了 `--merge`：個別 PDF 都已下載完成，但全卷 PDF 沒產出 | 常見原因：上一份全卷 PDF 還開在閱讀器裡被鎖住、記憶體不足（約需下載總大小 × 2.5）、或沒有可合併的檔案。排除後重跑同一指令（已下載的會跳過，只重做合併）；仍失敗就把 `merge_error` 回報使用者 |
| `io` | 1 | `after_fix` | 本機寫檔失敗（輸出資料夾建不起來，或 PDF 寫不進去：權限不足、路徑過長、磁碟滿）；同一案同時有網路失敗時仍以 `io` 為準 | 換一個 `--out` 或排除原因後重跑（已存好的檔會跳過） |
| `s092` | 1 | `never` | 其他官方 API 錯誤（非預期的回應代碼、查詢結果缺申請案號、回應的清單或欄位型別異常——工具不會丟掉看不懂的資料假裝成功） | 回報 `error` 原文 |
| `partial` | 1 | `per_case` | batch 有案件未成功或清單有無效片段；或 `download --with-relations` 的關聯案有未成功 | 依 `cases[]`／`related[]` 的 `kind` 各自處理；`invalid_lines` 修正後可另跑 |
| `internal` | 1 | `never` | 程式內部錯誤 | 回報 `error` 原文 |
| `not_run`（僅出現在 `cases[]`／`related[]`） | — | `never` | 批次或關聯案下載中途被停下，此案未執行 | 不要自行重跑；依頂層 `kind`（`auth` 或 `rate_limited`）回報使用者，使用者排除原因後重跑同一指令即續傳 |

## 6. 狀態值

案件層 `status`：

| 值 | 意思 |
|---|---|
| `success` | 本案所有檔案都已在資料夾（含先前已下載而跳過的） |
| `not_found` | 查無案件（`kind` 區分 `not_found` 案號不存在／`not_public` 案號不公開） |
| `invalid_number` | 號碼格式錯誤 |
| `network_error` | 網路錯誤（可重試） |
| `rate_limited` | 被限流暫停 |
| `error` | 其他錯誤（含帳密遭拒、部分檔案失敗、寫檔失敗；看 `kind`） |
| `cancelled` | 未執行（batch 或關聯案下載被中止） |

檔案層 `files[].status`：

| 值 | 意思 |
|---|---|
| `success` | 本次下載完成 |
| `skipped` | 檔案先前已存在，跳過（續傳） |
| `network_error` | 網路錯誤，重跑會補 |
| `rate_limited` | 被限流，未下載 |
| `error` | 其他錯誤，看 `error_reason` |
| `cancelled` | 因中止而未下載 |

## 7. 流量紀律與耗時（必須遵守）

- 工具內建**每次呼叫間隔至少 1 秒**（含下載），你不需要自己 sleep，也不能調快。
- **不要同時執行兩個以上的 `tipo-s092-cli`**（也不要同時開視窗版下載）：節流是各行程各自計算，
  配額卻是同一個帳號共用。多案請用一次 `batch`。
- **S092 絕不重試硬打**：遇 429／403 工具立刻停下、不自動重試；帳密遭拒時工具也不會在同一次執行中
  再送同一組帳密。你同樣不能自行重試這兩類錯誤（第 5 節：`retry: never`）。
- **耗時**：每個檔案約 1–3 秒，說明書、外文本等大附件可能數十 MB（實測 123 MB 單檔約 47 秒）。
  一案通常 10–40 個檔案，約半分鐘到數分鐘。請先 `list` 看 `n_files`，依此設定你的指令逾時，
  或改成背景執行。
- **中斷是安全的**：被逾時砍掉或中途停止後，重跑同一指令會跳過已存在的檔案（`skipped`）續傳。
- 不要為了「確認一下」重複下載同一案；檔案都在 `output_dir`，先讀那裡。

## 8. 輸出位置與檔案

```
<--out 指定的資料夾，或程式資料夾旁的 output\>
└─ 104142817_聽取裝置\                        ← 申請案號_案件名稱（截 20 字）
   ├─ 20151218_1042071383-0_收_申請書.pdf      ← 公文日期_公文文號_收|發_文件名稱（截 40 字）
   ├─ 20170104_10620002240_發_發文抄件.pdf
   ├─ …（依檔名排序即審查歷程順序）
   ├─ 104142817_聽取裝置_全卷.pdf              ← 給了 --merge 才有
   ├─ case_info.json                           ← 書目與公文清單快照（含每個檔案的下載狀態）
   └─ download_log.jsonl                       ← 下載稽核紀錄（含工具版本）
```

- 日期一律西元 `YYYYMMDD`。同一公文同名多檔，第二個起加 `-2`、`-3`。
- 已下載與否以「公文文號＋文件名稱」判斷；智慧局日後補登公文，重跑只會補新的。
- 沒有檔案的公文（如「繳納申請費」）只記在 `case_info.json`，不產生 PDF。

## 9. 輸出遮蔽

- 為防帳密外洩，所有輸出都經過遮蔽：
  - **已知帳密**：工具讀得到的 S092 帳號與密碼（環境變數、`config.json`、`--config`），長度 6 以上者，
    出現在任何地方都整段換成 `***`。
  - **形狀**：任何**連續 24 個以上、至少含一個英文字母的英數字串**（例如存取權杖）整段換成 `***`。
  - **不回聲輸入**：號碼格式錯誤時，錯誤訊息與 `input_raw` 都不帶你輸入的原文；
    batch 清單的無效片段只給行號。參數錯誤的訊息也不帶你打的值。
- 遮蔽範圍：你輸入內容的回聲（號碼、路徑）、錯誤訊息、本機路徑（`output_dir`、`files[].output_file` 等）、
  stderr 的進度與記錄。書目內容（`case_info`、公文與檔案名稱、`relations[].title`）
  只遮已知帳密，不做形狀遮蔽，以免誤傷。
- 寫到磁碟的東西（資料夾名、檔名、`case_info.json`、`download_log.jsonl`）一律精確遮蔽已知帳密。
- 有任何欄位被遮過時，物件帶 `"redacted": true`。看到 `***` 是遮蔽，不是資料損壞；
  若路徑被遮，請用你自己給的 `--out` 推算位置，或直接列該資料夾。
- `--out` 的路徑若含已知帳密或上述形狀會被直接拒絕（`kind: usage`），請換路徑；
  合法但很長的英數資料夾名（如 `PatentDownloadsWorkspace2026`）也會被擋，這是憑證保護的代價。

## 10. 已知資料特性（不是 bug）

- 涵蓋範圍：約 2008 年（民國 97 年）以後申請、且已公開的案件。更早的案件（含其公開號、公告號）
  與尚未公開的案件，官方一律回「案號不公開」→ `not_public`。
- 關聯案：分割、分割改請、改請新型都以「母案／子案」出現。**一案兩請**的另一案、**衍生設計**與其母案，
  官方關聯案資料都沒有連結——請使用者自行提供號碼，分別下載。
- `--with-relations` 只展開一層（主案的直接母案、子案）；要更遠的家族，對 `related[].app_no` 再跑 `relations`。
- PDF 由官方即時產生，同一文件兩次下載大小可能差數 bytes，屬正常。
- 案件名稱、案件狀態、文件名稱都是官方原文（中文）。

## 11. 範例

```
tipo-s092-cli --json reference
tipo-s092-cli --json normalize TWI642307
tipo-s092-cli --json list I642307
tipo-s092-cli --json download 104142817 --out D:\patent-work\tipo
tipo-s092-cli --json download I642307 --merge --with-relations --out D:\patent-work\tipo
tipo-s092-cli --json relations 104142817
tipo-s092-cli --json batch D:\patent-work\cases.txt --merge --out D:\patent-work\tipo
tipo-s092-cli --json --version
```

原始碼版同義：在專案根目錄執行 `python cli_launcher.py --json …`（或 `python -m s092_downloader --json …`）。
