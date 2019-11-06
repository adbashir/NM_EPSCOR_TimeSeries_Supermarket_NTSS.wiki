Please follow these steps to setup IG stack. We will be running two separate containers, one for influxdb and other for grafana. We will be using Host IP and ports (In this case public IP and ports of VM ). We assume that you already have docker installed in your VM. The VM which we have been using is Ubuntu 18.04 LTS. 

1. [Composing YML for docker compose](#Composing-YML-for-docker-compose)

#### YML for docker compose

`docker-compose` comes with docker installation. It basically lets you define multiple docker containers configuration in one file and you can run it by using this command:

 ```
docker-compose -f docker-compose.yml up -d
```

Following is the content of docker-compose.yml:

```
                                                                                                                                                                                   ```




