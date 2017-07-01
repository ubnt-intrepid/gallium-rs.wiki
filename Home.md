Welcome to gallium's wiki!

## Overview
The goal of this project is to provide the simple way of setting up a self-hosted Git service, like GitLab or Gogs.

## Features
* HTTP(s)/SSH protocols
* RESTful API

## Difference to similar projects
`gallium` is not aimed to replace other Git hosting softwares.

## Setup

```console
$ docker-compose up -d
$ ./scripts/diesel.sh setup
$ ./scripts/build.sh
```