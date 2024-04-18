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

We want to click "Create a Maven Project". We will then be greeted by this window:
![eclipse maven greeting](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/new_maven_project.png) <br>
After clicking on "Create a simple project", click "Next" on the bottom right.
The next window that will appear, looks like this:
![eclipse maven project info](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/project_info.png) <br>
We will fill in the "Group Id" field with "texnologia.logismikou" and the "Artifact Id" with "Cinematrix". The Artifact Id basically corresponds to the name of our project. Once we are done we will click "Finish".

Eclipse will then generate our project, which we can find in the left sidebar of the IDE. <br> 
![eclipse project done](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/project_done.png)