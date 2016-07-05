The most frequently asked question is "How do I run the example bot? - I know nothing of web programming". So I decided to refine the example a bit, and split the part that concerns the web service part and the bot. If you are an avid programmer, who knows web technologies, **you do not need this**. However, if you would like to run the example, you need to be familiar with *Java* programming and building an application using *maven*. This document also assumes that you have the Dota2 addon installed and running. Refer to the Readme for that.

The easiest way to get started using the Java code:
- Load the code of the `Example Bot` project into eclipse (or your favourite IDE that supports maven builds)
- The pom.xml is preconfigured to compile against the classes of the the Java framework
- a `mvn package` will build a jar you'll need in the procedure below.

Here is how you run things:
- Download the Tomcat 8 version for your operating system from their [Download Page](http://tomcat.apache.org/download-80.cgi)
- Unzip to a directory of your likings. I will refer to that directory simply as `Tomcat`
- Edit `Tomcat/conf/tomcat-users.xml`. Before the `</tomcat-users>` line, add `  <user username="tomcat" password="tomcat" roles="tomcat,manager-gui"/>` Save that file
- Open a terminal, navigate to `Tomcat/bin`. Start the server using `catalina start`
- Download the latest version of my Java framework (it's currently [this file](https://github.com/lightbringer/dota2ai/raw/mvn-repo/se/lu/lucs/Dota2BotFramework/0.0.1-SNAPSHOT/Dota2BotFramework-0.0.1-20160705.175157-1.war)). It's ending on *.war
- Rename this file to `Dota2BotFramework.war`. **This is important**, or the auto-configuration will mess up your paths
- Navigate your web browser to `http://localhost:8080/manager/`. Login using *tomcat* and *tomcat*. 
- Under "Deploy", select the WAR file you previously downloaded. This will install it as an application.
- Drop your Bot.jar in `Tomcat/webapps/Dota2BotFramework/WEB-INF/lib`
- Click on *Reload* near the Dota2BotFramework application in your web browser