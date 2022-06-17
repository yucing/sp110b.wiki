# 參考資料
* [維基百科-FTP](https://zh.wikipedia.org/zh-tw/%E6%96%87%E4%BB%B6%E4%BC%A0%E8%BE%93%E5%8D%8F%E8%AE%AE)
* [維基百科-Client-server model](https://zh.wikipedia.org/zh-tw/%E4%B8%BB%E5%BE%9E%E5%BC%8F%E6%9E%B6%E6%A7%8B)
* [維基百科-對等網路](https://zh.wikipedia.org/zh-tw/%E5%B0%8D%E7%AD%89%E7%B6%B2%E8%B7%AF)
* [什麼是FTP?](http://www.ftpserver.tw/ftp.html)
* [什麼是FTP?](https://experience.dropbox.com/zh-tw/resources/what-is-ftp)

# FTP (File Transfer Protocol) 檔案傳輸協定
* 「8位元」的客戶端-伺服器端協定
* 用於「客戶端」和「伺服器」間檔案傳輸的應用層協定
* 能操作任何類型的檔案而不需進一步處理
> * 高延遲
* 主從式架構 Client-server model

# 歷史
* 由 Abhay Bhushan 編寫, 並於1971年4月16日作為RFC 114發布
* 1980年, FTP 才在TCP/IP的前身NCP上執行
* 該協定先被TCP/IP版本, RFC 765 取代，後來又被 RFC 959所取代

# FTP 服務
* port number : 20 / 21
> 1. 20 : 客戶端和伺服器之間傳輸資料流
> 2. 21 : 傳輸控制流, 而且是命令通向FTP伺服器的進口

# FTP 實現目標
* 檔案共享
* 間接或隱式的使用遠端電腦
* 向使用者封鎖不同主機中各種檔案儲存系統（File system）的細節
* 可靠和高效的傳輸資料

# FTP 主動和被動模式
* 主動模式 : 要求客戶端和伺服器端同時打開並且監聽一個埠以建立連接
> * 因防火牆可能導致發生問題
> > * 創立被動模式
*  被動模式 : 只要求伺服器端產生一個監聽相應埠的行程
> * 解決防火牆問題

# 主從式架構 Client-server model
* 將客戶端與伺服器端區分開
* 每個客戶端軟體都可向伺服器或應用程式伺服器發出請求
* 常見例子 : 網際網路上用的網頁

# 主從式特徵
## 伺服器端
* 被動角色
* 等待使用者請求
* 處理請求並傳回結果
## 客戶端
* 主動角色
* 發送請求
* 等待直到回應

# FTP 優點
* 同時傳輸多個檔案
* 連線中斷後恢復檔案傳輸
* 排定傳輸作業
# FTP 缺點
* 安全性不足

# 對等網路 peer-to-peer (P2P)
* 去中心化、依靠使用者群交換資訊的網路體制
* 減低網路傳輸中的節點, 降低資料遺失的風險
* 常見例子 : 比特幣

# Client-server module v.s P2P

~ | Client-server module | P2P
---- | ---- | ----
角色 | 客戶端和伺服器端分開 | 可同時扮演客戶端跟伺服器端
