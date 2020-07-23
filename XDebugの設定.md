### XDebugの設定<img width="35" alt="任意" src="https://user-images.githubusercontent.com/58512836/71432434-00d95780-271d-11ea-8a25-9f987a73156c.png">

PHPの設定部分はWindowsとMacで手順が異なります。  

#### PHPの設定(Windowsの場合)

TODO: 未作成

#### PHPの設定(Macの場合)

1. [http://localhost/phpinfo.php](http://localhost/phpinfo.php) にアクセスし、`php.ini` で検索してiniファイルの場所を特定します  
表示されない場合は [こちら](phpファイルの作成・編集)  を参考に、まず `phpinfo.php` を作成してください
1. Visual Studio Codeを起動して `php.ini` を開きます（[参考](https://github.com/tech-is/student-wiki/wiki/Mac関連Tips#visual-studio-codeで任意のフォルダを開く)）
1. 末尾にある `;zend_extension=` で始まる行の `;` を削除します
1. 末尾に次の2行を追加します
    ```
    xdebug.remote_enable=1
    xdebug.remote_autostart=1
    ```
1. MAMPでサーバーを再起動（Stop Serversを押して、再びStart Serversを押す）します。

#### Visual Studio Codeの設定(Windows,Mac共通)

1. 機能拡張タブで `PHP Debug` をインストールします
1. デバッグを行いたいフォルダ（例えばhtdocsフォルダなど）を開きます
1. 実行タブで `launch.json ファイルを作成します` をクリック、続いて `PHP` を選択します

以上で準備は完了です。  
デバッグしたい場所にブレークポイントを設定（行番号の左側をクリック）して、`F5`キーでデバッグを開始します。
