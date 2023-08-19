## Local Debug
* Clone the repository
* Set your GOROOT (requires Go 1.18)
* Run `go mod download`
* Run docker-compose only for DB: `docker-compose --env-file ./env/hacker.env up --build -d mongodb`

## Docker-Compose Instructions
* Run docker compose: `docker-compose --env-file ./env/hacker.env up --build -d`
