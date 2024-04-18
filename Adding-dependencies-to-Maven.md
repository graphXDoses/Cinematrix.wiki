Maven is a great tool at handling dependencies and libraries for us. It will automatically download any files and information necessary for our specified dependency to run properly on our project. Here is how to add dependencies to a Maven project!

# Visiting the repository

Maven supports thousands of dependecies and libraries. As an example I will add the JUnit dependency to my project.After visiting the [Maven repository](https://mvnrepository.com/) and being greeting to the homepage, we can use the search bar and type "junit". 

![maven search results](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/maven_repo.png)

Let's select the first search that seems to have been updated very recently as well. 

In the next page I will choose one fairly recent version of JUnit. 

![junit versions](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/junit_version.png)

I will be greeted with a page containing information about the JUnit artifact and at the bottom there is tab containing xml text for Maven.

![junit xml](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/junit_xml.png)

I will now copy this text and open my Maven project in Eclipse. 

Then open the "pom.xml" file and after creating a new `dependencies` tag, paste the text inside of it.

![junit dep](https://github.com/graphXDoses/Cinematrix/blob/master/docs/help/maven_setup/junit_dep.png)

After updating the project, you can notice at the bottom right of the Eclipse IDE that the dependency along with any other necessary files will be downloaded. From now on any new dependencies that a developer might want to add, will require the same copy paste procedure **inside** the 'dependecies' tag!

*Note: We can also see on the structure of our project that a 'Maven Dependencies' has been added. This will hold all the artifacts that we might add during development*