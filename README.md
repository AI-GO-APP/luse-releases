# RiiCH releases

RiiCH 的安裝檔與自動更新檔。程式碼在另一個 repo。

- 安裝：到 Releases 下載最新的安裝檔。
  - Windows：`RiiCH-win-Setup.exe`。
  - Mac（Apple 晶片）：`RiiCH-osx-Setup.pkg`。安裝檔還沒有 Apple 簽章，第一次打開會被擋下，到「系統設定 → 隱私權與安全性」按「仍要打開」。更新後第一次開啟如果問「RiiCH 要使用鑰匙圈」，按「永遠允許」。Intel Mac 不支援。
- 已安裝的 RiiCH 會自己檢查並下載更新。Windows 與 Mac 的版本號共用；某個平台沒有出的版本號，那個平台就跳過。
- `policy.json`：最低可用版本。低於這個版本的 RiiCH 會停止連線、只留「更新」。
