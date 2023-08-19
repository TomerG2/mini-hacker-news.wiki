## Local Debug
* Clone the repository
* Set your GOROOT (requires Go 1.18)
* Run `go mod download`

## Run in docker
* This will run both server and mongodb in docker: `docker-compose --env-file ./env/docker.env up --build -d`

## Run in IDE
* This will run only mongodb in docker: `docker-compose --env-file ./env/local.env up -d mongodb`