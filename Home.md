node.js

 - runserver<br>
   - (on mac) npm start

 - install mysql module by using npm<br>
   - (on mac) npm install mysql

mysql

 - give grant
   - grant all privileges "db_name".* to "user_name"@localhost identified by "user_password" with grant option

 - run mysql<br>
   - (linux) service mysqld start
   - (on mac) mysql.server start

 - connect mysql<br>
   - (on mac)mysql -u"user_id" -p"user_password"

 - to Interoperate MySql - Chatting app
   - first, create new file which path is "DB/db_info.json"
   - second, in the above file write code like this<br> 
      {<br>
       &nbsp;&nbsp;&nbsp;"host" : "localhost",<br>
       &nbsp;&nbsp;&nbsp;"user" : "YOUR_DB_ID",<br>
       &nbsp;&nbsp;&nbsp;"password" : "YOUR_DB_PASSWORD",<br>
       &nbsp;&nbsp;&nbsp;"port" : 3306,<br>
       &nbsp;&nbsp;&nbsp;"database" : "YOUR_DB_NAME"<br>
       }