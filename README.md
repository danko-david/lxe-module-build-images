# LXE ECorp module build image

This module is part of the [LXE ecorp ecosystem](https://www.linuxengineering.eu/resources/project/ecorp/).

This project provides Docker images for use within GitLab CI/CD pipelines; various projects
within the ecorp infrastructure rely on the images built by this repository.

Once imported into an ecorp infrastructure GitLab instance, the project is 
built automatically, and the resulting images become available on the host machine.

Build jobs are tagged with 'core', ensuring they run in a container with access to the host machine's Docker socket.

## Images

An image is a directory with a `Dockerfile` and a `version` file, named after the directory
(`devops-build-image`). Its `description` file is the one-line description on Docker Hub (at most
100 characters); the page there is the image's own `README.md`, or this one.

```
./build-images images                 the images and their version
./build-images ci_ensure [image...]   build and publish the versions not yet published, update Docker Hub descriptions
./build-images ci_weekly [image...]   rebuild on the newest base images, publish as <version>-<year>w<week> and latest
./build-images dockerhub_readme       send the descriptions and READMEs to Docker Hub
./build-images run_tests              offline tests
```

The pipeline calls the same commands. Raising `version` publishes a new image with the next
pipeline on the default branch. The weekly build (`1.1.0-26w49` is the build of ISO week 49 of
2026) ships the fixes of Debian and the tools without a new version; it runs in a pipeline
schedule on the default branch (CI/CD > Schedules, Monday early morning). Inside an ecorp
infrastructure the images are built into the docker of the host, and pushed nowhere unless a
variable below says so.

| Variable | Meaning |
| --- | --- |
| `DOCKERHUB_USERNAME`, `DOCKERHUB_PASSWORD` | Docker Hub login. The password is a personal access token with read, write and delete scope. Without them nothing goes to Docker Hub. |
| `DOCKERHUB_NAMESPACE` | Docker Hub namespace of the images, `lxeu` by default. |
| `GITLAB_DOCKER_REGISTRY` | Also push to this GitLab registry, logged in with the job token. |
| `FORCE_BUILD_IMAGE` | Build even if the version is published already. |
| `NOT_LATEST` | Do not move `latest` to the built image. |
| `DEBUG_CATCH_CONTROL` | Makes a job wait forever before its work, to enter the job container. |
