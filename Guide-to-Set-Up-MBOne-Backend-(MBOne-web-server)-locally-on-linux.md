Although the MBOne web server (i.e. MBOne-Backend) runs in a serverless environment in production, it can be set up on your local machine for development purpose.  Therefore, when you want to contribute code to the MBOne-Backend, the first step is to set up the development environment for MBOne-Backend on your local machine.  This guide is going to walk through the steps on how to set up such a development environment.

| Summary of Steps                          |
| ------------------------------------------|
| 1. Install git                            |
| 2. Install nodejs and npm                 |
| 3. Install build tools                    |
| 4. Install sqlite3                        |
| 5. Fork and clone multiplied-by-one (MBO) |
| 6. MBO server configuration               |
| 7. MBO server installation                |
| 8. Running the MBO web server             |

## Install git

***
1. Check whether git has been installed on your machine already:

   `git –version`

2. If git is not installed yet, install git ([see instructions here](https://www.atlassian.com/git/tutorials/install-git))

## Install nodejs and npm

***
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
## Install build tools
***
(Optional and applicable only to Debian/Ubuntu distribution) To compile and install native addons from npm, you may also need to install build tools:
```
# use `sudo` on Ubuntu or run this as root on debian
apt-get install -y build-essential
```

