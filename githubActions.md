# Github Actions

![img.png](Images/githubActions/a2.png)
[link to excalidraw](https://excalidraw.com/#json=nkGi1zwxt8QofWObY3qyG,ypBqJi5AFsl8-_vnG85F-w)  

When we have to deploy an application to a server we typically follow these steps :-
1. push the code to github
2. do the `ssh` to your server
3. run the paricular deployement command you need to run like docker compose etc.
so there are mostly a lot of manual efforts involved here son here comes into the pictutre the concept of CI/CD


## Github Actions
here we will give step by step instructions in YAML files

like  
1. Whenever there is a PUSH.
2. SSH into my sever.
3. CD home/app
4. git pull.
5. docker compose -D

no as soon as you push the code to github, in github there is something known as runner, they will interpret these YAML commands and execute the given steps automatically based on instructions


### How to declare the actions
1. create a `.github` folder (no other name could be there)
2. Have a subfolder inside that says (`workflows`)
3. now all the `yaml` files within this will be considered as the file for the github actions

github actions gives you the option to create and run the CI/CD pipelines and this is nothing but the series of steps needs to be executed after some event runner executes this  



create the ssh key enter the public in the server and the private in the github actions


example `yaml` file for github actions
```yaml
# Name of the GitHub Actions workflow
# This is what you see in the Actions tab
name: Deploy NodeJS Application to Hostinger

# Event that triggers this workflow
on:
  push:
    # Workflow runs only when code is pushed to the main branch
    branches:
      - main

# Jobs define what actually runs
jobs:
  # Job ID (can be any name, here it's "deploy")
  deploy:
    # The OS used by the GitHub Actions runner
    runs-on: ubuntu-latest

    # Steps are executed sequentially
    steps:
      # Step 1: Checkout repository code into the runner
      - name: Checkout Code
        # Official GitHub action to clone the repo
        uses: actions/checkout@v4

      # Step 2: Deploy the app to the server via SSH
      - name: Deploy Via SSH
        # Third-party GitHub Action to run SSH commands
        uses: appleboy/ssh-action@v1.0.3

        # Configuration for the SSH action
        with:
          # Server IP / domain stored securely in GitHub Secrets
          host: ${{ secrets.SSH_HOST }}

          # SSH username (root user on the server)
          username: root

          # Private SSH key stored in GitHub Secrets
          key: ${{ secrets.SSH_KEY }}

          # Commands that will be executed on the server
          script: |
            # Move to the project directory on the server
            cd /root/nodejs-application-deploy-github-actions

            # Pull latest code from GitHub
            git pull

            # Rebuild and restart containers using Docker Compose
            docker compose up -d --build

```

## Bug in actions/runner
later 
![img.png](Images/githubActions/a1.png)

earlier we had != condition which was causing the infitinite loop since the cpu second the value in miliseconds and if the cpu executed a command after even a delay of 1 milisec it will just go to infinite loop becuase of `!=` condition which ideally should be `<=`