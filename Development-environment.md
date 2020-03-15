# Requirements
Docker and docker-compose are needed.  

> A [beginner’s guide](https://www.freecodecamp.org/news/a-beginners-guide-to-docker-how-to-create-your-first-docker-application-cc03de9b639f/?source=rss------programming-5) to Docker — how to create your first Docker application
## Install
### Mainstream OS
Installation instructions are available [here](https://docs.docker.com/compose/install/)

### Arch/Manjaro Linux
Install the `docker` + `docker-compose` packages from AUR. 
> And for you noobs, [here some tips](#noobs)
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
![image](https://user-images.githubusercontent.com/12049360/76068636-c8ae8a80-5f91-11ea-8ef2-62a3ae685f5b.png)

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

![image](https://user-images.githubusercontent.com/12049360/76068885-470b2c80-5f92-11ea-920e-5d2c7410a39c.png)

### Modify `docker-compose.yml`
Add
```yaml
environment:
  POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
```
to `postgresql` configuration

![image](https://user-images.githubusercontent.com/12049360/76069043-8fc2e580-5f92-11ea-9c2c-935641238b11.png)

---

## Noobs
:warning: Here is my config:  
- OS: linux **Manjaro**
- Git client: **Gitkraken**
- Edition Software: **Atom** (+ platform.io but not needed)
- Installed **docker** and **docker-compose** packages via AUR
### to test if your install is ok
Just write `docker-compose` in a terminal  
If installed, you should have something like that:  
![image](https://user-images.githubusercontent.com/12049360/76067231-55a41480-5f8f-11ea-9df3-cb196ed76fac.png)
### where is my files?
Well, it's where you put it when cloning. For ex, I put it in my home folder under `.../github/app-membres/`
### Open it with Atom
![image](https://user-images.githubusercontent.com/12049360/76066887-b848e080-5f8e-11ea-8fee-8e0f5654528e.png)

And now, you are ready to edit files as explain in [the steps to configure this container](#configuration)  
![image](https://user-images.githubusercontent.com/12049360/76067032-f80fc800-5f8e-11ea-8515-910d1c8c02b7.png)

### You'll maybe need to use the magic word
![image](https://user-images.githubusercontent.com/12049360/76073135-76716780-5f99-11ea-8651-6776983b6c50.png)

`sudo dockerd`, `sudo docker-compose up`, `sudo docker-compose build`

### the docker Daemon
If like me, docker service is not set to start with OS startup, then you need to start it manually with `dockerd`, before launching `docker-compose up`.   

> It's best to open 2 terminals because this one will be busy logging Docker activities and you'll need to `Ctrl+C` to stop the service.  I didn't find a simpler way to do it and to add `-d` is only working for `docker-compose` 

_More to read about docker daemon config [here](https://docs.docker.com/config/daemon/)_  

### If new dependency added to this container
You'll need to pull the last version from github then rebuild the container with `docker-compose down && docker-compose up --build` (as explained by @121593)
> But for me, maybe because I'm on linux, this command is not working, I use then `sudo docker-compose build` which do perfectly the job. I think I don't need to `docker-compose down` because I don't run the container in the background (with `-d`)... I don't know. I'm a noob.
