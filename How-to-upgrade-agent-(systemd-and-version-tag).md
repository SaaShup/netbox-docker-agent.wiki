It is possible to **upgrade your agent from netbox** with the following setup. 

Use _systemd_ (ex: _/etc/systemd/system/netbox-docker-agent.service_) with a similar configuration : 

```
[Unit]
Description=Netbox Docker Agent
After=docker.service
Requires=docker.service

[Service]
TimeoutStartSec=0
ExecStart=/home/debian/upgrade-agent.sh
ExecStop=/usr/bin/docker stop netbox-docker-agent
Restart=always
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

upgrade-agent.sh script :

```
#!/bin/bash
 
_quit(){ 
    local retCode="$1" msg="${*:2}"
 
    printf '%s\n' "$msg"
    exit "$retCode"
}
 
: "${DEBUG:=0}"
: "${API_USERNAME:=admin}"
: "${API_PASSWORD=\$2a\$08\$s.NFdSn4Gm4d7gHErya//e6O8RO1/3f7TZ7zflXJ9jfFV0cI6jGwK}"
: "${ADMIN_USER:=admin}"
: "${ADMIN_PASSWORD=\$2a\$08\$s.NFdSn4Gm4d7gHErya//e6O8RO1/3f7TZ7zflXJ9jfFV0cI6jGwK}"
: "${PORT:=1880}"
: "${DOCKER_SOCKET:=/var/run/docker.sock}"
 
extra_args=(
    "-e API_USERNAME=${API_USERNAME}"
    "-e API_PASSWORD=${API_PASSWORD}"
    "-e ADMIN_USER=${ADMIN_USER}"
    "-e ADMIN_PASSWORD=${ADMIN_PASSWORD}"
)
extra_args+=("-e ENABLE_EDITOR=1")
[[ -n "$DISABLE_EXEC" ]] && extra_args+=("-e DISABLE_EXEC=1")
[[ -n "$DISABLE_SSL_CHECK" ]] && extra_args+=("-e DISABLE_SSL_CHECK=1")
[[ -n "$NODE_EXTRA_CA_CERTS" ]] && extra_args+=("-e NODE_EXTRA_CA_CERTS=${NODE_EXTRA_CA_CERTS}")
[[ -n "$NETBOX_URL" ]] && extra_args+=("-e NETBOX_URL=${NETBOX_URL}")
 
if (( DEBUG > 0 )); then
    set -x
    _run="echo"
else
    _run=""
fi

NETWORK_NAME="mgmt"

if ! docker network inspect "$NETWORK_NAME" >/dev/null 2>&1; then
    echo "Docker network '$NETWORK_NAME' does not exist. Creating it..."
    docker network create "$NETWORK_NAME"
else
    echo "Docker network '$NETWORK_NAME' already exists."
fi

docker_run() {
    $_run docker run --network "$NETWORK_NAME" --name "$container_name" -v "${DOCKER_SOCKET}:/var/run/docker.sock:rw" -v netbox-docker-agent:/data "${extra_args[@]}" -p "${PORT}:1880" "${image_name}:${latest_release[0]}"
}
 
for bin in curl jq docker; do
    type "$bin" &>/dev/null || _quit 1 "Required binary '$bin' not found. Please install it."
done
 
image_name="saashup/netbox-docker-agent"
arch_name="amd64"
container_name="netbox-docker-agent"
 
mapfile -t latest_release < <(curl -s "https://registry.hub.docker.com/v2/repositories/${image_name}/tags/?page_size=100" | jq --arg arch "$arch_name" -r '.results[] | select((.images[]?.architecture==$arch) and (.name|test("v.*")) ) | .name ' )
 
 
[[ ${#latest_release[@]} -eq 0 ]] && _quit 1 "No releases found for image '$image_name' with architecture '$arch_name'."
 
image_sha="$(docker inspect --format='{{ index .Image }}' "$container_name")"
image_version="$(docker image inspect --format='{{index .RepoTags 0 }}' "${image_sha/sha256:/}")"
 
if [[ -z "$image_sha" ]]; then
    docker_run
    _quit 0 "Container '$container_name' started with the latest image version '${latest_release[0]}'."
fi
 
if [[ -z "$image_version" ]]; then
    docker_run 
    _quit 0 "Container '$container_name' started with the latest image version '${latest_release[0]}'."
fi
 
if [[ "${image_version##*:}" != "${latest_release[0]}" ]]; then
    printf 'Updating container "%s" to version "%s" ... \n' "$container_name" "${latest_release[0]}"
 
    $_run docker pull "${image_name}:${latest_release[0]}" || _quit 1 "Failed to pull the latest image."
 
    $_run docker stop "$container_name" || _quit 1 "Failed to stop the container '$container_name'."
    $_run docker rm "$container_name" || _quit 1 "Failed to remove the container '$container_name'."
 
    docker_run || _quit 1 "Failed to start the new container with the latest image."
    _quit 0 "Container '$container_name' updated successfully to version '${latest_release[0]}'."
else
    if [ "$(docker inspect -f '{{.State.Running}}' "$container_name" 2>/dev/null)" = "false" ]; then
      $_run docker start -a "$container_name" || _quit 1 "Failed to start the container '$container_name'."
    fi
    _quit 0 "Container '$container_name' is already up-to-date with version '${image_version##*:}'."
fi
```

Reload systemd and enable the service:
```
sudo systemctl daemon-reload
sudo systemctl enable netbox-docker-agent
sudo systemctl start netbox-docker-agent
```

If you run the _netbox-docker-agent_ with this configuration you can then connect to your _netbox_ to upgrade.

Go on the host you want to upgrade and check version and status : 

![Screenshot from 2025-05-28 11-26-31](https://github.com/user-attachments/assets/a9b79585-c20f-4f2e-8f1c-29c3f94f2708)

Then select the _netbox-docker-agent_ container on this host : 

![Screenshot from 2025-05-28 11-27-03](https://github.com/user-attachments/assets/f3e4aa9e-21d6-43ba-a9ae-8b840bcc685f)

Click on the stop Button : 
![Screenshot from 2025-05-28 14-05-33](https://github.com/user-attachments/assets/a4609259-bc32-4756-82f0-486b9c0fec2a)

**By stopping the container _systemd_ will detect it and launch the pull / delete and create of the _netbox-docker-agent_ container.**

Going back on the Host you will see a new _netbox-docker-agent_ container. Select it and check the status : 

![Screenshot from 2025-05-28 11-28-01](https://github.com/user-attachments/assets/b345006d-468f-4b97-a83f-6cb63b94464c)

Going back on the host page you will see the new version of the host agent : 

![Screenshot from 2025-05-28 11-28-42](https://github.com/user-attachments/assets/c93e97d8-6d5a-4a68-9b76-6fe9293fb7c8)

Voila! Your agent is up to date.
