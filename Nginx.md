# [設定HTTPS](https://blog.gtwang.org/linux/nginx-create-and-install-ssl-certificate-on-ubuntu-linux/)

+ 安裝nginx
+ 建立放置憑證的目錄
```
sudo mkdir /etc/nginx/ssl
```

+ 使用 openssl 產生自行簽署的 SSL 憑證

```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/ssl/nginx.key -out /etc/nginx/ssl/nginx.crt
```

+ 填寫基本資料
```
Country Name (2 letter code) [AU]:TW - 1
State or Province Name (full name) [Some-State]:Taiwan - 2
Locality Name (eg, city) []:Taipei - 3
Organization Name (eg, company) [Internet Widgits Pty Ltd]:My Company - 4
Organizational Unit Name (eg, section) []:My Unit - 5
Common Name (e.g. server FQDN or YOUR name) []:myhost.gtwang.org - 6
Email Address []:user@gtwang.org - 7

1 國家代碼，台灣就填 TW。

2 州或省，台灣就填 Taiwan。

3 城市，例如台北就填 Taipei。

4 公司名稱。

5 部門名稱。

6 伺服器的 FQDN，這個一定要填寫正確，如果沒有申請網域名稱的話，也可以用 IP 位址替代。

7 E-mail 信箱。
```