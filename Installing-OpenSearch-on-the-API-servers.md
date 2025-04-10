Follow these commands to install the OpenSearch package on the Unipept API servers:

**1. Install the required dependencies**
```sh
sudo apt-get update && sudo apt-get -y install lsb-release ca-certificates curl gnupg2
```

**2. Add the public GPG key for OpenSearch**
```sh
curl -o- https://artifacts.opensearch.org/publickeys/opensearch.pgp | sudo gpg --dearmor --batch --yes -o /usr/share/keyrings/opensearch-keyring
```

**3. Create an APT repository for OpenSearch**
```sh
echo "deb [signed-by=/usr/share/keyrings/opensearch-keyring] https://artifacts.opensearch.org/releases/bundle/opensearch/2.x/apt stable main" | sudo tee /etc/apt/sources.list.d/opensearch-2.x.list
```

**4. Verify that the repository was created successfully**
```sh
sudo apt-get update
```

**5. Install OpenSearch**
> [!NOTE]
> It's possible that OpenSearch throws an error at the end when installing this way.
> This error is thrown because we didn't provide an admin password, but can be ignored here.
> Since the OpenSearch instance will only be accessible on the local machine, we are going to disable it entirely in later steps.
```sh
sudo apt-get install -y opensearch
```

**6. Edit the main config file and add the following lines**
```sh
sudo nano /etc/opensearch/opensearch.yml
```

Add these lines
```
discovery.type: single-node
network.host: 127.0.0.1
```

**7. Remove the security plugin**
> [!WARNING]
> Doublecheck and make sure that port 9200 is closed on this machine!
> It should only be accessible by this machine locally.
```sh
sudo rm -rf /usr/share/opensearch/plugins/opensearch-security
```

**8. Make sure to set the correct permissions for the directories of OpenSearch**
```sh
sudo chown -R opensearch:opensearch /etc/opensearch /var/lib/opensearch /usr/share/opensearch /var/log/opensearch
```

**9. Move the directories of OpenSearch to another drive**
```sh
sudo systemctl stop opensearch
sudo mkdir -p /mnt/ssd/opensearch-data
sudo chown opensearch:opensearch /mnt/ssd/opensearch-data
sudo rsync -av /var/lib/opensearch/ /mnt/ssd/opensearch-data/
sudo rm -rf /var/lib/opensearch
sudo chmod 750 /mnt/ssd/opensearch-data
```

**10. Update the config file**
```sh
sudo nano /etc/opensearch/opensearch.yml
```

Update this line
```
path.data: /mnt/ssd/opensearch-data
```

**11. Increase max memory of OpenSearch**
```sh
sudo nano /etc/opensearch/jvm.options
```

Change these lines:
```
-Xms40g
-Xmx40g
```

**11. Start OpenSearch again through systemd**
```sh
sudo systemctl start opensearch.service
```

**12. Test if OpenSearch is running successfully**
```sh
curl http://localhost:9200
```