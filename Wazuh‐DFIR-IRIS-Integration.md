```bash
sudo nano wazuh-docker/single-node/config/wazuh_cluster/wazuh_manager.conf
```
```python
  <!-- IRIS integration -->
  <integration>
    <name>integration-iris.py</name>
    <hook_url>https://<IRIS_IP_ADDRESS>/alerts/add</hook_url>
    <level>7</level>
    <api_key><IRIS_API_KEY></api_key> <!-- Replace with your IRIS API key -->
    <alert_format>json</alert_format>
  </integration>
```

```bash
./main.sh
```

```bash
sudo docker-compose -f wazuh-docker/single-node/docker-compose.yml ps -a
```

