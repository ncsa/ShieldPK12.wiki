## What is Docker
Docker is a set of platform as a service products that use OS-level virtualization to deliver software in packages called containers. Containers are isolated from one another and bundle their own software, libraries and configuration files; they can communicate with each other through well-defined channels. [Read More...](https://www.docker.com/)

Our app leverages Docker technology: the [flask](https://flask.palletsprojects.com/en/2.0.x/) based app itself, [Nginx](https://www.nginx.com/) web server, as well as [Certbot](https://certbot.eff.org/) are all individual, self-contained docker images. For each image, we use `dockerfile` to to build the image (see below section).

**To install Docker on various platform, visit [here](https://docs.docker.com/engine/install/).**

## What is Docker Compose
Compose is a tool for defining and running multi-container Docker applications. With Compose, you use a YAML file to configure your application’s services. Then, with a single command, you create and start all the services from your configuration. [Read More...](https://docs.docker.com/compose/). In this case, we use `docker-compose.yml` file to coordinate the above-mentioned 3 docker images: the flask app, nginx server, and certbot (see below section).

**To install Docker compose, visit [here](https://docs.docker.com/compose/install/).**

## Dockerfile explained

1. Flask App
```
FROM python:3

EXPOSE 5000

COPY . .
RUN pip install -r requirements.txt

#CMD ["gunicorn", "run:subdirectory_app", "--config", "/app/gunicorn.config.py"]
#CMD ["gunicorn", "app:app", "--config", "gunicorn.config.py"]
```
This dockerfile installed the required libraries for running a flask app, and expose port 5000 where the app runs. If you wish to use gunicore for other deployment pattern, uncomment the last two lines. 

2. Nginx W/WO SSL

If you wish to use SSL, check out `/nginx/Dockerfile` folder. Otherwise use `/nginx_wo_ssl/Dockerfile`. The content is the same, difference is copying different nginx configuration (nginx.conf) into the image. 
```
FROM nginx:1.17-alpine

RUN rm /etc/nginx/conf.d/default.conf
COPY nginx.conf /etc/nginx/conf.d
```
Note that you have to change this line `server_name shield-k12-playbook.ncsa.illinois.edu;` in `/nginx/nginx.conf` to point to your designated DNS entry.


## Docker compose YML file explained
To start: `docker-compose -f docker-compose.yml -d --build up`
To stop: `docker-compose down`

```
version: '3.3'

services:
  web:
    build: .
    command: gunicorn app:app --config gunicorn.config.py
    expose:
      - 5000
    restart: unless-stopped
  nginx:
    build: ./nginx
    volumes:
      - ./data/certbot/conf:/etc/letsencrypt
      - ./data/certbot/www:/var/www/certbot
    ports:
      - 80:80
      - 443:443
    depends_on:
      - web
    command: "/bin/sh -c 'while :; do sleep 6h & wait $${!}; nginx -s reload; done & nginx -g \"daemon off;\"'"
    restart: unless-stopped
  certbot:
    image: certbot/certbot
    volumes:
    - ./data/certbot/conf:/etc/letsencrypt
    - ./data/certbot/www:/var/www/certbot
    entrypoint: "/bin/sh -c 'trap exit TERM; while :; do certbot renew; sleep 12h & wait $${!}; done;'"
    restart: unless-stopped
```
- line: `command: gunicorn app:app --config gunicorn.config.py` is to use gunicorn with flask app. Read about [How To Serve Flask Applications with Gunicorn and Nginx](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-18-04)
- line: `command: "/bin/sh -c 'while :; do sleep 6h & wait $${!}; nginx -s reload; done & nginx -g \"daemon off;\"'"` is used to automatically reload nginx every 6 hours
- Opens up ports for `http` and `https`
```
ports:
     - 80:80
     - 443:443
```
- line: `entrypoint: "/bin/sh -c 'trap exit TERM; while :; do certbot renew; sleep 12h & wait $${!}; done;'"` automatically check if SSL certificate expires or not every 12 hours; renew the certificates when expired behind the scene
- line: `restart: unless-stopped` restart the container if any failure happens. You can change that line to other [options](https://docs.docker.com/config/containers/start-containers-automatically/#use-a-restart-policy)

***
If you wish to use `http` only, use `docker-compose_wo_ssl.yml` file. This yaml file only contains flask app and nginx images, and only expose port 80 to the public.
```
version: '3.3'

services:
  web:
    build: .
    command: gunicorn app:app --config gunicorn.config.py
    expose:
      - 5000
  nginx:
    build: ./nginx_wo_ssl
    ports:
      - 80:80
    depends_on:
      - web
```