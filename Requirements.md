These are the software requirements for working on the project.

# VSCode (optional)
You will need an IDE for writing code. A widely used and high-quality one is [Visual Studio Code](https://code.visualstudio.com/download), or VSCode, but you can use a different one if you prefer. If you choose VSCode, you will have several options for additional components during installation. We recommend only selecting the options related to this project's tech stack (e.g. Git, Node.js).

# Git
Git allows you to contribute code to the project repository. You can find the correct Git installation for your operating system [here](https://git-scm.com/downloads). Once you have installed Git, you can clone your fork of the project repository from the command line using `git clone https://github.com/[your username]/Community-Resource-Forum.git` and checkout the dev branch using `git checkout dev`. Now, you can push changes from your computer to your fork on GitHub using `git add`, `git commit`, and `git push`.

More information on commonly used Git commands can be found [here](https://education.github.com/git-cheat-sheet-education.pdf), and more information about authenticating to GitHub can be found [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github).

# MySQL
Our database for this project is [MySQL](https://dev.mysql.com/downloads/installer/). Once you install MySQL, you need to create a local database for the project code to access. To do this, open the MySQL Shell (you can do this by entering `mysqlsh` in the command line) and connect to your local MySQL instance by entering the command `\connect mysql://root:password@localhost:3306` where `password` is the root password you chose when installing MySQL. Then, enter the command `\sql create database devdogstest;`. Now, when you enter `\sql show databases;` in the MySQL Shell, you should see `devdogstest` in the list of databases.

# Node.js
We are using Next.js for the frontend and backend of our project, and [Node.js](https://nodejs.org/en/download/) is a requirement for Next.js.

# pnpm
Node.js comes with a built-in package manager called npm. However, we recommend you use pnpm instead. Both package managers function the same way, but pnpm has better performance. After you have installed Node.js, you can install pnpm from the command line with the command `npm install -g pnpm`.

# Drizzle and other dependencies
Once you've installed pnpm, you can install Drizzle and all other dependencies for our project from the command line. To do this, change directories into the root directory of the project repository (the name of the folder should be Community-Resource-Forum) and run `pnpm install`. This will install the project's dependencies, including Drizzle.

