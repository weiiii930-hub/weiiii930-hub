# 嗨，這裡是 weiiii 👋

一個什麼都懂一點的雜食型人類。
手寫程式不太行，但很會想事情——想法交給 AI，一起蓋出來。

> I don't write much code by hand. I design systems, set the rules, and build them together with AI.

---

## 🦠 草履蟲生態缸 · paramecium-tank

一缸會自己演化的草履蟲和櫛毛蟲。族群像雲霄飛車一樣起伏，卻不會全滅；
每一缸由一個種子決定，有些缸會長出意想不到的行為——挖牆、圍牧場、擠壓暗殺……
長期目標是做成遊戲上架 Steam：玩家發現的新行為附上種子碼，放進圖鑑讓別人也能去看。

### 走過的路

| 日期 | 里程碑 |
|---|---|
| 11/15 | 開專案。寫下硬規定：**全整數、跟順序無關、存檔可攜、黃金雜湊**。第一版藍圖當天作廢，重寫 |
| 11/20–21 | Python 整數核心 + 驗證，架構定稿 |
| 12 月初 | 規則書改到第 6 版定稿，Python 版封存唯讀，當作「標準答案」 |
| 12/05 | 開 `ptank-rust` 分支，把 Python 版**逐模組直譯**成 Rust |
| 12/08 | **35／35 個模組逐位元對上**——每一步、每一個數字都跟 Python 一模一樣；41 組黃金種子從頭跑到尾全同 |
| 12/11 | 大優化：中型缸每步 57.5 → 約 15 毫秒，結果仍逐位元相同 |
| 12/11 | 開始搬上 GPU（wgpu／WGSL），第一批核心在顯卡上算出來也全對 |

接下來：Godot 遊戲外殼。

> 為什麼一直強調「逐位元相同」？因為同一個種子在任何電腦上都要長出同一缸，圖鑑和種子碼才有意義。

---

## 💞 我們 · 情侶共享 App

做給兩個人用的 Android App：記事本、記帳、集點與兌換券，對方完成事項、確認後才發點數。

- **Kotlin + Jetpack Compose**，後端 **Firebase**（Auth、Firestore、Cloud Functions、推播）
- 安全規則只讓兩個人看得到彼此的資料

`✅ 完成，每天在用` — 第一個從頭做到尾、真的有人每天在用的專案

---

## ⚙️ ai-hub · AI 協作流水線

讓好幾個 AI 分工做專案的開發流程：
需求單（編號追蹤）→ 藍圖 → 派工單 → 實作 → 審查 → 交接。
步驟之間用腳本接起來，AI 只在卡住的地方出手；很多斷點會停下來等我決定。
目標是**掌控**，不是全自動。上面的生態缸就是用它做出來的。

`⚙️ 每天在用` · 之後想開源

---

## 🐱 悠悠 · 本地 AI VTuber

我的第一個專案。住在自己電腦裡的藍色貓娘 VTuber。

老實說：它是一盤**義大利麵**。那時候還不懂架構，想到什麼就接什麼，沒有藍圖、沒有地圖。
但麵條一根一根拆開來，都還是能用的：

- **VTube Studio 串接** — 做完了，可能會貢獻給開源專案 AIRI
- **記憶系統**
- **強化學習**
- **好感度系統**
- 一整套自己的控制面板

`⏸ 停工` · 之後會把能用的零件拆出來，給新專案用。
後來的 ai-hub 流水線，某種程度上就是為了不要再煮出一盤麵而生的。

---

## 🧪 實驗室（構想中）

- **身體與大腦的內耗** — 一個會餓、會痛、不會說話的身體（SNN），配一顆理性的 LLM 大腦。
  兩邊不是控制，而是透過只有彼此懂的 0/1 暗號「商量」。會不會演化出暗號？會不會說謊？
  打算住在生態缸的地下室裡做。
- **控制室** — 打開它就代表「開工」的個人工作台，科幻控制室風格，中間養著一缸草履蟲。
- **文明宇宙** — 還在腦子裡。

## 🛠 常碰的東西

![Rust](https://img.shields.io/badge/Rust-000?logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Godot](https://img.shields.io/badge/Godot-478CBF?logo=godotengine&logoColor=white)
![WebGPU](https://img.shields.io/badge/wgpu-005A9C?logo=webgpu&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?logo=archlinux&logoColor=white)

本地 LLM · ComfyUI · 逆向工程（拆開、看懂、照自己的方式重做）

---

<sub>一次只做一個專案，慢慢來。</sub>
