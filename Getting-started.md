# Run project
From root folder run `sudo docker-compose up`

# Useful commands
- Open a shell in 'node' container : `docker exec -it $(docker container ls  | grep 'node' | awk '{print $1}') sh`