# 翊禎的HR小幫手｜HR Buddy

網頁放在 GitHub Pages，資料存在 Firebase（Firestore），登入後才能讀寫。公司電腦、家裡電腦用同一個網址、同一組帳號，資料即時同步。

## 檔案
- `index.html`：整個網頁（含 Firebase 設定 `FC`）
- `firestore.rules`：資料庫安全規則（貼到 Firebase 主控台）

## 資料存在哪裡
Firestore 路徑都在 `users/{你的 uid}/` 底下：
- `jobs/{id}`、`cands/{id}`：職缺、人選，一筆一份文件
- `meta/main`：題庫、題本、編制、異動、例行工作、差勤、專案
- `files/{id}`：履歷檔（切塊存放，單檔上限 5MB）
- `backups/bk-YYYYMMDD`：每天第一次開啟時自動備份，保留 30 份（「備份」頁可下載）

## 注意
- `index.html` 裡的 Firebase apiKey 公開是正常的，真正擋住別人的是登入與安全規則。
- 履歷與面試備註屬於個資，請只在受信任的電腦登入，用完公用電腦要按「登出」。
