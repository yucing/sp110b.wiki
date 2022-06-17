# 參考網址
* [解說 FTP](https://blog.miniasp.com/post/2008/06/29/FTP-Protocol-Definitive-Explanation)

# FTP 傳輸
* 建立至少 2 個 port 來建立網路通道
## 指令通道 Command Channel
* 預設 port 21 建立連線
* 傳輸 FTP 指令
## 資料通道 Data Channel
* 預設 port 20 
* 因選擇「連線模式」不同而不同

# FTP Client
* 建立連線時都會下 PORT 或 PASV 指令
```
指令 : PASV
回應 : ...
```
* 指令傳輸資料時, 都會建立一次 data connection, 包含取得遠端的檔案清單時回傳的檔案列表、下載檔案、上傳檔案