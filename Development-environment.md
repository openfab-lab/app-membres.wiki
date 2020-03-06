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
It should be located at `config/database.json` and contains something of this kind :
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

### Fix registration problem
An email is to be sent on registration, which will fail with the dev parameters.
You need to edit `controllers/inscription/etape4.js` and comment the lines responsible for the message e.g : 
```javascript
return mailgun.sendMessage(message)
   .then(result => {
// ...
   })
```

`@todo: use NODE_ENV to conditionally skip mail sending ?`