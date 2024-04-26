There are two methods to run the application: (1) running the docker-compose setup or (2) local development setup.

## Docker Compose Setup
In this option, the `docker-compose` command will be used to start the backend and frontend. This setup is favored for launching in an EC2 instance.

As a pre-requisite, ensure that you have followed the [installation guide](https://docs.docker.com/compose/install/) for Docker Compose.

Then, from the top level directory "nhl_dashboard/", run the command `docker compose up`.

Docker will take care of installing all the required packages and launching the frontend and backend on your machine.

## Local Development Setup
TODO