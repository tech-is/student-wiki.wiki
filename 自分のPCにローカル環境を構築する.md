### windowsの場合
apache+php+mysql 等が一気にインストールでき、管理も簡単なソフトウェアがあります。  
こちらをインストールしてください。  
**https://www.apachefriends.org/jp/index.html**  

### Macの場合
Macの場合はおおよその場合、既にapacheとphpはすでに入ってます。 
ですので別にmysqlだけインストールする必要があるのですがそのためにまずmacでパッケージを管理するツール「Homebrew」を入れます。 

* Homebrewのインストール(そのままコピーして貼り付け)
```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
* 続いてmysqlをインストール
```
brew install mysql
```
> MySQL 8.0の`caching_sha2_password`認証方式にPHPがまだ対応していないため、従来の認証方式に変更します。  
> 設定ファイルを開きます。
> ```
> open -e /usr/local/etc/my.cnf
> ```
> 末尾に以下を追加します。将来PHPが対応すれば、この操作は不要となります。
> ```
> default_authentication_plugin=mysql_native_password
> ```
* MySQLの起動
```
brew services start mysql
```