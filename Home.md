# installation

## create a dedicate user for the service

```sh
# TODO
```

## frontend

```sh
git clone https://github.com/bitem-heg-geneve/ebiodiv-matching-frontend
cd ebiodiv-matching-frontend
git checkout dist
```

## backend

git clone and install dependencies:
```sh
git clone https://github.com/bitem-heg-geneve/ebiodiv-matching-backend
cd ebiodiv-matching-backend
python3 -m venv venv
source ./venv/bin/activate
pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
```

create a config.ini:
```ini
[server]
root_path=/
host=localhost
port=8888 # change this according to your need
default_proc_name=ebiodiv
# worker=8
# ssl_keyfile=
# ssl_certfile=

[datasource]
url=https://tb.plazi.org/GgServer/gbifOccLinkData/
timeout=180
```

Configure your web server to reverse proxy "../ebiodiv/api/v2" to specified port in config.ini. Example for Apache HTTPD:
```apache
ProxyPass /eBioDiv/demo/api/v2 http://localhost:8888 connectiontimeout=180 timeout=900 
ProxyPassReverse /eBioDiv/demo/api/v2 http://localhost:8888
```


### start backend using a systemd unit

```sh
systemctl enable $(pwd)/ebiodiv-backend.service
systemctl start ebiodiv-backend.service
```

### alternative: start the backend using gunicorn from the distro

the backend is a AWSGI application, so it can be started gunicorn from the distro ( https://packages.debian.org/bullseye/gunicorn3 ).

### alternative: start the backenbd using Docker

there is a Dockerfile to build a docker image.


# update procedure

* git pull of both repositories
* restart the systemd unit
