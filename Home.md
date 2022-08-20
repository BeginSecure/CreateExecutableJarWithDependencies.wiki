Welcome to the CreateExecutableJarWithDependencies wiki!

1) The code is staged in three steps. On the main branch is the original project. 

2) On the step1 branch is the code created from the mvn archetype:generate step. To get this code, run:

git clone https://github.com/BeginSecure/CreateExecutableJarWithDependencies.git -b step1

3) On the step2 branch is the code for the completed project. This includes the updates to the pom.xml file as well as the updates to the com.beginsecure.app.App code to make use of the JSON library. To get this code, run:

git clone https://github.com/BeginSecure/CreateExecutableJarWithDependencies.git -b step2

Delete the previous code before you clone the new branch to avoid errors.
