# Running HistoJS with a Local Digital Slide Archive (DSA)

## Why Use a Local DSA?

Several public DSA servers previously used by HistoJS are no longer available. Running a local DSA instance ensures that HistoJS remains fully functional and independent of external servers.

This guide describes the exact steps used to successfully run HistoJS with a local DSA instance based on this forked repository.

---

# Prerequisites

Install:

```bash
sudo apt update
sudo apt install git docker.io python3-pip
```

Add your user to the Docker group:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

Verify Docker:

```bash
docker --version
docker ps
```

---

# Clone the forked old DSA Repository

```bash
git clone  https://github.com/Mmasoud1/digital_slide_archive.git
cd digital_slide_archive/ansible
```

---

# Compatibility Fix for Modern Docker Python SDK

Older versions of DSA expect:

```python
docker.version
```

to be a version string.

Modern Docker SDK versions expose:

```python
docker.__version__
```

instead.

Open:

```bash
ansible/deploy_docker.py
```

Find:

```python
if not (LooseVersion('1.9') <= LooseVersion(docker.version)):
```

Replace with:

```python
if not (LooseVersion('1.9') <= LooseVersion(docker.__version__)):
```

This modification is required for modern Python and Docker installations.

---

# Start DSA

From:

```bash
cd digital_slide_archive/ansible
```

Run:

```bash
python3 deploy_docker.py start
```

The first startup may take several minutes while Docker images are downloaded and configured.

When complete, open:

```text
http://localhost:8080
```

Default credentials:

```text
Username: admin
Password: password
```

---

# Enable CORS for HistoJS

HistoJS communicates with DSA through the Girder API.

Without CORS enabled, browsers will block requests and HistoJS will show:

```text
No JSON response for request
Cross-Origin Request Blocked
Access-Control-Allow-Origin missing
```

To fix this:

1. Login as admin.
2. Open:

```text
Admin Console
→ Settings
→ Advanced Settings
```

3. Locate:

```text
CORS Allowed Origins
```

4. Set:

```text
*
```

5. Click:

```text
Save
```

After saving, HistoJS should immediately be able to communicate with DSA.

---

# Configure HistoJS

Add the local DSA endpoint:

```text
http://localhost:8080/api/v1
```

Example host entry:

```text
Name: Local DSA
Path: http://localhost:8080/api/v1
```

<img width="648" height="405" alt="image" src="https://github.com/user-attachments/assets/a881ac50-acd3-43c7-a05a-9bf76f44da5a" />


---

# (Optional) Verify DSA API

Test:

```bash
curl http://localhost:8080/api/v1/system/version
```

Expected output:

```json
{
  "release": "...",
  "serverStartDate": "..."
}
```

---

# Stop DSA

```bash
python3 deploy_docker.py stop
```

---

# Restart DSA

```bash
python3 deploy_docker.py restart
```

---

# Remove DSA Containers

```bash
python3 deploy_docker.py rm
```

This removes the containers but preserves data stored in:

```text
~/.dsa
```

---

# Persistent Data Location

By default DSA stores:

```text
~/.dsa/
```

including:

```text
~/.dsa/assetstore
~/.dsa/db
~/.dsa/logs
```

These directories should be backed up regularly.

---

# Backup Working DSA Data

Create a backup:

```bash
tar -czvf dsa_backup.tar.gz ~/.dsa
```

Restore:

```bash
tar -xzvf dsa_backup.tar.gz -C ~
```

---

# Backup Docker Images

To preserve a known working DSA installation:

```bash
docker save \
dsarchive/dsa_girder:latest \
dsarchive/dsa_worker:latest \
mongo:latest \
rabbitmq:management \
memcached:latest \
-o dsa_images.tar
```

Restore later:

```bash
docker load -i dsa_images.tar
```

This guarantees future availability even if images disappear from Docker Hub.

---

# Recommended Long-Term Preservation

Keep:

1. Forked DSA repository.
2. Docker image archive (`docker save`).
3. ~/.dsa backup.
4. This installation guide.

With these four items, a fully working HistoJS + DSA environment can be restored even if public DSA servers are no longer available.
