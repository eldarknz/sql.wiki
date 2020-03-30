## Getting Started with MySQL

### Installing and Starting MySQL

There are several ways to use MySQL:

[The following covers the easiest methods for installing and starting MySQL on different platforms. ](https://dev.mysql.com/doc/mysql-getting-started/en/#mysql-getting-started-installing)

[Start MySQL with Docker container](https://hub.docker.com/_/mysql)

### Useful tools

[MySQL Workbench](https://www.mysql.com/products/workbench/)

[WWW SQL Designer](https://ondras.zarovi.cz/sql/demo/)

I use MySQL in the docker container.

Starting a MySQL instance is simple:

```bash
$ docker run --name some-mysql -e MYSQL_ROOT_PASSWORD=my-secret-pw -d mysql:tag
```

> Where `some-mysql` is the name you want to assign to your container, `my-secret-pw` is the password to be
>
> set for the MySQL root user and tag is the tag specifying the MySQL version you want. See the list above for 
>
> relevant tags.

Then you need to go to the containerized server.

```bash
$ docker exec -it some-mysql mysql -uroot -p.
```

> Where сonnect to MySQL server from the command line as root.


## Creation of bases and tables