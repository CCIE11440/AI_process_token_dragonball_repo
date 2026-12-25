# 額度算力統計表（七龍珠版 Q 版）Common

一個 Q 版動畫風的 AI 額度／算力統計表靜態網頁：龜派氣功長條圖、龍珠雷達圓餅圖、8 隻小神龍一排、賽亞人型態背景。Common 版只含**範例數據**（已用 42%、剩餘 58%），沒有任何個人額度、帳號或日期資料，適合公開分享。

## 一鍵開啟（不用安裝）

- GitHub Pages（repo 啟用 Pages 後）：<https://ccie11440.github.io/AI_process_token_dragonball_repo/>
- 本機：下載 ZIP 或 clone 後，直接用瀏覽器開啟 `index.html` 即可，不需伺服器、不需 build。

```bash
git clone https://github.com/CCIE11440/AI_process_token_dragonball_repo.git
cd AI_process_token_dragonball_repo
# 用瀏覽器開啟 index.html，或：
python3 -m http.server 8000   # 然後開 http://localhost:8000
```

## 啟用 GitHub Pages（repo 擁有者一次設定）

1. 開 repo → **Settings → Pages**
2. Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save
3. 約一分鐘後，網址 `https://ccie11440.github.io/AI_process_token_dragonball_repo/` 即可公開開啟，分享這個連結就好。

## 裝進自己的 Muse Space

把這個 repo 連結貼給你的 Muse，說：「照這個 repo 建一個 Space，名稱『額度算力統計表(七龍珠版Q版)』，數據換成我的。」Muse 會用 `index.html` 與 `assets/` 重建；之後只要更新數字即可。

## 改成自己的數據

所有數字都在 `index.html` 裡，搜尋範例值替換：

| 範例值 | 意義 |
|---|---|
| `42%` / `58%` | 已用／剩餘百分比 |
| `18 → 32 → 42` | 趨勢 |
| `4/10` | 影片生成用量範例 |
| `38G/100G` | 磁碟用量範例 |
| `週一 09:00` | 重置時間範例 |

注意：長條圖寬度等 CSS 也用了 `.42` 之類比例，改百分比時一併搜尋 `42` 與 `.42` 同步調整。

## 結構

```
index.html      # 主頁（樣式與數據都在這裡）
icon.webp       # 圖示
assets/         # Q 版角色、8 隻神龍、背景、步道 logo
```

頁尾置中為「跟著C爸走步道」logo 與官網連結：<https://ccie11440.github.io/taipei-trails-podcast/>

## 說明

- 角色與背景為 AI 生成的原創 Q 版插圖，非官方素材；本專案為粉絲致敬作品，與原作權利人無關。
- 範例數據僅供示範，請勿把個人額度、帳號資訊 commit 進公開 repo。
