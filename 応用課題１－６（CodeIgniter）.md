### １－６－１．CodeIgniterの概要（難易度：★★☆☆☆）<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">
- 下記を参照し、CodeIgniterの概要を理解しましょう。

#### フレームワークとは？
フレームワークとは、１から開発するのは大変なのである程度の基礎的な仕組みを作ってくれており、アプリ開発時にはそれに乗せるような形で実装をしていく事を可能とするツール群です。PHPのフレームワークもいっぱいあるのですが一番わかりやすいと思うフレームワーク、CodeIgniterをTECH I.S.では採用しました。

#### MVCモデル
フレームワークはどのフレームワークも基本MVCモデルで構成されています。
MVCモデルとは、役割ごとにModel, View, Controllerに分割してコーディングを行うモデルです。
それぞれの役割は，

* Model --> システムの中でビジネスロジックを担当する
* View --> 表示や入出力といった処理をする
* Controller --> ユーザーの入力に基づき，ModelとViewを制御する

となっており、以下の図のような流れで処理します。  
(※厳密にいうとMVC2モデル)

![c351bee66a8db1316e2c277d444fd19c8b7210f8 2918 original](https://user-images.githubusercontent.com/49708888/59547582-0e4aa380-8f7c-11e9-8241-5e42c518cac9.png)

#### フレームワークを使うメリット
![image](https://user-images.githubusercontent.com/49708888/60318081-94b7aa00-99ac-11e9-88a3-2509f2af0af9.png)  
あともう１点はこちら  
![image](https://user-images.githubusercontent.com/49708888/60318312-85852c00-99ad-11e9-8bc7-4f0ac0783dec.png)

#### TECH I.S.では多くあるフレームワークの中で一番簡単なCodeIgniterを採用しました。
![image](https://user-images.githubusercontent.com/49708888/60318428-f4fb1b80-99ad-11e9-9ed1-680aa3886fb1.png)

### １－６－２．CodeIgniter環境構築（難易度：★★☆☆☆）<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">
- CodeIgniterを自分のPCにダウンロードしてください。
    - URL：[https://codeigniter.com/](https://codeigniter.com/)

### １－６－３．CodeIgniter移行（ひとこと掲示板）（難易度：★★★★☆）<img width="35" alt="必須" src="https://user-images.githubusercontent.com/58512836/71432435-03d44800-271d-11ea-9ef9-dfafa1b45e25.png">
- 下記のCodeIgniter書籍等を参考にしながら、ひとこと掲示板をCodeIgniterで作り直してみましょう。

### １－６－４．CodeIgniter移行（その他）（難易度：★★★★★）<img width="35" alt="任意" src="https://user-images.githubusercontent.com/58512836/71432434-00d95780-271d-11ea-8a25-9f987a73156c.png">
- 今まで作ったものをCodeIgniterで作り直してみましょう。

### 【参考資料】  
- 下記にCodeIgniterの書籍がありますのでご活用ください！
    -  [codeigniter書籍PDF版](https://drive.google.com/open?id=1uqYBEh1NnqMfRtYmvvZccKtH6StbmvMM)  
- URIの中にあるindex.phpを取り除きたい場合は、下記を参照に設定の見直しを行ってください。
    -  [codeigniter参考資料](codeigniter参考資料) 
- [CodeIgniter ユーザガイド](https://codeigniter.jp/user_guide/3/index.html)
- [軽量PHPフレームワーク 'CodeIgniter' 徹底ガイド！](http://www.ci-guide.info/)

### 【サンプルコード】  
- [Codeigniter版ひとこと掲示板](https://github.com/tech-is/bbs_codeigniter_sample)
