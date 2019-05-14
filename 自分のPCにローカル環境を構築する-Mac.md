ターミナルを起動して以下のインストールを行います。

### XCode Command Line Toolsのインストール

```
xcode-select --install
```

### Homebrewのインストール

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### Visual Studio Codeのインストール

1. [Visual Studio Codeのサイト](https://code.visualstudio.com/)の「Download for Mac」でダウンロードしてインストールします
2. ターミナルから起動できるように、パスを通します
```
echo 'export PATH="$PATH:/Applications/Visual Studio Code.app/Contents/Resources/app/bin"' >> ~/.bash_profile
```
3. 変更を反映させるために、ターミナルを再起動します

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

[http://localhost:8080/](http://localhost:8080/) にアクセスして「It works!」と表示されることを確認します。

> ポート番号を80にするには、サーバーを`sudo`付きで起動する必要があります。  
> 変更する場合の設定方法は「apache ポート番号」でググって調べてみましょう。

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
> 使い方は「MySQL Workbench 使い方」などでググって調べてみましょう。

### phpファイルの作成・編集

デフォルトでDocumentRootフォルダは `/usr/local/var/www` となっています。  
次でvscodeを起動してphpファイルを作成・編集します。
```
code /usr/local/var/www
```