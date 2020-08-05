### MAMPのインストール<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">

https://qiita.com/kuro-wassan/items/1cb32995acc07a4b4cc6

**最新のMAMPではWeb ServerにNginxが使われるようになっていますが、設定でApacheを使うように変更してください。**  
Apacheではデフォルトでhtdocs以下のファイル一覧が表示できるようになっています。  

アプリケーションに「MAMP」と「MAMP PRO」がインストールされますが、使うのは「MAMP」フォルダの「MAMP」です。  
「MAMP PRO」はゴミ箱に移動しても構いません。  

### Visual Studio Code(VS Code)のインストール<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">

[Visual Studio Codeのサイト](https://code.visualstudio.com/)の「Download for Mac」でダウンロードしてインストールします。  
インストール後にこちらの [VS Code関連のTips](https://github.com/tech-is/student-wiki/wiki/VS-Code関連のTips) を参考に初期設定を行います。

### phpファイルの作成・編集<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">

Visual Studio Codeを起動して `/Applications/MAMP/htdocs/` フォルダを開いてphpファイルを作成・編集します。
- 例）phpinfo.phpファイルを作成し、プログラムを実行してみる
    - Visual Studio Codeから`/Applications/MAMP/htdocs/` フォルダを開きます（[参考](https://github.com/tech-is/student-wiki/wiki/Mac関連のTips#visual-studio-codeで任意のフォルダを開く)）
    - 新規ファイル `phpinfo.php` を作成し、以下を入力して保存します
      ```
      <?php
      phpinfo();
      ?>
      ```
    - [http://localhost/phpinfo.php](http://localhost/phpinfo.php) でアクセスし、プログラムの結果が表示されることを確認できれば、環境構築は完了となります

### XDebugの設定<img width="35" alt="任意" src="https://user-images.githubusercontent.com/58512836/71432434-00d95780-271d-11ea-8a25-9f987a73156c.png">

PHPを勉強していくにつれて、書いたプログラムが何故か動かないということが結構出てくると思います。  
その原因を特定するためにデバッグという作業を行うのですが、PHPをデバッグするための設定です。  
必要になった地点で設定するので構いません。  

詳細は、[XDebugの設定](XDebugの設定) を参照してください。