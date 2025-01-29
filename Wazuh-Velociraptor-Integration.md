```bash
sudo ./modules/velociraptor/velociraptor/velociraptor --config server.config.yaml config api_client --name admin --role administrator api.config.yaml
```

```bash
sudo cp modules/velociraptor/velociraptor/api.config.yaml iris-web/docker/api.config.yaml
```

```bash
sudo docker-compose -f iris-web/docker-compose.yaml down
```

```bash    
sudo docker-compose -f iris-web/docker-compose.yaml up -d