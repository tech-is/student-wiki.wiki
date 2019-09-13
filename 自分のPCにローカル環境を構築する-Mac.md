MAMP版 https://qiita.com/kuro-wassan/items/1cb32995acc07a4b4cc6

ターミナルを起動して以下のインストールを行います。

### XCode Command Line Toolsのインストール

```
xcode-select --install
```

### Visual Studio Codeのインストール

1. [Visual Studio Codeのサイト](https://code.visualstudio.com/)の「Download for Mac」でダウンロードしてインストールします
2. ターミナルから起動できるように、パスを通します
```
echo 'export PATH="$PATH:/Applications/Visual Studio Code.app/Contents/Resources/app/bin"' >> ~/.bash_profile
```
3. 変更を反映させるために、ターミナルを再起動します

### Homebrewのインストール

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### phpのインストール

```
brew install php
```

### apacheのインストール

```
brew install httpd
```

設定ファイルを開きます。
```
code /usr/local/etc/httpd/httpd.conf 
```

以下の変更を行います。
```diff
- Listen 8080
+ Listen 80
```
```diff
  <IfModule dir_module>
-     DirectoryIndex index.html
+     DirectoryIndex index.html index.php
  </IfModule>
```

末尾に以下を追加します。
```
ServerName localhost

LoadModule php7_module /usr/local/opt/php/lib/httpd/modules/libphp7.so
<FilesMatch \.php$>
    SetHandler application/x-httpd-php
</FilesMatch>
```

サーバーを起動します。
```
brew services start httpd
```

[http://localhost/](http://localhost/) にアクセスして「It works!」と表示されることを確認します。

### mysqlのインストール

```
brew install mysql
```
> MySQL 8.0の`caching_sha2_password`認証方式にPHPがまだ対応していないため、従来の認証方式に変更します。設定ファイルを開きます。
> ```
> code /usr/local/etc/my.cnf
> ```
> 末尾に以下を追加します。将来PHPが対応すれば、この操作は不要となります。
> ```
> default_authentication_plugin=mysql_native_password
> ```

MySQLを起動します
```
brew services start mysql
```

### MySQL Workbenchのインストール

MySQL公式のGUIクライアントツールです。  
[ダウンロードサイト](https://dev.mysql.com/downloads/workbench/)から入手してインストールします。  

> アカウント作成を求められますが「No thanks, just start my download.」をクリックすると作らずに入手できます。
> 使い方は「MySQL Workbench 使い方」などでググって調べみてください。

### phpファイルの作成・編集

デフォルトでDocumentRootフォルダは `/usr/local/var/www` となっています。  
次でvscodeを起動してphpファイルを作成・編集します。
```
code /usr/local/var/www
```
- 例1）[http://localhost/hoge.php](http://localhost/hoge.php) でアクセス可能なページを作成
  ```
  code  /usr/local/var/www/hoge.php
  ```
  以下を入力し保存し、アクセスする。
  ```
  <?php
  phpinfo();
  ?>
  ```
- 例2）[http://localhost/test/fuga.php](http://localhost/test/fuga.php) でアクセス可能なページを作成
  ```
  mkdir /usr/local/var/www/test
  code  /usr/local/var/www/test/fuga.php
  ```
  以下を入力し保存し、アクセスする。
  ```
  <?php
  phpinfo();
  ?>
  ```
