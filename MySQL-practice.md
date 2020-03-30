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

### Database deletion

```
DROP DATABASE [IF EXISTS] db_name
```

>If you try to drop a database that does not exist, MySQL will issue an error.
>
>To prevent an error from occurring if you delete a database that does not exist, you can use the IF EXISTS
>
>option. In this case, MySQL terminates the statement without issuing any error.

### Database creation

```
CREATE DATABASE [IF NOT EXISTS] db_name
```

>First, specify the database_name following the CREATE DATABASE clause. The database name must be unique within
>
>the MySQL server instance. If you try to create a database with a name that already exists, MySQL issues an 
>
>error.
>
>
>Second, to avoid an error in case you accidentally create a database that already exists, you can specify the 
>
>IF NOT EXISTS option. In this case, MySQL does not issue an error but terminates the CREATE DATABASE statement 
>
>instead.
>
>
>Third, specify the character set and collation for the new database at creation time. If you omit the CHARACTER 
>
>SET and COLLATE clauses, MySQL uses the default character set and collation for the new database.
