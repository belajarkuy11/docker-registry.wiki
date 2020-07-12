
# Push Image
docker push < nama-host >/< nama-image >:< version >

# Pull Image
docker pull < nama-host >/< nama-image >:< version >

# Delete Image
- get list name of repository
  > GET < nama-host >/v2/_catalog
- get list tag of repository
  * GET < nama-host >/v2/< name >/tags/list
  * < name > = repository name
- get manifest of repository tag / reference
  > GET < nama-host >/v2/< name >/manifests/< reference >
  * < name > = repository name
  * < refference > = can be tag or digest
- return:
  * the Docker-Content-Digest is response.Header ["Docker-Content-Digest"]
  * the layerDigests is response.body["fsLayers"]["blobSum"]
- delete blobs
  > DELETE < nama-host >/v2/<name>/blobs/< digest >
  * < name > = repository name
  * < digest > = response.body["fsLayers"]["blobSum"]
- delete tags / references
  > DELETE < nama-host >/v2/< name >/manifests/< reference >
  * < name > = repository name
  * < reference > = response.Header["Docker-Content-Digest"]
- garbage-collector
  > docker exec -it -u root <container-name-registry> bin/registry garbage-collect --delete-untagged /etc/docker/registry/config.yml