### ファイル権限の変更
windowsでもあるようにlinuxでもファイルの所有者や権限の概念があります。  
簡単にいうと数字3文字で管理されてます。  
  
デフォルトは755なのですがこれは  
[Ownerの権限][Groupの権限][Otherの権限]  
で表現されてます。  
755というのはOwnerであれば読み書き自由、他は読み込みのみという権限です。  
詳しくはこちらをご覧ください  
・[ファイル権限](https://qiita.com/mizu0715/items/c901cc103a21c7eb62c1)  
  
777が誰でも書き込め読み込める権限ですが、変にこれにすると悪意のあるユーザーから書き換えられることもあるので注意です。  
・[権限の変更](https://eng-entrance.com/linux-command-chmod)  
・[ユーザの変更](https://webkaru.net/linux/chown-command/)