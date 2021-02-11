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

#### https通信ができるようapache2設定ファイルを書き換える
apache2設定ファイルは以下のコマンドで書き換える。
```
sudo vi /private/etc/apache2/httpd.conf
```
使っている`sudo`や`vi`といったunixコマンドの説明は省く。この後使う`vi`なども同様。
linux sudo、linux コマンド、linux vi、などで検索すれば良い。

以下を探してコメントを外す（行の先頭に`#`があるとコメント文とみなされるので、`#`を削除する。これをコメントを外すという）。
```
LoadModule socache_shmcb_module libexec/apache2/mod_socache_shmcb.so
LoadModule ssl_module libexec/apache2/mod_ssl.so
Include /private/etc/apache2/extra/httpd-ssl.conf
```
次に、上記Include文で指定されているファイル
> /private/etc/apache2/extra/httpd-ssl.conf

の内容を以下のコマンドで確認。
```
sudo vi /private/etc/apache2/extra/httpd-ssl.conf
```
最低限、以下の3つの記述が必要。
```
ServerName www.example.com:443
SSLCertificateFile "/private/etc/apache2/server.crt"
SSLCertificateKeyFile "/private/etc/apache2/server.key"
```
また`ServerName`については
```
ServerName localhost:443
```
に変更。

### SSLの秘密鍵・証明書準備
https通信をする場合、SSLの証明書ファイルを用意する必要がある。<br/>
これが、先の`httpd-ssl.conf`で`SSLCertificateFile`、`SSLCertificateKeyFile`に指定されていたファイル。
初期状態では`/private/etc/apache2/`ディレクトリ内に、このファイルは存在しないので、自分で用意する必要がある。

#### SSLの秘密鍵・証明書の作成
`SSLCertificateFile`、`SSLCertificateKeyFile`に指定するファイルの場所や名前は任意。
ここでは、そのまま`/private/etc/apache2/server.key`、`/private/etc/apache2/server.crt`を作ることにする。

だが、もし、webサーバにドメインをつけているなら、そのドメイン名と同じにするのが管理しやすくて良い。<br/>
ここでは、自分のマシンを意味するドメイン名`localhost`を指定する前提で説明を進める。<br/>
最初に秘密鍵`server.key`を作り、そこから証明書`server.crt`を作る。<br/>
まずは、以下のコマンドで秘密鍵`server.key`を作成。
```
sudo openssl genrsa -out /private/etc/apache2/server.key 2048
```
次に、以下のコマンドで作成された秘密鍵`server.key `から証明書`server.crt`を作る。
```
sudo openssl req -new -x509 -key /private/etc/apache2/server.key -out /private/etc/apache2/server.crt -days 3650 -subj /CN=localhost
```
この際、Common Name（コモンネーム）の指定が重要。ここでは
```
CN=localhost
```
としているが、これはhttps:通信時に、URLのドメイン名と対応することになる。
```
https://localhost
```
と指定したドメイン用の証明書となる。

秘密鍵に`.key`、証明書に`.crt`という拡張子をつけるのは慣例。

##### 証明書について
公的な証明書発行局から発行されたものではない証明書は、実質なんの証明にもならない。その点で言うと、ここで作成した証明書は偽物。<br/>
自分でそれを承知で使う分には問題ないわけだが、macOSにはわからない。偽物と承知で使っていることをmacOSにも知らせるためには以下のキーチェーンへの登録を行う。ただ、これをしてもSafariやChromeは、公的な証明書ではないが大丈夫かと聞いてくる。加えてsafariの場合は、プライベートウィンドウでの表示でないと先に進めない。
```
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain /private/etc/apache2/server.crt
```
無料で使える公的な証明書発行局ではLet's Encryptが有名。

https://letsencrypt.org/ja/

### webサーバの起動・再起動
webサーバは以下のコマンドで起動する。
```
sudo apachectl start
```
起動中に設定ファイルを書き換えた場合は、以下のコマンドで再起動する。
```
sudo apachectl restart
```
設定ファイルに記述ミスがないか調べたい場合は以下のコマンドを実行。
```
sudo apachectl configtest
```
以上で作業は完了。

### バーチャルドメインの設定
組み込みの`localhost`以外の名前で読み込みたい場合、例えば
```
https://wxy
```
と指定して自分のサーバーが参照されるようにするには
```
wxy
```
を設定ファイル`/etc/hosts`を書き換えてドメイン名としてmacOSに登録する必要がある。
以下のコマンド
```
sudo vi /etc/hosts 
```
で、最終行に
```
127.0.0.1       wxy
```
を追加する。

次にapache2用の設定ファイル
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
#### SSLの秘密鍵・証明書の置き場の作成
https:通信はドメイン名ごとの秘密鍵・証明書が必要になる。先程と同じように作成する。
このファイルの置き場はどこでもいいが`apache2`用の設定ファイルと同階層に専用ディレクトリを作成し、その中に置くのが無難。
ディレクトリ名は任意、ここでは`ssl`とする。
```
sudo mkdir /private/etc/apache2/ssl
```
ファイル名はドメイン名を使うのが管理しやすくておすすめ。
ドメイン名が
```
wxy
```
なら、次のようになる
```
sudo openssl genrsa -out /private/etc/apache2/ssl/wxy.key 2048
sudo openssl req -new -x509 -key /private/etc/apache2/ssl/wxy.key -out /private/etc/apache2/ssl/wxy.crt -days 3650 -subj /CN=wxy
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain /private/etc/apache2/ssl/wxy.crt
```

次に
> /private/etc/apache2/extra/httpd-vhosts.conf

に以下を
```
sudo vi /private/etc/apache2/extra/httpd-vhosts.conf
```
で追加する。
公開したいディレクトリを
```
/Library/WebServer/Documents
```
としているが、別のディレクトリを指定することも可能。
```
<VirtualHost *:443>
   ServerName wxy
   DocumentRoot "/Library/WebServer/Documents"

   SSLEngine on
   SSLCipherSuite ALL:!ADH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP:+eNULL
   SSLCertificateFile /private/etc/apache2/ssl/wxy.crt
   SSLCertificateKeyFile /private/etc/apache2/ssl/wxy.key

   <Directory "/Library/WebServer/Documents">
       Options Indexes FollowSymLinks
       AllowOverride All
       Order allow,deny
       Allow from all
       Require all granted
   </Directory>
</VirtualHost>
```

