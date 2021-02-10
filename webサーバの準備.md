### webサーバの準備
Macの場合、apache2が対象となる。
apache2用の設定ファイルは以下に置かれているので、これらを書き換える必要がある。

> /private/etc/apache2

### SSLの証明書準備
https通信をする場合、SSLの証明書を作る必要がある。<br/>

#### SSLの証明書フォルダの作成

このファイルの置き場はどこでもいいが、一般的にはapache2用の設定ファイルを置くフォルダを利用する。<br/>
SSLの証明書は、この中に専用ディレクトリとして'ssl'というフォルダを作成し、その中に置くのが一般的。'ssl'というフォルダ名は別の名前でもいい。
```
$ sudo mkdir /private/etc/apache2/ssl
```
#### SSLの秘密鍵・証明書の作成
最初に秘密鍵localhost.keyを作り、そこから証明書localhost.crtを作る。<br/>
ドメインを使って管理している場合は、この```localhost```を、そのドメイン名にする。
```
$ sudo openssl genrsa -out /private/etc/apache2/ssl/localhost.key 2048
$ sudo openssl req -new -x509 -key /private/etc/apache2/ssl/localhost.key -out /private/etc/apache2/ssl/localhost.crt -days 3650 -subj /CN=localhost
```
信頼のおける証明書発行局から、もらわない証明書は、なんの証明にもならない。
その点で言うと、ここで作成した証明書は偽物。ただし、自分でそれを承知で使う分には問題ない。偽物と承知で使っていることをMacのシステムにも知らせるためには以下のキーチェーンへの登録を行う。
```
$ sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain /private/etc/apache2/ssl/localhost.crt
```

#### SSLの証明書をapache2に使わせる
apache2用の設定ファイルを設定する。
> /private/etc/apache2/httpd.conf
コメントになっている以下の行を有効にする
```
LoadModule socache_shmcb_module libexec/apache2/mod_socache_shmcb.so
LoadModule ssl_module libexec/apache2/mod_ssl.so
Include /private/etc/apache2/extra/httpd-ssl.conf
```
そして、上記Include文で指定されているファイル
> /private/etc/apache2/extra/httpd-ssl.conf
に、先ほど作った秘密鍵と証明書を設定する。
```
SSLCertificateFile "/private/etc/apache2/server.crt"
SSLCertificateKeyFile "/etc/apache2/ssl/server.key"
```
を
```
SSLCertificateFile "/private/etc/apache2/ssl/localhost.crt"
SSLCertificateKeyFile "/private/etc/apache2/ssl/localhost.key"
```
追加で
```
ServerName localhost
LoadModule vhost_alias_module libexec/apache2/mod_vhost_alias.so
```
#### バーチャルホストの設定

> /private/etc/apache2/extra/httpd-vhosts.conf
以下を追加
```
<VirtualHost *:443>
   ServerName localhost
   DocumentRoot "/Users/ユーザ名/Sites/ssl"

   SSLEngine on
   SSLCipherSuite ALL:!ADH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
   SSLCertificateFile /etc/apache2/ssl/localhost.crt
   SSLCertificateKeyFile /etc/apache2/ssl/localhost.key

   <Directory "/Users/ユーザ名/Sites/ssl">
       Options Indexes FollowSymLinks
       AllowOverride All
       Order allow, deny
       Allow from all
       Require all granted
   </Directory>
</VirtualHost>
```