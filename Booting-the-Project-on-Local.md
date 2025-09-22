# To Run the Project Locally:

- You must have everything in [Setup Guide](https://github.com/DevDogs-UGA/Community-Resource-Forum/wiki/Setup-Guide) completed.

## Each Time you Sit Down to Develop

- **Sync your fork** on your cloud repo page (e.g., `https://github.com/[YOUR_USER_HERE]/Community-Resource-Forum`)

- Pull your cloud repository changes to your local repository with `git pull` in the terminal in your project directory folder (e.g., `Community-Resource-Forum`)

- Run `pnpm install` (for any changes in dependencies)

- You're all caught up to continue working!

## Running on localhost

You will need to use **2 terminal windows** to run the project locally:

### Terminal Window 1

`pnpm dev`

If this is your first time running it, wait for the db to download and for the terminal to output 'Ready in 4.7s' or something similar. This is a script made by us to run the docker (container) commands



### Terminal Window 2

`pnpm db:migrate`

This will finish with 'migrations applied successfully!'. This is a script created by us to run all of the schema setup with Drizzle for our MySQL local db to run.

#### When you are Finished and want to close the image

- Go to Terminal Window 1

- Type `CRTL+C`

- Run `docker compose down`

## Picture References

Sync:

<img width="1205" height="733" alt="image" src="https://github.com/user-attachments/assets/d2488fe5-04ac-4a57-a487-de3a8f315812" />

Git pull:

<img width="694" height="278" alt="image" src="https://github.com/user-attachments/assets/9fead179-175d-45b6-84ad-f91f64c593f2" />

