# How to run (one computer).
You can download or clone project repository using link: https://github.com/caroo7/battleship.git

Under linux console go to the project main directory and execute "mvn package" ("mvn install" or any different maven command which creates necessary packages). 

After necessary jars generation go to "Client" and "Server" directory. In both there is "target" dir in which you can find client-executable.jar and server-executable.jar. Copy them to the main directory of project.

In main project dir you can find "script.sh" file. After you copy jars to this dir just run this script and game will start.

# How to run (server and two machines).
There is also possibility to play on two machines. In this case user has to change config.properties file which is located under 'Client/src/main/resources/' dir. This file contains one property which determine the IP address of machine in LAN (local area network) on which server is running.

So, after project is downloaded user has to built only client part of application (Client module). Before that he should set up entry which was mentioned above.

Second client who want to play on other machine should do the same.

If server under specified address is running the game starts after second client connects. 