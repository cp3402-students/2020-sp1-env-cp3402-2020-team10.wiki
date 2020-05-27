# Setup Guide

## Requirements
**Download and Install**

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

* Open browser and navigate to **URL**: `http://192.168.35.10`

* Setup WordPress

## PHPStorm Setup

Create new PHPStorm project with wp-content files.
* Create New Project from Existing Files
* Source files are in a local directory, no Web server is yet configured.
* Navigate to wp-content folder that is synced with your var/www.
* Finish

### Set PHP Interpreter

* **File** -> **Settings**
* **Languages & Frameworks** -> **PHP**
* **PHP Language Level** -> Latest version

### Set Node Interpreter and NPM Package Manager

<u>Note</u>: PHPStorm should automatically detect the node interpreter and package manager.

* **File** -> **Settings**
* **Languages & Frameworks** -> **Node.js and NPM**
* **Node interpreter** -> file path to **node.exe**
* **Package manager** -> file path to **npm**

### Set Deployment

* Go to **File** -> **Settings**
* Go to **Build, Execution, Deployment** -> **Deployment**
* Add **Local or mounted folder**
* Name your new server
* Set folder to **html** folder where your virtual box is.
* Enter the **Web Server URL:** `http://192.168.35.10`
* Go to **mappings tab** and ensure local path is pointing toward your **wp-content** folder.
* Press the **tick** above your new deployment to use as **default**.
* Navigate to **index.php** and run through your chosen browser to ensure it is working correctly.

## Clone wp-content repository from GitHub repository

* **<u>Delete</u>** wp-content folder from current html directory (..\html\wp-content)
* Open Git Bash (**<u>Run as Administrator</u>**)
* Traverse to **html** folder (..\html)
* `git clone https://github.com/CP3402-2020-team10/wp-content wp-content`

## Enable File Watching using Grunt
* Vagrant SSH into your local Vagrant box
* Traverse to TownsvilleJazzClub Theme folder
* `sudo grunt`
* **<u>Note</u>:** CTRL + C to cancel watching files