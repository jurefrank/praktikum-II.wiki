There are some requirements to deploy our service. This deployment tutorial is targeting Docker platform.
To build on docker you will need docker and docker-compose. Our deployment kind of depends on three images, fr4nk97/praktikum-ii which is our main image. This image is built on latest wildfly image and already deploys project. It deploys from our github repository jurefrank/praktikum-II, from master branch, with Dockerfile which moves parts of build folder to make deployable service. As soon as we push new version to github master branch docker hub automatically builds fr4nk97/praktikum-ii image. We also depend on Watchtower image and container, this is key to automatic deployment as it pulls new latest image and applies it to current container. Last but not least we use docker-compose.yml for defining our mongodb container for storing users to be able to login and register.
Our docker hub repo: https://hub.docker.com/r/fr4nk97/praktikum-ii/

Instructions:
1. docker pull v2tec/watchtower
2. docker run -d --name watchtower -v /var/run/docker.sock:/var/run/docker.sock v2tec/watchtower
3. Locate to docker-compose.yml and use command: docker-compose up
4. If mongodb is not running use docker start
5. docker inspect mongo and take a not of ip address and network configuration
6. docker pull fr4nk97/praktikum-ii
7. docker run --name <name> -p 8080:8080 -p 8443:8443 -p 9990:9990 --link <mongoname>:<mongoname> --net <noted_network_of_mongo> -it fr4nk97/praktikum-ii

Some additional commands if you are not familiar with docker that might get in hand:
docker start <container>
docker attach <container>
docker exec -u 0 -it <container> <cmd>
Sequence to leave docker container without stoping it CTRL+P, CTRL+Q


!!!Very important!!!

Server must have configured host file which is either located in bin folder or in same folder as ../wildfly one folder infront of wildfly folder. Host file is read row by row. First row IP ADDRESS, second row PORT, if necessary third row for USERNAME and fourth for PASSWORD. Note host file is legit only if it has 2 or 4 rows.

Example of host file:

172.19.0.2

27017

root

root