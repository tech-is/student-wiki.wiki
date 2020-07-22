### MAMPのインストール<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">

https://qiita.com/kuro-wassan/items/1cb32995acc07a4b4cc6

> アプリケーションに「MAMP」と「MAMP PRO」がインストールされますが、使うのは「MAMP」フォルダの下の「MAMP」です。  
> 「MAMP PRO」はゴミ箱に移動しても構いません。

### Visual Studio Codeのインストール<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">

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