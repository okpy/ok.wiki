V3 uses a few external services for deployment

- Docker Hub (hub.docker.com) 
 * Docker Hub stores docker image builds for the ok app 
 * [ok-server](https://hub.docker.com/r/cs61a/ok-server) is the manually pushed version
 * [ok](https://hub.docker.com/r/cs61a/ok-server) is automatically built on pushes to github and tags that start with v3 

- Quay (Quay.io) 
 * Same as docker above, but only the automatic parts. 
 * Serves as backup host for docker images

- Kubernetes/GKE 
 * See google cloud console and kubernetes.md
 * Runs our containers on clusters 

