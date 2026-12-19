# 走迷宮（PWA）

幫小動物走出迷宮：🐰→🥕、🐶→🦴、🐝→🌻、🐭→🧀、🐧→🐟。
迷宮用遞迴回溯（recursive backtracker）自動產生，每次都不一樣。

| 難度 | 年齡 | 格數 | 內容 |
|---|---|---|---|
| 1 彎彎小路 | 3 歲 | 4×6 | 只有一條彎路，運筆練習 |
| 2 小岔路 | 4 歲 | 5×7 | 主路 + 2 條短死路 |
| 3 找出路 | 5 歲 | 5×8 | 主路 + 3 條較長死路 |
| 4 方格迷宮 | 6 歲 | 6×9 | 完整迷宮 |
| 5 大挑戰 | 6 歲+ | 8×12 | 完整大迷宮 |

## 部署到 GitHub Pages
1. 建一個 repo（例如 `maze-game`），把這個資料夾所有檔案上傳到根目錄。
2. Settings → Pages → Source 選 `Deploy from a branch`，Branch 選 `main` / `/ (root)` → Save。
3. 約一分鐘後開 `https://<帳號>.github.io/maze-game/`。
4. iPhone：Safari 分享 →「加入主畫面」；Android：Chrome 選單 →「安裝應用程式」。

## 改版
修改後把 `sw.js` 第一行的 `maze-v1` 改成 `maze-v2`，手機重開兩次 app 就會更新。
