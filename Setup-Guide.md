Follow this guide so that you can work on the Community Resource Forum project on your own computer.

# VSCode (optional)
You will need an IDE for writing code. A widely used and high-quality one is [Visual Studio Code](https://code.visualstudio.com/download), or VSCode, but you can use a different one if you prefer. If you choose VSCode, you will have several options for additional components during installation. For now, you only need to select the options related to this project's tech stack (e.g. Git, Node.js).
# Fork repository
In order to contribute to the project, you will need to create your own fork of it on GitHub. To do this, go to the [repository](https://github.com/DevDogs-UGA/Community-Resource-Forum) on GitHub and click fork. **Do not** select the "copy main branch only" option—development will be done on feature branches rather than main, so you want to copy the feature branches as well.

<img width="1097" height="724" alt="image" src="https://github.com/user-attachments/assets/94ac6c77-56fe-414e-a5a7-525e27dc715b" />
<img width="509" height="311" alt="image" src="https://github.com/user-attachments/assets/fe4a0924-9b19-4dde-9ef4-b2ef7b670526" />


# Git

Git will allow you to contribute code to the project repository. You can find the correct Git installation for your operating system [here](https://git-scm.com/downloads). Once you have installed Git and cd into your preferred file directory, you can clone your fork of the project repository from the command line (Command Prompt on Windows) using `git clone https://github.com/[your username]/Community-Resource-Forum.git`. Then cd into the Community-Resource-Forum folder and 'checkout' to your dev branch using `git checkout dev`. Now, you can move changes from your computer (local files) to your fork (cloud) on GitHub using `git add`, `git commit`, and `git push` in your terminal (or GitHub Desktop if you prefer a GUI). Pictures below:

<img width="1073" height="664" alt="image" src="https://github.com/user-attachments/assets/f81b1001-a87f-4290-a095-76a4a1388601" />
<img width="1075" height="662" alt="image" src="https://github.com/user-attachments/assets/b26d4347-fa86-4dda-8692-4dde2d128cd4" />
<img width="1209" height="655" alt="image" src="https://github.com/user-attachments/assets/548383b4-93e9-452c-a887-c3d5e0357c3b" />


If you are using a MacOs I would recommend installing homebrew with this command `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`. Once it is installed you can run `brew install git`. 

## Adding additional branches from original repo
If you only have main on your forked repository (cloud), then please run the following commands to add the upstream feature branches:

`git remote add upstream https://github.com/DevDogs-UGA/Community-Resource-Forum.git`

`git fetch upstream [FEATURE_BRANCH_NAME]` (e.g., search, event-calendar)

`git checkout -b [YOUR_NEW_BRANCH_NAME] upstream/[FEATURE_BRANCH_NAME]`

<img width="1234" height="650" alt="image" src="https://github.com/user-attachments/assets/0eea54bf-50b9-48e0-985c-79d7c4dddbbe" />


More information on commonly used Git commands can be found [here](https://education.github.com/git-cheat-sheet-education.pdf), and more information about authenticating to GitHub can be found [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github).


# MySQL
Our database for this project is [MySQL](https://dev.mysql.com/downloads/installer/). Once you install MySQL, you need to create a local database for the project code to access. To do this, open the MySQL Shell (you can do this by entering `mysqlsh` in the command line) and connect to your local MySQL instance by entering the command `\connect mysql://root:password@localhost:3306`, where `password` is the root password you chose when installing MySQL. Then, enter the command `\sql create database devdogstest;`. Now, when you enter `\sql show databases;` in the MySQL Shell, you should see `devdogstest` in the list of databases.

# Node.js
We are using Next.js for the frontend and backend of our project, and Node.js is a requirement for Next.js. You can install Node.js [here](https://nodejs.org/en/download/).

# pnpm
Node.js comes with a built-in package manager called npm. However, we recommend you use pnpm instead. Both package managers function the same way, but pnpm has better performance. After you have installed Node.js, you can install pnpm from the command line using the [instructions for your device on their website](https://pnpm.io/installation).

# Drizzle and other dependencies
Once you've installed pnpm, you can install Drizzle and all other dependencies for our project from the command line. To do this, change directories into the root directory of the project repository (the name of the folder should be Community-Resource-Forum) and run `pnpm install`. This will install the project's dependencies, including Drizzle.

# Google OAuth
In order to sign in to the community resource forum website on your own computer for testing, you will need to set up a Google OAuth client. A guide on how to do this can be found [here](https://support.google.com/cloud/answer/15549257). When asked for an authorized redirect URI, put `http://localhost:3000/api/auth/callback/google`. Once you've created your OAuth client, save the client ID and secret, as you will need them in the next step.

# Set up .env file
In order to run the project on your computer, you will need to specify some environment variables in a .env file. To do this, first create a copy of the .env.example file and rename the copied file .env, and then add values to the variables in this .env file. For `AUTH_GOOGLE_ID`, put your Google OAuth client ID. For `AUTH_GOOGLE_SECRET`, put your Google OAuth client's secret. For `DATABASE_URL`, put `mysql://root:password@localhost:3306/devdogstest`, where `password` is your MySQL root password. `.env` should **NOT** be committed in your git history, and should be default ignored regardless (DO NOT COMMIT YOUR SECRET AND CLIENT IDs TO GITHUB FOR SECURITY!!)

# Push the Database Schema
Push the database schema in the repository to your local database instance by running `pnpm db:migrate` in the terminal.

# That's it!
Now that you've followed these steps, you can run the project on your computer. From the terminal, enter the command `pnpm dev` in the root directory of the project repository. Then, enter the URL `localhost:3000` in your local browser, and you should see the homepage of the website.


## Alternative With Docker:

You will need an IDE for writing code. A widely used and high-quality one is [Visual Studio Code](https://code.visualstudio.com/download), or VSCode, but you can use a different one if you prefer. If you choose VSCode, you will have several options for additional components during installation. For now, you only need to select the options related to this project's tech stack (e.g. Git, Node.js).

# Fork repository
In order to contribute to the project, you will need to create your own fork of it on GitHub. To do this, go to the [repository](https://github.com/DevDogs-UGA/Community-Resource-Forum) on GitHub and click fork. **Do not** select the "copy main branch only" option—development will be done on feature branches rather than main, so you want to copy the feature branches as well.


# Git & GitHub

Git will allow you to contribute code to the project repository. You can find the correct Git installation for your operating system [here](https://git-scm.com/downloads). Once you have installed Git, you can clone your fork of the project repository from the command line using `git clone https://github.com/[your username]/Community-Resource-Forum.git` and checkout the dev branch using `git checkout dev`. Now, you can push changes from your computer to your fork on GitHub using `git add`, `git commit`, and `git push`.

If you are using a MacOs I would recommend installing homebrew with this command `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`. Once it is installed you can run `brew install git`. 

More information on commonly used Git commands can be found [here](https://education.github.com/git-cheat-sheet-education.pdf), and more information about authenticating to GitHub can be found [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github).


# Google OAuth
In order to sign in to the community resource forum website on your own computer for testing, you will need to set up a Google OAuth client. A guide on how to do this can be found [here](https://support.google.com/cloud/answer/15549257). When asked for an authorized redirect URI, put `http://localhost:3000/api/auth/callback/google`. Once you've created your OAuth client, save the client ID and secret, as you will need them in the next step.



# Set up .env file
In order to run the project on your computer, you will need to specify some environment variables in a .env file. To do this, first create a copy of the .env.example file called .env, and then add values to the variables in the .env file. For `AUTH_GOOGLE_ID`, put your Google OAuth client ID. For `AUTH_GOOGLE_SECRET`, put your Google OAuth client's secret. For `DATABASE_URL`, put `mysql://root:password@localhost:3306/devdogstest`, where `password` is your MySQL root password.

# Install and Open Docker

Docker makes it easy to run services (like MySQL) in a containerized environment. 


- Download and install Docker Desktop for macOS: https://www.docker.com/products/docker-desktop/

- After installing, open Docker Desktop and wait until it reports "Docker is running" (whale icon in the menu bar).

- If you're on Apple Silicon (M1/M2), Docker Desktop will run natively; no extra steps are required in most cases.

### Windows Only
- Windows requires WSL 2 backend for best compatibility. During Docker Desktop installation you can enable the WSL 2 feature and install a Linux kernel update. 

If you prefer to set up WSL 2 manually or miss that you can install it with `wsl --install' in the terminal. Then restart your machine. You can check if you already have wsl (Windows Subsystem for Linux) with `wsl --version` in Command Prompt (or preferred terminal environment).

- After installing Docker Desktop with the instructions [here](https://docs.docker.com/desktop/features/wsl/), ensure WSL 2 is enabled and Docker is configured to use the WSL 2 backend (Docker Desktop settings > General / Resources)

Pictures below for Windows:

After running Docker Desktop Installer.exe (it takes a bit):

<img width="529" height="369" alt="image" src="https://github.com/user-attachments/assets/8503dd34-8914-43c8-b963-53eac8cdd800" />

<img width="529" height="371" alt="image" src="https://github.com/user-attachments/assets/e2bb47fd-f55a-4d04-b17d-707ca0b01838" />

After restart, open Docker Desktop, and create an account and/or login. Then click the settings icon:

<img width="944" height="503" alt="image" src="https://github.com/user-attachments/assets/b4916ecf-8c25-4d6a-abeb-7201394d96f7" />

Scroll down to the below option and confirm that WSL 2 base engine is checked (if your system supports it, it will be default applied)

If it's not checked, click it and hit "Apply":

<img width="933" height="510" alt="image" src="https://github.com/user-attachments/assets/772de23d-5c27-4eb5-8cb3-486393146ba3" />

Now `docker` commands work from Windows using the new WSL 2 engine and you can run Docker.





## Run with Docker

Once your .env file is set up and DockerDesktop is running, you can start a container with the following command.

`Docker Compose Build -d`

Then create the images with 

`Docker Compose up`

Now you should be able to access the app at `http://localhost:3000` in your web browser.

Once you're done woring, you can stop the images with `Docker Compose down`






## Notes and troubleshooting

- If port 3306 is already in use on your machine, change the host port mapping (for example `-p 3307:3306`) and update `DATABASE_URL` in your `.env` accordingly.
- On Windows, if you use Command Prompt instead of PowerShell/WSL, the line-continuation backslashes (\) won't work—either run the commands in PowerShell/WSL or paste the full docker run command on one line.
- If you want the container to persist data across restarts, add a volume mount: `-v devdog-mysql-data:/var/lib/mysql` to the `docker run` command.

---

