# docker image prune

you can do this via the portainer ui, but this is the command line version

```
sudo docker image prune
...
Total reclaimed space: 10.65GB
```


# How to determine disk usage for the volumes

ssh to server

```
sudo docker volume ls
sudo docker volume inspect VOLUME_NAME
sudo du -s -BG "Mountpoint"
```

```shell
ubuntu@ip-172-31-9-0:~$ sudo docker volume ls
DRIVER    VOLUME NAME
local     dagster_v2_dagster-postgres
local     dagster_v2_dagster-storage
local     graph
local     logs
local     minio
local     traefik_data
ubuntu@ip-172-31-9-0:~$ sudo docker volume inspect graph
[
    {
        "CreatedAt": "2023-06-02T23:27:19Z",
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/graph/_data",
        "Name": "graph",
        "Options": null,
        "Scope": "local"
    }
]
ubuntu@ip-172-31-9-0:~$ sudo du -s -BG /var/lib/docker/volumes/graph/_data
46G     /var/lib/docker/volumes/graph/_data
```

more details on graph
```
sudo su root
cd /var/lib/docker/volumes/graph/_data
ls -al
```