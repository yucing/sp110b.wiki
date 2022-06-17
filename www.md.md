# 參考資料
* [什麼是FTP](https://experience.dropbox.com/zh-tw/resources/what-is-ftp)
* [什麼是SFTP伺服器](https://www.ipswitch.com/tw/resources/best-practices/sftp-server)
* [什麼是SSH](https://codecharms.me/posts/security-ssh)
* [維基百科-CA](https://zh.wikipedia.org/zh-tw/%E8%AF%81%E4%B9%A6%E9%A2%81%E5%8F%91%E6%9C%BA%E6%9E%84)

# SFTP SSH File Transfer Protocol
* 透過安全外殼協定 SSH 資料串流來運作的獨立協定
* 可提供較高的保護層級
* port number : 22

# 什麼是 SSH ?
* 一個連線加密機制
* 提供防火牆友好和加密的通道檔案運輸使用
* 先將訊息加密後再傳送

# SSH 加密機制
* 使用 public-key cryptography 為資料流加密
## public-key
* 每一個使用者有2把鑰匙 : 公鑰 public key 和 私鑰 secret key
* 私鑰 : 電子簽名與解密, 公鑰 : 讓別人確認簽名的正確性與加密成只有自己能解密的檔案
### 例子 : 小明要傳檔案給小美
* 小明 : 公鑰 A, 私鑰 A
* 小美 : 公鑰 B, 私鑰 B
1. 小明用 私鑰A (小明的電子簽名) , 將檔案加密一次
2. 小明用 公鑰B (只有小美能看) ,再將檔案加密一次
3. 小明傳訊息給小美
4. 小美用 私鑰B (只有小美知道), 將檔案解密
5. 小美用 公鑰A (證明是小明的電子簽名), 將檔案解密
6. 小美看到訊息

# 加密演算法 RSA v.s DSA
* 皆為公鑰加密演算法 public-key encryption algorithms
## RSA Rivest-Shamir-Adleman
* 最早出現的加密演算法之一
* 之前受專利保護, 現已沒有
* 所有 SSH client 都支援 RSA
* 因為時間有點久, 使用 4096 bits 的鑰匙長度來加密, 較安全
## DSA Digital Signature Algorithm
* 鑰匙長度只能為 1024 bits
* 目前常用的還是 RSA

# SSL/TSL
* SSL 現已變成 TLS
* 建立網站與訪客之間的安全連線協定 ( Ex: 網站前面的鎖 )
## 連線
* 瀏覽器(客戶端)連上網站(伺服器端)時, 進行「握手的儀式」, 並使用 CA (Certificate Authority) 進行身分確認

# SSH v.s SSL/TLS
 
~ | SSH | TLS
---- | ---- | ----
功能 | 執行指令 | 資料傳輸
CA | 無 | 有

# Certificate Authority / CA
* 數位憑證認證機構, 也可稱電子商務認證中心
* 電子商務交易中受信任的第三方
* 承擔公鑰體系中公鑰的合法性檢驗責任
## 介紹
* 為每個使用公開金鑰的使用者發放一個數位憑證
* 使攻擊者不能偽造和篡改憑證
* 負責產生、分配並管理所有餐與網上交易的個體所需的數位憑證
* 安全電子交易的核心環節


