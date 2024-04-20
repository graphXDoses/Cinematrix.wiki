Maven is a powerful project management tool that will help us build, understand and manage our Java application. Below are the steps that every member of the Programmers and Testers team should follow, in order to ensure the smoothest experience possible during development.

# 1. Prerequisites

## Eclipse
As long as one of the newest Eclipse versions is downloaded, we should encounter no problems, even if team members have slightly different versions of the IDE. If for some reason, you **DO NOT** have Eclipse already downloaded, you can visit the [Eclipse Downloads page](https://www.eclipse.org/downloads/) and proceed to install one of the latest versions of the IDE.
![Eclipse Version](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/eclipse_version.png)

## Java
If a user wants to develop applications on Java they would normally want to download a JDK (Java Development Kit), however, Eclipse comes pre-installed with its own tools for development as well as a JRE (Java Runtime Environment) that allows our Java programs to run. For reasons that will be explained later, it is required that the team has both a JDK downloaded and of the same version. We can visit [Oracle's downloads page](https://www.oracle.com/java/technologies/downloads/) to install the latest JDK, **JDK 22**.
![JDK download](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/jdk.png)
<br>
*Note: It is recommended that you remember the location where you install the JDK since we will need to use it later on*.

# 2. Creating a project
Creating a Maven project is fairly simple. For starters, we want to open Eclipse and look in the top left corner. We will encounter these prompts: <br>
![eclipse project prompts](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/eclipse_new_project.png) <br>
*Note: if you don't see these prompts, you can also go to File>New>Maven Project*.

We want to click "Create a Maven Project". We will then be greeted by this window: <br>
![eclipse maven greeting](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/new_maven_project.png) <br>
After clicking on "Create a simple project", click "Next" on the bottom right.
The next window that will appear, looks like this: <br>
![eclipse maven project info](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/project_info.png) <br>
We will fill in the "Group Id" field with "texnologia.logismikou" and the "Artifact Id" with "Cinematrix". The Artifact Id basically corresponds to the name of our project. Once we are done we will click "Finish".

Eclipse will then generate our project, which we can find in the left sidebar of the IDE.
![eclipse project done](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/project_done.png)<br>
# 3. Resolving issues

Looking into our project file structure, we can find a file named "pom.xml". POM stands for Project Object Model and this .xml file is where Maven stores information and configuration details that will be used to build our project. Try double-clicking the "pom.xml" file.  
It should look something like this: <br>
![pom xml](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/pom.png) <br>
We can instantly notice an error in our xml file. If we hover our mouse over the word project, we will see the message "Cannot find declaration of element 'project'". In order to resolve this error, all we have to do is take **every** "http" link that is an attribute of the tag and replace "http" to "https". Moving forward, you might have noticed 3 warnings in our "Problems" tab at the bottom of the screen.
The warnings should be these three: <br>
![pom errors](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/pom_errors.png)<br>
Let's take these warnings one by one. 

1. The first warning requires us to add configuration to the "pom" file that was mentioned before. You should add the following to your "pom.xml" file: <br>

***Note** : Since forcing the developer to make changes to their IDE isn't the ideal solution we decided to not specify the Java version. As a result Maven will run on a lot of different Java versions including Eclipse's default JRE, meaning that you **should** skip this step entirely if you feel like it. However the use of an up-to-date version is still recommended for compatibility reasons. If you want to use such a version follow the steps that resolve the 3rd issue*

```c
<build>
    <plugins>
        <plugin>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.11.0</version>
            <configuration>
	            <source>22.0.1</source>
	            <target>22.0.1</target>
	        </configuration>
        </plugin>
    </plugins>
</build>
``` 
<br>
Here is also an image of the changes:

![pom config](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/pom_config1.png) <br>
Inside the "source" and "target" tags we will need to input our Java version. If you followed the steps on the 'Prerequisites' category, you most likely have the latest version of Java downloaded, which is "22.0.1". To find out if you have the same version installed, you can head over to cmd and type `java --version`.

Once you change the xml file, save your file. Eclipse should reload your project and you should see that the warning goes away. If Eclipse won't reload the project for you though, you can do it by hitting right click on the project root (Cinematrix in this example) > Maven > Update Project.

2. The second warning will be fairly simple to fix as well. We will need to modify the xml file again. This time add this after our "build" tag. 
```c
<properties>
	<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>
``` 
<br>

For this change to take effect we **will** need to reload the project. You can do that following the steps mentioned above.

3. One last warning to go. For this one we will need to make some changes to Eclipse. Navigate to the following screen with Window>Preferences>Java>Installed JREs
We should see this image:

![jres](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/jres.png) <br>

Click "Add".

![jre setup](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/jre_setup.png) 

Click "Standard VM" and then "Next".

![jre directory](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/jre_directory.png)

Click "Directory" and navigate to the place where you downloaded JDK 22 in the 'Prerequisites' step and select the "jdk-22" folder.
Once we do this, select the new jdk that you just added, in order for it to be used when building Java projects.

![jre changed](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/jre_changed.png)

Click "Apply and Close" and the last warning should now disappear.

To learn how to add dependencies to Maven, you can visit the corresponding wiki page that's located in the sidebar!


