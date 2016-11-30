Access the demo app here: [demo.cloudstorm.io](http://demo.cloudstorm.io)  
Log in with `info@cloudstorm.io`/`cloudstorm` credentials or create your own user.

The app is the `todo-list` rails sample application from the [Cloudstorm Rails Examples repository](https://github.com/cloudstorm/cloudstorm-rails-examples).

The app runs on Amazon Elastic Beanstalk, see the [management console](https://eu-central-1.console.aws.amazon.com/elasticbeanstalk/home?region=eu-central-1#/environment/dashboard?applicationName=csRailsSampleTodoList&environmentId=e-jtngpvfeih) for more details. It uses a publicly available docker container from [Docker Hub](https://hub.docker.com/r/cloudstorm/rails-todo-app/) which contains the application and a PostgreSQL database residing in [amazon RDS](https://eu-central-1.console.aws.amazon.com/rds/home?region=eu-central-1#dbinstances:id=cstodolisttest;sf=all)

We use [CloudFlare](https://www.cloudflare.com/a/dns/cloudstorm.io) for DNS related services, see the `CNAME` records there.

## Update container on Docker Hub:

- Check out `https://github.com/cloudstorm/cloudstorm-rails-examples`
- Navigate to `/todo-list` folder
- Execute `docker-compose build`
- Execute `docker tag <containerId> cloudstorm/rails-todo-app:latest`, where `<containerId>` is the identifier of the container built in the previous step
- Execute `docker login` (Use the following values: username is `cloudstorm`, password is the usual, email is `info@cloudstorm.io`
- Execute `docker push cloudstorm/rails-todo-app`

## Update demo app on EBS:

- Make a zip archive from the `Dockerfile` and `Dockerrun.aws.json` files in the `/todo-list/docker` folder
- Open the [management console for the EBS app](https://eu-central-1.console.aws.amazon.com/elasticbeanstalk/home?region=eu-central-1#/environment/dashboard?applicationName=csRailsSampleTodoList&environmentId=e-jtngpvfeih)
- Click the `Upload and Deploy` button
- Increase version number and upload the archive you just created
