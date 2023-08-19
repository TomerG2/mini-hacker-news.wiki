## Project Intro
* Clone the repository
* Set your GOROOT (requires Go 1.18)
* Run `go mod download`

## Docker-Compose Instructions
* Create new file env file under `~/hacker.env`
* Receive env file (contains DB user, password, etc)
* Init compose: `docker-compose --env-file ~/hacker.env up --build -d`
