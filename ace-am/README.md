You will need to put a copy of the latest ace-dist in the directory and ensure the version number is correct in the Dockerfile in order to build this image.

This build is based on:

https://github.com/ualibraries/ace-audit-manager

# Build and Push

```
cp <path>/audit-control-environment/ace-dist/target/ace-dist-1.15.0-RELEASE-bin.tar.gz .
docker build --network host --rm -t local/ace-dev .
```
Edit chronopolis docker-compose to test
```
services:
  audit:
    image: 'local/ace-dev'
```
Get personal access token (aka PAT) from github
```
docker tag local/ace-dev:latest ghcr.io/chronopolis-digital-preservation/ace-audit-manager:1.16.0
docker login ghcr.io -u rstanonik
docker push ghcr.io/chronopolis-digital-preservation/ace-audit-manager:1.16.0
```
Make sure the container is public in ghcr.io
