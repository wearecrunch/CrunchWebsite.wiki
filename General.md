# General Procedures

## New Web Project (Asana + GitHub + Unito)  
Below you will find the general procedures for starting a new Project.  
  
**1.Asana**  
First you need to create a new task in Asana (e.g. Start Developing Website), and assign it to you or other member.  
  
**2.GitHub**  
From your IDE, where you have all the files of the project(website), create .gitignore first and then Share Project on wearecrunch - GitHub, in a new repository.  
  
**3.Unito**  
From Unito - link the Asana task just created (e.g. Start Developing Website) with the repository just created on GitHub.

## .gitignore
.gitignore is used to stop the files being pushed on github. 
   
Important: **.gitignore file should be created before pushing the file to github**   
  
Implementation:
* in the root directory where your project is, simply create a file named `.gitignore`
* add in this file `directories` or `files` that you want to be stopped by pushing to github (e.g. `wp-config.php`)
* after the files were added to `.gitignore` push this one to github