Although the MBOne web server (i.e. MBOne-Backend) runs in a serverless environment in production, it can be set up on your local machine for development purpose.  Therefore, when you want to contribute code to the MBOne-Backend, the first step is to set up the development environment for MBOne-Backend on your local machine.  This guide is going to walk through the steps on how to set up such a development environment.

| Summary of Steps                          |
| ------------------------------------------|
| 1. [Install git](https://github.com/Multiplied-By-One/MBOne-Backend/wiki/Guide-to-Set-Up-MBOne-Backend-(MBOne-web-server)-locally-on-linux#Install-git)                            |
| 2. [Install nodejs and npm](https://github.com/Multiplied-By-One/MBOne-Backend/wiki/Guide-to-Set-Up-MBOne-Backend-(MBOne-web-server)-locally-on-linux#Install-nodejs-and-npm)                 |
| 3. [Install build tools](https://github.com/Multiplied-By-One/MBOne-Backend/wiki/Guide-to-Set-Up-MBOne-Backend-(MBOne-web-server)-locally-on-linux#Install-build-tools)                    |
| 4. [Install sqlite3](https://github.com/Multiplied-By-One/MBOne-Backend/wiki/Guide-to-Set-Up-MBOne-Backend-(MBOne-web-server)-locally-on-linux#Install-sqlite3)                        |
| 5. [Fork and clone multiplied-by-one (MBO)](https://github.com/Multiplied-By-One/MBOne-Backend/wiki/Guide-to-Set-Up-MBOne-Backend-(MBOne-web-server)-locally-on-linux#Fork-and-clone-multiplied-by-one) |
| 6. [MBO server configuration](https://github.com/Multiplied-By-One/MBOne-Backend/wiki/Guide-to-Set-Up-MBOne-Backend-(MBOne-web-server)-locally-on-linux#MBO-server-configuration)               |
| 7. [MBO server installation](https://github.com/Multiplied-By-One/MBOne-Backend/wiki/Guide-to-Set-Up-MBOne-Backend-(MBOne-web-server)-locally-on-linux#MBO-server-installation)                |
| 8. [Running the MBO web server](https://github.com/Multiplied-By-One/MBOne-Backend/wiki/Guide-to-Set-Up-MBOne-Backend-(MBOne-web-server)-locally-on-linux#Running-the-MBO-web-server)             |

## [Install git](#Install-git)
1. Check whether git has been installed on your machine already:

   `git –version`

2. If git is not installed yet, install git ([see instructions here](https://www.atlassian.com/git/tutorials/install-git))

## [Install nodejs and npm](#Install-nodejs-and-npm)
For MBO web server to run properly, you are strongly advised to install **node 14** and **npm 6**.
1. Check whether node 14 and npm 6 have already been installed on your machine.

   ```
   node -v
   npm -v
   ```

2. If not installed yet, install the correct versions of node and npm using the [source code](https://nodejs.org/en/download/) or [binary distributions](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions) following the instructions in the official nodejs website.
3. After installation completed, check that the correct version of node (node 14) and npm (npm 6) have been installed:

   ```
   node -v
   npm -v
   ```
## [Install build tools](#Install-build-tools)
(Optional and applicable only to Debian/Ubuntu distribution) To compile and install native addons from npm, you may also need to install build tools:

```
# use `sudo` on Ubuntu or run this as root on debian
apt-get install -y build-essential
```

## [Install sqlite3](#Install-sqlite3)
For the development environment, we are using sqlite3 for database storage.  Therefore you’ll need to install sqlite3 on your local machine when you are developing locally.

To install sqlite3, following the instructions in the following tutorial:
[https://www.servermania.com/kb/articles/install-sqlite/](https://www.servermania.com/kb/articles/install-sqlite/)

## [Fork and clone multiplied-by-one (MBO)](#Fork-and-clone-multiplied-by-one)
1. [Create a GitHub account](https://github.com/join) if you don't already have one.
2. Go to [MBO/backend github repository](https://github.com/Multiplied-By-One/MBOne-Backend) and click on the “Fork” button.
3. On your machine, open a command prompt or terminal window. Change to the directory that you want the MBOne-Backend's codebase to be copied under.  
   For example, if you want to install the MBO backend repos under a directory called repos, then type

   `cd ~/repos`

   **Be sure to stay in this directory for the rest of the instructions.**

4. Clone your copy of MBOne-Backend's repository with the command below (replace <YourUsername> with your github username):

   `git clone https://github.com/<YourUsername>/MBOne-Backend.git`

5. Change directory into the MBO backend repos:

   `cd MBOne-Backend`

6. Configure git to sync your fork with MBO backend repository:

   `git remote add upstream https://[your_github_personal_access_token]@github.com/Multiplied-By-One/MBOne-Backend.git`

7. Type “git remote -v” and make sure that you see the following:

   ```
   origin	https://github.com/<YourUsername>/MBOne-Backend.git (fetch)
   origin	https://github.com/<YourUsername>/MBOne-Backend.git (push)
   upstream	https://[your_github_personal_access_token]@github.com/Multiplied-By-One/MBOne-Backend.git (fetch)
   upstream	https://[your_github_personal_access_token]@github.com/Multiplied-By-One/MBOne-Backend.git (push)
   ```

8. Type "git branch".  You should see

   `* master`

   This means that you are in the master branch, as should be.

## [MBO server configuration](#MBO-server-configuration)
In the files .env and .env.localdev, replace the “[Insert Key here]” values in the fields GOOGLE_OAUTH_CLIENT_ID and GOOGLE_OAUTH_CLIENT_SECRET with the appropriate keys.  Please send a message to ??? to request for the google key and secret used for this project.

## [MBO server installation](#MBO-server-installation)
To install the MBO/backend-specific npm packages:

```
npm i
npm run db:create
```

## [Running the MBO web server](#Running-the-MBO-web-server)

`npm run start`



