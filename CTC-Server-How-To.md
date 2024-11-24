
# 1. How do I connect to the server?

Use ssh! From a windows or linux terminal:

    ssh ctcserve@ctc.org.nz

Ask Nick for the password if you don't know it

# 2. How is the server set up?

# 3. Help, the CTC website is down, what do I do?

Don't panic! From time to time the server process does fall over, but it's usually a simple procedure to restart it.

First, connect to the server via ssh (see 1. above)

``` 
ssh ctcserve@ctc.org.nz
```

Now change directory to the `ctcserve` directory which is where the server runs from

```
cd ctcserve
```
    
To check if the server is running ok, run

```
dc ps
```

You should see output like this:

```
NAME                   IMAGE                   COMMAND                  SERVICE      CREATED          STATUS          PORTS
ctcserve-db-1          mysql:5.7               "docker-entrypoint.s…"   db           18 seconds ago   Up 17 seconds   0.0.0.0:3306->3306/tcp, :::3306->3306/tcp
ctcserve-webserver-1   ctcserve                "docker-php-entrypoi…"   webserver    18 seconds ago   Up 17 seconds   0.0.0.0:80->80/tcp, :::80->80/tcp, 0.0.0.0:443->443/tcp, :::443->443/tcp
phpmyadmin             phpmyadmin/phpmyadmin   "/run.sh phpmyadmin"     phpmyadmin   18 seconds ago   Up 17 seconds   9000/tcp, 0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
```

There should be three "containers" shown as running - the webserver, the database and phpmayadmin (this last one is just for developer access to the database and isn't critical). If either the webserver or database container isn't showing up, or isn't shown as running, try to restart everything with:

```
dc up -d
```

Execute the command, then wait a minute or so and check `dc ps` again. You should now see all three containers running, and the webserver should be running OK. If not:

 In the past it was sometimes necessary to rebuild the container image sometimes. You can do that by doing
```
dc down
dc build --no-cache
```
Then running `dc up -d` again as described above.

If this doesn't help, take a look at the container logs to see what the problem is:

```
dc logs
```
If all else fails, you can restore from the latest backup using the digitalocean control panel, but for this you need access to the account (ask Nick)
