### フレームワークとは？
フレームワークとは、１から開発するのは大変なのである程度の基礎的な仕組みを作ってくれており、アプリ開発時にはそれに乗せるような形で実装をしていく事を可能とするツール群です。PHPのフレームワークもいっぱいあるのですが私が一番わかりやすいと思うフレームワーク、Codeignighterをtechisでは採用しました。

### MVCモデル
フレームワークはどのフレームワークも基本MVCモデルで構成されています。
MVCモデルとは、役割ごとにModel, View, Controllerに分割してコーディングを行うモデルです。
それぞれの役割は，

* Model --> システムの中でビジネスロジックを担当する
* View --> 表示や入出力といった処理をする
* Controller --> ユーザーの入力に基づき，ModelとViewを制御する

となっており、以下の図のような流れで処理します。  
(※厳密にいうとMVC2モデル)

![c351bee66a8db1316e2c277d444fd19c8b7210f8 2918 original](https://user-images.githubusercontent.com/49708888/59547582-0e4aa380-8f7c-11e9-8241-5e42c518cac9.png)

### フレームワークを使うメリット
![image](https://user-images.githubusercontent.com/49708888/60318081-94b7aa00-99ac-11e9-88a3-2509f2af0af9.png)  
あともう１点はこちら  
![image](https://user-images.githubusercontent.com/49708888/60318312-85852c00-99ad-11e9-8bc7-4f0ac0783dec.png)

### Tech i.s.では多くあるフレームワークの中で一番簡単なCodeignighterを採用しました。
![image](https://user-images.githubusercontent.com/49708888/60318428-f4fb1b80-99ad-11e9-9ed1-680aa3886fb1.png)

### 早速Codeignighterを自分のPCにインストールしてみよう
1. Codeignighterを自分のPCにダウンロード ここ→https://codeigniter.com/
1. (codeigniter参考資料)[codeigniter参考資料]を参考に設定を行う。
1. 今まで作ったものを全てCodeignighterで作り直します。