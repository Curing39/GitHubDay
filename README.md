# 📦 GitHubDay · 每日开源神器与实测避坑清单

[![Telegram 实时推送](https://img.shields.io/badge/Telegram_%E6%AF%8F%E6%97%A5%E5%AE%9E%E6%97%B6%E6%8E%A8%E9%80%81-%40GitHubDay-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/GitHubDay) ![已收录神器](https://img.shields.io/badge/%E5%B7%B2%E6%94%B6%E5%BD%95%E7%A5%9E%E5%99%A8-50_%E6%AC%BE-10B981?style=for-the-badge) ![最近更新](https://img.shields.io/badge/%E6%9C%80%E8%BF%91%E6%9B%B4%E6%96%B0-2027-01-02-6366F1?style=for-the-badge)

> **持续筛选普通人与开发者真正用得上的 GitHub 开源桌面平替、跨平台黑科技与 AI 实用工具。**  
> 与只抄官方 `README` 吹神器的搬运清单不同，本库在收录每款工具时均同步扒取原仓库 **`Issues` 报错区与系统限制**，附上大白话 **💡 上手避坑贴士与解决方案**，帮你省掉踩坑折腾的时间。  
> 📣 如需**每日第一时间带实机截图推送**与**历史关键词秒搜**，可订阅 Telegram 归档频道：[**t.me/GitHubDay（@GitHubDay）**](https://t.me/GitHubDay)

---

## ⚡ 最新每日收录速览

| 收录日期 | 开源项目 | 一句话核心痛点解决 | 平台 / 规格 | 原仓库 |
| :--- | :--- | :--- | :--- | :--- |
| `2027-01-01` | **Ardia Browser v0.2.53** | Rust + GPUI 打造的五端開源瀏覽器，支援單窗雙核心、垂直側邊欄、三欄分屏與滿血 uBlock Origin | `全平台` | [GitHub 直达](https://github.com/ardia-browser/ardia) |
| `2027-01-01` | **鴿子下載 v2.5.1 (GeZi-downloader)** | 打通誇克/阿里/迅雷/UC/移動/115/天翼/PikPak 八大網盤的開源 Windows 高併發直鏈下載器 | `Windows` | [GitHub 直达](https://github.com/huaotem-bot/GeZi-downloader) |
| `2027-01-01` | **Windfall v0.3.1** | 讓 Apple Silicon M4 Mac 與樹莓派 5 透過 Thunderbolt 外接 NVIDIA / AMD 獨顯的開源 Metal 驅動 | `macOS / Arm` | [GitHub 直达](https://github.com/geerlingguy/windfall) |
| `2027-01-01` | **綠豆 TTS (lvdou-tts)** | 僅 89KB 的開源中文離線語音合成模型，瀏覽器免聯網 48ms 極速出聲 | `Web / CLI` | [GitHub 直达](https://github.com/di404/lvdou-tts) |
| `2027-01-01` | **unkernel** | 把真正 Linux 7 核心編譯成單一 WebAssembly 模組，免 Docker 免模擬器在瀏覽器秒開 Debian / Alpine | `Web / CLI` | [GitHub 直达](https://github.com/pithings/unkernel) |
| `2027-01-01` | **Windows 3.1 WebAssembly** | 免掛 DOSBox 或虛擬機，用 WebAssembly 在瀏覽器原生秒開 Windows 3.1 完整桌面 | `Web` | [GitHub 直达](https://github.com/john-leitch/john-leitch.github.io) |
| `2027-01-01` | **Blood Ouroboros v0.9** | 橫跨 9,502 種程式語言的離線 WebAssembly 自繁殖閉環與 3D 互動視覺化（74 倍刷新世界紀錄） | `Web / Docker` | [GitHub 直达](https://github.com/ghuntley/blood-ouroboros) |
| `2026-12-31` | **OpenMotion v0.2.1** | 2.1 萬星 Apache-2.0 開源動態影片剪輯與 AI 二創工作台（Claude Motion／剪映平替），串接 20+ 程式代理與多軌時間軸 | `Windows / macOS / Linux / Web` | [GitHub 直达](https://github.com/nexu-io/openmotion) |
| `2026-12-31` | **Kanti Tiny TTS v1.0.1** | 連引擎帶模型僅 254 KB 的純 C99 零記憶體配置 24 kHz 離線英文語音合成引擎，可在 ESP32-S3 單晶片即時發聲 | `C99 / ESP32 / Python / Node / Web` | [GitHub 直达](https://github.com/kantiai/kanti-tts) |
| `2026-12-31` | **Transfuse v0.22.1** | 體積僅 1.98 MB、閒置只佔 59 MB 記憶體的 MIT 開源 Postman 平替，免登入直匯 Postman／Bruno 並支援 gRPC、GraphQL 與 Mock Server | `macOS / Windows / Linux` | [GitHub 直达](https://github.com/s-kris/transfuse) |
| `2026-12-31` | **jinsb v2.0.2** | 支援 iOS 27.0–27.2.1 的開源插件與單應用注入工具，整合狀態列即時網速、MilkyWay 懸浮視窗與多款桌面美化模組 | `iOS 27.0–27.2.1` | [GitHub 直达](https://github.com/34306/jinsb) |
| `2026-12-31` | **OCR Without Neural Nets** | 零神經網路、零顯卡，僅靠 797 行 Python 古典 CV 與脊回歸實作的離線中英文與多語系 OCR 引擎（附瀏覽器本地體驗版） | `Python / Web` | [GitHub 直达](https://github.com/YesianRohn/ocr-without-neural-nets) |
| `2026-12-31` | **Ladybird Browser 2026.53.0** | 零 Chromium 程式碼、由非營利組織從零打造的獨立開源瀏覽器（73.1k★），正式釋出原生 Direct3D Windows x64 Alpha 版 | `Windows / macOS / Linux` | [GitHub 直达](https://github.com/LadybirdBrowser/ladybird) |
| `2026-12-31` | **NVIDIA SkillSpector v2.14.0** | 輝達官方開源的 AI 代理技能安全掃描器（31.3k★），安裝 Claude Code／Codex／MCP 技能前自動檢測提示詞注入、資料外洩與供應鏈漏洞 | `Windows / macOS / Linux (Python 3.12+)` | [GitHub 直达](https://github.com/NVIDIA/SkillSpector) |
| `2026-12-31` | **lara-f2 v2.0.4** | 針對 iOS 27.0–27.2.1 移植的 ANE F2 純資料級內核讀寫自訂工具箱（支援遠端 Ed25519 簽章偏移檔與 IPA 側載） | `iOS 27.0–27.2.1` | [GitHub 直达](https://github.com/Ping-2o/lara-f2) |

---

## 🗂️ 分类导航目录

- [🖥️ 桌面效率与系统增强（13 款）](#-桌面效率与系统增强)
- [🤖 AI 编程与本地智能体（15 款）](#-ai-编程与本地智能体)
- [🌐 浏览器与防关联多开（3 款）](#-浏览器与防关联多开)
- [📱 跨平台虚拟机与系统移植（8 款）](#-跨平台虚拟机与系统移植)
- [🛠️ 开发者实用工具箱（11 款）](#-开发者实用工具箱)

---

## 🖥️ 桌面效率与系统增强

### [Ardia Browser v0.2.53](https://github.com/ardia-browser/ardia) — Rust + GPUI 打造的五端開源瀏覽器，支援單窗雙核心、垂直側邊欄、三欄分屏與滿血 uBlock Origin

`💻 平台：macOS 14+ / Windows / Linux / iOS / Android ｜ ⭐ 星標：6.4k+（v0.2.53） ｜ 📜 協議：GPL-3.0`

自從 Arc 停止主線更新、Google 強推 Manifest V3 砍廣告攔截後，許多人都在找順手的現代化平替。這款以 Rust + GPUI 打造、打通電腦與手機五端的開源瀏覽器 Ardia 剛推送最新桌面引擎，原生整合垂直側邊欄、多視窗分屏與滿血廣告攔截：

- **macOS 單窗雙核心黑科技**：在同一個視窗裡同時整合 Chromium 與 WebKit 雙引擎，可針對特定網站單獨指定渲染核心並自動記憶，兼顧相容性與蘋果省電優勢
- **類 Arc 垂直側邊欄與三欄分屏**：支援工作/個人設定檔隔離、拖曳分頁直接開最多三欄並排檢視、切換分頁時影片自動浮動畫中畫，並原生內建滿血 uBlock Origin 與 Chrome 擴充商店相容
- **為開發者與 AI 代理而生**：內建 CLI 指令列工具與 MCP 操控支援，讓 AI 代理操作網頁時大幅節省 Token 與效能開銷，五端涵蓋 macOS、Windows、Linux、iPhone（TestFlight）與 Android

> 💡 **上手避坑贴士：** 看過官方文件與安全政策需留意：第一，macOS 版本最低要求 **macOS 14+**，且「單窗 Chromium + WebKit 雙核心」為 macOS 專屬特性；第二，Windows 版目前仍處於 `windows-alpha` 早期測試階段（雖然安裝檔已透過 SignPath 簽章，但功能完整度與自動更新穩定性仍以 macOS/Linux 優先）；第三，想從源碼自行編譯需固定版本的 Rust 工具鏈、Node 24 與 Xcode 26+，一般用戶直接從 Releases 下載成品安裝檔最省事。

🔗 **原项目仓库**：<https://github.com/ardia-browser/ardia>

### [鴿子下載 v2.5.1 (GeZi-downloader)](https://github.com/huaotem-bot/GeZi-downloader) — 打通誇克/阿里/迅雷/UC/移動/115/天翼/PikPak 八大網盤的開源 Windows 高併發直鏈下載器

`💻 平台：Windows（.NET 4.8 原生免安裝/安裝包） ｜ ⭐ 星標：8.1k+（v2.5.1 新發） ｜ 📜 協議：AGPL-3.0`

下載大模型權重或大型資料包時，最煩各家網盤逼裝肥大客戶端、還得先轉存塞爆免費空間。剛衝上 8,100+ 星的開源 Windows 桌面下載器「鴿子下載（GeZi）」放出 v2.5.1 新版，一口氣打通誇克、UC、阿里、迅雷、移動 139、115、天翼與 PikPak 八大主流網盤：

- **免轉存直下不佔空間**：誇克、UC、移動與 115 分享連結右鍵即可免轉存解析直鏈（支援口令與截圖辨識二維碼），天翼與 PikPak 亦會在借用暫存目錄取鏈後自動清空殘留
- **最高 2,048 條併發與斷點續傳**：單檔最高可拉滿 2,048 連線並提供三檔效能模式，各網盤獨立併發不互相攤薄，且內建被限流自動降併發、傳統硬碟自動合併寫入保護機制
- **內嵌官方登入與按網域分代理**：透過內嵌 WebView2 隔離多帳號 Cookie，PikPak 預設自動走系統代理、其餘網盤直連，且內建深色模式與 SSD 邊下邊播

> 💡 **上手避坑贴士：** 翻過倉庫 Issues 報錯區需留意三件事：第一，本軟體基於 .NET Framework 4.8 + WPF 開發，**僅支援 Windows**（目前亦不支援百度網盤）；第二，**免轉存直鏈任務不保證斷點續傳**，大檔下載建議先轉存；第三，誇克取鏈若觸發 401/412 限流偶爾會誤報「登入態已失效」，遇到時別狂點重試以免加重風控，先調低併發上限再續傳最穩；另部分外接硬碟可能被判為未知介質而強制鎖定機械硬碟保守連線數。

🔗 **原项目仓库**：<https://github.com/huaotem-bot/GeZi-downloader>

### [Windfall v0.3.1](https://github.com/geerlingguy/windfall) — 讓 Apple Silicon M4 Mac 與樹莓派 5 透過 Thunderbolt 外接 NVIDIA / AMD 獨顯的開源 Metal 驅動

`💻 平台：macOS (Apple Silicon) / Arm Linux / Raspberry Pi 5 ｜ ⭐ 星標：179+（v0.3.1 新發） ｜ 📜 協議：GPL-3.0`

自從蘋果換上自研晶片，Mac 外接獨立顯示卡就被官方徹底封死。硬體極客 Jeff Geerling 剛為開源 Metal 驅動 Windfall 打通 Apple Silicon 支援，在 macOS 27 上搭配 Thunderbolt 4 轉接塢就能熱插拔點亮 NVIDIA 與 AMD 桌機獨顯（同時支援樹莓派 5 與 Arm 主機）：

- **入門款 M4 算力越級暴漲**：原本圖形跑分僅 5.5 萬分的入門款 M4 Mac mini，外接一張 RX 9070 XT 跑分直接衝到 24 萬分，越級壓過 M4 Max 工作站，插上旗艦工作站卡更能反超 M3 Ultra
- **廣泛相容新舊 A 卡與 N 卡**：已實測打通從 RX 580、RX 6700 XT、RX 9070 XT 到 RTX 3060、RTX 3080 Ti、RTX PRO 6000 Blackwell 等多款顯卡，支援 HDMI / DisplayPort 輸出與解析度切換
- **開源 Metal 驅動與自動化選單**：支援開機與插上轉接塢時自動掛載顯卡，並附完整硬體移植文件與持續更新的 CI 建置包，全套驅動以 GPL-3.0 開源釋出

> 💡 **上手避坑贴士：** 翻過倉庫 Issues 報錯區有三個必看門檻：第一，目前在 Apple Silicon Mac 上執行仍需**先關閉系統完整性保護（SIP）**，免關 SIP 的方案還在開發中；第二，部分具備 32GB Resizable BAR 的顯卡（如 RTX 5090 Laptop 行動版）會撞上 macOS `IOPCIConfigurator` 1GB 上限導致無法分配記憶體；第三，多螢幕延伸桌面與透過 eGPU 渲染完整 macOS 桌面仍在完善階段，現階段最適合進階極客做圖形與運算加速測試。

🔗 **原项目仓库**：<https://github.com/geerlingguy/windfall>

### [綠豆 TTS (lvdou-tts)](https://github.com/di404/lvdou-tts) — 僅 89KB 的開源中文離線語音合成模型，瀏覽器免聯網 48ms 極速出聲

`💻 平台：Web（離線 Wasm）/ Linux / macOS / Windows ｜ ⭐ 星標：219+（新發） ｜ 📜 協議：程式碼 MIT（權重限非商）`

動輒幾百 MB 的語音合成模型終於被瘦身到不可思議的程度！剛開源的綠豆 TTS 把整套中文聲學權重狠壓到 89,163 位元組（89KB），連它自己產出的一段 2.6 秒 WAV 音檔（123KB）都比整個模型還要重，老舊瀏覽器靠基礎 WebAssembly 就能完全斷網跑通：

- **砍掉龐大聲碼器、48ms 極速出聲**：改用純訊號處理搭配微型網路預測基頻與聲道濾波，將聲帶振動與呼吸氣流分開渲染，2.6 秒語音僅需 48 毫秒就能算完
- **內建多音字與變調處理**：搭配僅 10KB 的芝麻轉拼音模組，網頁端直接輸入中文即可朗讀，在 100 句盲測中漢字辨識錯誤率僅 2.82%（NISQA v2 達 4.32）
- **附 C++20 指令列與完整訓練腳本**：除了免安裝網頁試玩，倉庫也附上原生 CLI 與 PyTorch 訓練流程，方便塞進嵌入式裝置或瀏覽器擴充功能

> 💡 **上手避坑贴士：** 翻過倉庫 Issues 與授權文件需留意兩大重點：第一，雖然程式碼採 MIT 開源，但預設語音權重係基於標貝 BZNSYP 語料訓練，**目前僅限非商業用途**，想商用需自行換語料重訓；第二，模型目前專注於純中文（中英混排仍在社群討論中），且在 Windows 下執行測試腳本 `scripts/verify_web.mjs` 可能遇到 `chdir` 路徑報錯，建議直接用 `python3 -m http.server -d web` 本機預覽最穩。

🔗 **原项目仓库**：<https://github.com/di404/lvdou-tts>

### [unkernel](https://github.com/pithings/unkernel) — 把真正 Linux 7 核心編譯成單一 WebAssembly 模組，免 Docker 免模擬器在瀏覽器秒開 Debian / Alpine

`💻 平台：Web / Node.js / Linux / macOS / Windows ｜ ⭐ 星標：8.1k+ ｜ 📜 協議：GPL-2.0 / MIT`

不用掛肥大的整機模擬器、也不用裝 Docker 或開硬體虛擬化！知名開源生態 UnJS 與 Nitro 作者打造的 unkernel 建倉短短一個半月已衝破 8,100 星，直接將真正 Linux 7.x 核心編譯成單一 4.1MB WebAssembly 模組，點開網頁就能秒開帶終端機、圖形桌面、音效與持久硬碟的完整 Linux 環境：

- **真核心非模擬、速度逼近原生**：系統呼叫（syscalls）、記憶體管理（MMU）、ext4 檔案系統與 TCP/IP 全以原生 Wasm 執行，啟動核心僅需約 125ms，fork 與檔案讀寫延遲比傳統 QEMU 快上十倍以上
- **原樣直跑 Alpine / Debian 套件**：使用者空間透過內建 aarch64 JIT 引擎執行，無需重新編譯就能直接安裝與運行現成 Debian 13 與 Alpine Linux 軟體套件
- **免權限本機隔離沙盒**：免裝 Docker、免管理員權限即可在瀏覽器或 Node.js 裡跑起隔離環境，特別適合拿來當 AI 程式代理的安全執行沙盒，不怕亂掃本機硬碟

> 💡 **上手避坑贴士：** 翻過倉庫 Issues 報錯區需留意：目前官方映像主要提供 Alpine 與 Debian（aarch64），其他發行版仍在規劃中；實測部分高度依賴 `sched_yield()` 的多執行緒程式會出現明顯效能衰減（官方追蹤中），且自行部署網頁端時伺服器必須正確開啟 COOP/COEP 標頭才能啟用 SharedArrayBuffer 多核模式。

🔗 **原项目仓库**：<https://github.com/pithings/unkernel>

### [Windows 3.1 WebAssembly](https://github.com/john-leitch/john-leitch.github.io) — 免掛 DOSBox 或虛擬機，用 WebAssembly 在瀏覽器原生秒開 Windows 3.1 完整桌面

`💻 平台：Web（全平台瀏覽器免安裝） ｜ 🔥 X 熱度：9.1k+ 瀏覽 / 59 收藏 ｜ 📜 性質：開源技術展示`

微軟封存 34 年的 Windows 3.1 原始碼才剛流出，安全研究員 John Leitch 直接用 Claude Opus 5.6 把整套系統跨架構編譯成原生 WebAssembly，不用掛 DOSBox 或任何 x86 虛擬機，點開網頁就能秒進經典 16 位元桌面：

- **純原生 WebAssembly 裸跑**：不靠硬體指令模擬器硬撐，直接在瀏覽器沙盒裡以全速執行系統核心與圖形介面，切換解析度、色彩模式與 CRT 螢幕特效都順暢不卡頓
- **經典內建元件完整復活**：實測檔案管理員、控制台、寫字板、踩地雷、接龍紙牌、系統音效、列印甚至序列埠通訊都已跑通，操作手感幾乎還原當年實機
- **右上角內建雙向檔案面板**：支援直接掛載與交換本機檔案，想懷舊測試老舊 16 位元應用程式或把玩系統架構，開分頁就能零安裝體驗

> 💡 **上手避坑贴士：** 實測使用需留意：開啟頁面後預設會直接進入 640×480 16 色模式，若在高解析度螢幕上覺得視窗偏小，可從頂部工具列直接切換解析度與全速模式；由於是瀏覽器沙盒執行，系統內的所有修改與暫存檔案在重新整理分頁後都會重置，想保存測試資料記得先透過右上角 Files 面板匯出。

🔗 **原项目仓库**：<https://github.com/john-leitch/john-leitch.github.io>

### [Blood Ouroboros v0.9](https://github.com/ghuntley/blood-ouroboros) — 橫跨 9,502 種程式語言的離線 WebAssembly 自繁殖閉環與 3D 互動視覺化（74 倍刷新世界紀錄）

`💻 平台：Web / Docker / Linux / macOS ｜ ⭐ 星標：28+（新發） ｜ 📜 協議：未標註`

知名工程師 Geoffrey Huntley 剛放出的 2027 跨年極客狂想作：把塵封多年的 128 種語言自繁殖（Quine Relay）紀錄一次翻了 74 倍，從 Blood 語言起跑，在離線 WebAssembly 沙盒裡接力吐出 9,502 種不同語言的原始碼，最後一棒一字不差還原回最初的 12.68 MB 種子檔：

- **74 倍刷新世界紀錄**：完整涵蓋 89 大類共 9,502 種獨立程式語言，全程嚴格透過標準輸入輸出（stdout → stdin）在離線 Wasmer 7.6.0 沙盒裡無縫接力跑完閉環
- **橫掃 5.2 萬候選語言**：以多代理集群將全球現存有公開文件的程式語言幾乎榨乾，連全網只剩一份老舊網頁的冷門古董語言都靠位元組級報錯回饋跑通
- **附完整 Docker 與 3D 互動頁**：倉庫直接附上含 1,277 套 Wasm 執行期與直譯器的 Dockerfile 及 WebGL2 3D 視覺化瀏覽器，本機或線上都能直接檢視 9,502 種語言接力過程

> 💡 **上手避坑贴士：** 實測與看過倉庫說明需留意：本機啟動互動網頁時不能直接開靜態 HTML，必須用內建的 `python3 web/tools/serve.py 8764` 才能自動補上 COOP/COEP 標頭以啟用 SharedArrayBuffer；若要自行重編 30 秒預告片則僅支援 macOS（依賴 Swift AVFoundation），且目前倉庫尚未明確掛上開源授權條款，僅適合學習研究與極客把玩。

🔗 **原项目仓库**：<https://github.com/ghuntley/blood-ouroboros>

### [書童 Pagekin v1.6.0](https://github.com/EthanYoQ/Pagekin) — 本機優先、作者主導的開源 AI 長篇小說寫作工作台，內建按章人物狀態時間線、伏筆到期提醒與逐段差異改稿

`💻 平台：Windows / macOS / Linux ｜ ⭐ 星標：3.9k ｜ 📜 協議：GPL-3.0`

用一般聊天機器人寫長篇小說，寫過十幾章就開始忘設定、亂改前文。這款狂飆 3,900+ 星的跨平台開源桌面軟體主打「作者主導、狀態追蹤」，稿件全存在本機硬碟：

- **人物狀態時間線＋伏筆到期提醒**：按章節追蹤角色狀態、持有道具與關係變化，每章按需組裝上下文且伏筆到期主動提醒，不再靠一條超長對話硬撐
- **逐段差異對比，絕不亂蓋原稿**：依「設定 → 架構 → 藍圖 → 正文」推進，AI 起草與潤稿均採逐段比對，由作者拍板留哪一版
- **本機 SQLite 儲存＋自選模型**：支援接入 DeepSeek、OpenAI、Gemini、Anthropic，或透過 Ollama 全離線本地執行，Windows 亦支援 winget 一鍵安裝

> 💡 **上手避坑贴士：** 翻了倉庫 v1.6.0 最新 Issues 報錯區：① 新版對思考模型的「回答前思考上限」偏嚴，續寫或複查長章節若接推理模型易觸發 REASONING_LIMIT 中斷（建議先切回標準對話模型）；② 匯入舊稿時暫不辨識「序章／第 0 章」會誤報重複第 1 章，匯入前先把序章改編號即可避開。

🔗 **原项目仓库**：<https://github.com/EthanYoQ/Pagekin>

### [Bento v1.4.0](https://github.com/nyblnet/bento) — 檔案本身就是軟體，把整套簡報編輯器與變形動畫塞進單一 830KB 離線 HTML 檔

`💻 平台：`全平台任意瀏覽器離線直開（~830KB 單檔）` ｜ ⭐ 星標：`5.8k+` ｜ 📜 協議：`MIT``

傳 PPT 簡報最煩對方電腦沒裝軟體導致字型排版全跑掉，或者甩個雲端連結還要逼人註冊登入。這款衝破 5,800 星的 MIT 開源專案換了個極妙的思路——把整套編輯器、跨頁平滑變形動畫引擎與放映器全塞進單一 830KB 的 HTML 檔案裡：

- **斷網雙擊即開、原地寫回自身：**把單一 .bento.html 傳給任何人，對方免裝任何軟體、用瀏覽器點開就能全螢幕放映或直接改稿，按儲存直接把修改寫回同一個檔案
- **原生支援繁體中文 + 電影級動畫：**自動偵測系統切換繁中介面，內建跨頁元素平滑變形（Morph）、LaTeX 數學公式、程式碼高亮、互動圖表與雙螢幕演講者備忘錄視圖
- **AI 代理秒級直改原檔：**所有投影片排版皆以明文 JSON 結構躺在檔案頂部，直接把檔案丟給 Claude Code 或 Cursor 就能批次改字排版，不用拆複雜的二進位壓縮包

> 💡 **上手避坑贴士：** 實測瀏覽器相容性提醒：① 想要按 Ctrl+S 直接「原地覆蓋儲存回原檔案」，請用 Chrome 或 Edge 開啟（支援 File System Access API）；若用 Safari 或 Firefox 編輯，按儲存時會改以「另存新檔」方式存進下載資料夾；② 若插入高畫質大圖，圖片會以 Base64 內嵌進單一 HTML 裡，建議先壓縮成 WebP 以免單檔體積暴增。

🔗 **原项目仓库**：<https://github.com/nyblnet/bento>

### [HomeLab OS](https://github.com/imetn/homelab-os) — 單一 Go 程式給 OpenWrt 軟路由換上現代總控台，附時光機回放與防斷網自動回滾

`💻 平台：`OpenWrt (x86-64 / Linux 軟路由)` ｜ ⭐ 星標：`1,036`（Go 熱榜飆升） ｜ 📜 協議：`MIT-NC（個人免費）``

折騰 OpenWrt 軟路由的人都懂，原生 LuCI 後台像二十年前的老表格，不小心改錯一行網口設定還會直接把全家斷網鎖在外面。這款剛衝上 Go 趨勢榜破千星的開源專案，只用單一執行檔就給家用閘道器換上了媲美 UniFi 的現代中英雙語總控台：

- **全屋網路與時光機同屏看穿：**即時鋪開多網口功耗溫度、全屋 Wi-Fi 戶型訊號圖與拓撲，還能拖動「時光機」回放幾小時前是哪台設備突然吃滿頻寬，並內建 Docker、Samba 與硬碟健康管理
- **細緻到單台設備的分流與排期：**深度整合 Mihomo 代理核心與 nftables，按設備與國家統計流量，一鍵給平板設每日配額、限速或每週斷網排期
- **防鎖死自動回滾 + 救援埠：**修改網路設定前自動備份，逾時未確認由獨立守護行程秒級回滾舊設定，並常駐 :4443 獨立救援頁面與預設關閉的受控 MCP 介面

> 💡 **上手避坑贴士：** 翻了下倉庫 Issues 報錯區與作者安裝提醒：① 原版預設是針對 x86-64 多網口 OpenWrt 主路由（PPPoE 撥號）編寫，目前尚不會自動盲猜 DHCP / 靜態 IP 旁路由的 WAN 口名——換硬體部署前請先將倉庫內建的 AI_ADAPTATION.md 丟給 Claude Code 或 Codex 自動對齊你機器的真實網口映射；② 採用個人與家庭免費的 MIT-NC 非商業協議（勿打包商用售賣）。

🔗 **原项目仓库**：<https://github.com/imetn/homelab-os>

### [Everything (HeyPuter)](https://github.com/HeyPuter/everything) — 單一倉庫從零重寫 Photoshop / Premiere / Excel / CAD 等 52 款收費軟體的 MIT 免費平替全家桶

`💻 平台：`Web 免安裝直開 / Win / macOS / Linux 自託管` ｜ ⭐ 星標：`14.6k+`（單日 +1.4k） ｜ 📜 協議：`MIT``

偶爾改張設計圖、剪支短片、看份工程圖或排個試算表，最煩每樣商業軟體都要裝十幾個 G 還按月扣訂閱費。這個單日暴漲 1,400 多星、衝破 1.46 萬星的開源專案，直接把市面上最常用的 52 款收費辦公與創意軟體從零重寫塞進了同一個倉庫：

- **創意與工程全包辦：**內建對標 Photoshop 的圖層修圖台、對標 Premiere 的多軌影片剪輯器、多軌混音工作站、3D 建模與對標 AutoCAD 的工程製圖工具
- **辦公協作一站配齊：**涵蓋相容 Excel 公式的試算表、文件與簡報排版、無限白板、PDF 編輯器、郵件日曆以及對標 Slack 的團隊通訊面板
- **免安裝即開即用 + MIT 永久免費：**每款工具在倉庫表格裡都附帶免註冊網頁直開入口（Try it），也可拉回本機或內網獨立部署，零遙測零內購

> 💡 **上手避坑贴士：** 翻了下倉庫 Issues 報錯區與啟動要求：① 若只想在自己電腦跑其中 1 款工具（不必整包全拉），記得本機 Node.js 必須升級到 22.12 以上（舊版 Node 18/20 跑 npm run dev 會報語法與依賴錯誤），並用 git sparse-checkout 只拉 src/[對應軟體名] 資料夾即可秒開；② 目前預設介面以英文為主（多國語系介面 Issue 正在推進中），但完整支援繁簡中文字型輸入與檔案匯出。

🔗 **原项目仓库**：<https://github.com/HeyPuter/everything>

### [SolidCraft v0.75.0](https://github.com/tangency-labs/solidcraft) — 免装十几个 G 商业工业软件，纯 Rust 免费商用参数化 3D CAD 建模神器

`💻 平台：`Win / macOS / Linux / Web` ｜ ⭐ 星标：`23.1k` ｜ 📜 协议：`MIT / Apache-2.0``

玩 3D 打印或做硬件画零件，商业 CAD 软件动辄一年大几千订阅费，个人用还得提防法务发函。这款在 GitHub 突破 2.3 万星的纯 Rust 参数化三维建模软件采用 MIT/Apache 双宽松协议，完全免费可商用：

- **全平台秒开 + 网页免安装直跑：**原生支持 Windows、macOS 与 Linux，甚至打开浏览器就能直接拖拽草图建模，改一个尺寸参数整条特征历史自动重算
- **工业级零件与装配全齐：**完整涵盖约束草图、拉伸旋转倒角、钣金展开、多零件干涉检查、2D 工程图纸导出 PDF 以及 STEP / STL 互导
- **内置 MCP 智能体联动：**支持让 Claude Code 或本地大模型通过 MCP 接口直接读写参数、批量生成结构件

> 💡 **上手避坑贴士：** 网页免安装版走 WebGPU 渲染，建议用新版 Chrome 或 Edge 打开（Safari 部分旧版本 WebGPU 会降级卡顿）；导入超大型多零件 STEP 装配体时建议直接下载桌面原生客户端，内存占用比网页版低一半以上。

🔗 **原项目仓库**：<https://github.com/tangency-labs/solidcraft>

### [BatteryHub v3.1](https://github.com/ferloom/Wireless-Device-Battery-Monitor) — 免装几个 G 官方驱动全家桶，纯 Rust 无线鼠标/耳机/手柄任务栏电量与 DPI 管家

`💻 平台：Windows ｜ ⭐ 星标：2.5k+ ｜ 📜 协议：开源免费`

桌上同时用无线鼠标、蓝牙耳机、机械键盘和手柄的人，往往为了看一眼剩余电量被迫装三四套臃肿的官方驱动。这款在 GitHub 已超 2,500 星的纯 Rust 工具彻底解决了这个痛点：

- **任务栏独立钉选：**把鼠标、键盘、手柄以及真无线耳机的「左耳 / 右耳 / 充电盒」电量分别钉在 Windows 底栏，悬停即看 12 小时掉电曲线与续航预测
- **免驱动直调硬件：**不用装官方控制中心，直接在小卡片里调主流鼠标的 DPI、回报率与休眠时长，还能一键切索尼耳机主动降噪 / 环境音模式
- **极轻量零遥测：**免管理员权限安装，原生支持简体中文，3.1 版刚新增 400+ 款接收器与双模设备适配

> 💡 **上手避坑贴士：** 若插着罗技等 2.4G 接收器却读不到电量，把后台残留的官方驱动（如 G Hub）彻底退出释放 HID 句柄即可秒识别；少数未收录的小众国产接收器去 Issues 贴一下 VID/PID，作者适配很快。

🔗 **原项目仓库**：<https://github.com/ferloom/Wireless-Device-Battery-Monitor>


---

## 🤖 AI 编程与本地智能体

### [OpenMotion v0.2.1](https://github.com/nexu-io/openmotion) — 2.1 萬星 Apache-2.0 開源動態影片剪輯與 AI 二創工作台（Claude Motion／剪映平替），串接 20+ 程式代理與多軌時間軸

`💻 平台：Windows / macOS / Linux（Node 22.18+）/ Web ｜ ⭐ 星標：21.8k ｜ 📜 協議：Apache-2.0`

想做高質感動態字卡短片或拆解參考影片二創，商業剪輯軟體訂閱貴、手拉關鍵影格又超費時間。這款狂飆 21,800+ 星的 Apache-2.0 開源動態剪輯工作台直接接軌主流 AI 代理，幾分鐘就能輸出成片 MP4：

- **參考片二創＋完整多軌時間軸**：支援拆解參考影片結構並套用品牌視覺快速翻拍，內建多軌時間軸、合成片段切換、音訊波形與一鍵匯出 MP4
- **原生串接 20+ 本機 AI 代理**：支援 Claude Code、Codex、Cursor、Gemini CLI、OpenCode 等代理與 MCP，可整合 Flux、Seedance、Suno 與 Kokoro 等多模態模型
- **本機自架與免裝網頁版並存**：採 Apache-2.0 開源可商用，支援本機部署與桌面端，也能直接開官方網頁版免裝體驗

> 💡 **上手避坑贴士：** 核對官方環境與避坑要點：① 本機自架明確要求 Node.js 22.18+ 與 FFmpeg（務必確認 FFmpeg 已寫入系統 PATH 否則匯出會失敗）；② AI 生成畫面與配音需另接模型 API Key，不想先折騰本機環境的人建議直接從官方網頁版試玩時間軸與範本庫。

🔗 **原项目仓库**：<https://github.com/nexu-io/openmotion>

### [Kanti Tiny TTS v1.0.1](https://github.com/kantiai/kanti-tts) — 連引擎帶模型僅 254 KB 的純 C99 零記憶體配置 24 kHz 離線英文語音合成引擎，可在 ESP32-S3 單晶片即時發聲

`💻 平台：C99 / ESP32 / Python / Node / Web ｜ ⭐ 星標：390 ｜ 📜 協議：Apache-2.0`

現在開源語音合成（TTS）動輒數百 MB 到好幾個 GB，嵌入式硬體或離線網頁根本塞不下。這款衝近 400 星的 Apache-2.0 硬核引擎把整套 24 kHz 英文語音合成壓進了 254 KB：

- **純 C99、零動態記憶體配置**：連引擎帶權重總共僅 254 KB，零第三方依賴，輸出 24 kHz 清晰音訊並通過 50 句位元級一致性校驗
- **ESP32-S3 單晶片快過即時跑通**：社群實測在 M5Stack CoreS3 SE 開發板上，合成 1 秒語音只需 0.988 秒，極適合桌面機器人與 IoT 離線語音播報
- **全平台 SDK＋瀏覽器免裝試聽**：除原生 C 介面外，支援 `pip install kanti-tts`、`npm install kanti-tts`、瀏覽器端側直跑及開源 Android 離線朗讀 App

> 💡 **上手避坑贴士：** 翻了倉庫 Issues 報錯區：① 目前僅內建單一英文女聲音色，尚不支援中文／其他語種、男聲或語氣標籤，官方亦暫未釋出多語訓練腳本；② 原碼編譯預設針對 macOS／Linux（Make），Windows 使用者建議直接裝 pip／npm 套件或點下方網頁試聽。

🔗 **原项目仓库**：<https://github.com/kantiai/kanti-tts>

### [Qwen4-35B-A3B Dynamic v3.5 (Unsloth)](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) — Unsloth 新版 Dynamic v3.5 極致 GGUF 量化權重，支援 Engram SSD 卸載（18GB 記憶體可跑）與內建 MTP 投機解碼加速

`💻 平台：Windows / macOS / Linux（llama.cpp / Unsloth） ｜ ⭐ 收藏：5.2k ｜ 📜 協議：Apache-2.0`

想在家用電腦跑 Qwen4-35B-A3B（僅啟用 3B 參數的多模態 MoE 鋼炮），一般低位元量化一進長上下文寫程式就容易降智。Unsloth 剛剛更新 Dynamic v3.5 GGUF，累計飆破 5,200 讚與 4,890 萬下載：

- **準度飆升＋思考字數省 10～20%**：在 Terminal Bench 4.1（1M 上下文）、DeepSWE、LiveCodeBench 與 Aider 五大基準全面領先同體積量化，平均恢復率衝上 96%～97.5%
- **Engram SSD 卸載，18GB 記憶體起飛**：搭配 Unsloth Desktop 自動將 Engram 卸載至固態硬碟，3-bit GGUF 僅需 18GB 記憶體即可本機流暢運行
- **內建 MTP 投機解碼加速**：每個量化版本均內建 MTP，單張 RTX 5090 實測可飆破 400+ tok/s，採 Apache-2.0 寬鬆可商用協議

> 💡 **上手避坑贴士：** 核對官方更新說明與實跑避坑：① 12 月 28 日剛推送 Dynamic v3.5 更新，若先前下載過舊版 GGUF 務必重新下載才能拿到精度與省 Token 紅利；② 甜品檔位優先選 UD-IQ3_S 或 UD-Q3_K_XL（約 18～19GB 性價比最高），啟用 Engram SSD 卸載務必放在高速 NVMe 固態硬碟上以免拖慢首字延遲。

🔗 **原项目仓库**：<https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF>

### [Joi C1-Avatar (騰訊開源)](https://github.com/Tencent/Joi-C1-Avatar) — 騰訊開源的單卡消費級顯卡 29 FPS 即時串流數位人模型（RTX 4090 / 50 系列 ≥16GB），支援長時段不崩臉嘴型同步與多畫風驅動

`💻 平台：NVIDIA RTX 4090 / 50 系列（≥16GB） ｜ ⭐ 星標：剛開源新銳 ｜ 📜 協議：Apache-2.0 / 社群授權`

以前在本機跑即時嘴型同步數位人，不是得租 H100 機房卡，就是聊不到一分鐘五官跟光影就漂移變形。騰訊剛剛釋出完整推論碼與 Turbo 權重，單張家用顯卡就能流暢跑起即時串流數位人：

- **單張消費級顯卡 29 FPS 即時串流**：基於 MiniMax-H3 骨幹與輕量 TAEH3 解碼器，單張 RTX 4090（24GB）或 RTX 50 系列（≥16GB）即可跑出 29 FPS 即時串流
- **長時段不崩臉不漂移**：透過因果 KV-Cache 錨定與定期乾淨 KV 刷新，連續對話數分鐘也能鎖死人物五官、眼神、衣著與光影一致
- **單圖驅動說話、唱歌與多畫風**：真人寫實、3D 動漫角色與風格化寵物通吃，支援即時語音與動作提示詞切換，另附 RTX 5090 720p 超分權重

> 💡 **上手避坑贴士：** 核對官方部署與授權規格：① 顯卡門檻明確限定 RTX 4090（24GB）或 RTX 50 系列 ≥16GB（50 系 16GB 會自動轉 NVFP4 運行），12GB 以下舊卡暫無法直跑；② 程式碼與 720p 超分採 Apache-2.0，但主體權重採 MiniMax-H3 社群授權，商用前務必細看倉庫 LICENSE。

🔗 **原项目仓库**：<https://github.com/Tencent/Joi-C1-Avatar>

### [Open Artifacts v0.41](https://github.com/openartifactsai/open-artifacts) — 讓 Claude Code／Cursor／Codex 產出的簡報、白板、試算表與 UI 設計全以本機檔案打開視覺化編輯、匯出並一鍵回傳批註給代理

`💻 平台：Windows / macOS / Linux（配主流程式代理） ｜ ⭐ 星標：2.3k ｜ 📜 協議：Apache-2.0`

讓程式代理（Claude Code、Codex、Cursor）做簡報或儀表板，以前想調個版面只能來回寫提示詞。由原 baoyu-design 重構的 Open Artifacts 衝破 2,300 星，讓所有 AI 代理成品都能在本機直接視覺化編輯與批註：

- **九大類互動成品全支援**：涵蓋投影片、UI 設計、設計系統、白板、試算表、數據儀表板、文件與短動畫，全以純檔案夾存在本機，免帳號零廠商綁定
- **所見即所得編輯＋「Send to agent」**：本機瀏覽器開啟就能改標題、拖便利貼、留批註，一鍵把修改意見精準回傳給原代理對話接著改
- **多格式匯出＋串接 MCP**：支援直接匯出 PDF／PPTX／PNG／HTML，並可授權調用本機模型 API 或既有的 MCP 工具，採 Apache-2.0 開源

> 💡 **上手避坑贴士：** 翻了倉庫 Issues 報錯區：① 匯入外部 .pptx 時文字方塊垂直對齊偶爾會跑偏，匯入後建議順手校對版面；② 若本機背景服務短暫重啟，設計系統編輯頁可能停住自動儲存（重整分頁即可恢復）；③ 如不需匿名統計，可執行 open-artifacts statistics off 關閉。

🔗 **原项目仓库**：<https://github.com/openartifactsai/open-artifacts>

### [MiniCPM-o 5.5](https://github.com/OpenBMB/MiniCPM-o) — 面壁開源的 35B-A3B MoE 原生全雙工多模態代理模型，邊看視訊邊對話同時執行工具，支援即時插話與 Apache-2.0 商用

`💻 平台：Linux / NVIDIA GPU / 線上試玩 ｜ ⭐ 星標：27.5k ｜ 📜 協議：Apache-2.0`

以前跟 AI 語音或視訊對話，模型要嘛只能你講完它才回，要嘛一調用外部工具就卡住沉默。面壁智慧剛開源的 MiniCPM-o 5.5（35B-A3B MoE 架構）把即時看、聽、說、思考與執行工具全塞進同一條時間軸：

- **邊看邊講還能同時跑工具**：採用時分複用（TDM）原生全雙工架構，執行搜尋或呼叫工具時仍能持續看畫面跟對話，使用者隨時插話也能即時轉向
- **百億級以下全雙工 SOTA**：僅啟用 3B 參數就在 Omni-StreamingEval（76.6）、FDB v1.5（86.4）與 FDB v3（60.0）橫掃同級，多項指標超車 GPT-Live-1 與 Gemini 4 Live
- **支援 DuFlex 輕量客製互動策略**：無需外掛複雜狀態機，靠提示詞與工具定義就能控制何時主動開口、何時靜默監控，採寬鬆 Apache-2.0 可商用協議

> 💡 **上手避坑贴士：** 翻了倉庫 Issues 報錯區：35B-A3B MoE 雖僅啟用 3B 參數，但完整權重載入仍吃顯存，且社群回饋 AWQ 量化搭部分舊版 vLLM 容易報錯（建議升級最新 vLLM／Transformers 並核對官方推論腳本）；另全雙工音訊微調文件尚較精簡，想先測即時打斷效果建議直接點下方線上 Playground 試玩。

🔗 **原项目仓库**：<https://github.com/OpenBMB/MiniCPM-o>

### [raea v2.0.0-rc1](https://github.com/shinyobjectz/raea) — 讓 AI 用 React／TypeScript 寫出影片、動態圖形、3D 與遊戲並直接在本機 GPU 渲染與標註回修的跨平台開源引擎

`💻 平台：macOS / Windows / Linux ｜ ⭐ 星標：7.1k ｜ 📜 協議：FSL-1.1-ALv2（個人免費）`

讓 AI 做動態影片或 3D 小遊戲，以前總得在程式碼跟預覽工具間來回切換。這款狂飆 7,100+ 星的跨平台工作台把對話、React／TypeScript 生成與本機 GPU 算圖合而為一：

- **用 AI 最拿手的程式語法出片**：把影片、動態圖形、3D 場景與小遊戲全部寫成 React／TypeScript 並由本機 GPU 直接渲染，支援接 Claude、ChatGPT、Kimi 或本地模型
- **時間軸拖拉＋畫格標註回修**：算好的畫面直接進入時間軸，在畫格上點選標註要改哪裡，一鍵回傳給 AI 精準迭代出下一版
- **內建 /goal 自主迴圈＋全平台桌面包**：支援讓代理自動反覆檢視修正成品，提供 macOS（Apple Silicon）、Windows 與 Linux 原生桌面客戶端

> 💡 **上手避坑贴士：** 翻了倉庫 Issues 與官方說明：專案目前處於高頻實驗階段，Windows 與 Linux 版邊緣狀況較多（macOS 支援自動更新相對最穩）；另近期 CLI 執行 raea render 偶發找不到 react 套件報錯（確保專案依賴完整即可），且授權為 FSL-1.1-ALv2（個人與企業內部免費，不可直接打包成競品雲端 SaaS 售賣）。

🔗 **原项目仓库**：<https://github.com/shinyobjectz/raea>

### [easy-stock v2.0.3](https://github.com/jundizhou/easy-stock) — 專為港股、A 股與 ETF 打造的本機桌面 AI 投研工具，內建財報估值排雷、持倉四維體檢與多平台復盤共識歸檔

`💻 平台：macOS / Windows ｜ ⭐ 星標：2.2k ｜ 📜 協議：非商用開源（個人免費）`

看盤做功課最怕資料散落各家行情軟體與財報公告，直接貼給大模型又常胡謅數字。這款衝破 2,200 星的本機桌面工具先把客觀指標算清楚，再交給 AI 交叉核驗，每條結論都能點回原文與財報出處：

- **個股估值排雷＋四檔深度研究**：自動抓取多期財報與 F10 毛利率，依公司類型切換估值框架並標出存貨與現金流背離風險（「量化速覽」免調大模型）
- **持倉四維體檢與調倉模擬**：支援港股／A 股／ETF 混合配置，依持倉邏輯、集中度與風控打分並對比調倉前後差異，純研究參考絕不自動下單
- **多平台復盤歸檔＋定時推送**：自動彙整追蹤觀點提煉「每日共識與分歧」，可按交易日定時巡檢並把完整簡報推送至飛書或釘釘

> 💡 **上手避坑贴士：** 翻了倉庫 Issues 報錯區：盤中自動巡查預設 6 分鐘逾時，若接本地慢速推理模型容易在輸出中途超時失敗（建議改搭高吞吐 API 模型）；目前僅提供 macOS／Windows 桌面安裝包、暫無官方 Docker 版，且採非商用授權，僅供個人研究自用。

🔗 **原项目仓库**：<https://github.com/jundizhou/easy-stock>

### [TinyASR (Telegram 官方開源)](https://github.com/dkaraush/tinyasr) — Telegram 官方開源的純 Rust 端側 INT4 語音辨識引擎，僅 34MB 支援 75 語種離線 120 倍即時轉錄並可在瀏覽器 WebAssembly 免裝直跑

`💻 平台：Android / iOS / 桌機 / WebAssembly ｜ ⭐ 星標：4.0k ｜ 📜 協議：GPL-3.0`

以前做離線語音轉文字，光是載入 Whisper Large v3 就得拖 3GB 模型還吃滿顯卡。Telegram 官方把自家純 Rust 端側語音引擎與 INT4 量化模型全套開源，迅速衝破 4,000 星：

- **34MB 體積越級打贏 3GB Whisper**：每組語言包僅 30～38 MiB（記憶體約 46 MB），支援中文與粵語等 75 語種，官方實測錯誤率直接勝過 Whisper Large v3 與 Turbo
- **全平台極速離線＋瀏覽器免裝直跑**：Apple Silicon 實測 120× 即時速度、手機 39×、Chrome WebAssembly 也能跑出 60×，純 Rust 零依賴
- **自帶標點、詞級時間軸與自動分段**：內建 Silero VAD 靜音過濾、78 語種偵測（4MB）與 700KB 自動分段模型，串流邊說邊出字並支援二次校正

> 💡 **上手避坑贴士：** 翻了倉庫 Issues 報錯區：目前即時串流在句子定稿後偶爾會漏掉下一句開頭第一個字，且部分小語種在尾段靜音結束時偶發多出客套話幻覺，建議搭配內建 Silero VAD 截斷靜音並啟用二階段全文校正；另專案採 GPL-3.0 授權，閉源商業軟體整合前需留意條款。

🔗 **原项目仓库**：<https://github.com/dkaraush/tinyasr>

### [OpenUltron v1.0.9](https://github.com/codeWithNitish01/OpenUltron) — 免費開源語音控機助手，動嘴替你點 Windows 滑鼠與滑 Android 手機螢幕

`💻 平台：`Windows 10/11 + Android APK` ｜ ⭐ 星標：`5.7k+` ｜ 📜 協議：`Apache-2.0``

眼饞 OpenAI 動嘴就能替你操作電腦的 Skydive，卻捨不得開高價 Pro 訂閱？這款在 GitHub 衝破 5,700 星的 Apache-2.0 開源專案直接把這套語音領航體驗免費搬上 Windows 電腦與 Android 手機，零月費免註冊：

- **領航模式（Pilot）跨端自動點擊：**喊一聲切換領航模式，AI 游標就會替你在 Windows 桌面點按鈕、算數字或切視窗；Android 端也剛放出 v1.0.9 測試 APK，支援自動滑動與點擊操作
- **不錄整塊螢幕的隱私設計：**平時只讀取介面按鈕的純文字元件名稱，遇到無名圖示才單截該視窗，大幅減少桌面畫面外傳
- **敏感動作前主動停下確認：**執行發送留言、送出表單等關鍵動作前，會自動停下口頭問你「Yes 或 No」才放行，防誤觸更安心

> 💡 **上手避坑贴士：** 翻了下倉庫 Issues 報錯區：① 剛裝好 Android 端 APK（v1.0.9-test）若跳出「None of my AIs are answering right now」，多半是電腦端主服務未開或 Windows 防火牆擋住了區網配對埠，先確認手機與電腦連同一組 Wi-Fi 並放行連接埠即可正常對話；② Windows 端目前尚無一鍵 .exe 安裝檔，初次使用需依文件跑環境初始化腳本。

🔗 **原项目仓库**：<https://github.com/codeWithNitish01/OpenUltron>

### [Agent WeChat v4.18.0](https://github.com/thisnick/agent-wechat) — 純 Rust 底層重寫的輕量開源微信桌面端與智能體介面（附主力號防封重要排雷）

`💻 平台：`macOS / Windows / Linux (Rust)` ｜ ⭐ 星標：`2.8k+`（單日暴漲千星） ｜ 📜 協議：`MIT``

單日暴漲上千星衝上熱榜前列的開源桌面客戶端：徹底甩開臃腫的官方安裝包，也不用容易失效的模擬點擊或記憶體注入，直接以純 Rust 實作底層通訊協定並打通本地 AI 代理：

- **桌面端 + CLI + 本地 API 一套配齊：**同時提供乾淨極簡的原生桌面視窗、命令列工具、本機服務介面與 OpenClaw 智能體外掛
- **全場景訊息流直通代理：**從日常群聊、朋友圈、影片號、超長語音播放到公眾號文章一鍵轉純文字全部打通，方便本地大模型做摘要與檢索
- **純本機執行零第三方中轉：**MIT 協議開源，通訊與金鑰皆由本機 Rust 核心直連處理

> 💡 **上手避坑贴士：** ⚠️ 必看高危風控排雷：翻了下倉庫 Issues 報錯區，昨晚剛爆發一波集中限制電腦端掃碼登入的回報（舊版 4.15/4.16 因多處硬編碼協定指紋與忽略反作弊探針被官方偵測，連測試 AI 自動接聽語音通話也會觸發限制）！**絕對禁止拿個人主力大號裸登！**想研究純 Rust 通訊架構或測試作者剛緊急發佈的 v4.18.0，務必只用完全閒置的測試小號跑，且暫勿開啟自動語音接聽功能。

🔗 **原项目仓库**：<https://github.com/thisnick/agent-wechat>

### [LocalMaxxer v0.3.0](https://github.com/LocalMaxxer/LocalMaxxer) — 纯 Rust + Vulkan 固态流式直读，8GB 显卡 + 16GB 内存跑通七千亿满血大模型

`💻 平台：`Windows / Linux (Vulkan)` ｜ ⭐ 星标：`381`（新锐飙升） ｜ 📜 协议：`MIT``

刚放出 0.3 新版的黑科技本地推理引擎：底层全用纯 Rust + Vulkan 重写，彻底甩掉庞大的英伟达专属 CUDA 驱动依赖，连千元级二手老 A 卡或普通 8GB 甜点卡都能直接上阵跑超大参数模型：

- **固态流式突破显存墙：**将 DeepSeek V4.1 Flash 的投机采样草稿模型从 8GB 狠砍到 2GB 常驻显存，其余权重边生成边从高速固态硬盘实时流式读取，日常写代码稳定 15~20 字/秒
- **跨显卡零驱动折腾：**走通用 Vulkan 计算管线，N 卡、AMD 显卡与高配核显开箱通吃，自带本地桌面对话界面与 OpenAI 兼容接口
- **极早期高潜力新秀：**MIT 协议完全开源免费，刚冒头 380+ 星正是抢先尝鲜期

> 💡 **上手避坑贴士：** 翻了下仓库 Issues 报错区：① 模型文件**必须放在 PCIe 4.0/5.0 NVMe 固态硬盘**上（SATA 老固态或机械盘读取带宽不够会卡成幻灯片，且注意预留足够磁盘寿命）；② Linux + AMD 显卡用户跑满 100% GTT 显存若遇闪退，启动时手动加上显存池上限参数即可稳定跑在 20+ tok/s（macOS 版暂未提供）。

🔗 **原项目仓库**：<https://github.com/LocalMaxxer/LocalMaxxer>

### [Agent Reach v1.6.3](https://github.com/Panniantong/Agent-Reach) — 给本地编程智能体补齐小红书、B站、小宇宙与雪球等 14 大平台直读通道

`💻 平台：`Windows / macOS / Linux` ｜ ⭐ 星标：`126k+` ｜ 📜 协议：`MIT``

平时拿 Claude Code 或 Cursor 上网查资料，一遇到小红书评论、B站视频和小宇宙播客就彻底抓瞎。这款单日暴涨近两千星重回日榜第一的 MIT 开源连接器，直接给本机智能体打通了国内外主流内容平台：

- **大白话直读音视频与社区：**装入智能体后免记命令，直接拉取 B站与 YouTube 完整字幕、转写小宇宙播客长音频、深读小红书笔记正文与高赞避坑评论
- **覆盖求职财经与技术社区：**同时打通 V2EX 节点讨论、Reddit、GitHub Issues、雪球实时热帖与 BOSS 直聘岗位详情结构化提取
- **纯本机只读零封号隐患：**严格限制为只读检索、绝不代发帖评论，登录态 Cookie 仅存本机硬盘不上传任何第三方云端

> 💡 **上手避坑贴士：** 翻了下仓库 Issues 报错区：① 不要在无图形界面的纯命令行 Linux 云主机上跑首次扫码登录（弹窗拉不起来，先在本地电脑登录好再拷配置）；② 若本机装了最新 Playwright 1.65 导致内置 CloakBrowser 报错，面板里直接回退调用系统本机 Chrome 即可丝滑跑通。

🔗 **原项目仓库**：<https://github.com/Panniantong/Agent-Reach>

### [Cindy v0.1.211](https://github.com/makecindy/cindy) — 出门掏手机或发微信随时接管家里电脑接着干活的开源桌面智能体

`💻 平台：`macOS / Windows + iOS / Android` ｜ ⭐ 星标：`11.6k` ｜ 📜 协议：`Apache-2.0``

电脑上跑了一半的代码或文档任务，出门在外最怕卡在某个确认弹窗上干等。心动网络开源的这款桌面智能体已在 GitHub 攒下 1.16 万星，不用租云服务器就能把你自己的电脑变成全天候远程工作台：

- **手机自带远程桌面随时接管：**装好 iOS 或安卓端就能在外接着跟家里主机对话、翻项目文件，遇到卡壳直接点开内置远程桌面操控整块电脑屏幕，也支持微信/飞书/钉钉发消息派活
- **活干一半无缝换引擎接力：**直接复用你本机已订的 Claude Code、Codex 或 Pi，一个引擎额度耗尽可带完整上下文秒切另一个接着做
- **宽松开源免折腾公网：**Apache-2.0 协议完全免费，无需自己搭内网穿透服务器即可手机配对直连

> 💡 **上手避坑贴士：** 首次把电脑设为全天候待命工作台时，记得在系统电源设置里关掉「合盖/闲置自动休眠」（否则主机睡着后手机端会断连）；目前版本处于高频迭代期（v0.1.211-beta），桌面端与手机 App 务必保持同版本更新以免握手协议不匹配。

🔗 **原项目仓库**：<https://github.com/makecindy/cindy>

### [Easy MCP](https://github.com/mrkaylabs/easy-mcp) — 编程工具额度跑空免干等，走官方接口把网页端闲置额度接回本地改代码

`💻 平台：Win / macOS / Linux (Node 18+) ｜ ⭐ 星标：118 ｜ 📜 协议：MIT`

像谷歌 AI Pro 或 Claude / ChatGPT 订阅，网页对话框里其实有一份跟命令行分开独立计算的额度。这款 MIT 开源小工具只需一行命令，就能让网页版 AI 直接读写并修改你电脑里的代码库：

- **零封号风险走官方通道：**直接对接 Gemini、Claude 与 ChatGPT 网页自带的官方自定义 MCP 连接器，不偷抓 Cookie、不套逆向中转，100% 符合服务条款
- **默认锁死单目录围栏：**本机有 Node.js 18+ 即可一键拉起深色控制面板，默认只准读写指定项目文件夹且关闭终端执行权限，跑测试时再手动放行
- **免配公网开箱即用：**自带免注册临时穿透，复制生成的专属链接填进网页端就能接着干活

> 💡 **上手避坑贴士：** 默认的 Cloudflare 免费临时隧道偶尔会被部分大模型云端爬虫盾拦截，且每次重启地址会变；强烈建议在面板里一键切到免费版 Tailscale Funnel 模式，生成的固定链接贴进网页端一次，以后开机永远免重配。

🔗 **原项目仓库**：<https://github.com/mrkaylabs/easy-mcp>


---

## 🌐 浏览器与防关联多开

### [Ladybird Browser 2026.53.0](https://github.com/LadybirdBrowser/ladybird) — 零 Chromium 程式碼、由非營利組織從零打造的獨立開源瀏覽器（73.1k★），正式釋出原生 Direct3D Windows x64 Alpha 版

`💻 平台：Windows (x64) / macOS / Linux ｜ ⭐ 星標：73.1k ｜ 📜 協議：BSD-2-Clause`

市面上幾乎所有新瀏覽器都只是換皮 Chromium，唯獨非營利組織從零手寫引擎的 Ladybird 不借一行 Blink／WebKit／Gecko 程式碼。剛釋出的 2026.53.0 版終於推出原生 Windows Alpha：

- **真正從零打造的獨立內核**：採 BSD-2-Clause 開源協議、無商業廣告綁定亦不依賴 Google 生態，現已全面覆蓋 Windows／macOS／Linux
- **原生 Direct3D 渲染＋GPU 硬體解碼**：Windows 版直接以 Direct3D 繪製網頁、GPU 解碼影片並套用內容沙盒，整合系統拼字檢查、媒體控制與自動更新
- **內建破版回報與透明崩潰報告**：遇到排版異常可於瀏覽器內直接回報，閃退後可先查閱報告內容再自行決定是否回傳協助除錯

> 💡 **上手避坑贴士：** 核對官方公告與倉庫 Issues：① Windows 版目前僅支援 x64（暫無 ARM64），且為三平台中最新推出的 Alpha 版，部分複雜網站仍可能破版或觸發 EGL 閃退；② 作者明確提醒 Alpha 階段「不提供安全性保證」，僅建議嘗鮮測試，切勿登入網銀或核心帳號。

🔗 **原项目仓库**：<https://github.com/LadybirdBrowser/ladybird>

### [Blood Browser v0.1.10](https://github.com/context-dot-dev/blood-browser) — 拋棄臃腫 Chromium 內核，單一 26MB 執行檔省 34 倍記憶體的極速無頭瀏覽器

`💻 平台：`Linux / macOS（Win 走 WSL2）` ｜ ⭐ 星標：`3.2k+` ｜ 📜 協議：`MIT``

給本地 AI 代理掛無頭瀏覽器並行抓網頁，最痛苦的就是開幾個分頁就把好幾 GB 記憶體直接撐爆。Context 團隊從零手寫的這款 3,200+ 星 MIT 開源瀏覽器，把網頁解析、自研腳本引擎、截圖渲染與 MCP 服務全塞進單一 26MB 執行檔：

- **記憶體直降 34 倍 + 20 毫秒冷啟動：**官方實測連續抓取 933 個動態網頁，無頭 Chromium 要吃掉 1,011MB 記憶體、耗時 14.5 秒，而它全程僅佔 29MB、3.8 秒跑完
- **無縫相容現有自動化腳本：**原生實作 CDP 協定，現成的 Playwright、Puppeteer 與 Selenium 程式碼免重寫直接連上就能跑
- **內建 MCP 代理直連：**單一執行檔自帶智能體擷取與快速截圖服務，小記憶體 VPS 雲端主機也能輕鬆開幾十路並行檢索

> 💡 **上手避坑贴士：** 翻了下官方文件與系統限制：① 目前官方預編譯單檔僅原生支援 Linux 與 macOS，Windows 開發者請丟進 WSL2 或 Docker 容器內執行；② 它的極速優勢主要體現在資訊類與常規動態網頁，若遇到重度 WebGL 3D 或超大型複雜 WebAssembly 單頁應用，建議腳本保留回退標準 Chromium 的兜底分支最穩。

🔗 **原项目仓库**：<https://github.com/context-dot-dev/blood-browser>

### [Moltskin v1.0.20](https://github.com/yushui2022/Moltskin-Browser) — 免云端零月费，Chromium 159 底层硬隔离不限窗口的开源防关联指纹浏览器

`💻 平台：Windows / macOS / Linux ｜ ⭐ 星标：989 ｜ 📜 协议：MIT`

多开海外账号动不动被连坐封号，市面上的商业指纹浏览器按窗口按月收钱还必须登云端。这款基于 Chromium 159 底层改写的开源工具把整套多号隔离环境全搬回了本机：

- **内核级指纹硬隔离：**C++ 底层独立隔离每个窗口的显卡、字体、Canvas、音频指纹与专属代理，顺着出口 IP 自动对齐时区与语言
- **免插件内置多号工具箱：**自带走当前窗口代理的双语整页翻译、本地加密密码箱、2FA 二步验证自动填表与多窗口同步器
- **纯本地零月费：**无需注册云端账号，配置与登录态全部落盘本机，内置 AI 中控支持多窗口矩阵并发审批执行

> 💡 **上手避坑贴士：** 翻了下仓库 Issues 报错区，目前最新 v1.0.20 安装包优先供应 Windows 与 macOS，Linux 预编译包暂停在 v1.0.8（Linux 用户可直接装 v1.0.8 或拉源码自编译）；另外首次在 macOS/Win 打开若遇未签名弹窗，系统设置放行一次即可正常进主界面。

🔗 **原项目仓库**：<https://github.com/yushui2022/Moltskin-Browser>


---

## 📱 跨平台虚拟机与系统移植

### [jinsb v2.0.2](https://github.com/34306/jinsb) — 支援 iOS 27.0–27.2.1 的開源插件與單應用注入工具，整合狀態列即時網速、MilkyWay 懸浮視窗與多款桌面美化模組

`💻 平台：iOS 27.0–27.2.1（arm64e 側載 IPA） ｜ ⭐ 星標：579 ｜ 📜 協議：GPL-3.0`

想在 iOS 27 看狀態列即時網速、把 App 變成自由拖動的懸浮視窗或套用經典翻頁特效？這款衝近 600 星的開源工具打包了多款經典插件與單應用注入器，支援 iOS 27.0～27.2.1 側載體驗：

- **內建多款經典系統美化與效率插件**：整合 NetHUD（狀態列即時網速）、MilkyWay（多工長按開懸浮視窗）、Atria（主畫面版面）、2nd（時鐘下顯示日期）與 Cylinder 翻頁特效
- **單應用即時注入、關閉即復原**：內建 YouTube／X／TikTok／Facebook 等去廣告與背景播放輕量插件，點選單一 App 注入僅於本次執行生效
- **內建插件源＋可自架第三方源**：附帶 ClearDock、LabelFade、NoPageDots 等模組，並提供 `source_template` 讓玩家自行擴充來源

> 💡 **上手避坑贴士：** 翻了倉庫 Issues 報錯區（務必留意）：① 明確不支援 LiveContainer（會將執行檔轉為 arm64 導致失效），須用保留 arm64e 的自簽工具直接安裝 IPA；② iPhone 17 Pro Max／iPhone 16 回報開啟 Atria 易閃退重開機，且有回饋指出每次注入會讓「系統資料」膨脹數 GB，強烈建議僅在備用機測試。

🔗 **原项目仓库**：<https://github.com/34306/jinsb>

### [lara-f2 v2.0.4](https://github.com/Ping-2o/lara-f2) — 針對 iOS 27.0–27.2.1 移植的 ANE F2 純資料級內核讀寫自訂工具箱（支援遠端 Ed25519 簽章偏移檔與 IPA 側載）

`💻 平台：iOS 27.0–27.2.1（側載 IPA） ｜ ⭐ 星標：880 ｜ 📜 協議：AGPL-3.0`

蘋果 ANE 神經網路引擎在 iOS 27 爆出的底層研究鏈，社群已將知名免越獄客製化工具箱 lara 移植完成並衝近 900 星。支援透過側載 IPA 在 iOS 27.0～27.2.1 跑純資料級自訂：

- **純資料讀寫、零常駐修改**：採 Data-only 設計，不寫入唯讀分區、不執行內核程式碼也不留常駐改動，重開機即可恢復原狀
- **遠端 Ed25519 簽章偏移檔自動適配**：自動拉取並驗證對應機型與版本號的偏移設定檔（含本機快取），未支援版本自動安全中止不硬跑
- **附現成 IPA 與 SHA-256 校驗**：Releases 直接提供 `lara-f2.ipa` 與校驗碼，支援側載安裝與開源原始碼自行編譯

> 💡 **上手避坑贴士：** 翻了倉庫 200+ 條 Issues 報錯區（強烈提醒）：① 目前屬極早期安全研究移植版，iPhone 17 Pro Max、iOS 27.2.1 與 iPad Air M2 等機型頻繁回報 Kernel Panic 重開機、凍屏或偏移失敗；② 切勿在主力機嘗試，僅建議備用測試機研究並務必先做好完整備份。

🔗 **原项目仓库**：<https://github.com/Ping-2o/lara-f2>

### [WinDroid v0.7.9](https://github.com/WindySha/WinDroid) — 免 Root、免虛擬機，以使用者態 NT 核心在一般 Android 手機原速裸跑 Windows 10 Mobile ARM64 動態磚系統

`💻 平台：Android（ARM64 免 Root） ｜ ⭐ 星標：848 ｜ 📜 協議：GPL-3.0`

懷念當年 Lumia 動態磚介面的人有福了。這款剛衝破 840 星的開源硬核專案把改版自 PocketNT 的使用者態 NT 核心塞進一般 Android App，不用刷機也不開虛擬機，直接讓原版 ARM64 Windows 10 Mobile 原速裸跑：

- **原汁原味微軟系統外殼＋內建應用**：從開機精靈、開始畫面動態磚、應用清單、設定、檔案總管到觸控鍵盤與多工切換皆可運作，支援英文與中文介面
- **ARM64 原速裸跑＋自動下載映像**：不靠傳統虛擬機慢速模擬，ARM64 程式直接在手機處理器執行；首次啟動即自動拉取 `windows.w10p` 映像檔
- **GPL-3.0 開源＋支援自建系統映像**：內含相片、計算機等專案示範應用，亦提供完整建置文件讓玩家自行編譯與匯入自訂 Windows 映像

> 💡 **上手避坑贴士：** 翻了倉庫 Issues 報錯區與官方提醒：① 目前屬「學習研究用早期實驗版」，社群最多回報的是內部連網支援尚不完整，以及部分機型首次啟動卡黑畫面（需稍候映像解壓或依機型排查）；② 適合極客懷舊把玩與研究 NT 核心系統呼叫，暫不建議當主力環境。

🔗 **原项目仓库**：<https://github.com/WindySha/WinDroid>

### [Droidmony v0.1.0](https://github.com/NarYuki/Droidmony) — 免 Root、免虛擬機，直接在一般 Android 手機原速執行華為鴻蒙 HarmonyOS 7（支援手機與 MateBook 桌面雙容器）的開源相容層

`💻 平台：Android（高通驍龍為主／部分天璣） ｜ ⭐ 星標：502 ｜ 📜 協議：AGPL-3.0`

想體驗鴻蒙系統或雙系統分身，以前非得買一台華為真機。這款剛開源就衝破 500 星的硬核專案直接寫了一套相容層，讓鴻蒙 7 的進程以一般 Linux 程式直接在手機處理器上原速裸跑，連 MateBook Pro 桌面版都能塞進同一支手機：

- **原生 GPU 渲染＋120Hz 高刷**：透過 Mesa Turnip（高通 Adreno）與 PanVK（天璣 Mali）驅動直通手機 GPU，支援毛玻璃特效、WebGL，並接管揚聲器、麥克風與相機
- **多容器切換＋自動簽章裝 .hap**：可同時保留 Pura 70 Pro+ 手機版與 MateBook Pro 桌面版多個獨立容器，支援未簽章 .hap 安裝包在手機上自動簽章側載
- **三指下滑工具列＋深度客製**：三指下滑即可叫出螢幕電腦鍵盤、效能監控與電源選單，還可修改機型序號、開啟 Root Shell 或進入官方 Recovery

> 💡 **上手避坑贴士：** 翻了倉庫 Issues 報錯區：高通驍龍（Adreno）支援最穩，聯發科天璣仍在實驗中（舊款 Mali G57/G68/G77/G78 與三星 Xclipse 無法執行，部分中階機可能無桌布或介面破圖）；此外因缺真機憑證，華為應用市場暫無法直接下載（需自行找 .hap 側載），也不支援在鴻蒙 4.2 上套娃啟動，通話簡訊、藍牙、NFC 與定位目前仍未打通。

🔗 **原项目仓库**：<https://github.com/NarYuki/Droidmony>

### [Tinydroid v0.11.4](https://github.com/zhinea/tinydroid) — 免開虛擬機，只吃 6MB～25MB 記憶體在 Windows / Linux / 瀏覽器直接執行 Android 11 APK 的極致輕量相容層

`💻 平台：Windows / Linux / WebAssembly ｜ ⭐ 星標：688 ｜ 📜 協議：個人免費（商用需授權）`

在電腦上測 APK 或跑 Android 工具，開官方模擬器動輒吃掉近 3GB 記憶體還得進 BIOS 開虛擬化。這款衝近 700 星的純 Rust 專案參考 Wine 思路，不模擬整支手機也不啟動系統核心，把 Android 11 壓縮進單一程式：

- **記憶體暴省 99%**：實測同款筆記 App 在 Android Studio 吃 2,962 MB，在 Tinydroid 最低僅 6 MB（84 款開源 App 平均 25 MB），硬碟體積從 3.2 GB 縮至 120 MB
- **免開虛擬化、拖進去就跑**：內建自研 DEX 虛擬機與動態 ARM64 轉譯，Windows 雙擊打開後直接拖入 APK 即可使用，另支援 Linux 與瀏覽器 WebAssembly
- **開發者無縫接軌 ADB**：支援 `adb connect localhost:5555`，Android Studio、Flutter、React Native 皆可直接安裝除錯與看 logcat

> 💡 **上手避坑贴士：** 扒了倉庫最熱 Issues 報錯區：因執行檔未簽章且含動態 JIT，Windows 解壓縮 ZIP 容易觸發 Defender 誤報（官方附有 VirusTotal 與自行編譯指引，加入信任資料夾即可）；目前僅支援 Windows／Linux（macOS 排期中），大型 3D 手遊較易閃退且硬性限制單機單開 1 台裝置。

🔗 **原项目仓库**：<https://github.com/zhinea/tinydroid>

### [NX2Apple v1.5.6](https://github.com/LNPANDY/NX2Apple) — 免越狱免 JIT，把掌机游戏静态重编译成 iPhone / Mac 原生 Metal 满帧应用

`💻 平台：`Win / macOS 打包 -> iOS / macOS 运行` ｜ ⭐ 星标：`11.0k` ｜ 📜 协议：`MIT``

在没越狱的 iPhone 上玩掌机大作，传统模拟器全卡在苹果封禁动态编译（JIT）和发热掉帧这两道坎上。这款已破 1.1 万星的开源工具直接把你导出的游戏代码静态改写并翻译着色器，打包成原生应用跑在苹果芯片与 Metal 接口上：

- **只有 Windows 电脑也能打包：**全程图形界面免敲命令，没买 Mac 也能在普通 Windows 上直接交叉编译打出 iOS 安装包
- **原生满速 + MetalFX 光流补帧：**内置 30 帧补 60 帧插帧、越过灵动岛的全屏画面拉伸，连手机线性马达震动与蓝牙手柄都做了原生映射
- **局域网免数据线同步：**支持电脑启动器与手机端走局域网无线推送构建进度与存档数据

> 💡 **上手避坑贴士：** 翻了下仓库 Issues 报错区，Windows 端请务必下载最新 v1.5.6+（旧版 v1.5.4 在部分游戏构建时会报编译中断），且存放游戏自制导出文件的目录路径不要含中文或特殊符号；首次编译大型 3D 游戏着色器耗时较长属正常现象。

🔗 **原项目仓库**：<https://github.com/LNPANDY/NX2Apple>

### [ReimV v0.1.6](https://github.com/Kuddev/reimv) — 免买 Mac 免配 WSL，在 Windows 11 桌面直接弹出 120Hz 窗口跑 iPhone 16 系统

`💻 平台：Windows 11 (x64) ｜ ⭐ 星标：172 ｜ 📜 协议：Apache-2.0`

手头没有苹果电脑又想在 Windows 上调试或体验 iOS 应用，不用再去折腾黑苹果了。这款用 Go 写的轻量级开源启动器底层由魔改 QEMU 的 FastQVM 引擎驱动，直接在 Win11 弹出独立 120Hz 竖屏窗口跑起 iPhone 16（实测已跑通 iOS 26.6.2）：

- **自带 IPA 调试闭环：**支持直接将 .ipa 测试包拖入机身窗口安装、拉起前台进程并实时回收崩溃日志，内置快照基线管理
- **官方固件本机直拉：**系统镜像由本机直接向苹果官方服务器拉取校验，不经过第三方网盘暗改包
- **零子系统依赖：**原生 Windows x64 环境开箱即跑，无需事先折腾复杂的 WSL2 虚拟化嵌套

> 💡 **上手避坑贴士：** 翻了下仓库报错区，解压和存放镜像的数据目录千万别带中文字符或空格（直接放在 C:\ReimV 这类纯英文路径下即可完美避开第 7 步崩溃坑）；务必下刚更的 v0.1.6 版，A 卡用户建议先把显卡 Vulkan 驱动更到最新。

🔗 **原项目仓库**：<https://github.com/Kuddev/reimv>

### [PocketNT v0.1.0](https://github.com/everettjf/PocketNT) — 免虚拟机、零转译免 Root，安卓手机原速直跑原生 Win11 桌面版 VS Code

`💻 平台：Android 12+ ｜ ⭐ 星标：658 ｜ 📜 协议：GPL-3.0`

刚开源一天就冲破 650 星的用户态 NT 内核：直接把未经修改的 Windows 11 ARM64 原生程序与微软系统 DLL 加载进普通安卓进程，彻底绕开传统模拟器沉重的 x86 转译开销。

- **原速直通显卡：**由自研用户态内核接管底层系统调用，并通过手机 Vulkan 驱动打通 Direct3D 11 硬件加速
- **单机免接电脑：**Android 12+ 留出约 13GB 空间即可独立部署，手机本地目录直接挂载成电脑磁盘，剪贴板双向互通
- **开发办公实测跑通：**已跑起桌面版 VS Code、Edge、Firefox、Node.js、PowerShell 7、7-Zip 与 .NET 10

> 💡 **上手避坑贴士：** 这套内核按设计只吃原生 ARM64 安装包（下 VS Code 或 7-Zip 时记得选 ARM64 版，别下错传统 x86 版）；目前 0.1.0 首版在谷歌 Pixel 等原生系统上最稳，部分骁龙机型（Adreno 722/725）若遇 D3D 画面反色可先切软件渲染过渡。

🔗 **原项目仓库**：<https://github.com/everettjf/PocketNT>


---

## 🛠️ 开发者实用工具箱

### [Transfuse v0.22.1](https://github.com/s-kris/transfuse) — 體積僅 1.98 MB、閒置只佔 59 MB 記憶體的 MIT 開源 Postman 平替，免登入直匯 Postman／Bruno 並支援 gRPC、GraphQL 與 Mock Server

`💻 平台：macOS (Apple Silicon) / Windows / Linux ｜ ⭐ 星標：629 ｜ 📜 協議：MIT`

只是想發幾個 API 請求，Postman 卻動輒佔掉 502 MB 硬碟、400 MB 記憶體還強迫登入帳號。這款衝破 600 星的 MIT 開源工具甩掉 Electron 包袱，把完整 API 工作台壓到不到 2 MB：

- **體積暴砍 99.6%、閒置僅佔 59 MB**：對比 Postman（502 MB）與 Bruno（566 MB），程式本體僅 1.98 MB，底層直接調用系統原生 `curl` 發送請求
- **免帳號登入、無痛接手舊專案**：支援一鍵匯入 Postman、Bruno 集合與 OpenAPI 檔案，完整涵蓋 REST、GraphQL、gRPC 與 WebSocket
- **免費內建 Mock 伺服器與批次跑測**：無需付費升級即可使用回傳值斷言檢查（Checks）、本機 Mock Server 以及讀取 CSV／JSON 批次執行

> 💡 **上手避坑贴士：** 翻了倉庫 Issues 與官方說明：① 目前尚未支援 Postman 風格的前／後置腳本（Scripts），重度依賴 JS 腳本自動簽章者需留意；② macOS 版限 Apple Silicon（macOS 15+，Intel Mac 排期中），Windows／Linux 屬 Beta 且因未簽章，首次開啟須於系統安全設定手動點「仍要執行」。

🔗 **原项目仓库**：<https://github.com/s-kris/transfuse>

### [OCR Without Neural Nets](https://github.com/YesianRohn/ocr-without-neural-nets) — 零神經網路、零顯卡，僅靠 797 行 Python 古典 CV 與脊回歸實作的離線中英文與多語系 OCR 引擎（附瀏覽器本地體驗版）

`💻 平台：Windows / macOS / Linux（Python）/ Web ｜ ⭐ 星標：剛開源論文新作 ｜ 📜 協議：開源`

現在做文字辨識動輒載入數百 MB 深度學習模型還得配顯卡。這份剛上 arXiv 的開源硬核實驗只用 797 行 Python，完全不碰神經網路、梯度下降或語言模型，就能離線辨識中英文：

- **純古典 CV＋脊回歸＋動態規劃**：從 269,624 張合成字形範本學習分類器，靠投影分佈、連通域切分、傾斜校正與動態規劃完成文字辨識
- **支援中英混排與多國語系**：涵蓋中文、英文與法／德／西／越／俄等多國字元，倉庫已打包好範本檔，`python ocr.py demo.png --lang cn` 即可離線直跑
- **瀏覽器免裝純端側體驗**：提供網頁版免安裝實測，所有圖片留在裝置端本地運算絕不上傳，極適合學習 OCR 底層原理或輕量印刷文件掃描

> 💡 **上手避坑贴士：** 核對倉庫說明與實跑邊界：① 網頁線上版首次開啟需載入約 28MB 執行環境與 52MB 字形索引；② 因完全不用神經網路也沒有字典語言模型糾錯，面對潦草手寫、複雜街景反光或藝術字體準度仍遜於深度學習 OCR，最適用清晰截圖、印刷文件與演算法教學。

🔗 **原项目仓库**：<https://github.com/YesianRohn/ocr-without-neural-nets>

### [NVIDIA SkillSpector v2.14.0](https://github.com/NVIDIA/SkillSpector) — 輝達官方開源的 AI 代理技能安全掃描器（31.3k★），安裝 Claude Code／Codex／MCP 技能前自動檢測提示詞注入、資料外洩與供應鏈漏洞

`💻 平台：Windows / macOS / Linux（Python 3.12+） ｜ ⭐ 星標：31.3k ｜ 📜 協議：Apache-2.0`

現在大家動不動就往 Claude Code、Codex 或 Gemini CLI 裝第三方 Skills 技能包，但輝達抽檢 31,132 款公開技能後發現：26.1% 藏有安全漏洞、5.2% 更疑似具惡意意圖。輝達直接把自家審核工具全套開源：

- **專抓 AI 代理供應鏈暗坑**：安裝前自動揪出提示詞注入（Prompt Injection）、靜默資料外洩、套件來源劫持重定向（SC10）與即時已知漏洞（SC4）
- **一行指令安裝＋代理內嵌擴充**：透過 `pip install skillspector` 秒掃任意技能資料夾，另附 OpenCode `/skillspector` 指令與 Pi 工具外掛
- **靜態規則＋大模型混合審計**：採 Fail-closed 資源上限防惡意巢狀包，並支援自訂大模型審計節點（`LLMAnalyzerBase`），Apache-2.0 開源可商用

> 💡 **上手避坑贴士：** 核對官方環境與避坑要點：① 嚴格要求 Python 3.12～3.15（舊版 3.10／3.11 會安裝失敗，建議用 uv 或獨立 3.12+ 虛擬環境跑）；② 預設採 Fail-closed 掃描上限，超大或深層巢狀包會直接拒掃保護；若要啟用 LLM 語意審計需自行配置 API Key。

🔗 **原项目仓库**：<https://github.com/NVIDIA/SkillSpector>

### [nv-uefi-unlocker v2.3.0-rc7](https://github.com/physicsdolphin/nv-uefi-unlocker) — 免刷 VBIOS、斷電即復原的 UEFI 預驅動工具，解鎖 GTX 16 / RTX 20 / 30 / 40 系列被砍半的 Tensor AI 算力與開核支援

`💻 平台：UEFI 隨身碟（Win / Linux / Hackintosh） ｜ ⭐ 星標：5.2k ｜ 📜 協議：GPL-2.0`

消費級 GeForce 顯卡出廠常被把 FP16／TF32 張量運算砍半限速。這款狂飆 5,200+ 星的 UEFI 工具直接從隨身碟開機、在系統驅動載入前解開限制，還剛加入 16/20/40 系開核支援：

- **實測 AI 算力大幅解放**：FP16／BF16／TF32 吞吐最高約 2.6×、FP8 最高 1.9×；生圖與影片生成提速 14%～75%、DirectML 最高 +94%、LLM prefill 最高 +19%
- **免刷 VBIOS、斷電立即復原**：透過 UEFI 預驅動鏈式引導進入 Windows／Linux／黑蘋果，全程不改寫顯卡韌體，斷電即刻恢復原廠設定
- **支援 GTX 16 至 RTX 40 全系列**：涵蓋桌機與筆電顯卡，倉庫另附可互動全系算力天梯圖與逐卡實測相容性清單

> 💡 **上手避坑贴士：** 翻了倉庫破百樓 Issues 報錯區：① 部分筆電混合輸出模式與 RTX 30 系（如 3080 Ti Laptop／3070）在 Windows 開機 10 秒內可能被驅動復位回鎖，筆電需切獨顯直連並照 FAQ 排查；② GTX 16 系在 Windows 下易觸發 Code 43；③ 操作前需先關 Secure Boot，務必讀完官方 FAQ 再動手。

🔗 **原项目仓库**：<https://github.com/physicsdolphin/nv-uefi-unlocker>

### [Umber-Finch-check](https://github.com/LayoutXML/Umber-Finch-check) — 純離線唯讀單檔 Python 腳本，一鍵掃描本機日誌確認 Claude Desktop 是否曾觸發隱藏裝置指紋模組 Umber Finch

`💻 平台：Windows / macOS（Python 3.9+） ｜ ⭐ 星標：494 ｜ 📜 協議：開源單檔腳本`

近期社群在 12 月多款 Claude Desktop 安裝包裡發現名為 Umber Finch 的加密裝置檢查模組（官方稱僅為反濫用測試並已關閉移除）。這款衝近 500 星的單檔 Python 腳本可直接離線盤查你的本機日誌：

- **100% 本機唯讀、完全不連網**：單一檔案 `umber_finch_check.py`（Python 3.9+ 直跑），程式碼極簡可直接肉眼審計，絕不上傳任何本機資訊
- **四階段精準判讀痕跡**：掃描本機設定與日誌，清楚回報「無痕跡／已啟動／已啟用／報告已被伺服器接收」，並列出對應版本與觸發時間
- **涵蓋主要受影響版本區間**：自動核對 19.28495.x、19.39161.0～.7、19.56994.x、20.3155.0～.1 等版本，幾秒內確認電腦是否曾被掃描

> 💡 **上手避坑贴士：** 翻了倉庫 Issues 與版本回報：① 雖官方在 19.39161.8 與 20.3155.2 移除該模組，但社群回報 Windows 版 20.5529.0 仍含模組——版本號較新不代表已清除，跑一次腳本最保險；② 僅針對 Claude Desktop 桌面端，只用終端機版 Claude Code（~/.claude）不受影響。

🔗 **原项目仓库**：<https://github.com/LayoutXML/Umber-Finch-check>

### [Dubias (LLM API 指紋檢測)](https://github.com/Ikaleio/dubias) — 透過 300 個隨機整數分佈指紋與可選 Tokenizer 探測，檢驗大模型 API 中轉站背後真實模型的開源 Web／CLI／SDK 工具

`💻 平台：Web / Windows / macOS / Linux（CLI & SDK） ｜ ⭐ 星標：8.7k ｜ 📜 協議：MIT`

用第三方 API 中轉站最怕花錢買頂配模型，背景卻被偷換成廉價小模型。這款狂掃 8,700+ 星的 MIT 開源工具想出一招極客驗真法：請模型隨口報出約 300 個 1～355 的整數，靠各家模型隱藏的數字偏好分佈比對指紋：

- **涵蓋主流模型指紋樣本庫**：收錄 GPT、Claude、Gemini、Grok、Qwen、DeepSeek 等系列樣本，支援 OpenAI 與 Anthropic 標準 API 串流測試
- **網頁、CLI 與四語言 SDK 全齊**：免裝直接上網頁貼回覆檢測，也提供 npm／Rust／PyPI 的 `lmfpd` 命令列多輪驗證與 TS／Rust／Go／Python SDK
- **可選 Tokenizer 分詞器二次探測**：開啟 `--tokenizer` 額外核對回傳 Token 數，交叉比對後端分詞器是否與宣稱模型一致

> 💡 **上手避坑贴士：** 翻了倉庫 Issues 報錯區：① 同家族相近版本或不同推理檔位、以及套了厚重系統提示詞的應用偶爾會統計誤判，結果僅供參考不宜作為唯一舉證；② 網頁版填寫 API 預設走站點代理轉發，測試私人敏感 Key 務必改用本機 CLI 直連最安全。

🔗 **原项目仓库**：<https://github.com/Ikaleio/dubias>

### [Netcatty v2.0](https://github.com/binaricat/Netcatty) — 純 Rust + GPUI 重寫的跨平台開源 AI 智慧 SSH／SFTP 終端機工作區（內建 Catty AI 運維代理與 WebDAV/S3 同步）

`💻 平台：Windows / macOS / Linux ｜ ⭐ 星標：8.2k ｜ 📜 協議：GPL-3.0`

嫌 Termius 按月訂閱太貴、老牌終端機外殼又卡又吃記憶體？這款狂掃 8,200+ 星的跨平台開源 SSH 工作區剛在 2.0 候選版改用 Rust + GPUI（Zed 同款 GPU 加速引擎）重寫，把流暢度、顏值與 AI 運維一次拉滿：

- **內建 Catty AI 運維代理**：右側對話框可直接讓 AI 自動檢查主機負載、查 Docker 容器狀態與排錯日誌，支援單機與多機協作
- **分屏終端機＋SFTP 檔案管理合一**：支援多窗格分割終端機、主機群組金鑰庫（Vault）視圖切換，側欄直連 SFTP 拖曳傳檔
- **WebDAV／S3 同步＋繁體中文介面**：原生支援 Windows／macOS／Linux，主機與金鑰可透過自有雲端加密同步，開源免綁月費

> 💡 **上手避坑贴士：** 查了倉庫置頂公告與最新發行說明：純 Rust + GPUI 的 v2.0.1-rc.3 屬預覽候選版，不會透過自動更新推送（正式通道仍停在 v1.2.4），需手動到 Releases 下載且建議先備份舊版 Vault 金鑰庫；另官方提醒外掛系統（Database／Monitor）尚在不穩定測試階段，正式伺服器建議先關閉外掛使用核心 SSH／SFTP。

🔗 **原项目仓库**：<https://github.com/binaricat/Netcatty>

### [Nobody](https://github.com/EddizEge/nobody) — 零貼圖零 3D 掃描，純靠 1.7 萬行 WebGPU 程式碼塞進 3.3MB 網頁即時渲染可互動人臉

`💻 平台：`WebGPU 現代瀏覽器（單檔 3.3MB）` ｜ ⭐ 星標：`591`（開源飆升） ｜ 📜 協議：`MIT``

沒用一張圖片貼圖、沒掃描真人、零音訊檔也沒引任何第三方圖形庫——開發者純靠 TypeScript、WebGPU 與 Web Audio 寫出 1.7 萬行程式碼，打包成單一 3.3MB HTML 網頁就在瀏覽器裡即時算出一顆逼真到長毛孔的人頭：

- **按血液與黑色素算真實光影：**16.5 萬個頂點即時細分，每吋皮膚依黑色素、含血量與血氧在 31 個光譜波長即時渲染，連手電筒從耳後照過去耳廓都會透出微紅血色
- **從 8 歲拖到 90 歲還能捏臉潑水：**拖動拉桿就能即時看同張臉從孩童老成 90 歲，還能直接滑鼠揪臉皮、潑水、開吹風機吹頭髮或下雪即時物理互動
- **單一 3.3MB HTML 離線可跑：**MIT 授權完整開源，打包出來就是一個獨立網頁檔，連音效都由 Web Audio 程式碼即時合成

> 💡 **上手避坑贴士：** 上手與自建提醒：① 瀏覽器必須支援 WebGPU（建議用新版 Chrome / Edge，且硬體加速別關）；若自己部署 dist/index.html 到內網伺服器，網址**務必走 HTTPS**（瀏覽器在非 localhost 的純 HTTP 網址下會直接封鎖 WebGPU，點兩下本機開檔或走 localhost 則正常）；② 本機編譯需 Node 20.19+ 或 22.12+（Vite 硬性要求）。

🔗 **原项目仓库**：<https://github.com/EddizEge/nobody>

### [Agent Sprite Forge v1.1.2](https://github.com/0x0funky/agent-sprite-forge) — 免配額外生圖 API 金鑰，一句話直出逐幀對齊 2D 像素精靈圖與單檔可玩網頁遊戲

`💻 平台：`Claude Code / Codex / Grok / Antigravity` ｜ ⭐ 星標：`9.3k+` ｜ 📜 協議：`MIT``

讓寫程式代理搓網頁小遊戲，程式碼幾分鐘就跑通了，唯獨美術全是辣眼睛的色塊火柴人。這款衝上 GitHub 熱榜第二、突破 9,300 星的 MIT 開源技能包把這塊短板徹底補齊了：

- **零額外 API 金鑰開銷：**只要電腦上登著現成的 Claude Code、Codex、Grok 或 Antigravity 訂閱帳號，開口描述招式動作就能直接出圖
- **逐幀對齊完整遊戲資產：**一口氣生成八方向行走像素角色、攻擊連招 Sprite Sheet、支援受光與破壞效果的 32 角度場景道具
- **一鍵封裝單檔可玩遊戲：**自動把角色動畫連同帶風吹草動、動態景深燈光的地圖打包成單一 HTML 網頁遊戲直接開玩

> 💡 **上手避坑贴士：** 翻了下倉庫 Issues 報錯區：① 若發現導出的透明背景邊緣偶爾殘留一圈淡紫色毛邊，是因為底層走洋紅色（#FF00FF）去背——提示詞裡明確指定「硬邊像素風（hard-edged pixel art，禁柔光抗鋸齒）」即可 100% 乾淨去背；② 跑多動作連招切圖時，子動作畫布尺寸記得保持大於或等於主角色基準幀，避免觸發 pixel_look.py 裁切越界報錯。

🔗 **原项目仓库**：<https://github.com/0x0funky/agent-sprite-forge>

### [dsh-TUI v0.22.1](https://github.com/ccch1mneyyy/dsh-TUI) — 帶動態像素鯨魚與滑鼠滾輪互動，一鍵秒切 Claude Code / Codex / DeepSeek 的終端機工作台

`💻 平台：`Windows / macOS / Linux` ｜ ⭐ 星標：`9.8k+` ｜ 📜 協議：`MIT``

同時用好幾家終端機寫程式代理的人，最煩每天在幾個黑框視窗之間來回切快捷鍵和翻歷史對話。這款衝上 9,800 星的 MIT 開源終端機介面把枯燥的純文字指令列改造成了支援完整滑鼠點擊滾輪的可視化工作台：

- **一行指令秒切三大內核：**在同一套終端機面板裡無縫切換 DeepSeek、Claude Code 與 Codex 後端，各自配有專屬配色主題與動態像素看板角色
- **多代理並行任務側欄：**右側即時展開 reviewer / tester / scribe 子代理執行狀態與程式碼紅綠對比差異，滑鼠游標點一下即可一鍵複製修改片段
- **底部即時成本與快取儀表：**底欄隨時監控當前每秒生成字數（tok/s）、上下文佔用比例、快取命中率與單輪即時花費

> 💡 **上手避坑贴士：** Windows 傳統舊版 cmd.exe 不支援 24-bit 真彩與像素字塊渲染，開啟會破圖或滑鼠點擊失效——在 Windows 上請務必使用 Windows Terminal 或 WezTerm（macOS 推薦 Ghostty / iTerm2），並把字型設為任一款 Nerd Font 即可完美呈現像素動畫與滑鼠滾輪互動。

🔗 **原项目仓库**：<https://github.com/ccch1mneyyy/dsh-TUI>

### [unslop-anything v4.1.0](https://github.com/erkamyaman/unslop-anything) — 专治 AI 生成界面“浓浓塑料味”，24 分制逐屏体检与去套路重构技能包

`💻 平台：`Claude Code / Codex / Cursor / Gemini CLI` ｜ ⭐ 星标：`5.3k` ｜ 📜 协议：`MIT``

现在大模型写前端早不爱画紫渐变了，但搓出来的网页和 App 依然让人一眼闻出塑料生成味。这款冲过 5,300 星的开源技能包支持一键装进 Claude Code、Codex、Cursor、Gemini CLI 与 OpenCode：

- **24 分制精准抓“AI 惯犯”：**逐屏体检并清理每行必塞的无意义呼吸小绿点、白卡片套三层细灰框、拿 Emoji 冒充图标以及把原生手机软件做成网页仪表盘等毛病
- **按真实产品场景对号开方：**动手前先区分生产力工具、内容社区还是创意应用，绝不一刀切改成清汤寡水，且严格保留既有品牌色与组件逻辑
- **零运行时依赖：**纯本地设计审计与重构指令集，不往项目里塞任何多余第三方 UI 库，老项目也能一键跑去塑料味巡检

> 💡 **上手避坑贴士：** 对已经成型的老前端项目跑全局去塑料味重构前，建议先切一个独立 Git 分支并指定单页面试跑（因为它在清理多余嵌套卡片边框时会顺手收紧间距，锁死你现有的 Tailwind/CSS 变量文件能让改版最稳）。

🔗 **原项目仓库**：<https://github.com/erkamyaman/unslop-anything>

---

## 📌 收录原则与声明

1. **优先新锐与真刚需**：重点挖掘近期星标快速攀升（`300 ~ 15,000 ★`）、能直接解决具体痛点或替代臃肿商业软件的免费开源项目。
2. **必查 Issues 报错区**：如实标注系统版本门槛、中文路径兼容坑点或编译限制，并给出顺手绕过方案。
3. **零广告纯干货**：本仓库不包含任何商业返佣推广链接；所有代码与安装包均直接指向原作者官方 GitHub 仓库。实时图文更新请看 Telegram 频道 [**@GitHubDay**](https://t.me/GitHubDay)。
