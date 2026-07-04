# TaBrowser-Kernel

TaBrowser 指紋瀏覽器的內核(自編 Chromium)發布倉庫。

安裝檔本身不含內核。TaBrowser 首次啟動時會讀取本倉庫的 `kernel-manifest.json`,
從對應的 Release 下載內核 zip,校驗 sha256 後解壓到 `~/.tabrowser/kernel/<version>/` 使用。

## 檔案

- `kernel-manifest.json` — 當前應提供的內核版本、下載網址、sha256、大小。
  換內核只需更新此檔並發一個新 Release,不必重編 TaBrowser。

## 內核 zip 內容

精簡後的 Chromium runtime(chrome.exe 於 zip 根層),已剔除建構中間產物,
只保留啟動所需檔案(chrome.dll、paks、locales、ANGLE/SwiftShader、VC runtime、
版本 manifest、WidevineCdm 等),解壓即可執行。

## 版本

| 版本 | Chromium | 說明 |
|------|----------|------|
| 149.0.7827.103 | 149 | 純 Chromium 149 自編 + 指紋套件,過 CreepJS lies=0 |
