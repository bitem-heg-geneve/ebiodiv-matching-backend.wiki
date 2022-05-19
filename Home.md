# Installation

## What the installation is going to do

* Add a new user `ebiodiv` (the choice of the name is actually free, this document is going to use ebiodiv)
* Install files in the `/opt/ebiodiv` directory (the choice of the directory is actually free, this document is going to use /opt/ebiodiv )
* Add the `/etc/systemd/system/ebiodiv-backend.service` file (the name of the systemd unit is free too)
* Change the Apache httpd configuration
* Add Debian packages
* Open a TCP port on localhost (8888 is this document, feel free to change it)

## Required Debian package

apt-get install [git](https://packages.debian.org/buster/git) [build-essential](https://packages.debian.org/buster/build-essential) [python3](https://packages.debian.org/buster/python3) [python3-dev](https://packages.debian.org/buster/python3-dev)

## Create a dedicate user for the backend service

```sh
adduser --system --group --disabled-password --disabled-login --home /opt/ebiodiv --shell /bin/sh ebiodiv
```

## Frontend

```sh
su - ebiodiv
cd /opt/ebiodiv
git clone https://github.com/bitem-heg-geneve/ebiodiv-matching-frontend
cd ebiodiv-matching-frontend
git checkout dist
```

## Backend

git clone and install dependencies:
```sh
su - ebiodiv
git clone https://github.com/bitem-heg-geneve/ebiodiv-matching-backend
cd ebiodiv-matching-backend
python3 -m venv venv
source ./venv/bin/activate
pip install --upgrade pip setuptools wheel
pip install -e .
```

create `/opt/ebiodiv/ebiodiv-matching-backend/config.ini` with the `ebiodiv` owner:
```ini
[server]
root_path=/
host=localhost
port=8888 # change this according to your need
default_proc_name=ebiodiv  # name of the Unix threads
# worker=8
# ssl_keyfile=
# ssl_certfile=

[datasource]
url=https://tb.plazi.org/GgServer/gbifOccLinkData/
timeout=180
```

### Start the backend using a systemd unit

Create `/etc/systemd/system/ebiodiv-backend.service` with the `root` owner:

```service
[Unit]
Description=ebiodiv backend service
After=network-online.target

[Service]
Type=simple
Restart=on-failure

User=ebiodiv
Group=ebiodiv

WorkingDirectory=/opt/ebiodiv/ebiodiv-matching-backend/
ExecStart=/opt/ebiodiv/ebiodiv-matching-backend/venv/bin/ebiodiv-matching-backend --production
TimeoutStopSec=3

[Install]
WantedBy=multi-user.target
```

Start the service:
```sh
systemctl start ebiodiv-backend.service
```

### Alternative to previous step: start the backend using gunicorn from the distro

the backend is a [ASGI application](https://asgi.readthedocs.io/en/latest/), so it can be started [gunicorn](https://packages.debian.org/bullseye/gunicorn3) from Debian.

### Second alternative to previous step: start the backenbd using Docker

there is a Dockerfile to build a docker image.

## Apache configuration

In the following configuration replace the `/ebiodiv` path by another path if needed:

```apache
ProxyPass /ebiodiv/api/v2 http://localhost:8888 connectiontimeout=180 timeout=900 
ProxyPassReverse /ebiodiv/api/v2 http://localhost:8888

Alias /ebiodiv "/opt/ebiodiv/ebiodiv-matching-frontend/"
<Directory "/opt/ebiodiv/ebiodiv-matching-frontend/">
  Options +Indexes
  AllowOverride None
  Order allow,deny
  Allow from all
</Directory>
```

# update procedure

```sh
systemctl stop ebiodiv-backend
su - ebiodiv
cd ebiodiv-matching-frontend
git pull
cd ../ebiodiv-matching-backend
git pull
source ./venv/bin/activate
pip install -e .
exit
systemctl start ebiodiv-backend
```
