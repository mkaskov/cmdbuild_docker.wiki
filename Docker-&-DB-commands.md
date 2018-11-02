## Docker commands

Start selected container  
`docker start <container_name>`

Stop selected container  
`docker stop <container_name>`

Restart selected container  
`docker restart <container_name>`

Get information about container  
`docker inspect <container_name>`

Stop all containers  
`docker stop $(docker ps)`

Delete all containers  
`docker rm $(docker ps -a -q)`

Delete all images  
`docker rmi $(docker images -q)`

## Database commands

Backup

    docker exec  -u postgres your-db-container pg_dumpall -c > dump_`date +%d-%m-%Y"_"%H_%M_%S`.sql

Restore  

    cat your_dump.sql | docker exec -i your-db-container psql -U postgres
