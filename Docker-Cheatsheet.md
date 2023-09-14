List All Exposed Ports

```sh
docker container ls --format "table {{.ID}}\t{{.Names}}\t{{.Ports}}" -a
```

More: [docker-container-ls](https://manpages.ubuntu.com/manpages/lunar/en/man1/docker-container-ls.1.html)