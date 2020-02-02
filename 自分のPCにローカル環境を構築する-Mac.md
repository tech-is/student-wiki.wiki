### MAMPのインストール<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">

https://qiita.com/kuro-wassan/items/1cb32995acc07a4b4cc6

### Visual Studio Codeのインストール<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">

[Visual Studio Codeのサイト](https://code.visualstudio.com/)の「Download for Mac」でダウンロードしてインストールします

### phpファイルの作成・編集<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">

Visual Studio Codeを起動して `/Applications/MAMP/htdocs/` フォルダを開いてphpファイルを作成・編集します。
- 例）test.phpファイルを作成し、プログラムを実行してみる。
    - Visual Studio Codeから`/Applications/MAMP/htdocs/` フォルダを開き、新規ファイル（test.php）を作成します。
    - test.phpファイルを追加して以下を入力し保存します。
  ```
  <?php
  phpinfo();
  ?>
  ```
    - [http://localhost/test.php](http://localhost/test.php) でアクセスし、プログラムの結果が表示されることを確認できれば、環境構築は完了となります。