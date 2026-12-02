<p align="center"><a href="https://frontendmasters.com/workshops/complete-intro-sql/"><img alt="code logo" title="code" src="./public/images/course-icon.png" /></a></p>

[![Frontend Masters](https://static.frontendmasters.com/assets/brand/logos/full.png)][fem]

<p align="center">
  Learn to construct databases, write queries, and optimize SQL with industry veteran Brian Holt.
</p>

## License

The **code** in this repo is licensed under the Apache 2.0 license.

The **content** is licensed under CC-BY-NC-4.0.

[fem]: https://frontendmasters.com/workshops/complete-intro-sql/

## Course Icon License

<a href="https://www.flaticon.com/free-icons/sql-server" title="sql server icons">SQL icons created by juicy_fish - Flaticon</a>

---

## Docker

- Run

  ```shell
  docker run -e POSTGRES_PASSWORD=lol --name=pg --rm -d -p 5432:5432 postgres:14
  ```

  - `-e`: environment variable
  - Authentication (samples)
    - `POSTGRES_PASSWORD=lol`: setting password as `lol` for the sake of simplicity
    - `--name=pg`: `pg` as in *Postgres* also for the sake of simplicity to reference later
  - `--rm`: Once this container is concluded, remove all the logs and stuff like that
  - `-d`: detach - render in the background, *don't* run in the foreground
  - `-p 5432:5432`: we expose the *port* 5432 to our local computer
  - Container information
    - `postgres`: the name of the *container*
    - `14`: the *version* of the container

  This is the hash of the container that is running (in this case)

  ```shell
  7c75e4f17ecb6d691869da3f61bda4b3e65183b0706d67cf9c512f6df5cd1d4d
  ```

- Check for the running container

  ```shell
  docker ps
  ```

  > [!TIP]
  > CONTAINER ID   IMAGE         COMMAND                  CREATED          STATUS          PORTS                                         NAMES<br>
  > 7c75e4f17ecb   postgres:14   "docker-entrypoint.s…"   11 minutes ago   Up 10 minutes   0.0.0.0:5432->5432/tcp, [::]:5432->5432/tcp   pg

- Stop

  ```shell
  docker kill pg
  ```

  Check running container

  ```shell
  docker ps
  ```

  ```shell
  CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
  ```

  Nothing is running

  > [!NOTE]
  > `docker kill` will delete (drop) everything that you've done
  > It's a good thing that you try to reset and start over
  > but it's a bad thing that if you don't mean to drop everything

  > [!TIP]
  > Docker is really good about just running quietly in the background
  > If you just close your laptop and come back, the docker container typically will still be running
  > Yet, restarting the computer will kill the containers

- Running in the *background* vs. *foreground*
  - Background (add the flag `-d`)

    ```shell
    docker run -e POSTGRES_PASSWORD=lol --name=pg --rm -d -p 5432:5432 postgres:14
    ```

  - Foreground (drop the flag `-d`)

    ```shell
    docker run -e POSTGRES_PASSWORD=lol --name=pg --rm -p 5432:5432 postgres:14
    ```

    Terminal

    ```shell
    2026-11-18 10:23:45.635 UTC [1] LOG:  starting PostgreSQL 14.25 (Debian 14.25-1.pgdg13+1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit
    2026-11-18 10:23:45.636 UTC [1] LOG:  listening on IPv4 address "0.0.0.0", port 5432
    2026-11-18 10:23:45.636 UTC [1] LOG:  listening on IPv6 address "::", port 5432
    2026-11-18 10:23:45.637 UTC [1] LOG:  listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
    2026-11-18 10:23:45.639 UTC [61] LOG:  database system was shut down at 2026-11-18 10:23:45 UTC
    2026-11-18 10:23:45.642 UTC [1] LOG:  database system is ready to accept connections
    ```

  It's useful when you want to see all the logs

- Run a bash command inside of the container
  - Run

    ```shell
    docker exec -u postgres -it pg psql
    ```
    - `docker exec`: Run a bash command inside of the container
    - `-u`: run it as the postgres user
    - `-it`: interactive
    - `pg`: the name of the container
    - `psql`: the name of the command that we're running inside the container

  - Check all databases

    Type `\l` at the postgres prompt to see all the existing databases

    ```shell
    postgres=# \l
    ```

    You'll see

    ```shell
    List of databases
      Name    |  Owner   | Encoding |  Collate   |   Ctype    |   Access privileges
    -----------+----------+----------+------------+------------+-----------------------
    postgres  | postgres | UTF8     | en_US.utf8 | en_US.utf8 |
    template0 | postgres | UTF8     | en_US.utf8 | en_US.utf8 | =c/postgres          +
              |          |          |            |            | postgres=CTc/postgres
    template1 | postgres | UTF8     | en_US.utf8 | en_US.utf8 | =c/postgres          +
              |          |          |            |            | postgres=CTc/postgres
    (3 rows)
    ```

  - Exit

    ```shell
    postgres=# exit
    ```

    > [!TIP]
    > The container is still running as we're just exiting our session with the database

  You can check whether the container is still running with `docker ps`

---

## SQL Overview & Creating a Database

- The difference between SQL and Docker?
  - SQL - Structured Query Language
  - Docker

- What we are doing? We're interacting with the Postgres database with a client called PSQL
  - Postgres is a database
  - PSQL is a client that is sending queries and getting information back

  > [!TIP]
  > You can have one database but you could have many clients
  > (You could host one database but everybody else could be querying it with their own PSQLs)

- Checking for the commands
  - First: Run a bash command inside of the container

    ```shell
    docker exec -u postgres -it pg psql
    ```

  - Then at the prompt:

    ```shell
    postgres=# \?
    ```

- Checking for existing table
  - First, as always, run a bash command inside of the container

    ```shell
    docker exec -u postgres -it pg psql
    ```

  - Then at the prompt

    ```shell
    postgres=# \d
    ```

    If you see this

    ```shell
    Did not find any relations.
    ```

    That means there are no existing tables

- Database
  - What is it? It is like a folder that contains many tables, which you can think of like spreadsheets
  - Creating a database

     - First, as always, run a bash command inside of the container

        ```shell
        docker exec -u postgres -it pg psql
        ```

    - Then at the prompt

      ```shell
      postgres=# CREATE DATABASE recipeguru;
      ```
      This is a very common pattern in SQL
      - The SQL commands are always going to be in all caps - `CREATE DATABASE` - it's easy to glance at
      - The optional user-controlled information is in lower case - `recipeguru`

      You'll see

      ```shell
      CREATE DATABASE
      ```

    - Checking the existing database and you'll see that the database **recipeguru** has been added to the table

      ```shell
      postgres=# \l
      ```

      ```shell
      List of databases
          Name    |  Owner   | Encoding |  Collate   |   Ctype    |   Access privileges
      ------------+----------+----------+------------+------------+-----------------------
      postgres   | postgres | UTF8     | en_US.utf8 | en_US.utf8 |
      recipeguru | postgres | UTF8     | en_US.utf8 | en_US.utf8 |
      template0  | postgres | UTF8     | en_US.utf8 | en_US.utf8 | =c/postgres          +
                |          |          |            |            | postgres=CTc/postgres
      template1  | postgres | UTF8     | en_US.utf8 | en_US.utf8 | =c/postgres          +
                |          |          |            |            | postgres=CTc/postgres
      (4 rows)
      ```

  - Side question: Should you shove everything into one database or split across databases?
    Answer:
    - If you would ever have to scale these things independently then it would be useful to split across databases.
    - Generally speaking, if you're just starting out then throwing everything in a database will be fine.

---

## Creating & Populating a Table

1. Enter the command prompt
2. Connect to the database

    ```shell
    postgres=# \c recipeguru
    You are now connected to database "recipeguru" as user "postgres".
    ```

3. Checking for existing database

    ```shell
    postgres=# \d
    Did not find any relations.
    ```

4. Creating the relation

    Make sure you are connected to database "recipeguru" as user "postgres" by running

    ```shell
    postgres=# \c recipeguru
    ```

    Then you can create the relation with

    ```shell
    CREATE TABLE ingredients (
    id INT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    title VARCHAR( 255 ) UNIQUE NOT NULL
    );
    ```

    Explanation
    - Types
      - `INT`, `INT4` or `INTEGER` are the same thing, feel free to use whatever works for you.
      - Similarly `DEC`, `FIXED`, and `DECIMAL` are the same thing.
    - `PRIMARY KEY`: this is essential for every table that you're going to create. It's how the table is going to be indexed.<br>
    In this case the `PRIMARY KEY` is going to be the `id`.
    - `GENERATED ALWAYS AS IDENTITY` makes the *Type* of `id` to be `sequence`, which means that the `id` will be incremented by `1`, thus the `id`s will be unique across the app.

    Then you'll see

    ```shell
    CREATE TABLE
    ```

    > [!NOTE]
    > It will always repeat the command to let you know that the command has successfully executed

    Checking for relation

    > [!NOTE]
    > Only when the *table* is successfully created, you can check for the new relation with the prompt `recipeguru=#`

    Check for the created relation with

    ```shell
    recipeguru=# \d
    ```

    ```shell
    List of relations
    Schema |        Name        |   Type   |  Owner
    --------+--------------------+----------+----------
    public | ingredients        | table    | postgres
    public | ingredients_id_seq | sequence | postgres
    (2 rows)
    ```

    You can also check for the information of *ingredients* with

    ```shell
    recipeguru=# \d ingredients
    ```

    You will see

    ```shell
                                      Table "public.ingredients"
    Column |          Type          | Collation | Nullable |           Default
    --------+------------------------+-----------+----------+------------------------------
    id     | integer                |           | not null | generated always as identity
    title  | character varying(255) |           | not null |
    Indexes:
        "ingredients_pkey" PRIMARY KEY, btree (id)
        "ingredients_title_key" UNIQUE CONSTRAINT, btree (title)
    ```