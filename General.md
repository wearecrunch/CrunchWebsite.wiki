# General Procedures  
  
## Working Procedure  
Project should be on 2 servers.  
**1. Local Server (Apache + MySql)**  
**2. Online (FTP + MySql Server)**  
  
The Local Server should be connected to Git and GitHub.  
* You have to edit the files on Local Server first and test them, and when changes made are ok, Commit and Push them.
* You may also choose in the same Commit and Push to Upload the files on the FTP, otherwise you can do this afterwards from Deployment - Upload to Crunch.  
  
_Remember to add a message(comment) to your Commit&Push and probably also to link the `commit` in `ISSUES` with a short explanation of what you have done_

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