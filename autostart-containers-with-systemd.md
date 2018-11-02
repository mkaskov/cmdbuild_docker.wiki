Create unit for container with db  
/etc/systemd/system/bla-bla-db.service # any name
   
> [Unit]  
> Description=bla-bla-db docker container # any name  
> Requires=docker.service  
> After=docker.service  

> [Service]  
> Restart=always  
> ExecStart=/usr/bin/docker start -a bla-bla-db # bla-bla-db - container name  
> ExecStop=/usr/bin/docker stop -t 2 bla-bla-db # bla-bla-db - container name  
> TimeoutSec=30  

> [Install]  
> WantedBy=multi-user.target  

Create unit for container with app  
/etc/systemd/system/bla-bla-app.service # any name

> [Unit]  
> Description=bla-bla-app docker container # any name  
> Requires=docker.service  
> After=docker.service bla-bla-db.service  

> [Service]  
> Restart=always  
> ExecStart=/usr/bin/docker start -a bla-bla-app # bla-bla-app - container name  
> ExecStop=/usr/bin/docker stop -t 2 bla-bla-app # bla-bla-app - container name  
> TimeoutSec=30  

> [Install]  
> WantedBy=multi-user.target  

systemctl daemon-reload

start containers
systemctl start bla-bla-db.service
systemctl start bla-bla-app.service

stop containers - stop

enable autostart containers
systemctl enable bla-bla-db.service
systemctl enable bla-bla-app.service

disable autostart - disable