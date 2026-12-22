<p align="center"><img src="https://raw.githubusercontent.com/jeffpny1123/MultiTool-Releases/main/icon.png" width="128" alt="Rabi Toolkit icon"></p>

# Rabi Toolkit 拉比工具箱

A lightweight Windows automation tool (.NET 9 WinForms, single-file `.exe`). Build your own macros with keyboard and mouse actions, on-screen image matching, loops, conditions and background execution, and chat with your own AI (Claude / ChatGPT / Gemini, or a free local AI) by text or voice to answer questions, open apps and websites, or write scripts for you.

一款輕量的 Windows 自動化工具（.NET 9 WinForms，單一 `.exe` 檔案）。可自行編寫巨集腳本，支援鍵盤與滑鼠操作、螢幕圖像比對、循環、條件判斷及背景執行；亦可透過文字或語音連接你自己的 AI（Claude／ChatGPT／Gemini，或免費的本地 AI），進行問答、開啟程式及網頁，或協助編寫腳本。

Developed by / 開發者：**白兔糖v3v**
Interface languages / 介面語言：Traditional Chinese, Simplified Chinese, English, Japanese, Korean, Russian, Spanish, Portuguese (Brazil), German, French / 繁體中文、簡體中文、英文、日文、韓文、俄文、西班牙文、葡萄牙文（巴西）、德文、法文 — switch at the bottom-left; the system language is used on first launch / 可於左下角切換，首次開啟時跟隨系統語言

---

## Download 下載

👉 **[Latest release 最新版本](https://github.com/jeffpny1123/MultiTool-Releases/releases/latest)**

1. Download `RabiToolkit-vX.X.zip` and extract it.
   下載 `RabiToolkit-vX.X.zip` 並解壓。
2. Run `RabiToolkit.exe` — no installation or .NET needed.
   直接執行 `RabiToolkit.exe`，無須安裝，亦無須 .NET。
3. Rabi Toolkit updates itself automatically when a new version is released here.
   有新版本時，Rabi Toolkit 會自動更新。

Optional free Workshop plugins (`video-download.mtplugin`, `stocks.mtplugin`) are attached to each release: open **Workshop → + New ▾ → Import** to add them.
每個版本亦附上免費工作坊插件（`video-download.mtplugin`、`stocks.mtplugin`），可於**工作坊 → + 新增 ▾ → 匯入**加入。

An internet connection is needed each time Rabi Toolkit starts: it checks for updates and closes if it can't update.
每次開啟 Rabi Toolkit 時均須連接網絡：程式會檢查更新，無法更新時會關閉。

Keep `RabiToolkit.exe` and the `data` folder together — your scripts, screenshots and settings are stored in `data`.
`RabiToolkit.exe` 須與 `data` 資料夾放在一起，你的腳本、截圖及設定都儲存在 `data` 內。

> If the target program (e.g. a game) runs as Administrator, run Rabi Toolkit as Administrator as well; otherwise Windows will block the simulated input.
> 若目標程式（例如遊戲）以系統管理員身分執行，Rabi Toolkit 亦須以系統管理員身分執行，否則 Windows 會阻擋模擬輸入。

This repository only hosts release files; the source code is private.
此 repo 只用作發佈檔案，原始碼並不公開。

---

## Features 功能

**My Scripts 我的腳本** — build automation scripts step by step / 逐步編寫自動化腳本

| Step 步驟 | Description 說明 |
|---|---|
| Key press 按鍵 | Any key or key combination (e.g. `Shift + Alt + T`), including the middle and side mouse buttons; hold for N milliseconds, press down only, or release only.<br>任何按鍵或組合鍵（例如 `Shift + Alt + T`），包括滑鼠中鍵及側鍵；可設定按住 N 毫秒、僅按下或僅彈起。 |
| Mouse 滑鼠 | Left button, right button or wheel (chosen from a drop-down) at a position, with a 3-second position picker. Buttons: hold, press down only, or release only. Wheel: up / down N notches. **Drag**: "Down" at A → delay → "Up" at B.<br>於指定座標使用左鍵、右鍵或滾輪（下拉式選單選擇），並提供 3 秒倒數的座標拾取功能。按鍵可按住、僅按下或僅彈起；滾輪可向上／向下捲動 N 格。**拖曳**：在 A 點「按下」→ 延遲 → 在 B 點「彈起」。 |
| Mouse move 滑鼠移動 | Move the mouse from A to B over N milliseconds without pressing any button (0 = jump instantly); works in background mode too.<br>於 N 毫秒內將滑鼠由 A 點移到 B 點，不按任何按鍵（0 = 立即跳到）；背景執行亦適用。 |
| Delay 延遲 | Pause for N milliseconds, or a random time between two values.<br>暫停 N 毫秒（ms），或於兩個時間之間隨機暫停。 |
| Type text 輸入文字 | Types a piece of text (any language); line breaks press Enter.<br>輸入一段文字（支援中文），換行會按 Enter。 |
| Find image & click 搵圖點擊 | Snip screen regions (up to 6 images per step) and click the best match above the similarity threshold.<br>擷取螢幕區域作為目標圖片（每個步驟最多 6 張），並點擊相似度最高且達到門檻的位置。 |
| Loop / Break 循環／中斷循環 | Repeat steps N times (0 = forever), optionally stop after N seconds or at a set clock time, and break out early when needed. When a loop ends, everything inside it stops at once and keys / buttons it pressed down are released.<br>重複執行步驟 N 次（0 代表無限次），可設定運行 N 秒後或到指定時間停止，並可提前跳出循環。循環結束時，其內所有步驟會即時停止，循環內按下的按鍵／滑鼠鍵會自動彈起。 |
| Parallel 同時運行 | Two or more branches (add more with **+**, up to 8) run at the same time; the next step runs after all branches finish.<br>兩條或以上支線（可按 **+** 新增，最多 8 條）同時執行，全部完成後才執行下一步。 |
| IF condition IF 條件 | Image found, image not found, pixel color, **text on screen**, **number on screen** (compare with > ≥ < ≤ = ≠), **variable compare**, clock time, countdown or time limit (script has run for N seconds). Several conditions can be combined with **AND / OR**; IFs can be nested. Text and numbers are read with Windows' built-in text recognition.<br>條件包括：找到圖片、找不到圖片、指定位置的顏色、**畫面出現文字**、**畫面數字比較**（> ≥ < ≤ = ≠）、**變數比較**、現實時間、倒數計時及時限（腳本已運行 N 秒）。多個條件可用 **AND／OR** 組合；可多層巢狀使用。文字及數字以 Windows 內置文字辨識讀取。 |
| System 系統 | Open an app, close a program, switch to a window, shut down the PC, or play a sound (once or repeating).<br>打開應用程式、關閉程式、切換視窗、關閉電腦，或播放音效（播放一次或不斷重複）。 |
| Variable 變數 | Set, add to or subtract from a named variable, or **read a number from a screen area** (e.g. HP or money). Variables start at 0 each run and are shared by the main thread, threads and IFs; use `{name}` in Type text and Notify.<br>設定、增加或減少一個具名變數，或**讀取畫面範圍內的數字**（例如血量、金錢）。每次運行由 0 開始，主線程、線程及 IF 共用；可於「輸入文字」及「通知」中以 `{變數名}` 插入數值。 |
| Notify 通知 | Shows a Windows notification and / or sends a message to Discord (webhook set in **Settings → Notifications**).<br>顯示 Windows 通知及／或傳送訊息至 Discord（webhook 於**設定 → 通知**設定）。 |
| Run script 行其他腳本 | Runs another script's main steps once, using this script's window settings; handy for reusing common parts.<br>以此腳本的視窗設定，執行另一個腳本的主線程步驟一次，方便重用常用部分。 |
| Stop script 停止腳本 | Stops the whole script, including all IF blocks and threads.<br>停止整個腳本，包括所有 IF 區塊及線程。 |

- **Threads**: click **+ New thread** below the main thread to add threads that run alongside it.
  **線程**：於主線程下方按 **+ 新線程**，新增與主線程同時運行的線程。
- **Record**: click **● Record** at the top of the editor, then play normally; keys, mouse buttons and wheel (not mouse movement) and the delays between them become steps. Press **F10** to stop.
  **錄製**：於修改頁頂部按 **● 錄製**，然後正常操作；按鍵、滑鼠鍵、滾輪（不記錄滑鼠移動）及其間隔會變成步驟。按 **F10** 停止。
- Run **once** or **continuously**, with a per-script **hotkey** to start and stop.
  可選擇**執行一次**或**持續執行**，每個腳本可設定獨立**快捷鍵**開始及停止。
- **Target window**: pick the program window a script works in (in the script list, the preview page or the editor). Positions are **relative to that window and scale with its size**, so you can move or resize it. If the same program is open several times, each window can be picked separately (`#1`, `#2`…).
  **目標視窗**：可選擇腳本運行的程式視窗（於腳本列表、預覽頁或修改頁設定）。座標**相對於該視窗並按視窗大小比例換算**，可隨意移動或調整視窗大小。同一程式開啟多個時可分別選擇（`#1`、`#2`…）。
- **Foreground mode** (default) uses the real mouse and keyboard; with a target window chosen, it switches to that window before starting. Only one foreground script can run at a time.
  **前景執行**（預設）使用真實滑鼠及鍵盤；已選擇目標視窗時，會先切換至該視窗再開始。同一時間只可運行一個前景腳本。
- **Background mode** captures, clicks, drags and types only inside the target window, even when it is covered by other windows. Some games (e.g. many DirectX games) do not accept background input; the window must not be minimized.
  **背景執行**只於目標視窗內擷取畫面、點擊、拖曳及輸入按鍵，即使被其他視窗遮擋亦可運行。部分遊戲（例如不少 DirectX 遊戲）不接受背景輸入；程式視窗不可最小化。
- **Administrator detection**: if the target program runs as Administrator, Rabi Toolkit offers to restart itself as Administrator (otherwise Windows blocks the input).
  **管理員權限偵測**：如目標程式以系統管理員權限執行，Rabi Toolkit 會提示以系統管理員身分重新啟動（否則 Windows 會阻擋輸入）。
- **Script list**: each script has its own **▶ Start / ■ Stop** button and a **run count** (once, N times or forever). Running scripts get a green frame and show their current round and step.
  **腳本列表**：每個腳本有獨立的 **▶ 開始／■ 停止** 按鈕及**運行次數**（一次、N 次或持續運行）。運行中的腳本會以綠色外框標示，並顯示目前輪數及步驟。
- **Monitor mode**: click **📺 Monitor mode** to see a live view of each script's target program (only scripts with a target window whose program is open). Tick scripts and start them together; each tile also has its own Start / Stop and shows the current step. Double-click a view to switch to that program. Views use Windows' DWM thumbnails (drawn by the GPU, no screenshots). Once scripts are running, ticked / running scripts move to the front and idle tiles stop showing their view to save resources. Views are only loaded while monitor mode is open.
  **監視模式**：按 **📺 監視模式** 即可即時查看各腳本目標程式的畫面（只顯示已設定目標視窗且程式正在開啟的腳本）。可勾選多個腳本一併開始；每格亦設有獨立的開始／停止按鈕並顯示目前步驟，雙擊畫面可切換至該程式。畫面使用 Windows DWM 縮圖（由顯示卡繪製，無須截圖）。腳本開始後，已勾選／運行中的腳本會排在最前，未運行的格不再顯示畫面以節省資源。只有在監視模式中才會載入畫面。
- **Emergency stop**: while scripts run, press **Esc 3 times** or push the mouse to the **top-left corner** of the screen to stop everything (only your own input counts, not the script's).
  **緊急停止**：腳本運行時連按 **3 下 Esc**，或將滑鼠移至螢幕**左上角**，即可停止所有腳本（只計你自己的操作，不計腳本模擬的輸入）。
- **Start several scripts together**: tick scripts in the list and click **Start selected**; **Stop all** stops every running script. One global hotkey does both: it starts the ticked scripts when nothing is running and stops all when something is.
  **多個腳本同時開始**：於列表勾選腳本後按**開始已選**；**全部停止**會停止所有運行中的腳本。同一個全域快捷鍵兼具兩者：沒有腳本運行時開始已選腳本，有腳本運行時全部停止。
- **Editing**: right-click a step to copy / cut / paste it (loops, IFs and branches are copied with everything inside) or insert a new step above / below. **↶ Undo** at the bottom-right restores the last change. Loops and parallel steps can be collapsed, and the top bar stays visible while scrolling.
  **編輯**：右鍵步驟可複製／剪下／貼上（循環、IF 及支線會連同其內容一併複製），或在上方／下方插入新步驟。右下角 **↶ 復原** 可還原上一次改動。循環及同時運行可摺疊，捲動時頂部列保持顯示。
- **Run speed** (0.5x – 3.0x) on the preview page scales delays, hold times, check intervals and countdowns; it can be changed while the script is running.
  預覽頁的**運行速度**（0.5x – 3.0x）會按倍率調整延遲、按住時間、檢查間隔及倒數，運行中亦可即時更改。
- **⏰ Schedule / notify** (top of the editor): start a script **daily at a set time** on chosen weekdays, **start it when Rabi Toolkit opens**, and get a **notification when it finishes or fails** (Windows + Discord). The same settings are on the **⏰** button of each script in the list, which also shows the schedule and the next start date and time.
  **⏰ 定時／通知**（修改頁頂部）：可設定**每日指定時間**（可揀星期幾）自動開始、**開啟 Rabi Toolkit 時自動開始**，以及**完成或出錯時通知**（Windows + Discord）。腳本列表每個腳本的 **⏰** 按鈕亦可設定，並會顯示定時及下次開始的日期和時間。
- Scripts are validated before running (missing images, unset keys, empty loops, etc.).
  執行前會自動檢查腳本（例如缺少圖片、未設定按鍵、空白循環等）。
- **Auto update** checks GitHub Releases whenever Rabi Toolkit opens (including when it starts with Windows, or when you open it again while it is running). A new version is downloaded and installed and the app restarts, without asking. Rabi Toolkit must be on the latest version: if it can't reach GitHub, a "Couldn't check the version" box offers only Retry or Exit.
  **自動更新**：每次開啟拉比工具箱時（包括開機自動啟動，以及程式已開啟時再次開啟）檢查 GitHub Releases。有新版本會自動下載、替換並重新開啟，無須確認。必須使用最新版本：無法連線至 GitHub 時會顯示「無法檢查版本」，只可選擇「重試」或「離開」。

**Script library 腳本庫** — share scripts peer-to-peer, no server / 點對點分享腳本，無須伺服器

- Open it with **Script library →** at the bottom-right of **My Scripts**.
  於**我的腳本**右下角按 **腳本庫 →** 開啟。
- Search and download scripts shared by users who currently have Rabi Toolkit open; files come directly from their PC. If they are offline or unreachable, the download fails.
  搜尋及下載目前開啟 Rabi Toolkit 的用戶所公開的腳本，檔案直接從對方電腦傳送；對方離線或無法連線則無法下載。
- Share your own: turn on sharing in **Script library → Sharing settings**, then right-click a script → **Share to library**. Your IP address is visible to other users while sharing; window handles, hotkeys and your user folder path are not shared.
  公開自己的腳本：於 **腳本庫 → 分享設定** 開啟分享，再於腳本右鍵選擇 **公開到腳本庫**。分享期間你的 IP 地址會被其他用戶看到；視窗、快捷鍵及用戶資料夾路徑不會被分享。
- Before adding a downloaded script, its system actions and typed text are listed for you to confirm. Downloaded scripts never start automatically.
  加入下載的腳本前，會列出其中的系統動作及輸入文字供你確認；下載的腳本不會自動開始。

**Tool library 工具庫** — choose which tools appear in the sidebar / 選擇側欄顯示的工具

- Tools are shown as tiles with a search box. **Install** adds a tool to the sidebar and **Remove** hides it again; your scripts and videos are kept. A fresh download starts with no tools installed; when upgrading from an older version, **My Scripts** stays installed.
  工具以方格排列，並設有搜尋欄。按**安裝**會在側欄加入該工具，按**移除**則會隱藏；你的腳本及影片會保留。全新下載時預設未安裝任何工具；由舊版更新時，**我的腳本**會保持已安裝。
- Tools that need extra files download them when installed (e.g. the recorder downloads FFmpeg, about 100 MB). No server of our own is involved.
  需要額外檔案的工具會於安裝時下載（例如螢幕錄影會下載約 100 MB 的 FFmpeg），不經任何自設伺服器。
- **Categories** (Gaming, Media, Productivity, System, Network) and **All / Installed / Not installed** tabs can be combined; commonly used tools are listed first and beta tools last.
  **分類**（遊戲、媒體、效率、系統、網絡）可與**全部／已安裝／未安裝**分頁一併篩選；常用工具排在最前，測試版排在最後。
- Only the newest batch of tools shows a **NEW** badge at the top-right of their tile, and these tools are listed first; older NEW badges disappear when a newer batch is released.
  只有最新一批推出的工具會於方格右上角顯示 **NEW** 並排在最前；推出新一批工具後，舊的 NEW 會自動消失。

**Email 電子郵件** — Gmail-style email client, install it from the Tool library / 類似 Gmail 的電郵程式，於工具庫安裝

- Accounts: **Gmail** (app password), **Outlook / Hotmail** (Microsoft sign-in; the first time you register a free Azure app for a Client ID — step-by-step instructions are in the Add account window) and **other IMAP** mailboxes (Yahoo, iCloud, work mail…). Passwords and tokens are encrypted with Windows DPAPI and stay on your PC.
  帳戶：**Gmail**（應用程式密碼）、**Outlook／Hotmail**（微軟帳戶登入；首次需在 Azure 註冊免費 App 取得 Client ID，加入帳戶視窗內有詳細步驟）及**其他 IMAP** 郵箱（Yahoo、iCloud、公司郵箱等）。密碼及登入資料以 Windows DPAPI 加密，只儲存在你的電腦。
- Several accounts at once, plus **All accounts** — every inbox merged into one list with a coloured tag showing which account each email belongs to.
  可同時使用多個帳戶，並有**全部帳戶**——所有收件匣合併為一個清單，每封郵件以顏色標籤顯示所屬帳戶。
- Folders, search, star, mark unread, archive, delete, spam; the list fills the window and opening an email shows it full-size (← Back / Esc returns).
  資料夾、搜尋、星號、標為未讀、封存、刪除、垃圾郵件；清單佔滿整個畫面，開啟郵件後以全畫面顯示（按「← 返回」或 Esc 返回清單）。
- Compose, reply, reply all and forward with attachments (drag files in); new-mail notifications.
  撰寫、回覆、全部回覆及轉寄，支援附件（可直接拖入檔案）；有新郵件通知。
- Emails are shown with Microsoft Edge WebView2 with scripts disabled; **remote images are blocked by default** (senders can't tell when you opened an email) — click **Show images** or always allow a sender.
  郵件以 Microsoft Edge WebView2 顯示並停用指令碼；**預設封鎖遠端圖片**（寄件人無法得知你何時開啟郵件），可按**顯示圖片**或一律允許某寄件人。
- **AI**: summarize an email, sort the inbox into Action needed / Later / Ads, draft a reply, or write an email for you.
  **AI**：摘要郵件、將收件匣分為需要處理／稍後再看／廣告、草擬回覆，或代為撰寫郵件。
- **AI watch** (✦ AI 監聽): the AI reads each new email and notifies you (Windows notification, and Discord if set up in Settings → Notifications) when it matches a topic you set.
  **AI 監聽**：AI 閱讀每封新郵件，與你設定的主題相關時通知你（Windows 通知；已在「設定 → 通知」設定 Discord 則一併通知）。
- **Label rules** (＋ 新增分組規則): make a new label and have mail from a sender, to an address, or with a subject or words filed into it automatically; it stays in the inbox too. Existing matching mail can be added at once. On Gmail you can also create a real Gmail filter (sign in to Google once), so mail is sorted even when the toolkit is closed; other accounts are sorted by the toolkit when it checks for mail. Right-click an email for "New label rule for this sender", or right-click a label to edit or delete its rule.
  **分組規則**（＋ 新增分組規則）：建立新分組，按寄件人、收件人、主旨或字詞自動放入郵件，收件匣照樣看得到；可一併放入現有符合的郵件。Gmail 帳戶可同時建立真正的 Gmail 篩選器（需登入 Google 一次），工具箱關閉時亦會分類；其他帳戶由工具箱檢查郵件時分類。於郵件按右鍵可「為此寄件人新增分組規則」，於分組按右鍵可修改或刪除規則。
- Replies don't include earlier messages unless you tick **Include original** (added in Gmail's quote style); paste images straight into the message with Ctrl+V.
  回覆預設不附上之前的紀錄，勾選**附上原文**才會以 Gmail 引用格式加入；圖片可按 Ctrl+V 直接貼入內文。

**Workshop 工作坊** — make your own tools, install it from the Tool library / 製作自己的工具，於工具庫安裝

- A plugin is a folder with `manifest.json`, `ui.html` and JavaScript. Plugins can call web APIs, show notifications, store data and encrypted keys, read files you pick, use your AI and start your scripts through the `mt.*` API.
  插件是一個包含 `manifest.json`、`ui.html` 及 JavaScript 的資料夾，可透過 `mt.*` API 連接網上 API、彈出通知、儲存資料及加密金鑰、讀取你選擇的檔案、使用你的 AI 及開始你的腳本。
- Built-in code editor (CodeMirror) with **Save**, **Run** (live preview on the right), a log panel and an API reference.
  內置程式碼編輯器（CodeMirror），設有**儲存**、**試行**（右邊即時預覽）、記錄區及 API 說明。
- **AI write**: chat with your AI, which asks about anything unclear, then writes or changes the plugin; apply or undo with one click.
  **AI 幫我寫**：與你的 AI 對話，它會先問清楚不明確的地方，再編寫或修改插件，可一鍵套用或復原。
- Safety: each plugin only reaches the websites listed in its manifest, permissions are shown and must be allowed before it runs, and it can't touch other files or run programs (unless it has the exec permission below).
  安全：插件只可連接 manifest 內列明的網站，運行前會列出權限並須同意，亦無法存取其他檔案或執行程式（取得下述 exec 權限者除外）。
- With the **exec** permission (shown as a warning), a plugin can download programs into its own folder and run them, use the shared FFmpeg, and save to folders you pick (`mt.download`, `mt.exec`, `mt.ffmpeg`, `mt.file.pickFolder`). Nothing else on your computer can be run.
  取得 **exec** 權限（會顯示警告）的插件可將程式下載到自己的資料夾並執行、使用共用的 FFmpeg，以及儲存到你選擇的資料夾（`mt.download`、`mt.exec`、`mt.ffmpeg`、`mt.file.pickFolder`）；電腦上其他程式一律不能執行。
- `name` and `description` in `manifest.json` can be an object such as `{"zh-Hant": "股票", "en": "Stocks"}`; the one matching the interface language is shown.
  `manifest.json` 的 `name` 及 `description` 可寫成 `{"zh-Hant": "股票", "en": "Stocks"}` 之類的物件，按介面語言顯示。
- **Add to sidebar**: a plugin gets its own sidebar item and runs whenever Rabi Toolkit is open. Plugins follow the light / dark theme and can be exported / imported as `.mtplugin` files.
  **加到工具欄**：插件在左側工具欄有自己的一格，開啟 Rabi Toolkit 時便會運行。插件會跟隨日光／深色主題，並可匯出／匯入為 `.mtplugin` 檔。
- **New ▾** offers **New tool** (a page of its own, as above), **New plugin** and **Import**.
  **新增 ▾** 可選擇**新工具**（有自己的介面，即上述的工具）、**新插件**及**匯入**。
- **Plugins** (`"type": "mod"`) have no page of their own: `mod.js` runs in the background and changes how Rabi Toolkit itself looks — **themes** with `mt.app.addTheme` (all colours, a background image across the whole window, a font file, card transparency; e.g. an anime theme), plus the sidebar, title bar, home page and settings page with `mt.ui.*` (override text, colours, fonts, sizes or images, hide elements, add buttons / pictures / HTML panels, listen for clicks or page changes). Elements are picked with CSS-like selectors (`@sidebar Label#themeMenu`); **🔍 Pick element** copies the selector of whatever you Ctrl + click. Existing tools' pages and windows can't be changed — write a new tool for new features.
  **插件**（`"type": "mod"`）沒有自己的介面：`mod.js` 在背景運行，修改 Rabi Toolkit 本身的外觀——以 `mt.app.addTheme` 加入**主題**（全部顏色、鋪滿整個視窗的背景圖、字型檔、卡片透明度，例如動漫主題），以及用 `mt.ui.*` 修改側欄、標題列、首頁及設定頁（override 文字、顏色、字型、大小或圖片、隱藏元件、加入按鈕／圖片／HTML 面板，以及監聽點擊或切換頁面）。元件以類似 CSS 的 selector 選擇（`@sidebar Label[key="拉比工具箱"]`）；**🔍 選擇元件**會複製你 Ctrl + 按下的元件的 selector。現有工具的頁面及視窗不可修改——如需新功能，請編寫新工具。
- Plugin themes appear in the **Theme** menu at the bottom left of the sidebar (Light / Dark / plugin themes); choosing one restarts Rabi Toolkit. `mt.ui` changes are restored as soon as a plugin is turned off or reloaded, and also apply to elements created later. When several plugins change the same thing, the later one in the Workshop order wins (↑ / ↓ to reorder). Plugins must be turned on (**⏻ Turn on**) and need the "change Rabi Toolkit's look" permission; password boxes can't be read or changed.
  插件主題會出現在左側欄底部的**主題**選單（日光／夜間／插件主題），選擇後會重新啟動。`mt.ui` 的修改在插件停用或重新載入時會即時還原，之後才建立的元件亦會自動套用。多個插件修改同一樣東西時，按工作坊的次序，排後面的會蓋過前面的（可按 ↑／↓ 調整）。插件須**⏻ 啟用**並同意「修改 Rabi Toolkit 的外觀」權限；密碼欄不能讀取或修改。

**Screen Recorder 螢幕錄影** — install it from the Tool library / 於工具庫安裝

- Record the full screen, a region or a window, with system audio and / or microphone, each with its own volume (0–300%).
  錄製全螢幕、指定範圍或指定視窗，可同時錄製電腦聲音及／或咪高峰，兩者可分別調整音量（0–300%）。
- Frame rate 15–144 FPS; resolution Original / 720P / 1080P / 2K / 4K (never upscales); show or hide the mouse cursor.
  幀率 15–144 FPS；解像度可選原始／720P／1080P／2K／4K（不會放大）；可選擇是否錄製滑鼠游標。
- Codec H.264 / H.265 (HEVC) / AV1 with GPU encoding (NVIDIA / Intel / AMD, auto-detected) or CPU only; quality Highest / High / Medium / Low; output MP4, MKV or AVI.
  編碼器 H.264／H.265（HEVC）／AV1，可用顯示卡編碼（自動偵測 NVIDIA／Intel／AMD）或只用 CPU；品質分最高／高／中／低；輸出 MP4、MKV 或 AVI。
- **Show mouse clicks**: an expanding ring appears where you click (left = orange, right = blue, middle = green) and is recorded into the video.
  **錄製滑鼠點擊**：點擊位置會出現擴散圓圈（左鍵橙色、右鍵藍色、中鍵綠色），並會錄入影片。
- Start / stop with a hotkey from anywhere. A small timer appears at the top-right while recording and is not captured in the video.
  可於任何地方以快捷鍵開始／停止。錄影期間右上角會顯示計時器，計時器不會被錄入影片。
- **Recent recording** shows the latest video with **Play** and **Delete** (moves it to the Recycle Bin).
  **最近錄影**顯示最新的影片，可**播放**或**刪除**（移至資源回收筒）。
- While the Screen Recorder page is open or a recording is running (even after switching to another tool), a frame on screen shows the recording area (blue, red while recording); it is not captured in the video. Drag its edges or corners to resize, drag the top bar to move, and click the label at the top-left to choose another recording area.
  停留在螢幕錄影頁或錄影期間（即使切換到其他工具），畫面上會以框顯示錄影範圍（藍色，錄影時變紅色），框不會被錄入影片；可拖曳四邊或四角調整大小、拖曳頂部移動位置，按左上角標籤可選擇其他錄影範圍。

**Video Editor 影片剪輯** — Clipchamp-style editing, install it from the Tool library / 類似 Clipchamp 的影片剪輯，於工具庫安裝

- **Timeline** with text, video and audio tracks: add videos, images and audio (or drag them in), trim by dragging clip edges, move and reorder clips, split at the playhead, delete and undo. Projects are saved automatically.
  **時間軸**設有文字、影片及音訊軌：加入影片、相片及聲音（亦可拖曳加入），拖曳片段兩邊剪頭尾、拖曳移動及排序、於播放頭分割、刪除及復原。專案自動儲存。
- **Live preview with sound**; scrubbing the timeline shows the frame at that point.
  **即時預覽連聲音**；拖曳時間軸會顯示該位置的畫面。
- **Preview volume**: the speaker and slider next to the timeline zoom buttons change only how loud the preview plays (click the speaker to mute); the video itself is not changed.
  **預覽音量**：時間軸放大／縮小按鈕旁的喇叭及音量條只調整預覽播放的音量（按喇叭可靜音），不會改變影片本身。
- **Text** titles / captions (position, size, colour, dark background, fade), **background music** (volume, fade in / out), **transitions** between clips (fade, dissolve, slide, wipe, circle, pixelate…), **speed** 0.25x – 4x, rotate / flip, fit or fill, brightness / contrast / saturation / black & white.
  **文字**標題／字幕（位置、大小、顏色、黑色底、淡入淡出）、**背景音樂**（音量、淡入／淡出）、片段之間的**轉場**（淡入淡出、溶解、滑動、擦除、圓形、馬賽克等）、**速度** 0.25x – 4x、旋轉／翻轉、完整顯示或填滿、亮度／對比／飽和度／黑白。
- **Image overlays** (stickers / logos): drop a photo onto the preview or onto Video 2+, drag text and images to position them, drag a corner or scroll to resize; opacity and fade.
  **疊圖**（貼圖／logo）：把相片拖入預覽畫面或影片 2 軌以上，可直接拖曳文字及圖片調整位置、拖曳四角或滾輪調整大小；可調不透明度及淡入淡出。
- **Main video position and size**: click the main video in the preview, then drag it to move it or drag a corner / scroll to resize; X, Y and size can also be set on the right.
  **主影片位置及大小**：在預覽畫面點選主影片，可拖曳移動，或拖曳四角／滾輪調整大小；亦可在右邊設定橫向、直向位置及大小。
- **Multiple tracks of every kind** — click “+” next to a track name to add text, video or audio tracks (drag a track name to reorder); items on different tracks can overlap (e.g. background music + sound effects), drag up / down to change track. **Video 2 and above = overlays (picture-in-picture / images)**. Clips snap to each other's edges, Shift + click selects several clips, and **Merge** joins adjacent clips. **Detach audio** from a video clip onto an audio track. The time display also shows the current / total frame.
  **每種軌都可以加多條**——按軌名旁的「+」新增文字、影片或音軌（拖曳軌名可調整次序），不同軌可以重疊（例如背景音樂＋音效），上下拖曳可換軌；**影片 2 軌以上＝疊加（子母畫面／圖片）**。拖曳時會吸附其他片段頭尾；Shift + 左鍵可多選，**合併**可把相連片段合成一段。可把影片的聲音**分離音軌**到音訊軌。時間旁亦顯示目前幀數／總幀數。
- **Open with**: right-click a video or photo in File Explorer → Open with → Video Editor (Rabi Toolkit) opens it in a new project (registered for the current user only, removed when the tool is uninstalled).
  **開啟檔案**：在檔案總管右鍵影片或相片 →「開啟檔案」→「影片剪輯 (Rabi Toolkit)」，會開新專案並加入檔案（只登記目前使用者，移除工具時會清除）。
- **Edit with Rabi Toolkit**: right-click a video or photo → **Edit with Rabi Toolkit** (on Windows 11, under "Show more options"); several selected files go into one project.
  **使用 Rabi Toolkit 編輯**：右鍵影片或相片 →「使用 Rabi Toolkit 編輯」（Windows 11 位於「顯示更多選項」），多選的檔案會放入同一個專案。
- **Export**: choose whether the folder opens after the export finishes (remembered).
  **匯出**：可選擇匯出完成後是否打開資料夾（會被記住）。
- **Fade in / out with a colour** at the start and end of each clip, for smooth joins between clips.
  每段片段開頭／結尾可**由顏色淡入、淡出至顏色**（可自選顏色），方便銜接影片。
- **Aspect ratio** 16:9, 9:16 (Shorts / Reels / TikTok), 1:1, 4:3, 3:4, 4:5, 5:4, 3:2, 2:3, 21:9, 2:1 or a **custom size**; 720p – 4K; 24 / 30 / 60 fps. **Export** MP4, MOV, MKV, AVI, WebM or WMV (H.264 formats can use GPU acceleration), or **audio only** as MP3, WAV, M4A or FLAC. Settings are grouped in collapsible sections.
  **畫面比例** 16:9、9:16（Shorts／Reels／TikTok）、1:1、4:3、3:4、4:5、5:4、3:2、2:3、21:9、2:1 或**自訂尺寸**；720p 至 4K；24／30／60 fps。**匯出** MP4、MOV、MKV、AVI、WebM 或 WMV（H.264 格式可用顯示卡加速），或**只匯出聲音**為 MP3、WAV、M4A 或 FLAC。設定分成可摺疊的區塊。

**Instant Replay 精彩重播** — keeps recording in the background, saves the last moments on a hotkey / 背景持續錄影，按快捷鍵儲存最近一段

- Keeps the last 15 s – 5 min of the screen (with system audio / microphone) and saves it as MP4 only when you press the hotkey, like ShadowPlay. Nothing is saved otherwise.
  背景保留最近 15 秒至 5 分鐘的畫面（可連電腦聲音／咪高峰），按快捷鍵才儲存為 MP4，類似 ShadowPlay；未按則不會儲存任何內容。
- Choose screen, FPS, resolution, quality, audio volume and cursor; can start automatically with Rabi Toolkit.
  可選擇螢幕、FPS、解像度、品質、音量及滑鼠游標；可於開啟 Rabi Toolkit 時自動開始。

**Key Remap 遊戲改鍵** — turn one key into another / 將一個按鍵變成另一個按鍵

- Rules like Caps Lock → Ctrl or mouse side button → F; targets can be keys or mouse buttons. Each rule can be limited to one program. On / off with a hotkey.
  規則例如 Caps Lock → Ctrl、滑鼠側鍵 → F；目標可為按鍵或滑鼠鍵，每條規則可限定只於指定程式生效，並可用快捷鍵開關。

**Window Manager 視窗管理**

- Keep any window on top, set its opacity (10–100%), make it borderless fullscreen or center it. Hotkeys act on the window in front.
  將任何視窗置頂、設定透明度（10–100%）、變為無邊框全螢幕或置中；快捷鍵作用於最前面的視窗。

**Clipboard History 剪貼簿紀錄**

- Remembers copied text and images (searchable, pinnable). A hotkey opens a popup anywhere; press 1–9 to paste. Text history can optionally be kept after restart; images stay in memory only.
  記錄複製過的文字及圖片（可搜尋、釘選）；快捷鍵可於任何地方開啟小視窗，按 1–9 直接貼上。文字紀錄可選擇於重新開啟後保留；圖片只保留於記憶體。

**Text Recognition 文字辨識**

- Select any area on screen (or an image file) to extract its text with Windows' built-in OCR — offline, no download. Copies the result automatically.
  框選畫面任何範圍（或選擇圖片檔），以 Windows 內建 OCR 擷取文字——離線使用，無須下載，並自動複製結果。

**Converter 格式轉換** — two tabs: Media and Documents / 分「影音」及「文件」兩個分頁

- **Media**: convert video, audio and images (MP4, MKV, WEBM, AVI, MOV, GIF, MP3, WAV, M4A, PNG, JPG, WEBP), resize and trim. Drag files in, convert in batches with progress. FFmpeg (~100 MB) is downloaded on first use from inside the tab.
  **影音**：影片、聲音、圖片互相轉換（MP4、MKV、WEBM、AVI、MOV、GIF、MP3、WAV、M4A、PNG、JPG、WEBP），可縮小及剪輯頭尾；可拖曳檔案批次轉換並顯示進度。首次使用時於分頁內下載 FFmpeg（約 100 MB）。
- **Documents**: convert between Excel (.xlsx), CSV, TSV and JSON without Office. Each sheet becomes its own file, or merge several files into one workbook. CSV output in UTF-8 with BOM (opens correctly in Excel), UTF-8, Big5 or GBK; old Big5 CSVs are detected automatically. Old `.xls` is not supported.
  **文件**：Excel（.xlsx）、CSV、TSV、JSON 互相轉換，無須安裝 Office。每張工作表輸出一個檔案，或將多個檔案合併為一個活頁簿。CSV 可輸出 UTF-8（附 BOM，Excel 可正常顯示中文）、UTF-8、Big5 或 GBK；自動辨認舊 Big5 CSV。不支援舊版 `.xls`。

**Video Downloader 影片下載** — now a free Workshop plugin / 現為免費工作坊插件

- Import `video-download.mtplugin` (attached to each release) in Workshop. Paste a link from YouTube, Bilibili, Twitch, TikTok, X, Vimeo, SoundCloud and 1000+ other sites and save it as MP3 or MP4; playlists supported. yt-dlp ([Unlicense](https://github.com/yt-dlp/yt-dlp)) and FFmpeg are downloaded on first use. Only download content you have the right to use.
  於工作坊匯入 `video-download.mtplugin`（每個版本均有附上）。貼上 YouTube、Bilibili、Twitch、TikTok、X、Vimeo、SoundCloud 等 1000 多個網站的連結，儲存為 MP3 或 MP4，支援播放清單。首次使用時下載 yt-dlp 及 FFmpeg。只下載你有權使用的內容。

**Stocks 股票** — free Workshop plugin / 免費工作坊插件

- Import `stocks.mtplugin`. US, Hong Kong and Canadian stocks and crypto from Yahoo Finance (no sign-up, may be delayed): watchlist grouped by market with ★ favourites, popular lists, area / line / candlestick / OHLC charts with MA20 / MA50 and volume (scroll to zoom, drag to pan), gain / loss from your buy price, and price / daily-move alerts. For reference only, not investment advice.
  匯入 `stocks.mtplugin`。資料來自 Yahoo Finance（毋須註冊，可能有延遲），涵蓋美股、港股、加股及加密貨幣：按市場分組的自選股及 ★ 標記、熱門股票、面積／線／K 線／美國線走勢圖，附 MA20／MA50 及成交量（滾輪縮放、拖動移動），按買入價計算盈虧，以及到價／單日升跌提醒。只供參考，並非投資建議。

**Performance Monitor 效能監控** — three tabs: Performance, Ping and Game Mode / 分「效能」、「Ping 監看」及「遊戲模式」三個分頁

- Live CPU, GPU, RAM, VRAM, disk and network usage with graphs, plus GPU temperature on NVIDIA cards, using Windows' own performance counters. Lists the programs using the most CPU and memory.
  即時顯示 CPU、GPU、RAM、VRAM、磁碟及網絡用量與走勢圖，NVIDIA 顯示卡另顯示 GPU 溫度，使用 Windows 內置效能計數器；並列出最耗 CPU 及記憶體的程式。
- **Game overlay**: a small always-on-top, click-through box in a screen corner, with a hotkey. Choose items, corner, font size and opacity. Works with borderless / windowed games (exclusive fullscreen covers it).
  **遊戲疊加**：於螢幕角落顯示永遠置頂、滑鼠可穿透的小框，並設有快捷鍵；可選擇顯示項目、位置、字體大小及不透明度。適用於無邊框／視窗模式遊戲（獨佔全螢幕會將其覆蓋）。
- **Ping**: pings up to 8 targets (e.g. 1.1.1.1, your router or a game server) every second and shows latency, packet loss and jitter with graphs; the overlay can show ping too.
  **Ping 監看**：每秒 ping 最多 8 個目標（例如 1.1.1.1、路由器或遊戲伺服器），以走勢圖顯示延遲、封包遺失及抖動；遊戲疊加亦可顯示 Ping。
- **Game Mode**: one click (or a hotkey) closes the apps you list and switches to the High performance power plan; click again to restore the power plan and reopen the closed apps.
  **遊戲模式**：一鍵（或快捷鍵）關閉你指定的程式並切換至高效能電源計劃；再按一下即還原電源計劃及重新開啟已關閉的程式。

**File Repair 檔案修復** — install it from the Tool library / 於工具庫安裝

- Drop in files that won't open and they're checked and repaired automatically; the repaired copy is saved next to the original (or a chosen folder) with "(已修復)" added to the name — the original is never changed.
  將無法開啟的檔案拖入即自動檢查及修復；修復後另存一份於原檔旁（或指定資料夾），檔名加上「(已修復)」，不會更改原檔。
- **Video / audio** (FFmpeg): rebuild the index and timestamps without re-encoding, fix a wrong extension, re-encode damaged files to H.264 / AAC (or always, for players that can't play HEVC / AV1). MP4 / MOV recordings cut off by a crash or power loss (no `moov` index) are rebuilt with **untrunc** from a working reference video recorded on the same device.
  **影片／聲音**（FFmpeg）：不重新壓縮下重建索引及時間戳、修正副檔名、損壞的檔案重新壓縮為 H.264／AAC（亦可一律轉換，供不支援 HEVC／AV1 的播放器使用）。錄影途中當機或斷電而遺失 `moov` 索引的 MP4／MOV，可選擇同一部裝置錄製的正常影片作參考，以 **untrunc** 重建。
- **Photos**: JPEG with junk before the header or a missing end, PNG with CRC errors or cut off (the missing rows are filled with grey), wrong extensions; HEIC / WEBP are converted to PNG.
  **相片**：JPEG 檔頭前有多餘資料或結尾遺失、PNG 校驗碼錯誤或不完整（遺失的行以灰色填補）、副檔名錯誤；HEIC／WEBP 轉為 PNG。
- **ZIP / Word / Excel / PowerPoint / EPUB**: rebuilt from the surviving local file headers when the central directory is damaged or the file is cut off; incomplete entries are listed.
  **ZIP／Word／Excel／PowerPoint／EPUB**：中央目錄損壞或檔案不完整時，從殘餘的檔頭重建，並列出不完整的項目。
- **PDF** (qpdf): rebuild a damaged cross-reference table, strip junk before the header and add a missing end.
  **PDF**（qpdf）：重建損壞的交叉參照表、移除檔頭前的多餘資料及補回結尾。
- FFmpeg, qpdf and untrunc are downloaded only when a file needs them, after asking.
  FFmpeg、qpdf 及 untrunc 只會在需要時經詢問後下載。

**Cloud Server 雲端伺服器** · **Flash Games Flash 小遊戲** — install them from the Tool library / 於工具庫安裝

- **Cloud Server**: rent a cloud server from Vultr (billed by Vultr by usage, with your own Vultr API key) and start Minecraft, Palworld, Valheim or Terraria servers and Discord bots in one click; several can run at once, 24/7, without leaving your own PC on.
  **雲端伺服器**：向 Vultr 租用雲端伺服器（費用按用量由 Vultr 直接收取，使用你自己的 Vultr API 金鑰），一鍵開設 Minecraft、Palworld、Valheim、Terraria 伺服器及 Discord bot；可同時運行多個，24 小時無須開著自己的電腦。
- **Flash Games**: add `.swf` files and play classic Flash games with the open-source Ruffle emulator (downloaded on first use, about 10 MB). No Flash Player needed.
  **Flash 小遊戲**：加入 `.swf` 檔即可用開源 Flash 模擬器 Ruffle 遊玩（首次使用時自動下載，約 10 MB），無須安裝 Flash Player。

**Documents 文書工具** — install it from the Tool library / 於工具庫安裝

- **One tool for office files** — the file type decides the editor. Documents (.docx), spreadsheets (.xlsx), slides (.pptx) and PDF, with menus modelled on Google Docs / Sheets / Slides.
  **一個工具處理文書檔案** — 按檔案類型使用對應的編輯器。支援文件（.docx）、試算表（.xlsx）、簡報（.pptx）及 PDF，選單參考 Google 文件／試算表／簡報。
- **Document editor** — fonts, sizes, colours, styles, lists, tables, images, headers and footers, page setup, find and replace, printing; saves back to .docx. A backup of the original is kept in `data\office\backup` the first time a file is overwritten.
  **文件編輯器** — 字型、大小、顏色、樣式、清單、表格、圖片、頁首頁尾、頁面設定、尋找及取代、列印；儲存為 .docx。首次覆寫檔案前，會把原檔備份到 `data\office\backup`。
- **Spreadsheet editor** — formulas, number formats, fonts, colours, borders, merged cells, freeze panes, sort, filter, find and replace, multiple sheets; saves back to .xlsx and can export the current sheet as CSV. **Charts** (column, bar, line, area, pie) float over the grid, follow the cell values and are saved as real Excel charts; charts of these types made in other programs are read back and stay editable. **Pictures** float over the grid too and scroll with their cells (move, resize, delete, or Insert → Image), and are kept on save along with cell notes. Other chart types (stacked, combined, scatter, 3D), pictures placed inside cells, pivot tables, conditional formatting and data validation are not supported yet: such files open with a warning and are saved as a new file so the original is never overwritten.
  **試算表編輯器** — 公式、數字格式、字型、顏色、框線、合併儲存格、凍結窗格、排序、篩選、尋找及取代、多個工作表；儲存為 .xlsx，並可把目前的工作表匯出為 CSV。**圖表**（直條圖、橫條圖、折線圖、區域圖、圓形圖）浮於格線上、隨儲存格數值更新，並儲存為真正的 Excel 圖表；其他程式製作的同類圖表亦可讀回並繼續修改。**圖片**同樣浮於格線上並跟隨儲存格捲動（可拖動、調整大小、刪除，或「插入 → 圖片」），儲存時連同儲存格註解一併保留。暫未支援其他圖表類型（堆疊、組合、散佈、立體）、放置於儲存格內的圖片、樞紐分析表、條件式格式及資料驗證：開啟此類檔案時會提示，儲存時會另存新檔，不會覆寫原檔。
- **Slides editor** — slide list, add / duplicate / delete / reorder slides, move and resize objects, edit text, text boxes, images, font size and colour, background colour, speaker notes (existing notes only), full-screen slideshow, export to PDF. Edits are written into the original file, so animations, masters and charts that were not touched are kept.
  **簡報編輯器** — 投影片清單，新增／複製／刪除／排序投影片，移動及縮放物件，修改文字，文字方塊、圖片、文字大小及顏色、背景顏色、演講者備忘稿（只限原本已有者）、全螢幕播放、匯出 PDF。修改直接寫入原檔，未改動的動畫、母片及圖表會保留。
- **Home with history, separate windows, Windows integration** — create or open by type, reopen recent files, open several windows, and register as an "Open with" / default app for .docx, .xlsx, .pptx and .pdf, each with its own file icon.
  **首頁及歷史紀錄、獨立視窗、Windows 整合** — 按類型新增或開啟、重開最近的檔案、同時開啟多個視窗，並可登記為 .docx、.xlsx、.pptx 及 .pdf 的「開啟檔案」/ 預設程式（各有專屬檔案圖示）。
- **AI** — with an AI connected, ask about the document or have the AI rewrite, format, add or remove paragraphs.
  **AI** — 已連接 AI 時，可詢問文件內容，或讓 AI 改寫、設定格式、加入或刪除段落。
- Everything is processed on your PC; the editor page cannot access the network.
  所有處理均在你的電腦進行；編輯器頁面無法連接網絡。

**PDF Editor PDF 修改器** — part of Documents; PDF files open in it automatically / 屬於文書工具，開啟 PDF 檔案時自動使用

- **Annotate**: add text (any language), images, pen strokes, highlights and white-out boxes; drag to move, drag the corner to resize, Delete to remove. Undo / redo.
  **加註**：加入文字（任何語言）、圖片、畫筆、螢光筆及塗白方塊；拖曳移動、拖曳角落調整大小、按 Delete 刪除，可復原／重做。
- **Sign**: draw your signature or use an image, place it anywhere; signatures can be remembered for next time (stored on this PC only).
  **簽名**：手畫簽名或使用圖片，放在任何位置；可記住簽名供下次使用（只儲存在本機）。
- **Pages**: rotate, delete, move up / down, add a blank page, and append pages from another PDF (merge). Saved as a new PDF; the original is never changed.
  **頁面**：旋轉、刪除、上移／下移、加入空白頁，以及加入另一個 PDF 的頁面（合併）。另存為新 PDF，不會更改原檔。
- **Forms**: fill in the PDF's own text fields, checkboxes and drop-downs directly (values are saved into the PDF); its Reset / Print / Save buttons work. Add your own **fillable fields** (text field, multi-line field, checkbox, Print button, Reset button) to turn any PDF into a fillable form or contract.
  **表單**：直接填寫 PDF 自帶的輸入欄、剔選方格及下拉選單（數值會寫入 PDF）；其重設／列印／儲存按鈕亦可使用。可加入自己的**可填寫欄位**（輸入欄、多行輸入欄、剔選方格、列印按鈕、重設按鈕），把任何 PDF 變成可填寫的表格或合約。
- **Recent files** on the start screen: reopen with one click, remove single entries or clear the list. **Print** from the toolbar (Ctrl+P).
  開始畫面設有**最近開啟**清單：一按重新開啟，可移除個別紀錄或全部清除。工具列可**列印**（Ctrl+P）。
- **Windows integration**: PDFs can be opened in their own window (several at once) with the ⧉ button; right-click a PDF → **Open with Rabi Toolkit - PDF** (on Windows 11, under "Show more options"), and Rabi Toolkit can be chosen as the default PDF app in Windows Settings. Removed again when the tool is uninstalled.
  **Windows 整合**：按 ⧉ 可用獨立視窗開啟 PDF（可同時開多個）；右鍵 PDF →**使用 Rabi Toolkit - PDF 開啟**（Windows 11 於「顯示更多選項」內），並可在 Windows 設定中選擇 Rabi Toolkit 作為預設 PDF 程式。移除工具時會一併清除。
- **Private**: files are processed only on your PC; the editor page cannot reach the internet.
  **私隱**：檔案只在你的電腦處理；編輯器頁面無法連接互聯網。
- **AI** (shown when an AI is connected): ask about the document (summary, key points, questions) or tell the AI to rotate / delete / move pages, add text or add fillable fields; changes can be undone.
  **AI**（已連接 AI 時顯示）：查詢文件內容（摘要、重點、提問），或讓 AI 旋轉／刪除／移動頁面、加入文字或可填寫欄位；改動可復原。

**Rabi Design 設計工具** — install it from the Tool library / 於工具庫安裝

- **Photo editor** — layers with blend modes and opacity; rectangle, ellipse, lasso and magic-wand selections (add / subtract / intersect); brush (with pen pressure) and eraser with size, hardness and opacity; fill, color picker, move (whole layer or the selected pixels); cut / copy / paste (also from other programs); image size, canvas size, crop, rotate and flip; undo history. Opens PNG, JPG, WebP, BMP and GIF; saves PNG, JPG, WebP or a Rabi Design project (`.rdesign`) that keeps the layers. The first time a file is overwritten a backup is kept in `data\design\backup`.
  **修圖** — 圖層（混合模式、不透明度）；矩形、橢圓、套索及魔術棒選取（加入／減去／交集）；筆刷（支援手寫筆壓力）及橡皮擦，可調大小、硬度及不透明度；填色、滴管、移動（整個圖層或選取部分）；剪下／複製／貼上（亦可貼上其他程式的圖片）；圖片尺寸、畫布尺寸、裁切、旋轉及翻轉；復原紀錄。可開啟 PNG、JPG、WebP、BMP 及 GIF；儲存為 PNG、JPG、WebP，或保留圖層的設計工具專案（`.rdesign`）。首次覆寫檔案前，會把原檔備份到 `data\design\backup`。
- **Photo tools, adjustments and filters** — polygonal lasso, crop tool, pencil, clone stamp, gradient, editable text layers and shape tools (rectangle, ellipse, line); Free Transform (scale, rotate, flip); Adjustments: Brightness/Contrast, Levels, Curves, Exposure, Vibrance, Hue/Saturation, Color Balance, Black & White, Photo Filter, Invert, Posterize, Threshold, Desaturate and Auto Tone / Contrast / Color; Filters: Gaussian and Motion Blur, Unsharp Mask, Sharpen, Add Noise, Median, Mosaic, Emboss, Find Edges and High Pass, all with live preview; Fill and Stroke; Select → Reselect, Feather, Expand, Contract, Border, Smooth; Layer via Copy / Cut, Merge Visible, Stamp Visible, Arrange; grid. Keyboard shortcuts follow the ones common photo editors use (V M L W C I B S E G T U H Z tool keys with Shift to cycle, [ ] brush size, Shift+[ ] hardness, number keys for opacity, Ctrl+T, Ctrl+L, Ctrl+M, Ctrl+U, Ctrl+B, Ctrl+I, Ctrl+J, Ctrl+E, Ctrl+Shift+E, Ctrl+Alt+Shift+E, Ctrl+Alt+Z, Ctrl+Alt+F, Shift+F5, Shift+F6, Alt+[ ], hold Space / Ctrl for a temporary Hand / Move tool, Alt+click with painting tools to pick a color).
  **修圖工具、調整及濾鏡** — 多邊形套索、裁切工具、鉛筆、仿製印章、漸層、可再修改的文字圖層及形狀工具（矩形、橢圓、直線）；任意變形（縮放、旋轉、翻轉）；調整：亮度／對比、色階、曲線、曝光度、自然飽和度、色相／飽和度、色彩平衡、黑白、相片濾鏡、負片、色調分離、臨界值、去色及自動色調／對比／顏色；濾鏡：高斯及動態模糊、遮色片銳利化、銳利化、增加雜訊、中間值、馬賽克、浮雕、找出邊緣及高反差保留，全部可即時預覽；填滿及筆畫；重新選取、羽化、擴張、縮減、邊框、平滑；拷貝／剪下的圖層、合併可見圖層、蓋印可見圖層、排列順序；格點。快捷鍵跟從常見修圖軟件的習慣。
- **Web Builder** (also in the Tool library as its own tool) — build a web page without writing code: drag headings, text, buttons, images, boxes, dividers and videos onto the page, or start from section templates (hero, three features, image + text, footer). Elements snap to a 12-column grid with 8 px rows and can be moved between sections; double-click text to edit it in place. On phones, elements stack top to bottom automatically (background boxes behind other elements are hidden, large text is scaled down); you can reorder them, hide them or set their height just for phones. Projects are saved as `.rweb`; **Export React project** creates a Vite + React + TypeScript project (one component per section, CSS grid layout, images in `src/assets`) — run `npm install` and `npm run dev`.
  **網頁工具**（亦可於工具庫獨立安裝）——無須編寫程式碼即可製作網頁：將標題、文字、按鈕、圖片、方塊、分隔線及影片拖放至頁面，或從區塊範本開始（頂部大標題、三欄特色、圖片 + 文字、頁尾）。元件自動對齊 12 欄格線（每行 8 px），可移到其他區塊；按兩下文字即可直接修改。手機版會自動由上至下排列（包住其他元件的底色方塊會隱藏，大字會縮小），亦可只為手機調整次序、隱藏或設定高度。專案儲存為 `.rweb`；「匯出 React 專案」會產生 Vite + React + TypeScript 專案（每個區塊一個元件，以 CSS Grid 排版，圖片放在 `src/assets`），執行 `npm install` 及 `npm run dev` 即可。
- **Workspace** — tools on the left (related tools grouped, hold or right-click for the rest), options bar on top, document tab, and Color, Swatches, Navigator, History and Layers panels on the right. Drag any panel tab to regroup it, dock it on either side or float it over the canvas; collapse a side to icons; Tab hides all panels; Window → Reset layout. The layout is remembered.
  **工作區** — 左邊工具列（同類工具收埋一組，撳住或右鍵揀其他）、頂部工具選項列、文件分頁，右邊有顏色、色板、導覽、步驟紀錄及圖層面板。拖曳面板分頁即可重新分組、停駐到左右兩邊或浮動於畫布上；可把一邊收合為圖示；Tab 隱藏所有面板；「視窗 → 還原預設版面」。版面會自動記住。
- **Vector drawing** — selection (move, Alt-drag to duplicate, scale and rotate handles), direct selection of anchors and handles, pen, pencil (smoothed), type, line, rectangle (rounded corners), ellipse, polygon, star, eyedropper; fill and stroke with stroke width, caps, corners and dashes; Properties, Align / Distribute, Shape operations (unite, minus front, intersect, exclude), Objects list (show, lock, rename, reorder), Color, Swatches and History panels; group / ungroup, arrange, flip and rotate, paste in front / back, artboard size. Opens and saves SVG and `.rdesign` projects; exports PDF (vector; drawings with Chinese or other non-Latin text are embedded as a high-resolution image) and PNG.
  **向量繪圖** — 選取（移動、Alt 拖曳複製、縮放及旋轉把手）、直接選取錨點及把手、鋼筆、鉛筆（自動平滑）、文字、直線、矩形（圓角）、橢圓、多邊形、星形、滴管；填色及筆畫（粗細、端點、轉角、虛線）；內容、對齊／分佈、形狀運算（聯集、減去前方、交集、排除）、物件清單（顯示、鎖定、改名、排序）、顏色、色板及步驟紀錄面板；群組／解散、排列、翻轉及旋轉、原地貼上、畫板尺寸。開啟及儲存 SVG 及 `.rdesign` 專案；匯出 PDF（向量；含中文等文字時改以高解像度圖片嵌入）及 PNG。
- Everything is processed on your PC; the editor page cannot access the network. Command line: `RabiToolkit.exe --design [file]`.
  所有處理均在你的電腦進行；編輯器頁面無法連接網絡。命令列：`RabiToolkit.exe --design [檔案]`。

**NAS Manager NAS 管理** — for Synology NAS, install it from the Tool library / 適用於 Synology NAS，於工具庫安裝

- Browse your NAS like Google Drive (grid or list view, remembered): drag-and-drop upload, download, new folder, rename, delete and share links. Shared folders are the top level.
  以類似 Google Drive 的方式瀏覽 NAS（格狀或清單檢視，會記住選擇）：拖放上載、下載、新增資料夾、改名、刪除及建立分享連結；最頂層為共用資料夾。
- System status (CPU, RAM, disks), Wake-on-LAN, restart and shut down. Supports two-step verification and self-signed HTTPS certificates (you confirm the certificate once). Passwords are encrypted with Windows DPAPI; a NAS that connected before is reconnected automatically when Rabi Toolkit starts.
  系統狀態（CPU、RAM、硬碟）、遙距開機（Wake-on-LAN）、重新啟動及關機。支援兩步驗證及自簽 HTTPS 證書（首次確認一次）。密碼以 Windows DPAPI 加密；曾成功連線的 NAS 會在開啟 Rabi Toolkit 時自動連線。

**Disk & App Manager 磁碟及軟件管理** (formerly Disk Space & Health / 前稱「磁碟空間及健康」)

- Used / free space for every drive, and drive health (status, temperature, SSD life used, power-on hours, read / write errors) from Windows' built-in storage data. Temperature, wear and hours need Rabi Toolkit to run as Administrator.
  顯示每個磁碟的已用／剩餘空間，以及 Windows 內置存放裝置資料中的硬碟健康（狀態、溫度、SSD 已用壽命、開機時數、讀寫錯誤）。溫度、損耗及開機時數須以系統管理員身分執行 Rabi Toolkit。
- **Space analysis**: scan a drive or folder and browse it as a treemap; the 30 largest files (100 MB+) are listed. Right-click to open in Explorer or move to the Recycle Bin (with confirmation).
  **空間分析**：掃描磁碟或資料夾並以方格圖瀏覽，列出最大的 30 個檔案（100 MB 以上）；右鍵可於檔案總管開啟或移至資源回收筒（會先確認）。
- **Duplicate files**: finds files with identical content (size → first 64 KB → full SHA-256). Ticked files go to the Recycle Bin; at least one file is always kept in each group.
  **重複檔案**：找出內容完全相同的檔案（先比大小 → 頭 64 KB → 整個檔案的 SHA-256）。已選的檔案移到資源回收筒，每組最少保留一個。
- **Startup programs**: disable or re-enable programs that start with Windows (the same mechanism as Task Manager; nothing is deleted). **Installed software**: search, sort by size, and open a program's own uninstaller.
  **開機程式**：停用或重新啟用開機自動執行的程式（與工作管理員相同的機制，不會刪除任何項目）。**已安裝軟件**：搜尋、按大小排序，並開啟該軟件自己的解除安裝程式。

**Image Tools 圖片處理** · **QR Codes 二維碼** · **Screen Translator 畫面翻譯** · **Expense Tracker 記帳** · **Unit & Currency Converter 單位及匯率換算** · **Drafting 繪圖**

- **Image Tools**: batch resize, compress, convert (JPG / PNG / BMP / GIF / TIFF), auto levels, brightness / contrast / saturation, sharpen, text watermark, rename and strip photo metadata. Originals are never changed.
  **圖片處理**：批次縮小、壓縮、轉換格式（JPG／PNG／BMP／GIF／TIFF）、自動調整光暗、亮度／對比／飽和度、銳化、文字水印、重新命名及清除相片資料。原圖不會被修改。
- **QR Codes**: create codes for text, links, Wi-Fi and contacts, or read one from the screen, an image or the clipboard. The encoder and decoder are written in-house (no third-party library) and run offline.
  **二維碼**：產生文字、網址、Wi-Fi 及聯絡人二維碼，或由畫面、圖片、剪貼簿讀取。編碼及解碼均為自行編寫（沒有使用第三方程式庫），離線運作。
- **Screen Translator**: draw a box on the screen and the text inside is translated whenever it changes, using Windows' built-in text recognition and the AI you chose (local AI works offline).
  **畫面翻譯**：在畫面上畫一個框，框內文字一變就翻譯；使用 Windows 內置文字辨識及你選擇的 AI（本地 AI 可離線使用）。
- **Expense Tracker**: daily income and spending, monthly totals, spending by category, CSV export. Stored only on your PC.
  **記帳**：每日收支、每月總結、各類別支出、匯出 CSV。資料只儲存在你的電腦。
- **Unit & Currency Converter**: offline unit conversion; daily exchange rates from public data (no AI, no account), cached for offline use.
  **單位及匯率換算**：離線單位換算；匯率使用公開的每日數據（無須 AI、無須帳戶），並會快取供離線使用。
- **Drafting** (first version): 2D drafting with lines, polylines, circles, arcs, text and dimensions; layers, object snap and a command line (L, C, M, TR…); move, copy, rotate, mirror, offset, trim, extend and fillet. Opens and saves DXF, exports SVG / PNG and prints to scale. Written from scratch, no third-party libraries.
  **繪圖**（初版）：2D 製圖，支援直線、聚合線、圓、弧、文字及尺寸標註；圖層、物件捕捉及指令列（L、C、M、TR…）；移動、複製、旋轉、鏡射、偏移、修剪、延伸、圓角。可開啟及儲存 DXF，匯出 SVG／PNG，按比例列印。全部自行編寫，沒有使用第三方程式庫。

**Remote Desktop 遠端桌面** — the Rabi Remote engine, built in / 內置 Rabi Remote 引擎，無須額外程式

- Low latency: the screen is captured with DXGI and encoded to H.264 on the GPU (NVIDIA NVENC, AMD AMF or Intel QSV, otherwise Windows' own encoder); the viewer decodes it in hardware. Video goes over UDP with Reed-Solomon error correction (smooth on long, lossy links), and the bitrate and resolution follow your connection automatically.
  低延遲：以 DXGI 擷取畫面，再用 GPU 編碼成 H.264（NVIDIA NVENC、AMD AMF 或 Intel QSV，沒有則用 Windows 內置編碼器）；觀看端以硬件解碼。畫面經 UDP 傳送並附 Reed-Solomon 糾錯（長途、會掉包的網絡亦流暢），位元率及解析度會按網速自動調整。
- Two tabs, Tailscale and Basic, each with this PC's address and password on the left and the computers to connect to on the right. Connect over Tailscale: online PCs are listed, one click to connect; or stream a single program with "Choose window…". Sound comes with the picture, and the host's cursor shape is shown with no lag. Works both ways with Rabi Remote (same protocol, port 47900).
  分為「Tailscale 版」及「基本版」兩頁，左邊為此電腦的地址及密碼，右邊為可連線的電腦。經 Tailscale 連線：自動列出在線電腦，一按即可連線；亦可用「選擇視窗…」只串流單一程式。聲音隨畫面傳送，並以對方的游標形狀顯示、零延遲。可與 Rabi Remote 互相連線（相同通訊協定，連接埠 47900）。
- Toolbar: picture quality, 30 / 60 fps, volume, Chinese / English input switch, full screen, switch screen, switch program, clipboard sync, sending and fetching files, lock the PC, Task Manager. Win key and Alt+Tab go to the other PC.
  工具列：畫質、30／60 fps、音量、中英輸入切換、全螢幕、切換螢幕、切換程式、剪貼簿同步、傳送及取回檔案、鎖定電腦、工作管理員。Win 鍵及 Alt+Tab 會傳送至對方電腦。
- Without Tailscale: connect by ID with a one-time password (asks for your permission) or a fixed password, end-to-end encrypted (ECDH P-256, AES-GCM). There is no relay server, so this needs the host to be reachable directly.
  無須 Tailscale：以 ID 及一次性密碼（每次詢問是否允許）或固定密碼連線，全程端對端加密（ECDH P-256、AES-GCM）。沒有中轉伺服器，被控電腦須可直接連線。
- Security: 5 wrong passwords lock that address for 30 minutes; you get a Windows notification when someone connects, and a red frame with a Disconnect button surrounds the screen while it is being controlled.
  安全：連續輸入錯誤密碼 5 次會鎖定該位址 30 分鐘；有人連入時會彈出 Windows 通知，被控期間螢幕四邊會顯示紅框及「中斷」按鈕。

**Game Servers 遊戲伺服器** — host dedicated servers with Valve's SteamCMD / 使用 Valve 官方 SteamCMD 架設專用伺服器

- One-click install / update with download progress: Palworld, Valheim, Enshrouded, 7 Days to Die, Satisfactory, V Rising, ARK: Survival Ascended, Rust, Project Zomboid, Counter-Strike 2, plus any number of custom Steam dedicated servers (App ID + executable + arguments).
  一鍵安裝／更新並顯示下載進度：Palworld、Valheim、Enshrouded、7 Days to Die、Satisfactory、V Rising、ARK: Survival Ascended、Rust、Project Zomboid、Counter-Strike 2，另可無限新增自訂 Steam 專用伺服器（App ID + 執行檔 + 參數）。
- **Server info** tab: name, password, admin password, players, port and extra arguments (written into each game's config automatically), start with Rabi Toolkit, auto restart on crash, public / LAN IP, UPnP port opening, firewall exception, and scheduled backups with restore.
  **伺服器資訊**分頁：伺服器名稱、密碼、管理員密碼、人數、端口及額外參數（自動寫入各遊戲設定檔）、開啟 Rabi Toolkit 時自動開始、當機自動重新啟動、對外／區網 IP、UPnP 開放端口、防火牆例外，以及定時備份與還原。
- **Files** tab: quick folders, the game's config files with a built-in editor, and a file browser. **Console** tab: live output and commands.
  **檔案**分頁：常用資料夾、遊戲設定檔（內建編輯器）及檔案瀏覽；**控制台**分頁：即時輸出及輸入指令。
- Servers stop gracefully (save first) when stopped or when Rabi Toolkit closes.
  停止伺服器或關閉 Rabi Toolkit 時，會先讓伺服器儲存再停止。
- UPnP ports are closed as soon as a server stops (and expire after 2 hours if Rabi Toolkit closes unexpectedly); starting a server without a password shows a warning.
  伺服器停止後會立即關閉 UPnP 連接埠（Rabi Toolkit 意外關閉時亦會於 2 小時後自動失效）；未設定密碼便開啟伺服器時會顯示警告。
- **AI helper**: with an AI signed in, a cloud button at the bottom-right can fill in server settings ("8 players, password abc123"), edit game config files inside the server folder only, and read the last lines of the console to explain errors. **Ask AI why** appears when a server fails.
  **AI 助手**：已登入 AI 時，右下角雲朵按鈕可代為填寫伺服器設定（例如「8 人遊玩，密碼 abc123」）、只於伺服器資料夾內修改遊戲設定檔，並查看控制台最後數行解釋錯誤；伺服器出問題時會出現**問 AI 原因**按鈕。

**Settings 設定**

- Start with Windows, minimize to the system tray on close (asked the first time you close), check for updates. Light / dark theme and language are at the bottom-left.
  開機時啟動、關閉時最少化至系統匣（首次關閉時會詢問）、檢查更新。日光／夜間主題及語言於左下角切換。
- **Hotkeys**: one table with every installed tool's hotkey (editable). Tick **Use outside page** to use a hotkey anywhere; otherwise it only works on that tool's page. Duplicate hotkeys cannot be ticked.
  **快捷鍵**：一個表格列出所有已安裝工具的快捷鍵（可直接修改）。勾選**頁面外使用**即可於任何地方使用，否則只可在該工具頁使用；重複的快捷鍵無法勾選。
- **Notifications**: set a Discord webhook (with a **Test** button) for the Notify step and finish / error notifications.
  **通知**：設定 Discord webhook（設有**測試**按鈕），供「通知」步驟及完成／出錯通知使用。
- **Backup & restore**: export My Scripts, tool settings and hotkeys to one zip, and restore it on another PC. Downloaded tools, AI models, game servers and files over 50 MB are skipped.
  **備份及還原**：將我的腳本、各工具設定及快捷鍵匯出為一個 zip，可於另一部電腦還原；不包括下載的工具、AI 模型、遊戲伺服器及大於 50 MB 的檔案。
- **VPN**: send all of the toolkit's connections (built-in web pages, downloads, AI, mail, updates and the tools it launches) through your VPN, without affecting other apps and without running the VPN's own app. **NordVPN connects in one click**: paste an access token once (from Nord Account → NordVPN → Manual setup), pick a country or Automatic, and the fastest server is chosen for you. For others, import a WireGuard config file (for example from Surfshark's manual setup) or enter a SOCKS5 proxy with service credentials. While connected, the top right of the window shows where you're connected (e.g. "Connected to: Taiwan #123"); click it to open the VPN settings. **Virtual location** (on by default): built-in web pages that ask for your location get the VPN location instead of your real one. **Test connection** shows the IP and country you appear from; the kill switch (on by default) blocks every connection while the VPN is down. Local network addresses (NAS, localhost) stay direct. Changes take effect after a restart.
  **VPN**：令整個工具箱的連線（內建網頁、下載、AI、郵件、更新，以及它開啟的工具）經你的 VPN，不影響其他程式，亦無需開啟 VPN 的 App。**NordVPN 一鍵連接**：貼上一次 access token（Nord 帳戶 → NordVPN → 手動設定），選擇國家或「自動」，即會自動選擇最快的伺服器。其他服務可匯入 WireGuard 設定檔（例如 Surfshark 手動設定），或填寫 SOCKS5 代理及 service credentials。連線期間，視窗右上角會顯示連線位置（例如「連線至：Taiwan #123」），按一下可開啟 VPN 設定。**虛擬定位**（預設開啟）：內建網頁要求位置時，會取得 VPN 所在地而非你的真實位置。**測試連線**會顯示你出去的 IP 及國家；斷線保護（預設開啟）會在 VPN 中斷時封鎖所有連線。區域網絡地址（NAS、localhost）照常直接連線。修改後需重新啟動程式。
- **Sidebar order**: drag items in the sidebar up or down, or right-click for Move up / Move down / Reset order. Home stays at the top and Tool library / Settings at the bottom. Each item has a small icon.
  **側欄排序**：可直接拖曳側欄項目上下移動，或右鍵選擇上移／下移／重設排序；首頁固定在最頂，工具庫及設定固定在最底。每項附小圖示。

**AI Assistant AI 助手** — uses the AI command-line tool already installed and signed in on your computer / 使用你電腦上已安裝並已登入的 AI 命令列工具

- **Main screen**: the app opens on the AI chat. The sidebar has **New chat** at the top, your recent chats in the middle, and **All tools** (can be folded) with Tool library and Settings at the bottom. An empty chat shows suggestions (write an email, key points, translate, automation script, explain code, brainstorm) that fill the input box.
  **主畫面**：開程式即見 AI 對話。側欄最上面是**新對話**，中間是最近對話，下面是可摺起的**所有工具**及工具庫、設定。未有對話時會顯示建議（寫電郵、整理重點、翻譯、寫自動化腳本、解釋程式碼、想點子），按一下即填入輸入框。
- **AI teamwork**: under the model picker, turn on AI teamwork and pick which AI (and model) handles each role: General chat (the lead), Documents, Coding, Image generation, Video generation, Research, Translation, Content review, or your own roles. The lead answers simple questions itself, otherwise hands up to 4 tasks to the other AIs in order and combines the result. With Content review ticked, every final answer is checked once more. Image and video tasks open the local AI image / video window with the description filled in.
  **AI 分工**：於選擇模型的選單開啟 AI 分工，為每項分工選擇負責的 AI 及模型：一般對話（主管）、文書項目、程式編寫、圖片生成、影片生成、搜尋資料、翻譯、內容審查，亦可自訂分工。主管會直接回答簡單問題，否則按次序把最多 4 項工作交給其他 AI，最後整合答覆；勾選內容審查後，每次最後答覆都會再檢查一次。圖片及影片工作會開啟本機 AI 製圖／製影片視窗並填入描述。
- **Folder chats work like Claude Code**: once a chat is connected to a folder, the AI can read and write files, run commands and use the internet there without asking for each step (private places such as .ssh and browser data stay blocked). Chats without a folder are chat-only.
  **連接資料夾的對話與 Claude Code 一樣**：連接資料夾後，AI 可在該處讀寫檔案、執行指令及上網，無需逐步批准（.ssh、瀏覽器資料等私人位置仍然禁止）。未連接資料夾的對話只可對話。
- **Replies**: Markdown with tables, code boxes with a Copy button, and forms the AI can ask you to fill in (choose, then Submit sends your answers). Chats are grouped by project folder in the sidebar; the connected project shows under the input box.
  **回覆**：支援 Markdown 及表格、附「複製」按鈕的程式碼框，以及 AI 可要求你填寫的問卷（選擇後按「提交」即傳送答案）。側欄按專案資料夾分組顯示對話；已連接的專案顯示於輸入框下方。
- **Scheduled**: under New chat, set tasks for the AI to run once, daily, on chosen weekdays or every few hours; each result is saved as a new chat (⏰) with a notification. The app must be running; a missed run happens once when the app next starts.
  **排程**：於「新對話」下方設定讓 AI 一次、每日、每星期指定日子或每隔數小時執行的工作；結果會存成新對話（⏰）並發出通知。程式須開著才會執行；錯過的會在下次開啟程式時補做一次。
- **AI PC control (Claude Code, Codex, Gemini)**: turn on "Let AI control this PC" in the + menu of a chat. The AI can take screenshots, click, type, press keys and scroll; before it uses each new app, a card in the chat asks you to allow once, always in this chat, allow all apps, or decline. It can never control the Rabi Toolkit window itself.
  **AI 控制電腦（Claude Code、Codex、Gemini）**：於對話的「＋」選單開啟「允許 AI 控制電腦」。AI 可截圖、點按、輸入文字、按鍵及捲動；每次操作新的程式前，對話中會出現卡片讓你選擇允許一次、此對話一律允許、全部程式都允許或拒絕。AI 永遠不能操作拉比工具箱本身的視窗。
- **AI uses your tools (Claude Code, Codex, Gemini)**: in the AI chat, the AI can open any installed tool and use all its features — it reads the tool's buttons, fields and lists, clicks and fills them in for you (for example adding a Ledger entry or making a QR code), and can create scripts in My Scripts directly. A "Go to …" button under the reply opens the tool or the new item. Approval follows the permission setting (Manual asks every time, Semi-auto once per tool). Tools built as web pages (Documents, Rabi Design, Web Builder) are reached with PC control. AI chats inside My Scripts, Workshop and Game Servers also appear in the sidebar, grouped by tool.
  **AI 使用你的工具（Claude Code、Codex、Gemini）**：在 AI 對話中，AI 可開啟任何已安裝的工具並使用其所有功能——讀取工具的按鈕、欄位及清單，替你點按和填寫（例如新增一筆記帳或製作 QR 碼），亦可直接在「我的腳本」建立腳本。回覆下方的「前往 …」按鈕可開啟該工具或新項目。批准方式跟隨權限設定（手動每次詢問，半自動每個工具詢問一次）。以網頁製作的工具（文書工具、設計工具、網頁工具）需透過控制電腦操作。「我的腳本」、「工作坊」及「遊戲伺服器」內的 AI 對話亦會按工具分組顯示在側欄。

| Platform 平台 | Required tool 所需工具 |
|---|---|
| Claude | [Claude Code](https://claude.com/claude-code) |
| ChatGPT | [Codex CLI](https://github.com/openai/codex) |
| Gemini | [Gemini CLI](https://github.com/google-gemini/gemini-cli) |
| Local AI 本地 AI | Free, one-click download inside Rabi Toolkit (llama.cpp + Qwen3.5 2B / 4B) 免費，於 Rabi Toolkit 內一鍵下載（llama.cpp + Qwen3.5 2B／4B） |

- **Model** (“Model: … ▾” at the top): choose Opus / Sonnet / Haiku / Fable for Claude or Pro / Flash for Gemini, or type a custom model name.
  **模型**（上方「模型：… ▾」）：Claude 可選 Opus／Sonnet／Haiku／Fable，Gemini 可選 Pro／Flash，或輸入自訂模型名稱。
- **Sign in / out** from the **Account** dialog; the top-right corner shows the current status (e.g. `已登入 Claude - Pro`). Rabi Toolkit never handles your account, password or token — sign-in is done by each official tool in your browser, and usage counts towards your own plan.
  在「帳號」視窗中**登入／登出**，右上角顯示目前狀態（例如 `已登入 Claude - Pro`）。Rabi Toolkit 不會接觸你的帳戶、密碼或權杖——登入由各官方工具於瀏覽器完成，用量計入你自己的方案。
- **Chat history** is saved automatically (`data/ai/chats/`) and listed on the left; reopen a chat to continue it, or rename / delete it with a right-click.
  **對話紀錄**自動儲存（`data/ai/chats/`）並列於左側；重新開啟可繼續對話，右鍵可重新命名或刪除。
- **Script AI helper**: while editing a script, click the cloud button at the bottom-right to describe what you want. The AI rewrites the current script, and you can **apply** or **undo** the result. It cannot create screenshots or guess screen positions — it leaves those for you to fill in and lists them after applying.
  **腳本 AI 助手**：編輯腳本時按右下角的雲朵按鈕，描述你想要的效果，AI 會改寫目前的腳本，你可**套用**或**復原**。AI 無法擷取圖片或猜測螢幕座標，會留空並於套用後列出需自行補充的項目。
- **Local AI** runs entirely on your PC — no account, no cost, no internet after downloading; uses your graphics card (Vulkan) when available. Cantonese is supported (the 4B model is recommended).
  **本地 AI** 完全在你的電腦上運行——無須帳戶、無須付費，下載後無須上網；有顯示卡時自動以 Vulkan 加速。支援廣東話（建議使用 4B 模型）。
- **PC actions**: the AI knows the PC's current date and time, and can **open installed apps** (scanned each time, list saved to `data/ai/keywords.txt`) and **open websites** in your default browser (addresses come from the AI's own knowledge). Only `http/https` pages and Start-menu apps can be opened.
  **電腦操作**：AI 知道電腦的目前日期及時間，並可**開啟已安裝程式**（每次即時掃描，清單儲存於 `data/ai/keywords.txt`）及以預設瀏覽器**開啟網頁**（網址由 AI 自行提供）。只可開啟 `http/https` 網頁及「開始」選單中的程式。
- **Web search**: Claude, ChatGPT and Gemini can search the web for news, weather, prices and other current information.
  **網上搜尋**：Claude、ChatGPT 及 Gemini 可上網搜尋新聞、天氣、價格等最新資料。
- **Folder per chat**: connect a folder to a chat and the AI can write, run and debug code, and create / edit / delete files inside that folder. Without a folder the AI can only chat and cannot run commands or modify your files.
  **每個對話可連接資料夾**：連接後，AI 可於該資料夾內編寫、執行及除錯程式，並建立／修改／刪除檔案。未連接資料夾時，AI 只可對話，不能執行指令或修改你的檔案。
- **Attachments**: send images and documents (PDF, Word, Excel, PowerPoint, text and code files) together with your message — click 📎, drag files in, or paste a screenshot with Ctrl+V (up to 10 files, 30 MB each). Also works in the script, game server and Workshop AI helpers. Word / Excel / PowerPoint text is extracted so every AI can read it; the local AI can read text files but not images.
  **附件**：可連同訊息一併傳送圖片及文件（PDF、Word、Excel、PowerPoint、文字及程式碼檔）——按 📎、把檔案拖入，或按 Ctrl+V 貼上截圖（最多 10 個，每個 30 MB）。腳本、遊戲伺服器及工作坊的 AI 助手亦適用。Word／Excel／PowerPoint 會另外抽出文字，令每個 AI 都讀得到；本地 AI 可讀文字檔，但無法查看圖片。

**Voice chat 語音對話** — set up under **AI Assistant → Voice settings** / 於「AI 助手 → 語音設定」設定

- Press the hotkey once and speak; it sends automatically after a 1-second pause (cancels if nothing is said within 1 second). A small window appears at the top-right without stealing focus from your game.
  按一下快捷鍵即可說話，停頓 1 秒後自動傳送（1 秒內沒有說話則取消）。小視窗會出現在右上角，不會搶走遊戲的焦點。
- Speech is recognized **offline on your PC** with Whisper (one-time model download; large-v3-turbo recommended for Cantonese). Recognition language: Cantonese, Mandarin, English or auto.
  語音以 Whisper **於本機離線辨識**（模型只需下載一次；廣東話建議使用 large-v3-turbo）。辨識語言：廣東話、普通話、英文或自動判斷。
- The reply (up to 50 words) is read aloud with a Windows voice (Cantonese voices supported) and is not saved.
  回答（50 字內）會以 Windows 語音讀出（支援廣東話語音），對話不會儲存。

---

## Changelog 更新紀錄

### v0.3.43
- **New: AI Video Studio: Memory guard** — when another app, such as a game, suddenly needs a lot of graphics memory while a video is being generated, generation pauses before the memory runs out. If that isn't enough, the finished steps are kept and ComfyUI is closed to free the memory; when the other app is closed, generation continues by itself from the saved step, even if you closed Rabi Toolkit in between. On by default, with a button at the top. Works with the ComfyUI on this PC started by the app and a graphics card with 4 GB or more of its own memory; Wan starts over after its memory is freed. A game that is already open before you start generating may not be detected.
  **新增：AI 影音工作室：記憶體防線**——生成緊片嗰陣，其他程式（例如遊戲）突然要大量顯示記憶體，就會喺爆之前自動暫停。仲係唔夠就留低做好嘅步數，閂咗 ComfyUI 騰返記憶體；閂咗嗰個程式之後，會自動由存檔嗰步繼續，中途閂過拉比工具箱都得。預設開，頂部有掣可以隨時開關。要用程式自己開嘅本機 ComfyUI，同埋有 4 GB 或以上專用記憶體嘅顯示卡；Wan 騰空之後要重頭嚟。開始生成之前已經開住嘅遊戲未必偵測到。

### v0.3.42
- **Fix: AI Video Studio: all-black MiniMax H3 videos after a graphics card crash** — saved steps are now checked. If a step comes out with broken values, generation stops right away instead of carrying on for hours, the good steps are kept, and you can continue from there; broken steps saved by an earlier version are redone. An all-black result is no longer marked as done: every step is kept and only the final decoding is repeated. Steps are also written fully to disk, so they survive a PC crash. Needs the ComfyUI on this PC started by the app.
  **修正：AI 影音工作室：顯示卡死機之後 MiniMax H3 出全黑片**——每步存檔而家會檢查。有一步嘅數值壞咗就即刻停，唔會再做幾個鐘先發現係黑片；之前好嘅步數會留低，可以由嗰度繼續，舊版存低嘅壞步數會重做。全黑嘅結果唔會再當完成：所有步數留低，只需要重做最後解碼。存檔亦會寫實落硬碟，成部機死機都仲喺度。要用程式自己開嘅本機 ComfyUI。
- **Fix: AI Video Studio: more memory left for Windows** — on AMD PCs with built-in graphics and 32 GB or more of dedicated graphics memory (such as Ryzen AI Max), ComfyUI now leaves 4 GB free for Windows and the display driver, to lower the chance of running out of memory and a black screen.
  **修正：AI 影音工作室：留多啲記憶體畀 Windows**——內置顯示卡而且分咗 32 GB 或以上專用顯示記憶體嘅 AMD 電腦（例如 Ryzen AI Max），ComfyUI 會預留 4 GB 畀 Windows 同顯示驅動，減低爆記憶體同黑畫面嘅機會。

### v0.3.41
- **New: AI images: default art style** — the AI Image window and the AI Video Studio's keyframes, character images and scene images now use a hand-drawn Japanese TV animation style by default. ChatGPT gets the full art direction; local models (Z-Image, Illustrious) get a short version, with negative prompts where the model supports them. Both versions can be edited or restored under "Edit style…". Turn it off with "Use default art style", per project in the studio. It is also on for existing projects: turn it off for live-action or other styles.
  **新增：AI 出圖：預設畫風**——「AI 製圖」視窗，同 AI 影音工作室嘅關鍵幀、角色圖、場景圖，而家預設用日系手繪電視動畫畫風。ChatGPT 會用全文；本機模型（Z-Image、Illustrious）用精簡版，支援負面提示詞嘅模型會一齊用埋。兩個版本都可以喺「改畫風…」改或者還原。唔想用就取消「套用預設畫風」，工作室係每個專案分開記。舊專案都會預設開咗：真人或者其他畫風嘅專案記得取消。

### v0.3.40
- **New: AI Video Studio: pause and continue** — a video being generated has a Pause button, on its card and in the queue; paused time isn't counted. MiniMax H3 now saves its progress after every step, so you can continue after closing the app, losing the connection to ComfyUI or a ComfyUI crash: a paused video stays paused when you reopen the app, one that was generating carries on by itself, and a failed one shows "Continue from step 9/20". At most the unfinished step is lost. Needs the ComfyUI on this PC started by the app; Wan can be paused but starts over after closing the app. No Python packages are installed and ComfyUI's own files aren't changed.
  **新增：AI 影音工作室：暫停、繼續**——生成緊嘅片可以暫停（喺張卡或者工作佇列），暫停嘅時間唔計入用時。MiniMax H3 每行完一步會自動存檔，閂咗程式、同 ComfyUI 斷線或者 ComfyUI 閃退之後都可以繼續：暫停咗嘅開返仍然係暫停，生成緊嘅會自動繼續，失敗嘅會有「由第 9/20 步繼續」。最多蝕咗未做完嗰步。要用程式自己開嘅本機 ComfyUI；Wan 可以暫停，但閂咗程式就要重頭嚟。唔會裝任何 Python 套件，亦唔會改 ComfyUI 嘅檔案。
- **New: AI Video Studio: Game mode** — turn it on or off at any time, even while generating: generation pauses briefly between small pieces of work and gets a lower priority, leaving about half of the graphics card for your game and taking about twice as long. The model stays in graphics memory.
  **新增：AI 影音工作室：遊戲模式**——隨時開關，生成途中都得：生成會做一陣休息一陣，兼調低優先權，大約讓一半顯示卡俾遊戲，生成時間大約長一倍。模型仍然會佔住顯示卡記憶體。

### v0.3.39
- **New: AI Video Studio: reference library** — store motion / camera reference clips by category (Battle, Dialogue, Chase, Emotion, Daily life, Scenery camera; add your own), shared by all projects. Add your own videos, a folder, generated clips or drag files in, then pick up to 5 seconds; clips are scaled to 480p and the originals are untouched. Search YouTube / Bilibili and download (up to 720p) with yt-dlp. In multi-reference mode the studio can pick the best clip for the prompt before generating (text AI, or category and tag matching) and adds a line telling H3 to follow only its motion and camera; you can remove or change both.
  **新增：AI 影音工作室：參考庫**——分類存放動作／運鏡參考片（戰鬥、對話、追逐、情感、日常、場景運鏡，可以自己加），全部專案共用。可以加自己嘅片、成個資料夾、之前生成嘅片或者直接拖入嚟，再揀最多 5 秒；會縮細做 480p，原檔唔會郁。可以用 yt-dlp 搜尋 YouTube／Bilibili 再下載（最高 720p）。多參考模式生成前可以按提示詞自動揀最啱嘅片（用文字 AI，冇就用分類同標籤配對），仲會喺提示詞加一句叫 H3 只參考動作同鏡頭；兩樣都可以自己移除或者改。

### v0.3.38
- **Fix: AI Video Studio: MiniMax H3 all-black videos** — ComfyUI currently produces all-black videos with the plain bf16 main models (unfixed ComfyUI issue #15563). The model library marks these two main models as unable to run and won't start a generation with them, pointing you to int8_convrot; unpruned main models no longer use the speed LoRA (also all black) and run in full mode.
  **修正：AI 影音工作室：MiniMax H3 出全黑片**——ComfyUI 而家用未壓縮 bf16 主檔會出全黑片（ComfyUI 未修好嘅問題 #15563）。模型庫會標明呢兩個主檔行唔到，揀咗都唔會開始生成，會叫你轉 int8_convrot；未刪減主檔唔再用加速 LoRA（都會全黑），自動用完整模式。
- **Fix: AI Video Studio: int8_convrot on AMD graphics** — int8_convrot main models and text encoders run on AMD (ROCm) too, no longer marked as needing NVIDIA; AMD computers pick int8_convrot automatically.
  **修正：AI 影音工作室：AMD 顯示卡用得 int8_convrot**——int8_convrot 主檔同文字編碼器喺 AMD（ROCm）都行到，唔再寫要 NVIDIA；你部機係 AMD 嘅話自動揀 int8_convrot。

### v0.3.37
- **New: AI Video Studio: generation timer** — a video being generated shows the elapsed time, updated every second; finished or failed ones show how long they took.
  **新增：AI 影音工作室：生成計時**——生成緊嘅片會每秒顯示已經用咗幾耐；完成或者失敗咗會顯示總共用咗幾耐。
- **Fix: AI Video Studio: MiniMax H3 "shape mismatch" on AMD graphics** — longer videos or many reference pictures failed on AMD (ROCm) with "shape mismatch … cannot be broadcast" (known ComfyUI issue #16604). The studio's own ComfyUI is now fixed automatically before it starts (following ComfyUI PR #16712, same results), with the original file kept as model.py.orig; a ComfyUI folder you chose yourself is not changed.
  **修正：AI 影音工作室：MiniMax H3 喺 AMD 顯示卡出 shape mismatch**——長啲嘅片或者多參考圖喺 AMD（ROCm）會出「shape mismatch … cannot be broadcast」（ComfyUI 已知問題 #16604）。工作室自己嘅 ComfyUI 啟動前會自動修正（跟 ComfyUI PR #16712，結果一樣），原本個檔備份做 model.py.orig；你自己揀嘅 ComfyUI 資料夾唔會改。
- **Fix: AI Video Studio: whether a model runs on Ryzen AI Max** — corrected from real tests: for example 64 GB graphics + 64 GB RAM running unpruned bf16 with the bf16 text encoder now shows "Possible" (borrows shared memory) instead of "Can't run".
  **修正：AI 影音工作室：Ryzen AI Max 行唔行到判斷**——按實測改正：例如 64 GB 顯示卡 ＋ 64 GB RAM 跑未刪減 bf16 ＋ bf16 文字編碼器會顯示「勉強」（要借共用記憶體），唔再寫行唔到。

### v0.3.36
- **Update: AI Video Studio: model library tabs** — the model library has a tab for each of the studio's seven steps (script, characters, storyboard, keyframes, image to video, sound, editing), each listing the models it uses.
  **更新：AI 影音工作室：模型庫分頁**——模型庫跟返工作室七個步驟分頁（劇本、角色、分鏡、關鍵幀、圖生影片、聲音、剪接），每步列出用得着嘅模型。
- **Update: AI Video Studio: MiniMax H3 main model and text encoder picked separately** — the main model and the text encoder (nvfp4, int8, bf16) are picked and downloaded separately; after you pick the main model it recommends a text encoder with the reason, and shows how much graphics memory and RAM the combination needs. Your earlier choice carries over with no new download.
  **更新：AI 影音工作室：MiniMax H3 主檔同文字編碼器分開揀**——模型主檔同文字編碼器（nvfp4、int8、bf16）分開揀同下載；揀完主檔會推薦文字編碼器同講原因，仲顯示成個組合要幾多顯示卡記憶體同 RAM。之前揀好嘅會自動轉過嚟，唔使重新下載。
- **Update: AI Video Studio: RAM counted when checking if a model runs** — checking whether your computer can run a model now counts how much RAM Windows has left; integrated graphics such as Ryzen AI Max with a large BIOS memory split are recognised, and the reason is stated correctly (for example "Not enough RAM: Windows has 32 GB left").
  **更新：AI 影音工作室：行唔行到計埋 RAM**——判斷你部機行唔行到會計埋 Windows 剩返幾多 RAM；Ryzen AI Max 之類喺 BIOS 分咗大份記憶體俾顯示卡都認得係內顯，原因會寫啱（例如「RAM 唔夠：Windows 得返 32 GB」）。
- **Fix: AI Video Studio: a dropped ComfyUI connection no longer fails the job** — if the live connection drops, it keeps waiting for the result and reconnects; if ComfyUI has actually stopped, it says why (for example not enough memory) and what to do.
  **修正：AI 影音工作室：ComfyUI 連線斷咗唔再即刻失敗**——即時連線斷咗會繼續等結果同自動接返；ComfyUI 真係停咗就講原因（例如記憶體唔夠）同點做。

### v0.3.35
- **Update: ChatGPT (Codex) default model** — if you have never picked a version, ChatGPT now uses GPT-6.2-Astra with "low" thinking by default, for faster replies and less usage; versions and thinking levels you picked stay as they are.
  **更新：ChatGPT（Codex）預設模型**——未揀過版本嘅話，ChatGPT 預設用 GPT-6.2-Astra、思考程度「低」，回覆快啲、慳用量；你揀過嘅版本同思考程度唔會改。

### v0.3.34
- **New: AI Video Studio: remove other versions** — in the model library, a model with more than one version downloaded has a "Remove other versions" button that keeps only the version you picked and deletes the others' files (files other models still use are kept); the version menu marks the downloaded versions with ✓.
  **新增：AI 影音工作室：移除其他版本**——模型庫入面，下載咗幾個版本嘅模型會有「移除其他版本」掣，只留低你揀緊嗰個，其他版本嘅檔刪走（其他模型用緊嘅共用檔會留低）；版本選單會用 ✓ 標明邊幾個已經下載。

### v0.3.33
- **New: AI Video Studio: expand prompt** — a ✨ button rewrites your prompt into MiniMax H3's official prompt format (detailed English, shot by shot, with the reference pictures labelled), using the text AI you set up; you can edit the result, and undo it.
  **新增：AI 影音工作室：擴寫提示詞**——✨ 掣用你設定好嘅文字 AI，將提示詞改寫成 MiniMax H3 官方提示詞格式（詳細英文、逐個鏡頭、標明參考圖）；結果可以改，亦可以還原。
- **New: AI Video Studio: split into shots** — the AI splits a long fight or scene into 3–5 second shots; you check and edit them, and each becomes a new segment to generate and edit together.
  **新增：AI 影音工作室：拆鏡頭**——AI 將一段長打鬥或者劇情拆成幾個 3–5 秒嘅鏡頭；你睇過、改完，每個變成一個新片段，逐個生成再剪埋。
- **New: AI Video Studio: upscale 2×** — finished videos have an "Upscale 2×" button (AnimeSharpV4 in ComfyUI, about 31 MB, non-commercial licence); the sound is kept and the original version stays.
  **新增：AI 影音工作室：放大 2×**——完成咗嘅片有「放大 2×」掣（ComfyUI 用 AnimeSharpV4，大約 31 MB，非商用授權）；聲音保留，原本嗰個版本唔會改。
- **New: AI Video Studio: unpruned MiniMax H3** — the model library offers the unpruned bf16 (66 GB, for example a Ryzen AI Max with 96 GB set for graphics) and unpruned int8 (34 GB, NVIDIA + CUDA 13) versions of Ref2VA and FL2VA; the prompt limit is now 6000 characters, as the official prompt guide needs.
  **新增：AI 影音工作室：未刪減 MiniMax H3**——模型庫多咗 Ref2VA 同 FL2VA 嘅未刪減 bf16（66 GB，例如 Ryzen AI Max 分 96 GB 俾顯示卡）同未刪減 int8（34 GB，NVIDIA + CUDA 13）；提示詞上限改成 6000 字，跟官方提示詞指南。
- **Update: AI Video Studio: model versions** — each version shows its name, the memory it needs, and whether it runs on your computer (detected from your graphics card, memory and ComfyUI), with the reason when it can't; new "unpruned bf16 + bf16 text encoder" version, the most faithful one.
  **更新：AI 影音工作室：模型版本**——每個版本顯示名稱、記憶體要求，同你部機行唔行到（按偵測到嘅顯示卡、記憶體同 ComfyUI），行唔到會講原因；新增「未刪減 bf16 ＋ bf16 文字編碼」，最原汁原味。

### v0.3.32
- **Fix: AI Video Studio: broken thumbnails** — reference images, videos and generated clips show again; after the WebView2 159 update the page could no longer read files in the project folder. Generation itself was not affected.
  **修正：AI 影音工作室：死圖**——參考圖、影片同生成好嘅片又顯示得返；WebView2 更新到 159 版之後，頁面讀唔到專案資料夾入面嘅檔。生成本身冇受影響。

### v0.3.31
- **New: AI Video Studio: add a whole folder of references** — in Image to Video, choose "Choose a whole folder…" or drag a folder (or files) from File Explorer onto the prompt box; images, videos and sounds are added in file-name order (1, 2 … 10), and a prompt.txt in the folder fills in the prompt (it asks first if the box already has text).
  **新增：AI 影音工作室：成個資料夾加參考素材**——圖生影片可以揀「揀成個資料夾…」，或者由檔案總管將資料夾（或者檔案）拖入提示詞框；圖、片、聲會按檔名次序（1、2…10）加入，資料夾入面嘅 prompt.txt 會填入提示詞（框入面已經有字會先問）。

### v0.3.30
- **Fix: AI Video Studio: collecting a finished video** — a generation that finished in ComfyUI no longer fails with "The node must be of type 'JsonObject'" while the video is being collected; a failed version that ComfyUI already made has a "Get result" button that fetches the video without generating it again.
  **修正：AI 影音工作室：收片**——ComfyUI 已經生成好嘅影片，收片嗰陣唔會再出「The node must be of type 'JsonObject'」而失敗；ComfyUI 已經整好但收片失敗嘅版本有「取回結果」掣，唔使重新生成都攞得返條片。

### v0.3.29
- **New: AI Video Studio: remove a version** — every finished, failed or cancelled generation has a Remove button; a finished video goes to the Recycle Bin, and files still used as a reference are kept.
  **新增：AI 影音工作室：移除版本**——每個完成、失敗或者取消咗嘅生成都有「移除」掣；完成咗嘅影片會放入資源回收筒，仲俾其他版本用緊做參考嘅檔會保留。
- **Fix: AI Video Studio: ComfyUI** — after ComfyUI stopped, "Start" and the automatic start before generating no longer fail because the log file was still in use; a stuck ComfyUI is closed before restarting, and if ComfyUI stops by itself the reason (for example a missing package or running out of memory) is shown next to the Start button.
  **修正：AI 影音工作室：ComfyUI**——ComfyUI 停咗之後，「啟動」同生成前自動啟動唔會再因為記錄檔被佔用而失敗；卡死嘅 ComfyUI 會先閂咗再重開；ComfyUI 自己停咗會喺「啟動」旁邊顯示原因（例如欠套件或者記憶體唔夠）。
- **Fix: AI Video Studio: model downloads** — "Paused" no longer stays on screen after you resume a download.
  **修正：AI 影音工作室：下載模型**——續傳之後唔會再一直顯示「已暫停」。

### v0.3.28
- **New: Remote Desktop: remote support service** — install it once on the PC being controlled (Remote Desktop → Remote support service → Install, one admin approval) and admin prompts (UAC) and the lock screen can be seen and clicked during remote control instead of showing a black screen. It runs as a Windows service from Program Files, only acts while those secure screens are showing, and can be uninstalled from the same button.
  **新增：遠端桌面：遠端支援服務**——喺被控嗰部機裝一次（遠端桌面 → 遠端支援服務 → 安裝，批准一次管理員權限），遠端控制時就睇到同撳到「系統管理員確認（UAC）」視窗同鎖機畫面，唔再黑屏。服務喺 Program Files 行，淨係喺嗰啲安全畫面出現時先會出手，同一個掣可以解除安裝。
- **Fix: Remote Desktop** — fixed frequent "Connection timed out": the controlled PC now keeps accepting Tailscale connections after Tailscale reconnects, the PC wakes from sleep, or Tailscale was not ready at startup, and connecting waits longer on slow Tailscale routes.
  **修正：遠端桌面**——修正經常「連線逾時」：Tailscale 重新連線、電腦瞓醒，或者開機時 Tailscale 未連好，被控機都照樣接受連線；Tailscale 路線慢時連線會等耐啲先放棄。

### v0.3.27
- **New: AI Video Studio: Sound** — a dialogue list built from the storyboard's "Character: line" (shot, character, language, tone); generate, preview, regenerate or replace each line with your own recording, and every version is kept for you to choose. Give each character a voice: Windows text-to-speech (adjustable speed and pitch) or custom ComfyUI workflows such as CosyVoice and IndexTTS for voice cloning and tone. Narration, sound effects and music tracks can be AI-made or uploaded, start at a shot with offset, volume and looping, and the AI can suggest sounds from the storyboard. For clips that came with audio, keep the original, replace it with the voice-over or mix them. Everything is mixed in on preview and export.
  **新增：AI 影音工作室：聲音**——由分鏡嘅「角色：對白」自動整理對白表（鏡頭、角色、語言、語氣）；逐句生成、試聽、重出，或者用自己錄音取代，每個版本都留低畀你揀。每個角色揀一把聲：Windows 讀稿（可以調語速同音調），或者自訂 ComfyUI 工作流程（例如 CosyVoice、IndexTTS）複製聲線同控制語氣。旁白、音效同背景音樂三條音軌可以 AI 生成或者上傳，由某個鏡頭開始、調延遲、音量同循環，AI 可以按分鏡建議音效同配樂。影片本身有聲嘅片段可以保留原聲、用配音取代或者混合。預覽同輸出時自動混音。
- **New: Model library: Stable Audio Open 1.0 and ACE-Step 1.5** — sound effects and short music, and full songs with lyrics (Cantonese supported), on local or remote ComfyUI.
  **新增：模型庫：Stable Audio Open 1.0 同 ACE-Step 1.5**——出音效同短配樂，同埋可以有歌詞嘅完整音樂（支援廣東話），用本機或者遠端 ComfyUI。
- **Fix: Remote Desktop** — when a VPN or firewall on your PC blocks the connection, it now says so and how to fix it, instead of "An attempt was made to access a socket in a way forbidden by its access permissions".
  **修正：遠端桌面**——連線俾本機 VPN 或者防火牆擋住時，會講清楚原因同點樣解決，唔再淨係顯示「嘗試存取通訊端被拒絕，因為存取權限不足」。

### v0.3.26
- **New: AI Video Studio: Script / idea** — enter a topic, length, genre and references and the AI writes an idea and a sectioned outline with timings; write each section as scenes (setting, action, dialogue), edit by hand or have the AI revise with instructions; total and per-section lengths are shown against the target. When something upstream changes, items below are marked "Needs update" instead of being overwritten.
  **新增：AI 影音工作室：劇本／構思**——輸入題材、片長、類型同參考作品，AI 出構思同分段大綱（每段秒數）；逐段寫劇本（場景、動作、對白），可以手動改或者叫 AI 按指示修改；顯示全片同每段預計時長，同目標片長對比。上游改咗，下游會標「需要更新」，唔會自動覆蓋。
- **New: AI Video Studio: Characters & style** — character cards (look, personality, moves / props, voice, sheets), place cards, style and fixed prompts (style line, camera line, negative) added to every image and video; characters can have a code name that replaces the real name in anything sent to an AI.
  **新增：AI 影音工作室：角色同風格**——角色卡（外觀、性格、招式／道具、聲線、設定圖）、場景卡、風格設定同固定提示詞（畫風句、運鏡句、負面），之後每次出圖出片自動加入；角色可以設代號，送去 AI 時自動將原名換成代號。
- **New: AI Video Studio: Storyboard** — film-strip frames with shot number, seconds, camera move, action, dialogue, characters and place; break a script into shots automatically, add, delete, drag, duplicate and play a rough cut by timing; select frames and "Make clip" to send them to Image to video with keyframes and a per-shot prompt filled in. Export the storyboard (with images), dialogue list and all prompts.
  **新增：AI 影音工作室：分鏡**——似傳統分鏡紙嘅菲林格：鏡號、秒數、鏡頭運動、動作、對白、出場角色、場景；可以由劇本自動拆鏡、手動加刪、拖動排序、複製、按秒數播放粗剪；揀幾格「合成片段」就送去圖生影片，自動填好關鍵幀同按鏡頭組合嘅提示詞。可以匯出分鏡表（連圖）、對白表同全部提示詞。
- **New: AI Video Studio: Keyframes** — prompts built from the storyboard, characters, places and style; generate one, the selected ones or a batch (three test images first for you to approve); every version is kept and you choose one, or upload your own. Uses ChatGPT (with character images as references), Illustrious XL on local or remote ComfyUI, or local AI images.
  **新增：AI 影音工作室：生成關鍵幀**——由分鏡、角色、場景同風格自動組合提示詞；單張、選中或者成批出（先出三張畀你確認風格先繼續）；保留所有版本，揀一張採用，亦可以上傳自己張圖。可以用 ChatGPT（帶角色圖做參考）、本機或遠端 ComfyUI 嘅 Illustrious XL、或者本機 AI 製圖。
- **New: AI Video Studio: Editing & post** — lays out each clip's chosen take in storyboard order, with keyframes standing in for shots without video; trim, set length, transitions, volume and order; subtitles from the dialogue, opening and closing cards, upscaling and frame interpolation; preview and export MP4 (whole video or a range, never overwriting old files).
  **新增：AI 影音工作室：剪接同後期**——按分鏡次序自動排好採用嘅片段，未有片嘅鏡頭用關鍵幀頂位；每段可以剪頭、改長度、轉場、調音量同次序；字幕由對白自動生成、片頭片尾字卡、放大同補幀；預覽同輸出 MP4（可以指定範圍，唔會覆蓋舊檔）。

### v0.3.25
- **New: AI Video Studio (phase 1)** — new tool (install it from the Tool Library): projects and image to video. Runs MiniMax H3 (text, first frame, first & last frame, multi-reference, with audio) and Wan 2.2 (first frame, first & last frame) on ComfyUI on this PC or another one; reference strip, prompt length, ratio, resolution, seconds, batch count and time estimate; redo, edit prompt and choose a take from the history; the job queue carries on after a restart; grab the previous segment's last frame for continuity. The home page shows your projects as cards with a cover taken from their videos or images.
  **新增：AI 影音工作室（第一期）**——新工具（喺工具庫安裝）：專案管理同圖生影片。用本機或者另一部電腦嘅 ComfyUI 行 MiniMax H3（純文字、首幀、首尾幀、多參考，連聲）同 Wan 2.2（首幀、首尾幀）；參考素材列、提示詞字數、比例、解像度、秒數、一次出幾條、預計時間；生成記錄可以重出、改提示詞、設為採用版本；工作佇列閂程式再開會繼續；可以抽上一個片段最後一幀做連戲。首頁用卡片顯示做過嘅專案，封面取自專案入面嘅片或圖。
- **New: Set up AI: assignments, model library, ComfyUI** — pick which AI does each job (connected AI, local ComfyUI, remote ComfyUI); the model library lists the actual Hugging Face files, sizes, licences and region limits, detects the user's GPU (including shared memory), RAM and disk, picks a suitable version automatically and resumes downloads; download ComfyUI or use an existing one, with automatic detection of a Python that has PyTorch (it never installs Python packages itself).
  **新增：配置 AI：分工表、模型庫、ComfyUI**——每項工作揀用邊個 AI（已設定嘅 AI、本機 ComfyUI、遠端 ComfyUI）；模型庫列出 Hugging Face 上嘅實際檔案、大細、授權同地區限制，偵測用家部機嘅顯示卡（連共用記憶體）、記憶體同硬碟，自動揀合適嘅版本，下載可以續傳；可以下載 ComfyUI 或者用已有嘅，自動搵裝咗 PyTorch 嘅 Python（唔會自己裝任何 Python 套件）。
- **Changed: Remote Desktop single app can pick Rabi Toolkit** — single-app streaming can now share Rabi Toolkit's own windows (main window, AI Video Studio, Rabi Design and so on); Remote Desktop's own windows are still left out.
  **變更：遠端桌面單一程式可以揀拉比工具箱**——「單一程式」而家可以串流拉比工具箱自己嘅視窗（主視窗、AI 影音工作室、設計工具等）；遠端桌面自己嘅視窗照舊唔會列出。

### v0.3.24
- **Fixed: Remote picture no longer turns green or ghosted** — on slower connections the stream automatically changes resolution, and the viewer's decoder wasn't reset, leaving a ghosted, mostly green picture until the next full frame; the decoder now resets as soon as the resolution changes.
  **修正：遠端畫面不再變綠或重影**——網絡較慢時遠端會自動改變串流解析度，之前觀看端的解碼器沒有跟著重設，畫面會重影、大半變綠，要等一段時間才回復；現在解析度一變就會即時重設解碼器。
- **Fixed: Remote stream no longer switches resolution back and forth** — it still lowers resolution within 2 seconds when bandwidth drops, but only raises it again after bandwidth has held for 8 seconds, so a connection hovering between two levels no longer keeps switching.
  **修正：遠端串流不再頻繁轉換解析度**——網速下降時照樣在 2 秒內降低解析度，但網速回升要穩定 8 秒才會調回，網速在兩級之間浮動時不會不停轉換。

### v0.3.23
- **New: Child desktop auto sign-in** — the child desktop can remember your Windows account password (encrypted by Windows and kept only on this PC; only your Windows account can decrypt it), so it signs in automatically instead of asking every time. Change or forget it with "Auto sign-in" on the toolbar.
  **新增：子桌面自動登入**——可在子桌面記住 Windows 帳戶密碼（以 Windows 加密只存於本機，只有你的 Windows 帳戶能解密），之後開啟子桌面會自動登入，不必每次輸入；工具列「自動登入」可更改或清除密碼。
- **New: Scalable child desktop window** — the child desktop window can be resized freely while keeping its aspect ratio, without changing the child desktop's resolution; resolutions larger than your screen can be picked and are shown scaled down.
  **新增：子桌面視窗按比例縮放**——子桌面視窗可自由拉大縮小並保持比例，子桌面解析度不變；可選比螢幕更大的解析度，會自動縮小顯示。
- **New: More 16:9 resolutions** — the child desktop resolution menu adds many 16:9 sizes (960×540 to 3840×2160), with 16:10 sizes in their own group.
  **新增：更多 16:9 解析度**——子桌面解析度選單新增多個 16:9 選項（960×540 至 3840×2160），16:10 另列一組。
- **Changed: Closing the child desktop window no longer signs out** — closing the window only disconnects; the child desktop and its apps and scripts keep running in the background and reopening reconnects instantly. It signs out only via "Sign out child desktop" or when Rabi Toolkit closes.
  **變更：關閉子桌面視窗不再登出**——關閉子桌面視窗只會斷線，子桌面及裡面的程式、腳本在背景繼續運行，再開啟即可接回；按「登出子桌面」或關閉拉比工具箱才會登出。
- **Fixed: Closing Rabi Toolkit also closes the child desktop** — however Rabi Toolkit is closed (including being force-ended), the child desktop signs out too, so updating or deleting the program no longer reports it as still running.
  **修正：關閉拉比工具箱時一併關閉子桌面**——無論以任何方式關閉拉比工具箱（包括被強制結束），子桌面都會一併登出，更新或刪除程式時不會再顯示「仍在運作中」。

### v0.3.22
- **Changed: Windows AI setting also turns off Recall and Resume** — "Turn off Windows AI" in Settings now also turns off the Recall optional feature (same as unticking it in "Turn Windows features on or off"; needs a restart) and the cross-device "Resume" feature, which were still raising errors in the child desktop. "Restore" turns both back on.
  **變更：關閉 Windows AI 加入 Recall 及「繼續」**——設定頁「關閉 Windows AI」現在亦會關閉 Recall（回顧）選用功能（等同在「開啟或關閉 Windows 功能」取消勾選，需重新開機）及跨裝置「繼續」功能，兩者之前仍會在子桌面彈出錯誤；按「還原」會重新開啟。
- **Changed: Child desktop no longer pauses startup apps** — the pause of startup apps while the child desktop signs in has been removed (they still opened once afterwards); startup apps that start inside the child desktop are closed there as before.
  **變更：子桌面不再暫停開機程式**——移除登入子桌面期間暫停開機程式的做法（還原後仍會開啟一次）；在子桌面內啟動的開機程式照舊會自動關閉。

### v0.3.21
- **New: Child desktop volume** — a mute button and volume slider on the child desktop toolbar control only the sound coming from the child desktop (remembered). Muting also silences the Windows error chime.
  **新增：子桌面音量**——子桌面工具列新增靜音按鈕及音量拉桿，只控制子桌面傳出的聲音（會記住設定）；靜音後 Windows 錯誤提示聲亦聽不到。
- **New: Input lock for the child desktop** — an "Input lock" button on the child desktop toolbar stops your mouse and keyboard from reaching the child desktop while the picture keeps updating and scripts keep running; click again to restore.
  **新增：子桌面防誤觸**——子桌面工具列新增「防誤觸」按鈕：開啟後滑鼠及鍵盤不會影響子桌面，畫面照常更新、腳本照常執行；再按一下恢復。
- **New: Confirm before opening the child desktop** — opening the child desktop first lists the programs that will be closed or kept from starting inside it (your startup apps and Windows apps that cannot run there); it only opens after you confirm, with a "Don't ask again" option.
  **新增：開啟子桌面前確認**——開啟子桌面前會先列出子桌面內會自動關閉或不會啟動的程式（開機啟動程式及子桌面無法使用的 Windows 程式），確認後才開啟，可選「下次不再詢問」。
- **Fixed: Startup apps no longer pop up outside** — signing in to the child desktop no longer makes single-instance startup apps (such as chat apps) pop up on your main desktop: they are paused in Windows startup settings while the child desktop signs in and restored automatically afterwards (with a backup, also restored after a crash).
  **修正：開機程式不再於外面彈出**——登入子桌面時，只准開一個的開機程式（例如聊天軟件）不會再在外面彈出：子桌面登入期間會暫時於 Windows 啟動設定停用它們，登入後自動還原（先備份，閃退後亦會還原）。
- **New: Turn off Windows AI (Settings)** — Settings has a new "Windows AI" card to turn off Click to Do, Copilot, Recall and similar features through Windows policies (settings only, no system files removed). Every value is backed up first and "Restore" puts it back exactly. Needs administrator rights; sign out or restart for it to take full effect.
  **新增：關閉 Windows AI（設定）**——設定頁新增「Windows AI」卡，可用 Windows 原則關閉 Click to Do、Copilot、Recall 等功能（只變更設定，不刪除系統檔）；變更前逐項備份，按「還原」即完全回復。需要管理員權限，登出或重新開機後才完全生效。

### v0.3.20
- **New: Fix white screen in web-UI apps (child desktop)** — a new "Fix white screen in web-UI apps" tick on the child desktop toolbar (on by default). Apps opened with "Open app…" are checked automatically: Electron / Chromium-based apps (such as many game launchers) draw their UI without the GPU so they no longer show a blank white window; the game itself still uses the GPU. Untick it to open every app normally.
  **新增：網頁介面程式防白屏（子桌面）**——子桌面工具列新增「網頁介面程式防白屏」剔選（預設開啟）。用「開程式…」開啟的程式會自動檢查：Electron / Chromium 類程式（例如許多遊戲啟動器）的介面改為不用顯示卡繪製，不會再整個白屏；遊戲本身仍使用顯示卡。取消剔選即照原本方式開啟。
- **Fixed: Child desktop error boxes hidden instantly** — startup error boxes from built-in Windows apps are now hidden the moment they appear instead of after a short delay, and which program raised each one is logged to data/childdesk-dialogs.log.
  **修正：子桌面錯誤視窗即時隱藏**——Windows 內置程式的開機錯誤視窗改為一出現就立即隱藏並關閉，不再停留約半秒；每個錯誤由哪個程式彈出會記錄於 data/childdesk-dialogs.log。

### v0.3.19
- **Fixed: Child desktop startup errors no longer keep coming back** — when a built-in Windows app (under Windows\SystemApps) shows an error in the child desktop, it is remembered; on later sign-ins it is closed inside the child desktop as soon as it appears, before it can show the error. Only that app inside the child desktop is affected, nothing outside. Remaining error boxes are also closed faster.
  **修正：子桌面開機錯誤不再反覆出現**——子桌面內的 Windows 內置程式（Windows\SystemApps）出錯一次後會被記下，之後登入時一出現就會在子桌面內立即關閉，趕在顯示錯誤之前；只影響子桌面內的該程式，外面不受影響。其餘錯誤視窗亦會更快關閉。

### v0.3.18
- **New: Two-pane file transfer** — the Remote Desktop "File transfer" window now shows this PC on the left and the remote computer on the right, each with its own folder browser (home, back, up, path box, refresh, new folder, search, sortable columns). Select files or folders and click "Send", or drag them to the other side, to copy them straight into the folder open there; folders keep their structure. Files can also be dropped from Explorer onto the remote side. A transfer list shows each job's size, progress and status, with a transfer log tab. Both computers need this version.
  **新增：雙欄檔案傳輸**——遠端桌面「檔案傳輸」視窗改為左邊顯示此設備、右邊顯示遠端電腦，各自可瀏覽資料夾（主頁、上一頁、上一層、路徑、重新整理、新增資料夾、搜尋、可排序欄位）。選取檔案或資料夾後按「發送」，或拖到另一邊，即可直接複製到該邊開啟的資料夾，資料夾結構會保留；亦可從檔案總管拖檔案到遠端一邊。下方傳輸列表顯示每項的大小、進度及狀態，另有傳輸日誌。兩部電腦都需要更新到此版本。

### v0.3.17
- **New: Child desktop resolution** — the child desktop toolbar has a "Resolution" button: pick a window size from 1280×720 up to 2560×1440 (sizes larger than the screen are greyed out), or Full screen, which uses the whole screen's resolution and shows the toolbar when the mouse touches the top edge. The change applies right away without signing in again, and the choice is remembered. Games inside can now pick resolutions above 1280×800.
  **新增：子桌面解析度**——子桌面工具列新增「解析度」按鈕：可選 1280×720 至 2560×1440 的視窗大小（大於螢幕的會變灰），或「全螢幕」使用整個螢幕的解析度，滑鼠移至畫面最上方時顯示工具列。即時套用，無須重新登入，並會記住設定。子桌面內的遊戲現可選用高於 1280×800 的解析度。

### v0.3.16
- **Changed: Open child desktop button** — "Open child desktop" is now at the top of My Scripts, next to "Monitor mode", instead of in each script's window menu and edit page.
  **變更：開子桌面按鈕**——「開子桌面」移至「我的腳本」頂部「監視模式」右邊，不再放在各腳本的視窗選單及修改頁。

### v0.3.15
- **New: Monitor mode shows child desktop scripts** — scripts that run in the child desktop now show a live view of their program (or the whole child desktop) in Monitor mode, while the child desktop window is open.
  **新增：監視模式顯示子桌面腳本**——在子桌面執行的腳本，於監視模式會即時顯示其程式畫面（或整個子桌面），子桌面視窗須保持開啟。
- **Changed: Safer clicks for scripts with a chosen window** — in the foreground, a click whose position is off screen or covered by another window (such as the taskbar) is skipped with a message, instead of hitting "Show desktop" and minimising the game. Debug mode logs what is under each click.
  **變更：已選擇視窗的腳本點擊更安全**——前景執行時，位置在螢幕外或被其他視窗（如工作列）遮住的點擊會略過並顯示原因，不會再按到「顯示桌面」令遊戲縮到工作列。Debug 模式會記錄每次點擊位置下的視窗。

### v0.3.14
- **Changed: Child desktop always runs as administrator** — opening the child desktop sets this up automatically (approve the Windows prompt once) instead of asking; Rabi Toolkit outside still runs normally, so dragging files in keeps working. The top of the child desktop window shows whether it has administrator rights, and programs that need them give a clear message when it doesn't.
  **變更：子桌面一律以管理員權限執行**——開啟子桌面時會自動設定（批准一次 Windows 確認即可），不再詢問；外面的拉比工具箱照舊以一般權限執行，拖放檔案不受影響。子桌面視窗頂部會顯示是否有管理員權限，沒有時開啟需要管理員權限的程式會清楚說明。
- **Changed: Closing the child desktop signs it out** — closing the child desktop window, pressing "Sign out" or closing Rabi Toolkit now signs the child desktop out, closing the programs and scripts inside it.
  **變更：關閉子桌面即登出**——關閉子桌面視窗、按「登出子桌面」或關閉拉比工具箱，都會登出子桌面，其中的程式及腳本會全部關閉。

### v0.3.13
- **New: Child desktop runs as administrator** — when setting up the child desktop you can let Rabi Toolkit inside it run as administrator (through a sign-in scheduled task), so "Open program…" can open Steam and games that need admin rights; the child desktop can't show the Windows permission prompt itself.
  **新增：子桌面以管理員權限執行**——設定子桌面時可讓其中的拉比工具箱以管理員權限執行（透過登入時的排程工作），「開程式…」即可開啟 Steam 及需要管理員權限的遊戲；子桌面本身無法顯示 Windows 權限確認。
- **Changed: Cleaner child desktop sign-in** — error boxes from Windows system apps that can't run in a child desktop (Click to Do and others) close automatically, and programs set to start with Windows are closed inside the child desktop for the first 90 seconds (programs you open with "Open program…" are kept).
  **變更：子桌面登入更整潔**——無法在子桌面執行的 Windows 系統程式（如 Click to Do）的錯誤框會自動關閉，開機自動啟動的程式在登入後 90 秒內會在子桌面內關閉（以「開程式…」開啟的程式會保留）。
- **Fixed: Child desktop messages** — some child desktop messages showed "\n\n" instead of line breaks.
  **修正：子桌面提示**——部分子桌面提示顯示「\n\n」而不是換行。

### v0.3.12
- **Fixed: Updating while the child desktop is open** — the copy of Rabi Toolkit running inside the child desktop kept the program file in use, so updating failed with "please rename RabiToolkit.update.exe by hand". It now closes before the update and starts again afterwards.
  **修正：開著子桌面時更新**——子桌面內執行的拉比工具箱一直佔用程式檔，令自動更新失敗並要求手動改名 RabiToolkit.update.exe。現在更新前會先關閉它，更新後再自動開啟。

### v0.3.11
- **New: Child desktop program launcher** — "Open program…" at the top of the child desktop window searches your Start menu and desktop programs (Windows search doesn't work inside a child desktop) or any program file, and opens it inside; "Task Manager" opens Task Manager inside.
  **新增：子桌面開程式**——子桌面視窗頂部的「開程式…」可搜尋開始功能表及桌面的程式（子桌面內無法使用 Windows 搜尋）或選擇任何程式檔，並在子桌面內開啟；「工作管理員」可在子桌面內開啟工作管理員。
- **New: Child desktop graphics card and 60 fps** — when opening the child desktop you can let it draw with your graphics card and show up to 60 frames per second (the Windows Remote Desktop limit); needs administrator rights once.
  **新增：子桌面使用顯示卡及 60 fps**——開啟子桌面時可讓其使用顯示卡繪圖，畫面最高每秒 60 格（Windows 遠端桌面上限）；只需一次管理員權限。
- **Changed: Child desktop hints** — ticking "Child desktop" on a script that uses a program reminds you to open that program inside the child desktop; starting without it open shows a clear message instead of "steps not set up".
  **變更：子桌面提示**——為已選擇程式的腳本剔選「子桌面」時，會提示須在子桌面內開啟該程式；未開啟就開始時會清楚說明，不再顯示「步驟未設定好」。

### v0.3.10
- **Changed: Remote Desktop connect window** — "Connect" on the right-hand computer list now opens a small window (with the password box if none is saved) to choose Connect, Single window, View only or File transfer, instead of a drop-down menu.
  **變更：遠端桌面連線視窗**——右邊電腦清單的「連線」改為彈出小視窗（未儲存密碼時一併輸入密碼），選擇「直接連線」、「獨立視窗」、「僅觀看」或「檔案傳輸」，不再使用下拉式選單。
- **Changed: Choosing a window** — choosing a program to stream (Single window, Choose window, and Switch program in the stream) now shows a small window with a list; double-click or press Connect.
  **變更：選擇視窗**——選擇要串流的程式（獨立視窗、選擇視窗及串流中的「換程式」）改為小視窗清單，雙擊或按「連線」即可。

### v0.3.9
- **Changed: Remote Desktop computer list** — each computer on the right now has a single "Connect" button with a menu: Connect, Single window, View only and File transfer. The "Full screen" and "View only" ticks on the left only apply to "Connect to another computer".
  **變更：遠端桌面電腦清單**——右邊每部電腦改為一個「連線」掣，按下可選「直接連線」、「獨立視窗」、「僅觀看」及「檔案傳輸」。左邊的「全螢幕」及「僅觀看」只套用於「連線到其他電腦」。
- **New: Remote Desktop file transfer** — send files to another computer (drag them in or pick them) and get the files copied on it, without opening its screen.
  **新增：遠端桌面檔案傳輸**——無須開啟畫面即可傳送檔案給對方（拖放或選擇檔案），以及取得對方已複製的檔案。
- **Changed: Remote Desktop toolbar** — when streaming a single program there is a "Whole screen" button; in view only, the lock and Task Manager buttons are hidden.
  **變更：遠端桌面工具列**——串流單一程式時新增「成個螢幕」按鈕；僅觀看時隱藏鎖定及工作管理員按鈕。
- **Changed: Child desktop** — the top of the child desktop window shows how to get your mouse and keyboard back (your stop hotkey, Alt+Tab or Ctrl+Alt+Del).
  **變更：子桌面**——子桌面視窗頂部顯示如何取回滑鼠及鍵盤（停止快捷鍵、Alt+Tab 或 Ctrl+Alt+Del）。

### v0.3.8
- **New: Child desktop for scripts** — tick "Child desktop" on a script in My Scripts to run it in a Windows child session: it has its own mouse and keyboard, so you can keep using your PC while it runs, and it works with programs that don't accept background clicks. Only one script can use the child desktop at a time; ticking one unticks the others. Open programs inside it from the script's window button ("Open child desktop"). Needs Windows 10 / 11 Pro or Enterprise; the first time asks to turn the feature on (admin) and sign in with your Windows password.
  **新增：腳本子桌面**——在「我的腳本」為腳本剔選「子桌面」，即可在 Windows 子工作階段中執行：子桌面有自己的滑鼠及鍵盤，執行期間你可照常使用電腦，不支援背景點擊的程式亦適用。同一時間只可有一個腳本使用子桌面，剔選一個會取消其他。可於腳本的視窗按鈕選「開子桌面」，在其中開啟程式。需要 Windows 10 / 11 專業版或企業版；第一次使用須開啟此功能（管理員權限）並以 Windows 密碼登入。
- **Changed: Update check** — updates are now checked when Rabi Toolkit opens (including when it starts with Windows, or when you open it again while it is running) instead of popping up every 30 minutes.
  **變更：檢查更新**——改為開啟拉比工具箱時檢查更新（包括開機自動啟動，以及程式已開啟時再次開啟），不再每 30 分鐘彈出。

### v0.3.7
- **Changed: 64-bit** — Rabi Toolkit is now a 64-bit program, so it is no longer limited to 4 GB of memory and long sessions no longer run out of memory. Updating from an older version switches over automatically.
  **變更：64 位元**——拉比工具箱改為 64 位元程式，不再受 4 GB 記憶體限制，長時間使用亦不會再出現記憶體不足。由舊版自動更新會自動轉換。
- **Fixed: Remote Desktop reconnecting** — after the host ended a stream (or the encoder failed to start once), new connections could fail until Rabi Toolkit was restarted; they now connect normally.
  **修正：遠端桌面重新連線**——被控電腦中斷串流後（或編碼器一次未能啟動後），新連線可能一直失敗直至重開拉比工具箱；現在可正常連線。

### v0.3.6
- **New: Remote Desktop view only** — tick "View only" before connecting (also works with Choose window), or switch it in the stream toolbar, to watch without your mouse and keyboard controlling the other PC.
  **新增：遠端桌面僅觀看**——連線前剔選「僅觀看」（選擇視窗亦適用），或於串流工具列切換，即可只觀看而不會以滑鼠及鍵盤控制對方電腦。
- **Changed: Remote Desktop defaults** — each new connection starts at 0% volume, and clipboard sync is on by default.
  **變更：遠端桌面預設值**——每次新連線音量由 0% 開始，剪貼簿同步預設開啟。

### v0.3.5
- **New: Remote Desktop image copy and paste** — with clipboard sync on, copied images now go both ways between your PC and the stream (both sides need Rabi Toolkit; text is sent first when both are copied).
  **新增：遠端桌面複製貼上圖片**——開啟剪貼簿同步後，複製的圖片可在本機及串流畫面之間雙向貼上（兩邊都需使用拉比工具箱；同時複製文字及圖片時會先傳送文字）。
- **New: Screenshot current program** — a toolbar button captures the streamed program (or the remote PC's front program when streaming the whole screen) to the remote clipboard, so Ctrl+V in the stream pastes it.
  **新增：截圖當前程式**——工具列按鈕會截取串流中的程式（串流整個螢幕時為對方最前面的程式）並放入對方剪貼簿，在串流畫面按 Ctrl+V 即可貼上。
- **Changed: AI chat progress** — work in progress shows as a "Plan" card with ticked, current and pending steps, plus a status line with the current action and elapsed time.
  **變更：AI 對話進度**——進行中的工作會以「工作計劃」卡顯示已完成、進行中及未開始的步驟，下方另有狀態列顯示目前動作及已用時間。
- **Fixed: Remote Desktop page** — long computer names in the Tailscale list no longer push the Connect buttons out of the card.
  **修正：遠端桌面頁面**——Tailscale 清單中的電腦名稱過長時，「連線」按鈕不會再超出卡片。

### v0.3.4
- **Changed: Update check** — Rabi Toolkit now also checks for updates every 30 minutes while it's open. If it can't reach GitHub, a "Couldn't check the version" box offers only Retry or Exit (closes the app). A new version found while you're using it asks you to update now or exit, so you can save first.
  **變更：檢查更新**——拉比工具箱開啟期間每 30 分鐘亦會檢查更新。無法連線至 GitHub 時會顯示「無法檢查版本」，只可選擇「重試」或「離開」（關閉程式）。使用期間發現新版本時會詢問「立即更新」或「離開」，讓你先儲存。

### v0.3.3
- **New: Remote Desktop switch screen and program** — the toolbar can switch to another of the remote PC's screens, or to another program (or back to the whole screen), without reconnecting by hand.
  **新增：遠端桌面切換螢幕及程式**——工具列可切換至對方另一個螢幕，或改為串流另一個程式（或返回整個螢幕），無須手動重新連線。
- **Changed: Remote Desktop page** — split into a Tailscale tab and a Basic tab: this PC's address and password on the left with a box to connect to others, and the computers on Tailscale and saved computers on the right. Click a computer to connect straight away; if no password is saved, a small box asks for it.
  **變更：遠端桌面頁面**——分為「Tailscale 版」及「基本版」：左邊為此電腦的地址、密碼及連線到其他電腦，右邊為 Tailscale 上的電腦及已儲存的電腦。按電腦即可直接連線；未儲存密碼時會彈出小視窗詢問。
- **Fixed: Remote Desktop input method** — when streaming a single program, the input method's candidate list is no longer cut off when it pops up outside the program's window.
  **修正：遠端桌面輸入法**——串流單一程式時，輸入法的選字框彈出至程式視窗以外亦不會再被截去。

### v0.3.2
- **New: Email label rules** — make a label and have matching mail (by sender, recipient, subject or words) filed into it automatically while staying in the inbox. Gmail accounts can create a real Gmail filter so sorting works even with the toolkit closed.
  **新增：電子郵件分組規則**——建立分組，按寄件人、收件人、主旨或字詞自動放入符合的郵件，收件匣照樣看得到。Gmail 帳戶可建立真正的 Gmail 篩選器，工具箱關閉時亦會分類。
- **Fixed: Remote Desktop clipboard sync** — text copied on your PC now pastes in the stream even after leaving the Remote Desktop page, and pasting right after copying no longer pastes the old text. Copy and paste inside the stream no longer fail now and then.
  **修正：遠端桌面剪貼簿同步**——離開遠端桌面頁面後，在本機複製的文字仍可在串流畫面貼上；複製後立即貼上不會再貼出舊內容；串流畫面內複製、貼上亦不會間中失敗。

### v0.3.1
- **New: Remote Desktop with the Rabi Remote engine** — replaces the old Remote Desktop: GPU H.264 encoding, video over UDP with error correction, automatic bitrate and resolution, sound, single-window streaming, clipboard sync and file transfer. Connect over Tailscale, or by ID without it; works both ways with Rabi Remote.
  **新增：遠端桌面改用 Rabi Remote 引擎**——取代舊版遠端桌面：GPU H.264 編碼、經 UDP 傳送並附糾錯、自動調整位元率及解析度、聲音、單一視窗串流、剪貼簿同步及傳送檔案。經 Tailscale 連線，或無須 Tailscale 以 ID 連線；可與 Rabi Remote 互相連線。
- **New: Pop-up guard for scripts** — scripts running in the foreground on a chosen window pause when something covers that window, then switch back to it after 10 seconds.
  **新增：腳本防彈窗模式**——於指定視窗前景執行的腳本，在視窗被遮住時會暫停，10 秒後自動切換回該視窗再繼續。

### v0.3.0
- **New: AI chat is the main screen** — Rabi Toolkit opens on a new chat. The sidebar has New chat, Scheduled and the Tool library at the top, your chat history (grouped by project folder or by tool) and a foldable "All tools" list; right-click a tool to pin it so it stays visible when the list is folded. Settings is at the bottom under the language.
  **新增：AI 對話成為主畫面**——拉比工具箱開啟後直接進入新對話。側欄上方有「新對話」、「排程」及「工具庫」，中間為對話紀錄（按專案資料夾或工具分組），下方為可摺疊的「所有工具」；於工具按右鍵可釘選，摺起清單時仍會顯示。「設定」移到語言下方。
- **New: works like Claude Code** — choose the AI, model and thinking level at the bottom right (Claude Code, Codex, Gemini), and the permission setting next to it (Manual / Semi-auto / Full access). Work in progress shows as a live task list; replies follow the language you write in, with copyable code boxes and fill-in forms.
  **新增：使用方式如 Claude Code**——右下角可選擇 AI、模型及思考程度（Claude Code、Codex、Gemini），旁邊可設定權限（手動／半自動／全部授權）。進行中的工作會以即時工作清單顯示；回覆跟隨你使用的語言，並提供可複製的程式碼框及可填寫的表單。
- **New: AI uses your tools** — Claude Code, Codex and Gemini can open any installed tool and use its features for you, create scripts in My Scripts, and (if you allow it) control your PC. Each action asks for permission in the chat according to your permission setting, and a "Go to …" button opens what was made.
  **新增：AI 使用你的工具**——Claude Code、Codex 及 Gemini 可開啟任何已安裝的工具並替你操作、在「我的腳本」建立腳本，以及（經你允許後）控制電腦。每項操作會按權限設定在對話中詢問，並提供「前往 …」按鈕開啟製作好的項目。
- **New: AI teamwork** — "AI Team" lets a lead AI split work between roles (documents, code, images, video, research, translation, content review), each with its own AI and model; with content review on, every reply is checked at the end.
  **新增：AI 分工**——「AI 分工」讓主管 AI 將工作分配給不同角色（文書、程式、圖片、影片、資料搜集、翻譯、內容審查），每個角色可設定所用的 AI 及模型；開啟內容審查後，每次回覆最後都會經過審查。
- **New: Scheduled AI tasks** — run a prompt once, hourly, daily or weekly.
  **新增：AI 排程**——設定問題在指定時間執行一次，或每小時／每日／每星期執行。
- **New: built-in VPN** — send all of Rabi Toolkit's connections through a VPN, with an optional kill switch. NordVPN connects in one click (paste an access token once, pick a country); Surfshark and others use a WireGuard config file or SOCKS5. The top right of the window shows where you're connected, e.g. "Connected to: Taiwan #123". Virtual location (on by default) gives built-in web pages the VPN location instead of your real one.
  **新增：內置 VPN**——令拉比工具箱的所有連線經 VPN 傳送，可選用斷線保護。NordVPN 可一鍵連接（貼上一次 access token，選擇國家）；Surfshark 等可使用 WireGuard 設定檔或 SOCKS5。視窗右上角會顯示連線位置，例如「連線至：Taiwan #123」。虛擬定位（預設開啟）令內建網頁取得 VPN 所在地而非你的真實位置。
- **New: Web Builder** — build a web page without code on a 12-column snap grid, with section templates, a phone view and Vite + React project export.
  **新增：網頁工具**——在 12 欄對齊格線上不用寫程式製作網頁，附區塊範本、手機版檢視及匯出 Vite + React 專案。
- **Improved: Spreadsheet images** — pictures in .xlsx files are shown and scroll with their cells; move, resize or delete them, or add one with Insert → Image. Saving keeps pictures and cell notes, so no "Save as" is needed.
  **改進：試算表圖片**——開啟含圖片的 .xlsx 時會顯示圖片，並跟隨所屬儲存格捲動；可拖動、調整大小或刪除，亦可於「插入 → 圖片」加入。儲存時會保留圖片及儲存格註解，無須另存新檔。
- **Improved: Email AI watch** — catches up on mail received while the app was closed, stricter matching, and the tray icon is always on.
  **改進：電子郵件 AI 監聽**——會補看程式關閉期間收到的郵件，配對更嚴格，系統匣圖示常駐。

### v0.2.9
- **New: Documents** (Tool library, installed by default for new users) — one tool for documents (.docx), spreadsheets (.xlsx, with real charts), slides (.pptx) and PDFs; the file you open decides which editor is shown. The PDF Editor is now part of it. Files are processed only on your PC.
  **新增：文書工具**（工具庫，新用戶預設安裝）——一個工具處理文件（.docx）、試算表（.xlsx，可建立真正的圖表）、簡報（.pptx）及 PDF；開啟甚麼檔案就顯示對應的編輯器。PDF 修改器已併入其中。檔案只在你的電腦上處理。
- **New tools** (Tool library): **Cloud Server** (rent a Vultr server and start game servers or Discord bots in one click), **Flash Games** (play `.swf` files with Ruffle), **Image Tools** (batch resize, convert, enhance, watermark, rename, strip photo data), **QR Codes** (create and read, offline), **Screen Translator** (draw a box and translate the text inside as it changes), **Expense Tracker** (pie / bar charts, CSV export) and **Unit & Currency Converter**.
  **新增工具**（工具庫）：**雲端伺服器**（租用 Vultr 伺服器，一鍵開設遊戲伺服器或 Discord bot）、**Flash 小遊戲**（以 Ruffle 遊玩 `.swf`）、**圖片處理**（批次縮小、轉換格式、修飾、加水印、重新命名、清除相片資料）、**二維碼**（產生及讀取，離線）、**畫面翻譯**（畫一個框，框內文字一變就翻譯）、**記帳**（圓形圖／棒形圖、匯出 CSV）及**單位及匯率換算**。
- **New: Drafting (first version)** (Tool library) — 2D drafting with DXF open / save, SVG / PNG export and printing to scale.
  **新增：繪圖（初版）**（工具庫）——2D 製圖，可開啟／儲存 DXF、匯出 SVG／PNG 及按比例列印。
- **New: Design** (Tool library) — our own photo editor and vector drawing tool: layers, selections, brushes, clone stamp, gradients, editable text, shapes, Free Transform, adjustments and filters with live preview, plus a vector editor with pen, shapes, text, align and shape operations. Opens and saves PNG, JPG, WebP, SVG and layered projects, exports PDF.
  **新增：設計工具**（工具庫）——自家的修圖及向量繪圖工具：圖層、選取、筆刷、仿製印章、漸層、可再修改的文字、形狀、任意變形、可即時預覽的調整及濾鏡，以及具備鋼筆、形狀、文字、對齊及形狀運算的向量繪圖。可開啟及儲存 PNG、JPG、WebP、SVG 及保留圖層的專案，匯出 PDF。
- **New: Email AI watch and composing** — the AI reads new emails and notifies you (Windows, and Discord if set up) when one matches a topic you set; replies no longer include earlier messages by default (tick “Include original”), and images can be pasted into the message with Ctrl+V.
  **新增：電子郵件 AI 監聽及撰寫改進**——AI 閱讀新郵件，與你設定的主題相關時通知你（Windows，已設定 Discord 則一併通知）；回覆預設不再附上之前的紀錄（可勾選「附上原文」），圖片可按 Ctrl+V 直接貼入內文。
- **New: Choose the AI model** (AI Assistant) — Opus / Sonnet / Haiku / Fable for Claude, Pro / Flash for Gemini, or a custom model.
  **新增：選擇 AI 模型**（AI 助手）——Claude 可選 Opus／Sonnet／Haiku／Fable，Gemini 可選 Pro／Flash，或自訂模型。
- **New: custom local AI models** — paste a Hugging Face model URL or a direct .gguf link to add your own model (GGUF only).
  **新增：本地 AI 自訂模型**——貼上 Hugging Face 模型網址或 .gguf 直接連結即可加入自己的模型（只支援 GGUF）。
- **Changed: Disk Space & Health is now Disk & App Manager** — adds duplicate file search, startup program management and an installed software list with uninstall.
  **變更：「磁碟空間及健康」改名為「磁碟及軟件管理」**——新增重複檔案搜尋、開機程式管理，以及可解除安裝的已安裝軟件清單。
- **New: AI Assistant** — the local AI can now see attached images (models marked “Sees images” download with their image add-on), look things up online from free public sources before answering (off by default; you can also enter your own search API key), and make short videos on your PC (text to video / image to video, free Wan models). Qwen3.5 2B is back as the lightest model. Models your PC can't run are marked in red and show a warning before download.
  **新增：AI 助手**——本地 AI 現可查看附加的圖片（標明「支援查看圖片」的模型會連同圖片識別組件下載）、回答前先從免費公開來源上網搜尋資料（預設關閉；亦可填寫自己的搜尋 API 金鑰），並可在你的電腦上製作短片（文字轉影片／圖片轉影片，免費 Wan 模型）。重新提供最輕量的 Qwen3.5 2B。電腦未達最低要求的模型會以紅色標示，下載前會顯示警告。
- **New: Interface** — the sidebar can be collapsed (and collapses automatically while a document is open); the Tool library has clearer categories (Gaming, Office, Media, System, Network) and HOT tags; Settings has a “Report a problem / suggest a feature” form.
  **新增：介面**——側欄可以摺疊（開啟文件時會自動摺起）；工具庫分類更清晰（遊戲、文書、媒體、系統、網絡）並加入 HOT 標籤；設定頁新增「回報問題／功能建議」表單。
- **Fixed: Email** — “All accounts” no longer waits for every account: each account's mail appears as soon as it loads, so one unreachable server doesn't block the others.
  **修正：電子郵件**——「全部帳戶」不再等待所有帳戶：各帳戶的郵件一載入即顯示，一個伺服器連不上不會拖住其他帳戶。
- **Fixed: antivirus false positives** — PowerShell helpers no longer use `-EncodedCommand` / `-ExecutionPolicy Bypass`.
  **修正：防毒軟件誤報**——PowerShell 輔助程式不再使用 `-EncodedCommand`／`-ExecutionPolicy Bypass`。

### v0.2.8
- **Changed: Updates are required** — Rabi Toolkit checks for updates every time it starts and must be on the latest version to run. If it can't reach GitHub (e.g. no internet), can't find the update server, or the update fails, it shows a message and closes. An internet connection is needed each time you open it.
  **變更：必須更新**——Rabi Toolkit 每次開啟時都會檢查更新，必須為最新版本才可使用。若無法連接 GitHub（例如沒有網絡）、找不到更新伺服器或更新失敗，會顯示訊息並關閉。每次開啟時均須連接網絡。

### v0.2.7
- **Changed: New name** — MultiTool is now **Rabi Toolkit 拉比工具箱**, with a new icon. New downloads are `RabiToolkit.exe`; if you are updated automatically, your existing file name and shortcuts keep working.
  **變更：新名稱**——MultiTool 改名為 **Rabi Toolkit 拉比工具箱**，並換上新圖示。新下載的執行檔為 `RabiToolkit.exe`；自動更新的用戶會沿用原有檔名，捷徑不受影響。
- **New: NAS Manager** (Tool library) — connect to your Synology NAS and browse it like Google Drive: drag-and-drop upload, download, rename, delete and share links, see CPU / RAM / disk status, and wake, restart or shut it down. Supports two-step verification and reconnects automatically when Rabi Toolkit starts.
  **新增：NAS 管理**（工具庫）——連接你的 Synology NAS，以類似 Google Drive 的方式瀏覽：拖放上載、下載、改名、刪除及建立分享連結，查看 CPU／RAM／硬碟狀態，並可遙距開機、重新啟動及關機。支援兩步驗證，開啟 Rabi Toolkit 時會自動連線。
- **Changed: Video Downloader is now a Workshop plugin** — it is no longer built into Rabi Toolkit. Download `video-download.mtplugin` from this release and import it in Workshop (**+ New ▾ → Import**). It works as before and downloads yt-dlp the first time you use it.
  **變更：影片下載改為工作坊插件**——不再內置於 Rabi Toolkit。請於本版本下載 `video-download.mtplugin`，在工作坊按 **+ 新增 ▾ → 匯入**，用法與之前相同，首次使用時會下載 yt-dlp。
- **New: Stocks plugin** — a free Workshop plugin (`stocks.mtplugin`) for US, Hong Kong and Canadian stocks and crypto: watchlist, candlestick charts, your gain / loss from a buy price, and price alerts. Data from Yahoo Finance, may be delayed; for reference only, not investment advice.
  **新增：股票插件**——免費工作坊插件（`stocks.mtplugin`），可查看美股、港股、加股及加密貨幣：自選股、K 線圖、按買入價計算盈虧及到價提醒。數據來自 Yahoo Finance，可能有延遲，只供參考，並非投資建議。
- **New: Workshop** — plugins can download files, run programs they downloaded (new "exec" permission, shown as a warning before you allow it), use the shared FFmpeg and save to folders you pick. A plugin's name and description can be written in several languages and follow the interface language. Background plugins in the sidebar start as soon as Rabi Toolkit opens.
  **新增：工作坊**——插件可下載檔案、執行自己下載的程式（新增「exec」權限，同意前會顯示警告）、使用共用的 FFmpeg 及儲存到你選擇的資料夾。插件名稱及介紹可寫成多種語言，跟隨介面語言顯示。加到側欄的背景插件會在開啟 Rabi Toolkit 時自動運行。
- **Fixed: Menus** — some submenus were hard to read in the dark theme.
  **修正：選單**——部分子選單在深色主題下難以閱讀。

### v0.2.6
- **New: Workshop plugins** — "+ New ▾" now offers New tool / New plugin / Import. Plugins change how Rabi Toolkit itself looks: themes (all colours, a background image across the window, a font, card transparency), plus the sidebar, title bar, home and settings pages. Existing tools can't be changed; the app name and version number are protected.
  **新增：工作坊插件**——「+ 新增 ▾」可選新工具／新插件／匯入。插件可修改 Rabi Toolkit 本身的外觀：主題（全部顏色、鋪滿視窗的背景圖、字型、卡片透明度），以及側欄、標題列、首頁及設定頁。現有工具不可修改，程式名稱及版本號亦受保護。
- **New: Theme menu** — the bottom-left theme switch is now a menu with Light, Dark and themes added by plugins.
  **新增：主題選單**——左下角改為主題選單，可選日光、夜間及插件加入的主題。
- **New: AI attachments** — send images and documents (PDF, Word, Excel, PowerPoint, text) together with your message in AI Assistant and the AI helpers (📎, drag and drop, or Ctrl+V).
  **新增：AI 附件**——AI 助手及各 AI 幫手可連同訊息傳送圖片及文件（PDF、Word、Excel、PowerPoint、文字檔）（📎、拖放或 Ctrl+V）。
- **New: Video Editor** — the timeline zooms out much further, with 1 / 2 / 5 / 10-minute marks.
  **新增：影片剪輯**——時間軸可縮得更小，刻度可達 1／2／5／10 分鐘。
- **Changed: Auto update** — the new version now replaces the old one by itself instead of through PowerShell, which should cause fewer antivirus false alarms.
  **變更：自動更新**——改由新版自行替換舊版，不再經 PowerShell，減少被防毒軟件誤報。

### v0.252
- **Changed: Version numbers** — the version number now uses the 0.xxx format (this release follows v2.5.2); auto update is not affected.
  **變更：版本號**——版本號改為 0.xxx 格式（此版本接續 v2.5.2），不影響自動更新。
- **New: File Repair** (Tool library) — drop in videos, audio, photos, Office / ZIP files or PDFs that won't open and a repaired copy is saved next to them.
  **新增：檔案修復**（工具庫）——將無法開啟的影片、聲音、相片、Office／ZIP 檔或 PDF 拖入，即自動修復並另存一份於原檔旁。
- **New: Video Editor** — "Edit with Rabi Toolkit" in the File Explorer right-click menu (Windows 11: under "Show more options").
  **新增：影片剪輯**——檔案總管右鍵選單新增「使用 Rabi Toolkit 編輯」（Windows 11 位於「顯示更多選項」）。
- **New: Video Editor** — a checkbox in the export window chooses whether the folder opens after exporting.
  **新增：影片剪輯**——匯出視窗新增選項，決定匯出完成後是否打開資料夾。
- **Fixed: Interface** — long text in some languages was cut off; it now wraps or shrinks to fit.
  **修正：介面**——部分語言的文字過長而顯示不全，現會自動換行或縮小字體。

### v2.5.2
- **New: Video Editor** — preview volume control (speaker and slider next to the timeline zoom buttons); it only affects the preview, not the video.
  **新增：影片剪輯**——預覽音量控制（時間軸放大／縮小按鈕旁的喇叭及音量條），只影響預覽，不會改變影片。
- **Changed: Auto update** — updates are now decided by an internal build number, so future version numbers can change format without breaking updates.
  **變更：自動更新**——改以內部版本編號判斷是否有新版本，日後更改版本號格式亦不影響自動更新。

### v2.5.1
- **New: Interface languages** — Japanese, Korean, Russian, Spanish, Portuguese (Brazil), German and French (bottom-left menu).
  **新增：介面語言**——日文、韓文、俄文、西班牙文、葡萄牙文（巴西）、德文及法文（左下角選單）。
- **New: Video Editor** — the main video can be moved and resized in the preview, or with X / Y / size on the right.
  **新增：影片剪輯**——主影片可在預覽畫面拖曳移動及調整大小，亦可在右邊設定位置及大小。
- **New: Screen Recorder** — the recording area frame can be resized and moved, its label opens the area menu, and it stays on screen during a recording even on other tools.
  **新增：螢幕錄影**——錄影範圍框可調整大小及移動，按標籤可選擇錄影範圍；錄影期間切換到其他工具時框仍會顯示。
- **Fixed: Video Downloader** — Bilibili videos could not be downloaded after Bilibili changed its video page addresses.
  **修正：影片下載**——Bilibili 更改影片網址後無法下載的問題。
- **Changed: Workshop** — new plugin templates and the API reference follow the interface language; plugin previews always load the latest files and follow the theme.
  **變更：工作坊**——新插件範本及 API 說明跟隨介面語言；插件預覽一律載入最新檔案並跟隨主題。

### v2.5
- **New: Email** — a Gmail-style email client for Gmail, Outlook / Hotmail and other IMAP mailboxes: several accounts and an All accounts inbox, search, compose / reply / forward with attachments, new-mail notifications, remote images blocked by default, and AI summary / inbox sorting / reply drafts.
  **新增：電子郵件**——類似 Gmail 的電郵程式，支援 Gmail、Outlook／Hotmail 及其他 IMAP 郵箱：多個帳戶及「全部帳戶」收件匣、搜尋、撰寫／回覆／轉寄及附件、新郵件通知、預設封鎖遠端圖片，以及 AI 摘要／整理收件匣／草擬回覆。
- **New: Workshop** — make your own tools with HTML + JavaScript: code editor with live preview, an AI that chats with you and writes the plugin, permissions, export / import, and **Add to sidebar**.
  **新增：工作坊**——用 HTML + JavaScript 製作自己的工具：程式碼編輯器及即時預覽、與你對話並代為編寫插件的 AI、權限管理、匯出／匯入，以及**加到工具欄**。
- **New:** the Screen Recorder shows the recording area on screen while its page is open or a recording is running.
  **新增：**停留在螢幕錄影頁或錄影期間，畫面上會顯示錄影範圍框。
- **Changed: Security** — the AI assistant can only write inside the connected folder and can't run commands; My Scripts shows a notice on first use; Remote Desktop needs a stronger fixed password, locks for 30 minutes after 5 wrong passwords and notifies you on connect; Game Servers close UPnP ports when stopped and warn when there is no password.
  **變更：安全**——AI 助手只可在已連接的資料夾內寫入檔案，亦不可執行指令；「我的腳本」首次使用時會顯示使用須知；遠端桌面需要更強的固定密碼，連續輸入錯誤 5 次會鎖定 30 分鐘，並在有人連入時通知；遊戲伺服器停止時會關閉 UPnP 連接埠，未設定密碼時會發出警告。
- **Changed:** only the newest tools show NEW in the Tool library, and they are listed first.
  **變更：**工具庫只有最新推出的工具顯示 NEW，並排在最前。

### v2.4.2
- **Changed: Hotkeys** — the hotkey table was removed from Settings; every tool and script hotkey now works anywhere. Setting a hotkey that another tool or script already uses is refused with a message saying who uses it.
  **變更：快捷鍵**——設定頁的快捷鍵表已移除，所有工具及腳本的快捷鍵一律可在任何地方使用；設定已被其他工具或腳本使用的快捷鍵時會被拒絕，並提示由誰使用。
- **Fixed:** script hotkeys could only stop, not start, when Rabi Toolkit was left on the My Scripts list in the background.
  **修正：**Rabi Toolkit 停留在「我的腳本」清單並在背後時，腳本快捷鍵只能停止、不能開始。
- **Fixed:** background image search on emulators such as LDPlayer — background capture now tries several methods and avoids black screenshots.
  **修正：**雷電等模擬器的背景找圖——背景截圖會嘗試多種方法，避免截到全黑畫面。

### v2.4.1
- **New: Else** for IF — click "+ 否則" at the bottom of an IF to run other steps when the condition is not met.
  **新增：「否則」**——IF 底部按「+ 否則」，條件不成立時執行另一組步驟。
- **New: Search area** — every image search can be limited to a box on screen.
  **新增：找圖範圍**——所有找圖都可限定只在畫面某個範圍內搜尋。
- **New: Position lists** — Variable → Find image saves every match as a list (the variable holds the count); loops can go through each position, the mouse can click the current / first / last / Nth position, and the list can drop its first / last / Nth item (under 清單管理).
  **新增：位置清單**——「變數 → 找圖（記錄所有位置）」把所有位置存成清單（變數＝數量）；循環可逐個位置執行，滑鼠可點擊目前／第一個／最後一個／第 N 個位置，並可在「清單管理」移除第一個／最後一個／第 N 個。
- **New: Debug mode** — logs every step and keeps every screenshot in `data\debug` for troubleshooting.
  **新增：Debug 模式**——記錄每一步並保留所有截圖於 `data\debug`，方便排查問題。
- **Changed:** the coloured block of a loop / IF now also wraps its own row; the main window remembers its size and position.
  **變更：**循環／IF 的色塊連同自身一行一併包住；主視窗會記住大小及位置。
- **Fixed:** the AI assistant no longer breaks newer step types when editing a script; a "for each list position" loop keeps its mode; steps using IF position can't be pasted outside an IF.
  **修正：**AI 助手修改腳本時不會再弄壞較新的步驟；「逐個清單位置」循環不會變回重複次數；使用 IF 座標的步驟不能貼到 IF 外。

### v2.4
- **New: Drag by image** in My Scripts — the Drag step can find every matching image on screen and drag them, e.g. **group identical inventory items together**, or drag rightmost → leftmost.
  **新增：拖拉搵圖**（我的腳本）——拖拉步驟可找出畫面上所有相同的圖再拖曳，例如**把背包內相同物品疊在一起**，或由最右拖到最左。
- **New: Mouse step — Position / Find image / IF position** — click a fixed point, the centre of a found image, or where the IF matched (image centre, colour point or text area centre; only inside an IF). Releasing ("Up") on a found image picks a different matching image from the one being held.
  **新增：滑鼠步驟可選「座標／找圖／IF 座標」**——點擊固定位置、找到的圖片中央，或 IF 找到的位置（圖片中央、顏色該點或文字範圍中央；只限 IF 內）。以「彈起」找圖時會自動選另一張相同的圖。
- **Changed:** when a window is chosen, image search only looks inside that window; the position picker button is renamed to 位置.
  **變更：**選擇了視窗時，找圖只會在該視窗內搜尋；記錄座標的按鈕改名為「位置」。
- **Fixed:** opening Rabi Toolkit twice no longer starts a second copy — the running one is brought to the front.
  **修正：**重複開啟 Rabi Toolkit 不會再開多一個，會把已開啟的視窗帶到最前。

### v2.3
- **New: Text and number conditions** in My Scripts — an IF can check whether a screen area shows some text, or compare the number in it (e.g. drink a potion when HP is below 300).
  **新增：文字及數字條件**（我的腳本）——IF 可檢查畫面範圍是否出現指定文字，或比較其中的數字（例如血量低於 300 便喝藥水）。
- **New: Variable step** — counters and numbers read from the screen, with a **variable compare** condition (e.g. stop after 50 runs).
  **新增：「變數」步驟**——計數器及讀取畫面數字，配合**變數比較**條件（例如執行 50 次後停止）。
- **New: Notify step** and **notify when finished / on error** — Windows notifications and Discord webhooks.
  **新增：「通知」步驟**及**完成／出錯時通知**——Windows 通知及 Discord webhook。
- **New: Schedule** — start a script daily at a set time, or when Rabi Toolkit opens.
  **新增：定時開始**——每日指定時間或開啟 Rabi Toolkit 時自動開始腳本。
- **New: Run script step** — run another script's steps inside this one.
  **新增：「行其他腳本」步驟**——於腳本內執行另一個腳本的步驟。
- **New: Ping monitor** and **Game Mode** tabs in Performance Monitor (renamed from 效能監看 to 效能監控).
  **新增：Ping 監看**及**遊戲模式**分頁（效能監看改名為效能監控）。
- **New: Backup & restore** for scripts and settings in Settings.
  **新增：腳本及設定的備份及還原**（設定頁）。
- **New tool: Video Editor** — Clipchamp-style editor: multiple text / video / audio tracks, picture-in-picture and image overlays you drag and resize in the preview, transitions, colour fades, speed and filters, detach audio, merge clips, snapping, live preview with sound, and export to MP4 / MOV / MKV / AVI / WebM / WMV or audio only (MP3 / WAV / M4A / FLAC). Right-click a video or photo → Open with → Video Editor.
  **新工具：影片剪輯**——類似 Clipchamp：多條文字／影片／音軌、子母畫面及疊圖（可於預覽拖曳及調整大小）、轉場、顏色淡入淡出、速度及濾鏡、分離音軌、合併片段、磁貼吸附、即時預覽連聲音，可匯出 MP4／MOV／MKV／AVI／WebM／WMV 或只匯出聲音（MP3／WAV／M4A／FLAC）。可在檔案總管右鍵影片或相片 →「開啟檔案」→ 影片剪輯。
- **New:** icons in the sidebar, and a **NEW** badge for newly released tools in the Tool library.
  **新增：**側欄圖示，以及工具庫新工具的 **NEW** 標籤。
- **Changed:** tools renamed — 錄影工具 → **螢幕錄影**, 轉檔工具 → **格式轉換**, 視窗工具 → **視窗管理** (Window Manager); Home, Tool library and Settings stay fixed in the sidebar.
  **變更：**工具改名——錄影工具 → **螢幕錄影**、轉檔工具 → **格式轉換**、視窗工具 → **視窗管理**；首頁、工具庫及設定固定於側欄。

### v2.2
- **Changed:** releases are now published in **[MultiTool-Releases](https://github.com/jeffpny1123/MultiTool-Releases/releases)**; auto update checks there.
  **變更：**新版本改於 **MultiTool-Releases** 發佈，自動更新會從該處檢查。

### v2.1
- **New: Show mouse clicks** in the Screen Recorder — an expanding ring at each click, recorded into the video.
  **新增：錄製滑鼠點擊**（螢幕錄影）——每次點擊位置出現擴散圓圈，並錄入影片。
- **New: Mouse move step** in My Scripts — move from A to B over a set time without clicking.
  **新增：滑鼠移動步驟**（我的腳本）——於指定時間內由 A 點移到 B 點，不按任何按鍵。
- **New:** the Key press step accepts the middle and side mouse buttons.
  **新增：**按鍵步驟可使用滑鼠中鍵及側鍵。
- **Changed: Auto update** now updates automatically without asking.
  **變更：自動更新**改為直接自動更新，無須確認。
- **Fixed:** Tab can be set as a hotkey.
  **修正：**快捷鍵可設定為 Tab。

### v2.0
- **New: Monitor mode** in My Scripts — live views of every script's target program in tiles; tick and start several scripts together, with per-tile Start / Stop and status. Ticked / running scripts move to the front and idle tiles hide their view to save resources; views load only while monitor mode is open.
  **新增：監視模式**（我的腳本）——以方格即時顯示各腳本目標程式的畫面；可勾選多個腳本一併開始，每格設有開始／停止及運行狀態。已勾選／運行中的腳本排在最前，未運行的格隱藏畫面以節省資源；只在監視模式中載入畫面。
- **Fixed:** sidebar items overlapped the theme / language / developer lines when many tools were installed or the window was short. Items now shrink to fit and the sidebar scrolls with the mouse wheel when needed.
  **修正：**安裝較多工具或視窗較矮時，側欄項目與主題／語言／開發者字樣重疊。項目現會自動縮小，必要時可用滑鼠滾輪捲動。

### v1.9.1 (Hotfix)
- **Fixed:** in My Scripts, recording could not be stopped with **■ Stop recording** or F10 after Rabi Toolkit was minimized.
  **修正：**我的腳本錄製時，Rabi Toolkit 縮細後無法以 **■ 停止錄製** 或 F10 停止錄製。

### v1.9
- **New: Video Downloader** — save links from YouTube, Bilibili, Twitch, TikTok and 1000+ sites as MP3 / MP4 (yt-dlp).
  **新增：影片下載**——將 YouTube、Bilibili、Twitch、TikTok 等 1000 多個網站的連結儲存為 MP3／MP4（yt-dlp）。
- **New: Remote Desktop (beta)** — built-in, ID + password, end-to-end encrypted, no relay server.
  **新增：遠端桌面（測試版）**——內置，以 ID + 密碼連線，端對端加密，沒有中轉伺服器。
- **New: Performance Monitor** — live CPU / GPU / RAM / VRAM / disk / network with graphs, top programs and an in-game corner overlay.
  **新增：效能監看**——即時 CPU／GPU／RAM／VRAM／磁碟／網絡走勢圖、最耗資源程式，以及遊戲角落疊加顯示。
- **New: Disk Space & Health** — free space per drive, drive health, treemap space analysis and largest files.
  **新增：磁碟空間及健康**——各磁碟剩餘空間、硬碟健康、方格圖空間分析及最大檔案。
- **Changed: Converter** now has **Media** and **Documents** tabs; Documents converts Excel / CSV / TSV / JSON and fixes garbled Chinese CSVs. FFmpeg is only downloaded when the Media tab is first used.
  **變更：格式轉換**新增**影音**及**文件**分頁；文件分頁可轉換 Excel／CSV／TSV／JSON 並修正 CSV 中文亂碼。FFmpeg 只會於首次使用影音分頁時下載。
- **Changed: Tool library** — category filters, commonly used tools first, beta tools last.
  **變更：工具庫**——新增分類篩選，常用工具排最前，測試版排最後。
- **Fixed:** the Tool library could not be scrolled when the list was taller than the window.
  **修正：**工具庫內容超出視窗時無法向下捲動。

### v1.8
- **New tools** in the Tool library: Instant Replay, Key Remap, Window Manager, Clipboard History, Text Recognition, Converter and Game Servers.
  **新工具**（於工具庫安裝）：精彩重播、遊戲改鍵、視窗管理、剪貼簿紀錄、文字辨識、格式轉換及遊戲伺服器。
- **New: Game Servers** — SteamCMD dedicated servers with settings, backups, UPnP, file editor, console and an AI helper that can fill in settings and explain errors.
  **新增：遊戲伺服器**——SteamCMD 專用伺服器，附設定、備份、UPnP、檔案編輯、控制台，以及可代填設定及解釋錯誤的 AI 助手。
- **New: Hotkeys table** in Settings — change every tool's hotkey in one place and choose whether it works outside its page.
  **新增：設定中的快捷鍵表**——一處修改所有工具的快捷鍵，並選擇是否於頁面外使用。
- **Changed:** redesigned home page — shows only installed tools, with tips for them.
  **變更：**重新設計首頁——只顯示已安裝的工具及相關提示。
- **Changed:** Tool library tiles show an icon for each tool.
  **變更：**工具庫方格顯示各工具圖示。

### v1.7
- **New: Tool library** (replaces the fixed sidebar) — install or remove tools as tiles, with search. Tools that need extra files download them on install.
  **新增：工具庫**——以方格安裝或移除工具，並可搜尋；需要額外檔案的工具會於安裝時下載。
- **New: Screen Recorder** — full screen / region / window, system audio and microphone with separate volume, 15–144 FPS, 720P–4K, H.264 / H.265 / AV1 with GPU encoding, quality levels, MP4 / MKV / AVI, cursor on / off, hotkey, on-screen timer that is not recorded.
  **新增：螢幕錄影**——全螢幕／範圍／視窗，電腦聲音及咪高峰可分別調整音量，15–144 FPS、720P–4K，H.264／H.265／AV1 顯示卡編碼，品質級別，MP4／MKV／AVI，可開關滑鼠游標，快捷鍵，以及不會被錄入的計時器。
- **New: Sidebar order** — drag items or right-click to reorder; the order is remembered.
  **新增：側欄排序**——拖曳或右鍵調整次序，並會記住。
- **Changed:** the Script library moved into My Scripts (button at the bottom-right).
  **變更：**腳本庫移至我的腳本內（右下角按鈕）。
- **Changed:** script hotkeys now start their scripts from any other page or when Rabi Toolkit is minimized; on the My Scripts page only the previewed script can be started by hotkey.
  **變更：**於其他頁面或 Rabi Toolkit 最小化時，可用快捷鍵開始任何腳本；在我的腳本頁內，只有預覽中的腳本可用快捷鍵開始。
- Fixed: setting a hotkey immediately triggered it (e.g. started a recording).
  修正：設定快捷鍵時會即時觸發（例如開始錄影）。
- Fixed: all hotkeys stopped working after setting one and switching to another page.
  修正：設定快捷鍵後切換至其他頁面，所有快捷鍵失效。

### v1.6
- **New: Script library** — share and download scripts peer-to-peer, no server.
  **新增：腳本庫**——點對點分享及下載腳本，無須伺服器。
- **New: AI folder per chat** — the AI can write, run and debug code inside a connected folder.
  **新增：AI 對話連接資料夾**——AI 可於連接的資料夾內編寫、執行及除錯程式。
- **New: Run count** — run a script once, N times or forever, set from the list, preview or editor.
  **新增：運行次數**——可於列表、預覽頁或修改頁設定運行一次、N 次或持續運行。
- **New: Start / Stop button per script** in the list; running scripts have a green frame and show their round and step.
  **新增：列表中每個腳本的開始／停止按鈕**；運行中的腳本以綠色外框標示，並顯示輪數及步驟。
- **New: Emergency stop** — Esc 3 times or mouse to the top-left corner.
  **新增：緊急停止**——連按 3 下 Esc 或將滑鼠移至左上角。
- **New: Settings page** — start with Windows, minimize to tray on close.
  **新增：設定頁**——開機時啟動、關閉時最少化至系統匣。
- **New: Light theme**, app icon, and an updated home page.
  **新增：日光主題**、程式圖示，以及更新後的首頁。
- Background mode now also tells the game it is focused before sending input, which helps some games.
  背景執行會在送出輸入前通知遊戲已取得焦點，有助部分遊戲接收輸入。
- Fixed: overlapping buttons at the top of the preview / editor and on the AI page.
  修正：預覽頁、修改頁頂部及 AI 頁的按鈕重疊問題。

### v1.5
- **New: System step** — open an app, close a program, switch to a window, shut down the PC, or play a sound (once or repeating).
  **新增：「系統」步驟**——打開應用程式、關閉程式、切換視窗、關閉電腦，或播放音效（播放一次或不斷重複）。
- **New: Record script** — record keys, mouse buttons and wheel with their timing; press F10 to stop.
  **新增：錄製腳本**——錄製按鍵、滑鼠鍵及滾輪連同時間間隔；按 F10 停止。
- **New: Type text step** and **mouse wheel** (in the Mouse step's drop-down).
  **新增：「輸入文字」步驟**及**滑鼠滾輪**（於「滑鼠」步驟的下拉式選單）。
- **New: Random delay** — pause for a random time between two values.
  **新增：隨機延遲**——於兩個時間之間隨機暫停。
- **New: AND / OR** — an IF can have several conditions.
  **新增：AND／OR**——IF 可加入多個條件。
- **New: Threads below the main thread**, **Undo**, **Cut**, collapsible loops / parallel steps, and a fixed top bar in the editor.
  **新增：主線程下方的線程**、**復原**、**剪下**、可摺疊的循環／同時運行，以及修改頁固定頂部列。
- "Mouse click" is renamed "Mouse"; loop stop conditions are added with "+ Stop condition"; less common steps are under "+ More"; the editor's "Start" button is renamed "Test".
  「滑鼠點擊」改名為「滑鼠」；循環停止條件改為以「+ 停止條件」加入；較少用的步驟移至「+ 更多」；修改頁的「開始」改名為「測試」。
- Faster editing with many steps, smoother window resizing, and buttons no longer overlap on long rows.
  步驟多時編輯更快、調整視窗大小更流暢，長行的按鈕不再重疊。

### v1.4
- **New: Parallel step** — two or more branches run at the same time (add more with **+**); the next step runs after all finish.
  **新增：「同時運行」步驟**——兩條或以上支線同時執行（可按 **+** 新增），全部完成後才執行下一步。
- **New: New thread step** — starts a side thread; the main thread continues immediately.
  **新增：「新線程」步驟**——開啟一條同時執行的支線，主線程立即繼續。
- **New: Time limits** — loops can stop after N seconds or at a set clock time; new IF condition "time limit" (script has run for N seconds).
  **新增：時限**——循環可設定運行 N 秒後或到指定時間停止；新增「時限」IF 條件（腳本已運行 N 秒）。
- **New: Stop script step** — stops the whole script, including IF blocks and threads.
  **新增：「停止腳本」步驟**——停止整個腳本，包括 IF 區塊及線程。
- **New: Right-click copy / paste / insert** — copy a step (loops, IFs and branches with all their contents), paste it above or below, or insert a new step above or below.
  **新增：右鍵複製／貼上／插入**——複製步驟（循環、IF 及支線連同全部內容）、貼上至上方或下方，或在上方／下方插入新步驟。
- **New: Target window for foreground scripts** — choose a window even without background mode; the script switches to it before starting.
  **新增：前景腳本亦可選擇目標視窗**——無須開啟背景執行亦可選擇視窗，開始前會自動切換至該視窗。
- **New: Positions scale with the window size** — clicks and pixel checks follow the target window when it is resized.
  **新增：座標按視窗大小比例換算**——調整目標視窗大小後，點擊及顏色檢查位置會自動跟隨。
- **New: Administrator detection** — offers to restart Rabi Toolkit as Administrator when the target program needs it.
  **新增：管理員權限偵測**——目標程式需要時，提示以系統管理員身分重新啟動 Rabi Toolkit。
- Only one foreground script can run at a time; starting a second one shows a reminder.
  同一時間只可運行一個前景腳本；嘗試開始第二個時會顯示提醒。
- The stop-all hotkey now toggles: start the ticked scripts, or stop all.
  「全部停止」快捷鍵改為開關：開始已勾選的腳本，或全部停止。
- Foreground mouse input now uses real mouse events, so more games register clicks.
  前景滑鼠輸入改用真實滑鼠事件，更多遊戲能夠接收點擊。
- Fixed: when a loop's time limit ends, inner loops and delays now stop immediately, and keys pressed down inside the loop are released.
  修正：循環時限結束時，內層循環及延遲會即時停止，循環內按下的按鍵會自動彈起。
- Fixed: switching back to Rabi Toolkit no longer puts the hotkey box into recording mode.
  修正：切換回 Rabi Toolkit 時不會再自動進入快捷鍵設定。
- Fixed: the mouse wheel no longer changes number boxes; it scrolls the page instead.
  修正：滑鼠滾輪不會再改動數字欄，改為捲動頁面。
- The script AI helper understands all new steps and options.
  腳本 AI 助手支援所有新步驟及設定。

### v1.3
- **New: Start several scripts together** — the script list is now one script per row with a tick box; tick scripts and click **Start selected** (each follows its own run-once / repeat setting).
  **新增：多個腳本同時開始**——腳本列表改為每行一個腳本並附勾選格；勾選後按**開始已選**即可一同開始（各自按「執行一次／持續執行」設定運行）。
- **New: Stop all** button and global hotkey; the button is greyed out when nothing is running.
  **新增：全部停止**按鈕及全域快捷鍵；沒有腳本運行時按鈕會變灰。
- **New: Choose the background program from the script list**, preview page or editor (no need to open the editor).
  **新增：可於腳本列表、預覽頁或修改頁選擇背景執行的程式**（無須進入修改頁）。
- **New: Positions relative to the program window** in background mode — move the window freely; existing scripts are converted automatically.
  **新增：背景執行時座標相對程式視窗**——可隨意移動視窗位置；舊腳本會自動轉換。
- **New: Drag** — "Down" at A, a delay, then "Up" at B drags from A to B (also works in background mode).
  **新增：拖曳**——在 A 點「按下」、延遲、再在 B 點「彈起」即可由 A 拖曳至 B（背景執行亦適用）。
- Hold / Down / Up is now a drop-down menu; choosing "Up" without an earlier "Down" shows a reminder. "Release" is renamed **Up**.
  按住／按下／彈起改為下拉式選單；如前面沒有「按下」而選擇「彈起」會顯示提醒。「放開」改名為**彈起**。
- Fixed: with several windows of the same program open, picking one no longer selects all of them.
  修正：同一程式開啟多個視窗時，選擇其中一個不會再全部被選取。

### v1.2
- **New: Voice chat** — press a hotkey and talk to the AI; offline speech recognition (Whisper), automatic end-of-speech detection, replies read aloud, Cantonese supported.
  **新增：語音對話**——按快捷鍵即可與 AI 對話；本機離線語音辨識（Whisper）、自動偵測說話結束、讀出回答，支援廣東話。
- **New: Local AI** — free AI that runs on your PC (llama.cpp + Qwen3.5), one-click download, no account needed.
  **新增：本地 AI**——在電腦上運行的免費 AI（llama.cpp + Qwen3.5），一鍵下載，無須帳戶。
- **New: PC actions** — the AI can tell the current time, open installed apps and open websites.
  **新增：電腦操作**——AI 可報時、開啟已安裝程式及開啟網頁。
- **New: Web search** for Claude, ChatGPT and Gemini.
  **新增：網上搜尋**（Claude、ChatGPT 及 Gemini）。
- **New: Interface languages** — Traditional Chinese, Simplified Chinese and English, switchable at the bottom-left (follows the system language on first launch).
  **新增：介面語言**——繁體中文、簡體中文及英文，可於左下角切換（首次開啟時跟隨系統語言）。
- **New: Script run speed** (0.5x – 3.0x) on the preview page.
  **新增：腳本運行速度**（0.5x – 3.0x），設於預覽頁。
- The "Wait" step is renamed **Delay**; delay and hold times are now set in milliseconds (ms).
  「等待」步驟改名為**延遲**；延遲及按住時間改以毫秒（ms）設定。
- AI Assistant: the top-right "Sign in" button is now **Account** (shows sign-in status and plan, e.g. `已登入 Claude - Pro`); settings button renamed **Voice settings**.
  AI 助手：右上角「登入」改為**帳號**（顯示登入狀態及方案，例如 `已登入 Claude - Pro`）；設定按鈕改名為**語音設定**。
- Opening apps / websites now works when Rabi Toolkit runs as Administrator.
  以系統管理員身分運行 Rabi Toolkit 時亦可正常開啟程式及網頁。

### v1.1
- **New: AI Assistant page** — chat with Claude, ChatGPT or Gemini through your own installed CLI tool, with sign-in / sign-out, status display and saved chat history.
  **新增：AI 助手頁面**——透過你自己安裝的命令列工具與 Claude、ChatGPT 或 Gemini 對話，支援登入／登出、狀態顯示及對話紀錄。
- **New: Script AI helper** — a cloud button in the script editor opens a small chat that can write or modify the current script, with apply and undo.
  **新增：腳本 AI 助手**——腳本編輯頁右下角的雲朵按鈕可開啟小型對話欄，協助編寫或修改目前腳本，支援套用及復原。
- Home page now introduces the AI Assistant.
  首頁加入 AI 助手介紹。

### v1.0
- First release: My Scripts (keys, mouse clicks, waits, find image & click, loops, IF conditions, parallel IF blocks, background mode, hotkeys), custom title bar and auto update.
  首個版本：我的腳本（按鍵、滑鼠點擊、等待、搵圖點擊、循環、IF 條件、並行 IF 區塊、背景執行、快捷鍵）、自訂標題列及自動更新。

---

## Third-party components 第三方元件

Bundled in the executable / 已包含於執行檔內：

- [Microsoft Edge WebView2 SDK](https://www.nuget.org/packages/Microsoft.Web.WebView2) (`Microsoft.Web.WebView2.Core.dll`, `WebView2Loader.dll`) — Microsoft WebView2 SDK license; uses the WebView2 Runtime already installed with Windows / 使用 Windows 已安裝的 WebView2 Runtime
- [CodeMirror 5](https://codemirror.net/5/) — MIT License, used by the Workshop code editor / 工作坊程式碼編輯器使用
- [PDF.js](https://mozilla.github.io/pdf.js/) — Apache License 2.0, used by the PDF Editor to display pages / PDF 修改器用於顯示頁面
- [pdf-lib](https://pdf-lib.js.org/) — MIT License, used by the PDF Editor to write PDFs / PDF 修改器用於寫入 PDF
- [Univer](https://github.com/dream-num/univer) — Apache License 2.0, the spreadsheet grid in Documents / 文書工具的試算表介面
- [ExcelJS](https://github.com/exceljs/exceljs) — MIT License, reads and writes .xlsx / 讀寫 .xlsx
- [Chart.js](https://www.chartjs.org/) — MIT License, draws spreadsheet charts / 繪製試算表圖表
- [pptx-browser](https://www.npmjs.com/package/pptx-browser) — MIT License, renders, plays and writes .pptx (with two small fixes applied by `web/office/patch-deps.js`) / 顯示、播放及寫入 .pptx（`web/office/patch-deps.js` 修正了兩個小問題）
- [fawazahmed0/exchange-api](https://github.com/fawazahmed0/exchange-api) — CC0-1.0, daily exchange rates fetched at run time (fallback: European Central Bank reference rates) / 執行時取得每日匯率（後備：歐洲央行參考匯率）
- [docx-editor](https://github.com/eigenpal/docx-editor) — Apache License 2.0, the document (.docx) editor in Documents, bundled with React, ProseMirror, JSZip and other MIT / Apache-licensed packages (full list in `lib/office/THIRD-PARTY-LICENSES.txt`) / 文書工具的文件編輯器，連同 React、ProseMirror、JSZip 等 MIT / Apache 授權套件（完整清單見 `lib/office/THIRD-PARTY-LICENSES.txt`）

Downloaded by the user on demand, not bundled in the executable / 由用戶按需下載，並未包含於執行檔內：

- [paper.js](http://paperjs.org/), [jsPDF](https://github.com/parallax/jsPDF), [svg2pdf.js](https://github.com/yWorks/svg2pdf.js) and [JSZip](https://stuk.github.io/jszip/) — MIT License (JSZip used under its MIT option), used by Design for vector drawing, PDF export and project files (full list in `lib/design/THIRD-PARTY-LICENSES.txt`) / 設計工具用於向量繪圖、匯出 PDF 及專案檔（完整清單見 `lib/design/THIRD-PARTY-LICENSES.txt`）
- [wireproxy](https://github.com/windtf/wireproxy) — ISC License, downloaded when you choose WireGuard in the VPN settings (SHA-256 checked) / 於 VPN 設定選擇 WireGuard 時下載（核對 SHA-256）
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) and [OpenAI Whisper](https://github.com/openai/whisper) models — MIT License
- [llama.cpp](https://github.com/ggml-org/llama.cpp) — MIT License
- [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) — MIT License, downloaded when you install an AI image or AI video model / 安裝 AI 製圖或 AI 製影片模型時下載
- [Wan 2.1 / 2.2 video models](https://github.com/Wan-Video) — Apache License 2.0, downloaded from Hugging Face when you choose one / 選用時由 Hugging Face 下載
- [Ruffle](https://ruffle.rs/) — MIT / Apache License 2.0, downloaded the first time Flash Games is used / 首次使用 Flash 小遊戲時下載
- Web lookup for the local AI queries these public services at run time (only when you turn it on): Wikipedia, GDELT, Hacker News, Bangumi, AnimeChan, PokéAPI, Steam, CheapShark, TVmaze, MusicBrainz / 本地 AI 的上網搜尋功能（開啟後才會使用）於執行時查詢上述公開服務
- [FFmpeg](https://ffmpeg.org/) (essentials build from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/)) — GPL, used by the recorder, Instant Replay, Video Editor, Converter, File Repair and the Video Downloader plugin as a separate program / GPL 授權，螢幕錄影、精彩重播、影片剪輯、格式轉換、檔案修復及影片下載插件以獨立程式方式調用
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — Unlicense, downloaded by the Video Downloader Workshop plugin / 由影片下載工作坊插件下載
- [qpdf](https://github.com/qpdf/qpdf) — Apache License 2.0, downloaded by File Repair for PDFs / 由檔案修復下載，用於 PDF
- [untrunc](https://github.com/anthwlock/untrunc) — GPL-2.0, downloaded by File Repair for MP4 / MOV without an index, run as a separate program / 由檔案修復下載，用於遺失索引的 MP4／MOV，以獨立程式方式調用
- [Yahoo Finance](https://finance.yahoo.com/) — public quote data used by the Stocks Workshop plugin, subject to Yahoo's terms / 股票工作坊插件使用的公開報價數據，受 Yahoo 條款約束
- [SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD) — Valve's command-line Steam client, downloaded by Game Servers; dedicated servers are downloaded from Steam under each game's own terms / Valve 官方命令列 Steam 用戶端，由遊戲伺服器下載；各專用伺服器從 Steam 下載，受各遊戲條款約束
- [Qwen3.5](https://huggingface.co/Qwen) models (GGUF by [unsloth](https://huggingface.co/unsloth)) — see each model's license / 請參閱各模型的授權
- Custom local AI models: you can paste a Hugging Face URL or a direct .gguf link to add your own model. These come from third parties and are not checked by this project; check each model's license yourself / 自訂本地 AI 模型：可貼上 Hugging Face 網址或 .gguf 直接連結自行加入；這些模型由第三方提供，本專案並未檢查，請自行查閱各模型的授權

---

## License 授權

© 白兔糖v3v. Licensed under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).
© 白兔糖v3v。本軟件依據 [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) 授權。

Free to use and share for non-commercial purposes. **Resale and any commercial use are prohibited.**
可免費作非商業用途使用及分享。**嚴禁轉售及任何商業用途。**
