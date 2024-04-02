Follow the steps below to setup the probability API. Please note that these instructions require [Docker](https://docs.docker.com/get-docker/).

## Quick Start
1. Pull the Docker image (`docker pull sgerstner/probability-api`)
2. Start the Docker container (`docker run -d --name probability-api
                                --publish 8080:8080 --env API_KEY=apikey
                                --env URL=http://localhoost:8080
                                --env CONTACT_NAME=name
                                --env CONTACT_EMAIL=contact@example.com
                                --env SERVER_DESC=Production
                                --restart unless-stopped
                                sgerstner/probability-api:latest`)