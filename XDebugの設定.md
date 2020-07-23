### XDebugの設定

最近のXAMPPおよびMAMPにはxdebugが同梱されているため、比較的簡単にデバッグ環境を整えられます。  
PHPの設定部分はWindowsとMacで手順が異なります。  

#### PHPの設定(Windowsの場合)

1. `C:\xampp\php\php.ini` をVisual Studio Codeなどで開く
1. 末尾に次を追加
    ```
    [XDebug]
    zend_extension=C:\xampp\php\ext\php_xdebug.dll
    xdebug.remote_enable=1
    xdebug.remote_autostart=1
    ```
1. XAMPPのApacheを再起動する

#### PHPの設定(Macの場合)

1. [http://localhost/phpinfo.php](http://localhost/phpinfo.php) にアクセスし、`php.ini` で検索してiniファイルの場所を特定します  
表示されない場合は [こちら](phpファイルの作成・編集)  を参考に、まずphpinfo.phpファイルを作成してください
1. Visual Studio Codeを起動して `php.ini` を開きます（[参考](https://github.com/tech-is/student-wiki/wiki/Mac関連Tips#visual-studio-codeで任意のフォルダを開く)）
1. `xdebug.so` で検索して見つかった行（おそらく最終行）の先頭にある `;` を削除します
1. 直後に次の2行を追加します
    ```
    xdebug.remote_enable=1
    xdebug.remote_autostart=1
    ```
1. MAMPサーバーを再起動します

#### Visual Studio Codeの設定(Windows,Mac共通)

1. 機能拡張タブで `PHP Debug` をインストールします
1. デバッグを行いたいフォルダ（例えばhtdocsフォルダなど）を開きます
1. 実行タブで `launch.json ファイルを作成します` をクリック、続いて `PHP` を選択します

以上で準備は完了です。  
デバッグしたい場所にブレークポイントを設定（行番号の左側をクリック）して、`F5`キーでデバッグを開始します。
