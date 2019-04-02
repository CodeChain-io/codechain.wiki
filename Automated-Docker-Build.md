If you push any commits to the “docker-build” branch, the job which creates a docker image will run.

When the job is finished, the docker image will be pushed to the [docker hub repository](https://hub.docker.com/r/kodebox/codechain/).

The docker image’s tag will be the commit hash of the “docker-build” branch.

You can use it by using the command `docker pull kodebox/codechain:v1.0.0`.
