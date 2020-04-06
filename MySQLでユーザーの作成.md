MySQLへログイン後Create Userコマンドを利用し管理者ユーザを登録する  

* 新しくユーザーを作成する（ユーザー名：admin、パスワード：adminpassの例）
    ```sql
    CREATE USER 'admin'@'%' IDENTIFIED BY 'adminpass';  //管理者
    CREATE USER 'dbuser'@localhost IDENTIFIED BY 'dbuserpassword';  //システム用
    ```
* 作成したユーザーに全てのデータベースの操作権限を付与する(特権ユーザ)  
    ```sql
    GRANT ALL PRIVILEGES ON *.* TO 'admin'@'%';  //管理者
    GRANT ALL PRIVILEGES ON *.* TO 'dbuser'@localhost;  //システム用
    ```

パスワードやユーザ名は自由に決めてください。  
このIDとパスワードはphpからmysqlにアクセスする際に利用します。