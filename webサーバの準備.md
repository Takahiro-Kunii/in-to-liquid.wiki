### webサーバの準備
Macの場合、組み込みのwebサーバは`apache2`。<br/>
https通信ができるようにするには、この設定ファイルを書き換える必要がある。

`apache2`用の設定ファイルの場所はコマンド
```
httpd -V
```
で確認できる。
上記コマンドの出力情報のうち`SERVER_CONFIG_FILE`に指定されているものが設定ファイル。
```
-D SERVER_CONFIG_FILE="/private/etc/apache2/httpd.conf"
```
であれば
> /private/etc/apache2/httpd.conf

を書き換える必要がある。

### SSLの秘密鍵・証明書準備
https通信をする場合、SSLの証明書を作る必要がある。<br/>

#### SSLの秘密鍵・証明書の置き場の作成

このファイルの置き場はどこでもいいが`apache2`用の設定ファイルと同階層に専用ディレクトリを作成し、その中に置くのが無難。
ディレクトリ名は任意、ここでは`ssl`とする。
```
sudo mkdir /private/etc/apache2/ssl
```
使っている`sudo`や`mkdir`といったunixコマンドの説明は省く。この後使う`vi`なども同様。
linux sudo、linux コマンド、linux vi、などで検索すれば良い。
#### SSLの秘密鍵・証明書の作成
ファイルの名前は任意だが、もし、webサーバにドメインをつけているなら、そのドメイン名と同じにするのが管理しやすくて良い。<br/>
ここでは、自分のマシンを意味するドメイン名`localhost`を指定する前提で説明を進める。<br/>
最初に秘密鍵`localhost.key`を作り、そこから証明書`localhost.crt`を作る。<br/>
```
sudo openssl genrsa -out /private/etc/apache2/ssl/localhost.key 2048
sudo openssl req -new -x509 -key /private/etc/apache2/ssl/localhost.key -out /private/etc/apache2/ssl/localhost.crt -days 3650 -subj /CN=localhost
```
秘密鍵に`.key`、証明書に`.crt`という拡張子をつけるのは慣例。
##### 証明書について
公的な証明書発行局から発行されたものではない証明書は、実質なんの証明にもならない。その点で言うと、ここで作成した証明書は偽物。ただし、自分でそれを承知で使う分には問題ない。偽物と承知で使っていることをMacのシステムにも知らせるためには以下のキーチェーンへの登録を行う。
```
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain /private/etc/apache2/ssl/localhost.crt
```
無料で使える公的な証明書発行局ではLet's Encryptが有名。

https://letsencrypt.org/ja/

#### SSLの証明書をapache2に使わせる
そのためには最初に紹介したapache2用の設定ファイル
> /private/etc/apache2/httpd.conf

を書き換える必要がある。
```
sudo vi /private/etc/apache2/httpd.conf
```
とし、以下を探してコメントを外す（行の先頭に`#`があるとコメント文とみなされるので、`#`を削除する。これをコメントを外すという）。
```
LoadModule socache_shmcb_module libexec/apache2/mod_socache_shmcb.so
LoadModule ssl_module libexec/apache2/mod_ssl.so
Include /private/etc/apache2/extra/httpd-ssl.conf
```
次に、上記Include文で指定されているファイル
> /private/etc/apache2/extra/httpd-ssl.conf

を書き換え、先ほど作った秘密鍵と証明書ファイルをそれぞれ設定する。
```
SSLCertificateFile "/private/etc/apache2/server.crt"
SSLCertificateKeyFile "/private/etc/apache2/server.key"
```
を
```
SSLCertificateFile "/private/etc/apache2/ssl/localhost.crt"
SSLCertificateKeyFile "/private/etc/apache2/ssl/localhost.key"
```
とする。
### バーチャルホストの設定
必要かどうかは不明。
こちらもapache2用の設定ファイル
> /private/etc/apache2/httpd.conf

を書き換える。
```
sudo vi /private/etc/apache2/httpd.conf
```
とし、以下を探してコメントを外す。
```
LoadModule vhost_alias_module libexec/apache2/mod_vhost_alias.so
Include /private/etc/apache2/extra/httpd-vhosts.conf
```

次に
> /private/etc/apache2/extra/httpd-vhosts.conf

に以下を
```
sudo vi /private/etc/apache2/extra/httpd-vhosts.conf
```
で追加する。
公開したいディレクトリが
```
/Users/kunii/weblab
```
であれば

```
<VirtualHost *:443>
   ServerName localhost
   DocumentRoot "/Users/kunii/weblab"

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