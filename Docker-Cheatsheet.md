List All Exposed Ports

```sh
docker container ls --format "table {{.ID}}\t{{.Names}}\t{{.Ports}}" -a
```