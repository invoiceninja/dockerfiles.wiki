## FAQ

### Missing or wrong application key

**Error**: `https://github.com/invoiceninja/dockerfiles/wiki/prerequisites#generate-an-application-key`

**Solution**  
You did not properly insert a valid application key. Please [check here](https://github.com/invoiceninja/dockerfiles/wiki/prerequisites#generate-an-application-key) and the linked blog post.

## Debugging 
Even when running your Invoice Ninja setup with Docker - errors can occur. Depending on where the error happens - the webserver, Invoice Ninja or the database - different log files can be responsible. 

### Enable debug mode
If you are not familiar with the command line or want to see error detail immediately on the screen instead of checking the logs, you can enable the _debug mode_ by setting `APP_DEBUG=true` as environment variable for the invoiceninja container.

Your `docker-compose.yml` then might look like this:

```yml
services:
  ...
  app:
    image: invoiceninja/invoiceninja:alpine-4
    restart: always
    environment: 
      - APP_URL=https://invoiceninja.localhost
      - APP_KEY=base64:123abc
      - APP_DEBUG=true
      ...
    volumes:
      ...
```



### Show logs without `docker-compose`

If you are not running `docker-compose` you first need to find the container id for your php container with `docker ps`. Then you can run

```shell
docker logs -f <CONTAINER NAME>
```

This gives you a constant output of the log files for the php container.

### Show logs with `docker-compose`

If you are running the `docker-compose` setup you can output all logs, from all containers, with the following command

```shell
docker-compose logs -f
```

If you better want a physical log file in in your `storage/logs` folder, just add `-e LOG=single` to the [usage](#usage) command. 
Or add an environment variable 

```yml
...
environment:
  LOG: single
...
```

to your `docker-compose.yml`.

This generated log file will only hold Invoice Ninja information.
