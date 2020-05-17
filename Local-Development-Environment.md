# Setup Guide

## Requirements
**<u>Download and Install</u>**

* **[Node.js](https://nodejs.org/en/)**
* **[Git](https://git-scm.com/)** 

## **Install Vagrant Box** 
<u>Credit</u>: Jesse Kerridge-Byrne's custom vagrant box

The custom vagrant box is tailored to install (includes configured user details and passwords):
* Apache Web Server
* MySQL Database
* PHP
* WordPress 

Open Git Bash (**<u>Run as Administrator</u>**) and navigate to chosen directory to store the vagrant box files.

`git clone https://github.com/JesseKerridge-Byrne/cms-local.git FOLDER_NAME`

<u>Note</u>: change FOLDER_NAME to your chosen folder name.

## PHPStorm Setup

Create new PHPStorm project with wp-content files.
* Create New Project from Existing Files
* Source files are in a local directory, no Web server is yet configured.
* Navigate to wp-content folder that is synced with your var/www.
* Finish

Set PHP Interpreter.

* **File** -> **Settings**
* **Languages & Frameworks** -> **PHP**
* **PHP Language Level** -> Latest version

Set Node Interpreter and NPM Package Manager.

<u>Note</u>: PHPStorm should automatically detect the node interpreter and package manager.

* **File** -> **Settings**
* **Languages & Frameworks** -> **Node.js and NPM**
* **Node interpreter** -> file path to **node.exe**
* **Package manager** -> file path to **npm**

Set Deployment
* Go to **File** -> **Settings**
* Go to **Build, Execution, Deployment** -> **Deployment**
* Add **Local or mounted folder**
* Name your new server
* Set folder to **html** folder where your virtual box is.
* Enter the Web Server URL: `http://192.168.35.10`
* Go to mappings tab and ensure local path is pointing toward your **wp-content** folder.
* Press the tick about your new deployment to use as default.
* Navigate to index.php and run through your chosen browser to ensure it is working correctly.

## Sync GitHub Theme to PHPStorm Project



VCS -> Enable Version Control Integration

# Define remote repository.
VCS -> Git -> Remotes...

# Add URL of repository.
https://github.com/CP3402-2020-team10/test_to_be_sassy.git

# Define local repository.
VCS -> Commit -> Add initial commit message

# Open Git Bash and traverse to PHPStorm project.
git pull origin master --allow-unrelated-histories

# Set upstream remote tracking branch (GitHub master) which will associate with your local branch.
# This is used to allow the use of VCS -> Update Project.
git branch --set-upstream-to=origin/master master

# This will sync your project files with our GitHub repository that will act as our master file structure for the staging instance.












