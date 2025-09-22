## Alternative With Docker:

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


# Google OAuth
In order to sign in to the community resource forum website on your own computer for testing, you will need to set up a Google OAuth client. A guide on how to do this can be found [here](https://support.google.com/cloud/answer/15549257). When asked for an authorized redirect URI, put `http://localhost:3000/api/auth/callback/google`. Once you've created your OAuth client, save the client ID and secret, as you will need them in the next step.


Step 1: Create a project. This can just be called DevDogs, however the name does not matter.

<img width="1276" height="760" alt="Screenshot 2025-09-22 at 3 52 36 PM" src="https://github.com/user-attachments/assets/1489b6e3-e94a-4d14-8959-43a247fb9cf6" />

Step 2: Use the search bar to navigate to Google Auth Platform

<img width="651" height="610" alt="image" src="https://github.com/user-attachments/assets/f99f4848-9cf0-4455-a08b-04e6758335ab" />

Step 3: Navigate to Clients and click get started


<img width="1291" height="639" alt="Screenshot 2025-09-22 at 4 04 33 PM" src="https://github.com/user-attachments/assets/9bd6075f-3efc-430d-aed2-e42b89ac6134" />

Step 4: Insert DevDogs as AppName and put your personal email into user support email and contact email. Select External Audience and create!



Step 5: Create a Client

<img width="1274" height="363" alt="Screenshot 2025-09-22 at 4 10 55 PM" src="https://github.com/user-attachments/assets/00636f71-4fa2-4056-b3c2-1c580f284d66" />

Step 6: Select Web Application, Insert Name as DevDogs (doesn't matter), and put `http://localhost:3000/api/auth/callback/google` into the redirect url. 

<img width="372" height="598" alt="image" src="https://github.com/user-attachments/assets/f131487b-649a-49d0-a643-f840086d55be" />


Step 7: 

Create and save your Client Id and Client Secret. This information will be useful to fill out the .env file later! 





# Set up .env file
In order to run the project on your computer, you will need to specify some environment variables in a .env file. To do this, first create a copy of the `.env.example` file called `.env`, and then add values to the variables in the `.env` file. For `AUTH_GOOGLE_ID`, put your Google OAuth client ID (saved from the Google OAuth setup). For `AUTH_GOOGLE_SECRET`, put your Google OAuth client's secret. For `DATABASE_URL`, put `mysql://root:password@localhost:3306/devdogstest`, where `password` is your MySQL root password.


# Node.js
We are using Next.js for the frontend and backend of our project, and Node.js is a requirement for Next.js. You can install Node.js [here](https://nodejs.org/en/download/).

This can also be installed with 'brew install node' if you prefer.



# Install and Open Docker

Docker makes it easy to run services (like MySQL) in a containerized environment. 


- Download and install Docker Desktop for macOS: https://www.docker.com/products/docker-desktop/

- After installing, open Docker Desktop and wait until it reports "Docker is running" (whale icon in the menu bar).

- If you're on Apple Silicon (M1/M2), Docker Desktop will run natively; no extra steps are required in most cases.

### Windows Only
- Windows requires WSL 2 backend for best compatibility. During Docker Desktop installation you can enable the WSL 2 feature and install a Linux kernel update. 

If you prefer to set up WSL 2 manually or miss that you can install it with `wsl --install' Then restart your machine.

- After installing Docker Desktop, ensure WSL 2 is enabled and Docker is configured to use the WSL 2 backend (Docker Desktop settings > General / Resources)






## Run 

 In terminal 1 run 

`pnpm run dev`

After using the above command wait until the output looks like this:
```
dev:next:    ▲ Next.js 15.5.3 (Turbopack)
dev:next:    - Local:        http://localhost:3000
dev:next:    - Network:      http://172.20.122.26:3000
dev:next:    - Environments: .env
dev:next: 
dev:next:  ✓ Starting...
dev:next:  ✓ Ready in 975ms
```
Once that is done open another terminal and run 

`pnpm dev`

After the services are running you should be able to access the app at http://localhost:3000 (if the web service is exposed on that port by the compose file). If it doesn't appear, check the compose file's port mappings and the container logs.




## Notes and troubleshooting

- If port 3306 is already in use on your machine, change the host port mapping (for example `-p 3307:3306`) and update `DATABASE_URL` in your `.env` accordingly.


