When I originally published the framework, I anticipated people using the Dota2 addon and writing their own solutions. However, the most frequent question I get is: "How do I run the example bot?". Even though I mostly work in machine learning, I'm used to using web technologies such as the Apache Tomcat. But I obviously underestimated the struggle other people had with running the version 0.0.1

I therefore changed the webservice to a much simpler, integrated, solution; eliminating the use of 3rd party programs. However, if you are an avid programmer, who knows web technologies, **you do not need this**. If you would like to run the example, you need to be familiar with *Java* programming and building an application using *maven*. This document also assumes that you have the Dota2 addon installed and running. Refer to the Readme for that.

The easiest way to get started using the Java code:
- Load the code of the `Example Bot` project into eclipse (or your favourite IDE that supports maven builds)
- The pom.xml is preconfigured to compile against the classes of the the Java framework
- The main application class is _se.lu.lucs.dota2.service.Dota2AIService_  pass its _main_ method the fully-qualified class name of the class implementing the _Bot_ interface (must be in the CLASSPATH) as the first command line argument. In the Example, it's _de.lighti.dota2.bot.Lina_ 
- Run Dota2 