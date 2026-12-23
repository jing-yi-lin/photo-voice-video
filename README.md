# 圖片配音影片

匯入圖片，替每張圖寫旁白、加上配音音檔和字幕，在瀏覽器裡輸出成影片。

- 使用 Google 登入後才能進入
- 影片可以下載到電腦，或存到登入者自己的 Google Drive
- 圖片和音檔只留在使用者的瀏覽器裡

## 設定 Google 登入

1. 在 Google Cloud Console 啟用 Google Drive API，並設定 OAuth 同意畫面。
2. 建立「網頁應用程式」的 OAuth 用戶端 ID，已授權的 JavaScript 來源填入 `https://jing-yi-lin.github.io`。
3. 用戶端 ID 已填在 `index.html` 的 `GOOGLE_CLIENT_ID`，更換時改這裡。不需要用戶端密鑰，也不要把密鑰放進這個 repo。

輸出 MP4 請使用新版的電腦版 Chrome 或 Edge。
