## Local Debug
* Clone the repository to your preferred location: `git clone git@github.com:TomerG2/mini-hacker-news.git`
  * Set your GOROOT, requires Go 1.18 (you can use [GVM](https://github.com/moovweb/gvm) to easily install Go)
* Run `go mod download`
* Run `main.go` 
  * Configure `env.local` as env file for your ide

## Build Docker-Compose and test Posts API
* This will run both server and mongodb in docker: `docker-compose --env-file ./env/docker.env up --build -d`
  * Don't forget to stop your IDE so there won't be a conflict on port 8080
* Navigate to http://localhost:8080/posts
  * you should see the following response: `{"posts":[]}`

## Run in IDE
* This will run only mongodb in docker: `docker-compose --env-file ./env/local.env up -d mongodb`