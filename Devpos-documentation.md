## Current pipe line
https://github.com/Brain-up/brn/actions/workflows/docker-build-push-redeploy.yml 

## Steps for run new server in selectel. Little action plan:

*  Create new server brain-up-new on vds.selectel.ru - Created with ubuntu 22.04 64bit. 512MB Memory / 20GB SSD / 1CPU
*  Install docker
*  install docker-compose
*  Install github self-hosted runner - installed with label selectel - [vds_selectel_brain-up-new](https://github.com/Brain-up/brn/settings/actions/runners/44)
*  look how to copy db from old instance
*  register new domain name
*  create configuration for new domain name
*  create pipelines to deploy into new instance
*  check if all works fine

## See app logs
go to server with command
`docker ps -a`
what containers are run

Then
`docker logs brn`
to see back logs by the container brn name  








