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

  Mind, to pass a file from your host machine to the dockerized Mythril, you must mount its containing folder to the container properly; e.g. for `contract.sol` file in the current working directory do:
  ```bash
  $ docker run -v $(pwd):/tmp mythril/myth -x /tmp/contract.sol
  ```
  
  If you want to run mythril on a truffle project then you need to move to the working directory through docker and then execute it, like:
  
   ```bash
   $ docker run -v $(pwd):/tmp -w "/tmp/" mythril/myth --truffle
   ```

