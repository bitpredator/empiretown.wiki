Welcome to the empiretown wiki!

1.To get started you will need to install these programs: 
[[XAMPP]](https://www.apachefriends.org/download.html) 
[[HeidiSQL]](https://www.heidisql.com/)

2.Now you can download the server you can choose between the latest released version (stable), or you can download the (development) version. 
[[STABLE]](https://github.com/bitpredator/empiretown/releases) 
[[DEVELOPMENT]](https://github.com/bitpredator/empiretown)

3.Using WinRAR or 7Zip or similar, extract the empiretown folder inside the archive.

4.Upload the sql file(database) in HeidiSQL. remember to start XAMPP and click on start MySQL.
You will find the database in empiretown/server-data/[SQL].

5.Now we need to create the start.bat file for the server to be started, the path to be entered inside it should look like the following 
" C:\empiretown\server\FXServer.exe +exec server.cfg ", the first letter can 'vary based on the name of your hard drive where you are going to put the folder.
WARNING: Remember to remove the .txt extension otherwise it will not work


Now just double-click on start.bat to start your server.


