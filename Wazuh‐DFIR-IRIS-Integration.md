This guide provides step-by-step instructions to integrate Wazuh, an open-source security monitoring platform, with DFIR-IRIS, a digital forensics and incident response (DFIR) platform. By integrating these tools, organizations can enhance their security posture by correlating threat intelligence, log analysis, and incident response workflows.

* Open the Wazuh configuration file:

```bash
sudo nano wazuh-docker/single-node/config/wazuh_cluster/wazuh_manager.conf
```
* Configure Wazuh to forward alerts to DFIR-IRIS by copy this script:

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

* Ensure the script paste between `<ossec_config>` and `</ossec_config>` tag

* Please refer to this example:

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-iris5.png)

* At this stage you need to copy the API DFIR-IRIS into the script.

* Access DFIR-IRIS page and login to get API key.

* Click `My settings` to get the API key.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-iris3.png)

* Copy the API key to the script for integration between Wazuh and DFIR-IRIS

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-iris4-edit.png)

* Here is the example of the script after filled with `your server ip` and `api key`.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-iris6-edit.png)

* Press `Ctrl + o` and `Enter` in your keyboard for confirm the edited file.

* Press `Ctrl + x` to exit the text editor.

* Execute the `main.sh` to access the socarium main menu page.

```bash
./main.sh
```

* Select `Socarium Configurations`. 

![](https://github.com/wahyusutejo1986/soc/blob/master/images/config1.png)

* Select `Integration Wazuh - DFIR IRIS`.

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-iris1.png)

* Integration process is finish

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-iris7.png)

* Verify the Wazuh docker service.

```bash
sudo docker-compose -f wazuh-docker/single-node/docker-compose.yml ps -a
```

![](https://github.com/wahyusutejo1986/soc/blob/master/images/wazuh-iris8.png)

