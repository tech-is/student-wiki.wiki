Mysqlへログイン後Create Userコマンドを利用し管理者ユーザを登録する  

-- 新しくユーザーを作成する  
CREATE USER 'admin'@'%' IDENTIFIED BY 'adminpass';  

-- 作成したユーザーに全てのデータベースの操作権限を付与する(特権ユーザ)  
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'%';  

パスワードやユーザ名は自由に決めてください。  
このIDとパスワードはphpからmysqlにアクセスする際に利用します。