There are two methods to run the application: (1) running the docker-compose setup or (2) local development setup.

## Docker Compose Setup
In this option, the `docker-compose` command will be used to start the backend and frontend. This setup is favored for launching in an EC2 instance.

As a pre-requisite, ensure that you have followed the [installation guide](https://docs.docker.com/compose/install/) for Docker Compose.

Then, from the top level directory "nhl_dashboard/", run the command `docker compose up`.

Docker will take care of installing all the required packages and launching the frontend and backend on your machine.

## Local Development Setup

In this option, the user will be required to start each resource through the command line. 

### Backend
__To start the FastAPI server__:
1. Ensure you have a virtual env. Activate your virtual env: `source env/bin/activate`
1. Change directory into backend: `cd backend`
1. Install all packages found in the backend directory: `pip install -r requirements.txt`
1. Start the FastAPI server: `uvicorn app:app --reload`

A UI for the API is provided by FastAPI through http://127.0.0.1:8000/docs#/

__To write queries against the sqlite3 db__:
1. Activate the virtual env: `source env/bin/activate`
1. Start the sqlite3 editor: `sqlite3`
1. Open the database file from backend: `.open db.sqlite`
1. Ensure all tables are present:

```
sqlite> .tables
boxscores  penalties  schedules  shots    
faceoffs   rosters    shifts     teams  
```

### Frontend
Ensure that you have node installed ([macOS directions](https://formulae.brew.sh/formula/node)).
1. Change directory into frontend: `cd frontend`
1. Install the necessary packages: `npm install`
1. Build the app: `npm run build -- --configuration development`
1. Start the app: `ng serve --host 0.0.0.0 --configuration development`

The app is accessible at http://localhost:4200/team/analysis