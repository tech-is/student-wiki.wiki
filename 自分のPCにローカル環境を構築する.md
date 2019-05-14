## windowsの場合
apache+php+mysql 等が一気にインストールでき、管理も簡単なソフトウェアがあります。  
こちらをインストールしてください。  
**https://www.apachefriends.org/jp/index.html**  

## Macの場合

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
2. パスを通します
```
echo 'export PATH="$PATH:/Applications/Visual Studio Code.app/Contents/Resources/app/bin"' >> ~/.bash_profile
```
3. 変更を反映させるために、ターミナルを再起動します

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