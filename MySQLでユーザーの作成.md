### MySQLでユーザーの作成<img width="35" alt="任意" src="https://user-images.githubusercontent.com/58512836/71432434-00d95780-271d-11ea-8a25-9f987a73156c.png">

実際に運用する場合は、phpからアクセスするユーザーを作成することがあります。  

プログラミングの学習をしている間は、この作業はスキップして、rootユーザーを使っても問題はありません。  
rootを使う場合の初期パスワードは「[こちら](https://github.com/tech-is/student-wiki/wiki/MySQL関連のTips#rootユーザーのデフォルトパスワード)」を参照してください。  

* 新しくユーザーを作成する（ユーザー名：admin、パスワード：adminpassの例）
    ```sql
    CREATE USER 'admin'@'%' IDENTIFIED BY 'adminpass';
    ```
* 作成したユーザーに全てのデータベースの操作権限を付与する(特権ユーザ)  
    ```sql
    GRANT ALL PRIVILEGES ON *.* TO 'admin'@'%';
    ```

パスワードやユーザ名は自由に決めてください。  
このIDとパスワードはphpからmysqlにアクセスする際に利用します。