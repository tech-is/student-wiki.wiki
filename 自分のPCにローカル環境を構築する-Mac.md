### MAMPのインストール<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">

https://qiita.com/kuro-wassan/items/1cb32995acc07a4b4cc6

> アプリケーションに「MAMP」と「MAMP PRO」がインストールされますが、使うのは「MAMP」フォルダの「MAMP」です。  
> 「MAMP PRO」はゴミ箱に移動しても構いません。

### Visual Studio Code(VS Code)のインストール<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">

[Visual Studio Codeのサイト](https://code.visualstudio.com/)の「Download for Mac」でダウンロードしてインストールします

### phpファイルの作成・編集<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">

Visual Studio Codeを起動して `/Applications/MAMP/htdocs/` フォルダを開いてphpファイルを作成・編集します。
- 例）test.phpファイルを作成し、プログラムを実行してみる
    - Visual Studio Codeから`/Applications/MAMP/htdocs/` フォルダを開きます（[参考](https://github.com/tech-is/student-wiki/wiki/Mac関連Tips#visual-studio-codeで任意のフォルダを開く)）
    - 新規ファイル `test.php` を作成し、以下を入力して保存します
  ```
  <?php
  phpinfo();
  ?>
  ```
    - [http://localhost/test.php](http://localhost/test.php) でアクセスし、プログラムの結果が表示されることを確認できれば、環境構築は完了となります

### XDebugの設定<img width="35" alt="任意" src="https://user-images.githubusercontent.com/58512836/71432434-00d95780-271d-11ea-8a25-9f987a73156c.png">

PHPを勉強していくにつれて、書いたプログラムが何故か動かないということが結構出てくると思います。  
その原因を特定するためにデバッグという作業を行うのですが、PHPをデバッグするための設定です。  
必要になった地点で設定するので構いません。

1. [http://localhost/test.php](http://localhost/test.php) でアクセスし、`php.ini` で検索して場所を特定します
1. Visual Studio Codeを起動して `php.ini` を開きます（[参考](https://github.com/tech-is/student-wiki/wiki/Mac関連Tips#visual-studio-codeで任意のフォルダを開く)）
1. 末尾にある `;zend_extension=` で始まる行の `;` を削除します
1. 末尾に次の2行を追加します
    ```
    xdebug.remote_enable=1
    xdebug.remote_autostart=1
    ```
1. 機能拡張タブ(表示 -> 機能拡張)で `PHP Debug` をインストールします
1. 実行タブ(表示 -> 実行)で `launch.json ファイルを作成します` をクリック、続いて `PHP` を選択します
1. TODO: 作成途中
