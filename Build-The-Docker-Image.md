Docker CE can be used to build Mythril Docker Image. Please refer [Docker CE docs](https://docs.docker.com/install/) to setup Docker for your environment. Once docker is installed use the below steps to build the mythril docker image.

```bash
$ git clone https://github.com/ConsenSys/mythril/
$ cd mythril
$ docker build -t mythril .
```

Once the image is build, you can use `docker run mythril` the same way you would use `myth` command, e.g.:
```bash
$ docker run mythril --help
$ docker run mythril -dc "0x6060"
$ docker run mythril -xc aabc
```