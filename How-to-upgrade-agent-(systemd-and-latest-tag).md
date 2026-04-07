**$${\color{red}Latest \space TAG \space is \space Not \space Recommended}$$**

It is possible to **upgrade your agent from netbox** with the following setup. 

Use _systemd_ (ex: _/etc/systemd/system/netbox-docker-agent.service_) with a similar configuration : 

```
        [Unit]
        Description=Netbox Docker Agent
        After=docker.service
        Requires=docker.service
        [Service]
        TimeoutStartSec=0
        ExecStartPre=-/usr/bin/docker pull saashup/netbox-docker-agent
        ExecStartPre=-/usr/bin/docker rm --force netbox-docker-agent
        ExecStart=/usr/bin/docker run -p 1880:1880 -e ENABLE_EDITOR=1 -v /var/run/docker.sock:/var/run/docker.sock:rw -v netbox-docker-agent:/data --name netbox-docker-agent saashup/netbox-docker-agent
        ExecStop=/usr/bin/docker stop netbox-docker-agent
        Restart=always
        RestartSec=5s
        [Install]
        WantedBy=multi-user.target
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
