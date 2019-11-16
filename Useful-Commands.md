## Build a Docker Image
`docker build --no-cache -t gitclonemaven --build-arg giturl="https://github.com/pestonm/buildsystem.git" .`

## Start Nexus Instance
`docker run -d -p 8081:8081 --name nexus -v nexus-data:/nexus-data sonatype/nexus3`

## Run the Container - deploy to Nexus Snapshots
`docker run -it -v maven-repo:/root/.m2 gitclonemaven2 mvn clean deploy -s /app/workspace/.m2/settings.xml`


## Useful links
[Docker Hub Nexus 3](https://hub.docker.com/r/sonatype/nexus3/)