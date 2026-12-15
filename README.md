# cutidote-config

Cutidote 桌面程式讀取的伺服器網址設定檔。程式只在啟動時與連不上伺服器時讀一次 `server.json`。

## 更新網址

在這個資料夾裡執行（會直接寫出 `server.json`）：

```
node ../tools/server-config/index.mjs sign <私鑰路徑> https://新的網址
```

然後 commit 並 push。幾分鐘內各台程式就會改連新網址。

`server.json` 有簽章，只有持有私鑰的人簽出來的才會被採用。私鑰不在這個 repo 裡。
