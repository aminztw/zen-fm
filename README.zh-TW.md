# ZenFM Kindle 版

[English](README.md) · [此分支的發佈頁面](https://github.com/aminztw/zen-fm/releases) · [原始專案](https://github.com/xZenLabs/zen-fm)

ZenFM 是 KOReader 的檔案管理外掛。啟動後，可以用同一個區域網路上的電腦或手機瀏覽、上傳和下載閱讀器上的檔案。這份指南適用於 `aminztw/zen-fm` 的 Kindle 版。

## 安裝到 Kindle

1. 取得對應版本的 `ZenFM-koreader-ereader-<版本>.zip` 並解壓縮。
2. 如果 Kindle 已安裝 ZenFM，請先停止 ZenFM，再退出 KOReader。
3. 用 USB 連接 Kindle，把整個 `zenfm.koplugin` 資料夾放到 Kindle 的 `koreader/plugins/`。Mac 若無法在 Finder 掛載 Kindle，可以用 OpenMTP 傳輸。
4. 拔除 USB，開啟 KOReader，在檔案瀏覽器的 ZenFM 選單選擇「啟動 ZenFM」。用同一個區域網路上的裝置開啟畫面顯示的網址。

更新外掛時，可以先備份舊的 `zenfm.koplugin`。原有設定位於 `koreader/settings/ZenFM/`，只需替換外掛資料夾。

## 使用台灣繁中

- **KOReader 外掛**跟隨 KOReader 的介面語言。請在 KOReader 選擇台灣正體中文。
- **Web 介面**登入後，在「設定」的「語言」欄選擇台灣繁中（`zh-TW`），再儲存設定。

## 內建更新（OTA）

首次從原專案切換到此版本時，請手動安裝此 fork 的 ZIP。重新開啟 KOReader 後，到 ZenFM 的「更新」選單，確認「外掛更新來源」顯示 `aminztw/zen-fm`。

| 裝置設定 | 可以收到的更新 |
| --- | --- |
| 測試版更新關閉 | 正式版，例如 `v1.2.3` |
| 測試版更新開啟 | 正式版及標記為 Pre-release 的測試版，例如 `v1.2.3-aminztw.1` |

更新器會挑選版本較新的相容套件，下載後核對 SHA-256。用於 OTA 的 GitHub 標籤、外掛版本與 ZIP 檔名必須對應。例如 `v1.2.3-aminztw.1` 對應套件版本 `1.2.3-aminztw.1` 和檔名 `ZenFM-koreader-ereader-1.2.3-aminztw.1.zip`。GitHub Release 草稿不會出現在 OTA。

## 啟動失敗時

如果出現「無法寫入接收資料夾」，請在 ZenFM 選單選擇已存在且可寫入的資料夾，例如 `/mnt/us/documents/Downloads`，再啟動 ZenFM。Kindle 上的 `/mnt` 是系統掛載位置，在部分裝置上無法寫入。

若問題仍在，可透過 USB 讀取 Kindle 上的 `koreader/crash.log`，找最近一次啟動時以 `ZenFM:` 標記的訊息。

## 授權

ZenFM 採用 [AGPL-3.0](LICENSE)。第三方來源與聲明見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
