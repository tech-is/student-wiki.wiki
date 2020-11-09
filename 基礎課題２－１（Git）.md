### ２－１－１．paizaラーニング（難易度：★★☆☆☆）<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">
* paizaラーニング「Git入門編」、「シェルコマンド入門編」、「Linux入門編」を実施してください。
    - URL：[https://paiza.jp/for_teams](https://paiza.jp/for_teams)

### ２－１－２．以下を参考にgit環境構築を行う（難易度：★★☆☆☆）<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">

#### gitのインストール(Windowsのみ)

> Macはデフォルトでインストールされているのでスキップしてよい

[https://gitforwindows.org/](https://gitforwindows.org/) からダウンロードしてインストールする。  
基本デフォルトのままで良いが、トラブル発生を軽減するために、以下は変更を推奨する。
- Adjusting your PATH environment
    - 「Use Git from Git Bash only」を選ぶ
    - デフォルトだとPATH環境変数に追加されるが、不用意にPATHを汚さない方が気持ちよいため
- Choosing HTTPS transport backend
    - 「Use the OpenSSL library」を選ぶ
    - OpenSSLと依存するライブラリを増やすより、Windowsの機能を使うほうが安心なため
- Configuring the line editing conversions
    - 「Checkout as-is commit as-is」を選ぶ
    - チェックアウトやコミット時に改行コードを変換しないようにするため

#### TortoiseGitのインストール(任意：Windowsのみ)

> gitのGUIクライアント。使いやすいため、Windowsユーザーならインストールを推奨する

1. [https://tortoisegit.org/download/](https://tortoisegit.org/download/) から64bit版をダウンロードしてインストールする
1. 同じページからLanguage PacksのJapaneseの64bit版をダウンロードしてインストールする
> 参考：[[ローカルにgitを入れる]]

#### git初期設定

> Windowsはスタートメニューから「Git Bash」、MacはSpotlightなどから「ターミナル」を起動して設定する

```
git config --global user.name "githubに登録したユーザー名"
git config --global user.email "githubに登録したユーザー名@users.noreply.github.com"
```

- `user.name`は任意の名前で良いが、githubのユーザー名にすると悩まなくて良い。
- `user.email`はコミットした人の判別に使われる。  
登録したアドレスは漏れるため、`@users.noreply.github.com` のダミーアドレスが使用でき、この方が安全。

### ２－１－３．以下を参考にコマンドを頭に入れる（難易度：★★☆☆☆）<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">
[gitコマンド集](gitコマンド集) 
- [gitブランチの作り方](http://jazzmaster0601.hatenablog.com/entry/2014/12/08/193202)  

