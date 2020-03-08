# Requirements
Docker and docker-compose are needed.
## Install
### Mainstream OS
Installation instructions are available [here](https://docs.docker.com/compose/install/)

### Arch/Manjaro Linux
Install the `docker` + `docker-compose` packages from AUR. 

## Docker 101 
1. [What is Docker and what it can do for you?](https://www.youtube.com/watch?v=EmrikChpdfY) [in 20 minutes] with examples  
1. [Docker compose tutorial for beginners](https://www.youtube.com/watch?v=4EqysCR3mjo) by example [all you need to know]  


# Configuration
The code from the repository does not works right away, some configuration is needed.

### Create a `.env` file
Configuration is read from this file, placed at the project root folder.
It should look like : 
```
EMAIL_API_KEY=123
EMAIL_DOMAIN=openfab.be
PG_HOST=postgresql
PG_PORT=5432
PG_USER=postgres
PG_DB=
PG_PASSWORD=123
VATLAYER_KEY=132
POSTGRES_PASSWORD=123
```

### Create sequelize-cli config
[Optional] Used to apply database updates, and to load test data


Create a file at `config/database.json` that contains something of this kind :
```json
{
  "development": {
    "username": "postgres",
    "password": 123,
    "database": "",
    "host": "postgresql",
    "dialect": "postgres",
    "operatorsAliases": false
  },
  "test": {
  },
  "production": {
  }
}
```

### Modify `docker-compose.yml`
Add
```yaml
environment:
  POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
```
to `postgresql` configuration
