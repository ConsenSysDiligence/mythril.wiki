All Mythril releases, starting from `v0.18.3`, are published to DockerHub as
Docker images under **mythril/myth** name.

To use them:

- [Install Docker CE](https://docs.docker.com/install/).

- Pull the latest release of **mythril/myth**:
  ```bash
  $ docker pull mythril/myth
  ```
- Use `docker run mythril/myth` the same way you would use `myth` command, e.g.:
  ```bash
  $ docker run mythril/myth --help
  $ docker run mythril/myth -dc "0x6060"
  $ docker run mythril/myth -xc aabc
  ```
