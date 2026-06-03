HistoJS + DSA Recovery Package (June 2026)

## Purpose

This package preserves a known working Digital Slide Archive (DSA) installation that is compatible with HistoJS.

## Contents

dsa_images_2026.tar
Working Docker images for:
- dsarchive/dsa_girder
- dsarchive/dsa_worker
- mongo
- rabbitmq
- memcached

digital_slide_archive_fork.zip
Forked DSA repository containing compatibility fixes.

deploy_docker_fix.patch
Patch changing:

```
    docker.version

to:

    docker.__version__

in deploy_docker.py to support modern Docker Python SDK versions.
```

CORS_settings.png
Screenshot of working DSA CORS configuration.

HistoJS_localhost_working.png
Screenshot proving HistoJS successfully connects to local DSA.

## Installation Summary

1. Restore Docker images:

   docker load -i dsa_images_2026.tar

2. Clone or extract digital_slide_archive_fork.zip

3. Start DSA:

   cd digital_slide_archive/ansible
   python3 deploy_docker.py start

4. Open:

   http://localhost:8080/

5. Login:

   Username: admin
   Password: password

6. Enable CORS:

   Admin Console
   -> Settings
   -> Advanced Settings

   CORS Allowed Origins:

   ```
    *
   ```

7. Configure HistoJS:

   http://localhost:8080/api/v1

## Known Working Environment

Verified June 2026 on Ubuntu Linux.

## Notes

Without enabling CORS, HistoJS cannot communicate with DSA and will display:

```
Cross-Origin Request Blocked
Access-Control-Allow-Origin missing
```

Setting CORS Allowed Origins to "*" resolves the issue.