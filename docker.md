# Motivation
Docker was already used early while developing the cartoongrabber as a way to run redis on a windows machine. Therefore, it made sense to explore this topic more.

I am still learning about docker. I will update this page with new info whenever I have something.

# Containers
## cartoongrabber-web
The cartoongrabber-web project, being a standalone web app, is a very good fit for a docker container. A simple dockerfile in the project root turns this component into a docker container.

## cartoongrabber-cli
The cartoongrabber-cli project is a tricky one. I haven't found out yet what to do with it. It is also dockerized, but I haven't found out yet what to do with the docker image.

# docker-compose
docker-compose takes several dependent containers and wires them together. A simple docker-compose.yml file in the cartoongrabber-web project defines the two services that exist (web and redis) and declares their ports. The rest is handled by docker-compose.
To try it out, simply cd into cartoongrabber-web and type `docker-compose up` 