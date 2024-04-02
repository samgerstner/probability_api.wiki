Follow the steps below to compile the source code and build the Docker image. Please note that these instructions require [Docker](https://docs.docker.com/get-docker/), [Apache Maven](https://maven.apache.org/download.cgi), and [Git](https://git-scm.com/downloads).

## Building From Source
1. Clone the GitHub repository (`git clone https://github.com/samgerstner/probability_api.git`)
2. Move into the project directory (`cd probability_api`)
3. Run maven installation command (`mvn install -DskipTests`)
4. Compile the project JAR file (`mvn clean package -DskipTests`)
4. Build the Docker image (`docker build -t probability-api:latest .`)