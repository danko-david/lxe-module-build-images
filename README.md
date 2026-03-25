# LXE ECorp module build image

This module is part of the [LXE ecorp ecosystem](https://www.linuxengineering.eu/resources/project/ecorp/).

This project provides Docker images for use within GitLab CI/CD pipelines; various projects
within the ecorp infrastructure rely on the images built by this repository.

Once imported into an ecorp infrastructure GitLab instance, the project is 
built automatically, and the resulting images become available on the host machine.

Build jobs are tagged with 'core', ensuring they run in a container with access to the host machine's Docker socket.
