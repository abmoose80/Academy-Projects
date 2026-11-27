# Academy-Projects

Cloud and AI Projects


"One Repository to rule them all"



This Git repository is restricted to authorized contributors only.

Only approved users may create, modify, merge, or delete content within this repository. All changes are subject to review, logging, and audit.

Unauthorized modifications may result in revocation of access privileges and additional administrative or legal actions.
__________________________________________________________________________________________________________________________________________________________

Project - Git

Tasks:

1. Create a GitHub Account:

https://github.com/abmoose80

2.Create a New Repository

 
- Navigate to your GitHub dashboard:

<img width="975" height="501" alt="image" src="https://github.com/user-attachments/assets/2c04ec40-e10e-49f2-81d1-64eedbebcf6b" />

-Click the "New" button to create a repository:

<img width="975" height="677" alt="image" src="https://github.com/user-attachments/assets/a22368d0-5793-4557-ae10-2248c8c88a81" />

-Name your repository and add an optional description:

<img width="975" height="617" alt="image" src="https://github.com/user-attachments/assets/bad5da82-2bd5-4f31-9bd5-2c857905c63f" />

-Initialize with a README file 

<img width="975" height="646" alt="image" src="https://github.com/user-attachments/assets/b5a7e08f-7bb8-48a3-92b5-3c233b62fd53" />

 -Choose a license if desired

 <img width="975" height="649" alt="image" src="https://github.com/user-attachments/assets/367077a6-ac6c-492a-bd68-7e97bbff3dc6" />

 -Create the repository:

 <img width="975" height="496" alt="image" src="https://github.com/user-attachments/assets/ac48933f-356c-4449-9aef-7d5760a24150" />


 3.Clone the Repository Locally

-Find and copy the repository's SSH URL on GitHub:

git@github.com:abmoose80/Academy-Projects.git
 
 
-Open your terminal or command prompt:

<img width="734" height="454" alt="image" src="https://github.com/user-attachments/assets/80b0f797-8744-4f81-bc6a-33678dd225fd" />

- Navigate to the directory where you want to store the project:
Commands used:
 
cd ..

cd C:\Users\AdamBrooks\Documents
 
mkdir Academy-Projects
 
 
-Use the appropriate git command to clone the repository:

commands used:


cd Academy-Projects
git init
git clone git@github.com:abmoose80/Academy-Projects.git
cd Academy-Projects
git remote -v
git status

<img width="975" height="867" alt="image" src="https://github.com/user-attachments/assets/9a93dfdf-d1ec-4233-bd5b-f2b3e2cddd33" />

4. Create or Modify the README File


 
-Open the project in your preferred text editor
 
 
 
-Create or update the README.md file with project information
 
 
 
-Save your changes:

<img width="975" height="488" alt="image" src="https://github.com/user-attachments/assets/c78c1948-18cb-452c-9b01-d01722546e87" />

-Use the necessary git commands to:
 
 
 
-Check the status of your changes
git status

 <img width="819" height="295" alt="image" src="https://github.com/user-attachments/assets/c3aaa1f2-1e24-4938-8b59-c677e0d4c6b5" />

 
 
-Stage your changes
git add .

<img width="975" height="476" alt="image" src="https://github.com/user-attachments/assets/c1897ff7-88f4-4a6f-a392-e7c931844027" />

-Commit your changes with a descriptive message:

git commit -m "updated readme file for Academy-Projects"
git status

<img width="975" height="401" alt="image" src="https://github.com/user-attachments/assets/ac5bcee4-ff6a-45f6-ba0b-b62a51f895b4" />

 -Push your changes to GitHub
git push
 
git status

<img width="975" height="581" alt="image" src="https://github.com/user-attachments/assets/ac262723-18e0-4fc6-b873-bb7a9063d40c" />

5.Verify Your Changes

 
-Go to your repository on GitHub:

Confirm that your changes appear in the README file:

Before changes were committed:

 
<img width="975" height="415" alt="image" src="https://github.com/user-attachments/assets/a2aaa3cf-3708-4438-a2fd-f7b887d40868" />

After changes were committed:

<img width="975" height="455" alt="image" src="https://github.com/user-attachments/assets/f763a789-c4d7-40d7-950f-15971b142904" />

Exercise 2: Branching and Pull Requests
 
Objective: Practice creating branches, making changes, and merging via pull requests.
 
Your Tasks:
 
 
1.Create a New Branch:
 
 
-In your terminal, make sure you're in your project directory:
Commands used:
 
git  branch

  
 
-Use the appropriate  git command to create a new branch with a descriptive name:
 
Commands used:

git branch test/git
git checkout test/git
git branch
2.Switch to the New Branch
 
Commands used:

git checkout test/git
 
 
Use the correct git command to checkout your new branch

 
Verify you're on the new branch

<img width="975" height="246" alt="image" src="https://github.com/user-attachments/assets/e1e2826e-6251-4b8f-8c68-02d7f8835265" />


3.Make Changes in This Branch

-Update the README.md file with additional information

<img width="975" height="393" alt="image" src="https://github.com/user-attachments/assets/0744da3f-8bbf-434f-8ad7-eb158fb54b8c" />

-Save your changes:
 
-Stage, commit, and push your changes to GitHub:

Commands used:

 
git add .
git commit -m "banner for authorized contributors added"
git status 
git push --set-upstream origin main
 
-Be sure to push to the correct branch:

git push origin

git push --set-upstream origin test/git

<img width="975" height="568" alt="image" src="https://github.com/user-attachments/assets/8e6db970-49a7-4e67-bcf5-5b33efb7e05c" />

4. Create a Pull Request

Go to your repository on GitHub
 
-Look for the prompt to create a pull request for your recently pushed branch

<img width="975" height="568" alt="image" src="https://github.com/user-attachments/assets/aab10952-7a72-434e-b8a1-141ea773bd0e" />

Create a new pull request:
 
-Set the base branch to main/master

Commands used:

git checkout main
git pull origin main
git merge
git push origin main
 
-Set the compare branch to your new branch
  
-Add a title and description explaining your changes
  
Create the pull request

<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/61aaf515-4542-472c-be43-263e09db4e3c" />

5.Review and Merge the Pull Request
 
 
 
-Review the changes in the pull request

 
 
 
-If everything looks good, merge the pull request
 
 
 
-Confirm the merge
 
<img width="975" height="566" alt="image" src="https://github.com/user-attachments/assets/495271bc-f4fe-49dc-a7b1-6e000c5ccbf3" />

<img width="975" height="482" alt="image" src="https://github.com/user-attachments/assets/c27cc947-c27e-45e4-b4df-0757ab6f7a2f" />

6.Update Your Local Repository
 
 
 
-In your terminal, switch back to the main/master branch
 
Commands Used:

git branch 
 
-Use the appropriate git command to pull the latest changes from GitHub

Commands Used:

git pull origin main

git remote -v
 
 
-Verify that your local main/master branch now contains the changes

git status

<img width="975" height="503" alt="image" src="https://github.com/user-attachments/assets/f5c0a454-609d-4121-a91a-ca2333b80ef9" />

Project - Install AWS CLI


Installing Amazon CLI for windows:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html


Commands run on power shell with Admin privileges 


irm https://awscli.amazonaws.com/v2/install.ps1 | iex

<img width="975" height="178" alt="image" src="https://github.com/user-attachments/assets/1f3532f5-a250-4942-9fa2-a70e3c87b79e" />

<img width="778" height="94" alt="image" src="https://github.com/user-attachments/assets/5c9991d9-61f7-4754-934a-9aa8beaed988" />
























