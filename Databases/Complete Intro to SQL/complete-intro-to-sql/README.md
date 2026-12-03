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

    ```postgresql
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

    ```postgresql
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

    ```postgresql
    postgres=# \?
    ```

- Checking for existing table
  - First, as always, run a bash command inside of the container

    ```shell
    docker exec -u postgres -it pg psql
    ```

  - Then at the prompt

    ```postgresql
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

      ```postgresql
      postgres=# CREATE DATABASE recipeguru;
      ```
      This is a very common pattern in SQL
      - The SQL commands are always going to be in all caps - `CREATE DATABASE` - it's easy to glance at
      - The optional user-controlled information is in lower case - `recipeguru`

      You'll see

      ```postgresql
      CREATE DATABASE
      ```

    - Checking the existing database and you'll see that the database **recipeguru** has been added to the table

      ```postgresql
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

    ```postgresql
    postgres=# \c recipeguru
    You are now connected to database "recipeguru" as user "postgres".
    ```

3. Checking for existing database

    ```postgresql
    postgres=# \d
    Did not find any relations.
    ```

4. Creating the relation

    > [!TIP]
    > *Spreadsheet* is an anology that is used interchangeably with *database* in the course.

    Explanation:
    - Database => folder, table => spreadsheet.<br>
    You can have many spreadsheets in a folder. Same with tables.

    > [!TIP]
    > You can essentially use Google Sheets as a database (appropriate for small, infrequent use.)

    - Make sure you are connected to database "recipeguru" as user "postgres" by running

      ```postgresql
      postgres=# \c recipeguru
      ```

      Then you can create the relation with

      ```postgresql
      CREATE TABLE ingredients (
      id INT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
      title VARCHAR( 255 ) UNIQUE NOT NULL
      );
      ```

        Explanation
        - First column **id**
          - Types
            - `INT`, `INT4` or `INTEGER` are the same thing, feel free to use whatever works for you.
            - Similarly `DEC`, `FIXED`, and `DECIMAL` are the same thing.
          - `PRIMARY KEY`: this is essential for every table that you're going to create. It's how the table is going to be indexed.<br>
          In this case the `PRIMARY KEY` is going to be the `id`.
          - `GENERATED ALWAYS AS IDENTITY` makes the *Type* of `id` to be `sequence`, which means that the `id` will be incremented by `1`, thus the `id`s will be unique across the app.
        - Second column **title**
          - `VARCHAR`: a type of string - text - max length is `255`. An ingredient of length `256` characters will be truncated, last character won't be stored.
            > [!TIP]
            > Setting max length helps keep the size small (shrink the size down) for *title* or *text*

      Then you'll see

      ```postgresql
      CREATE TABLE
      ```

      > [!NOTE]
      > It will always repeat the command to let you know that the command has successfully executed

    - Checking for relation

      > [!NOTE]
      > Only when the *table* is successfully created, you can check for the new relation with the prompt `recipeguru=#`

      Check for the created relation with

      ```postgresql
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

      ```postgresql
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

      Spreadsheet analogy explanation
      - We now have a table, *ingredients*. Our table has two fields in it, an incrementing *ID* and a string that is the the *title* of the ingredients.<br>
      You can think of *fields* like *columns* in a spreadsheet.

5. Add a *record* to the *table*

    ```postgresql
    recipeguru=# INSERT INTO ingredients (title) VALUES ('bell pepper');
    INSERT 0 1
    ```

    Check for added *ingredients*

    ```postgresql
    recipeguru=# SELECT * FROM ingredients;

      id |    title
    ----+-------------
      1 | bell pepper
    (1 row)
    ```

    > [!NOTE]
    > We didn't specify any *id*. The *id* come from this line<br>
    > `id INT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,`
    > when we created the *relation*

6. Remove the relation

    Drop a table

    ```postgresql
    recipeguru=# DROP TABLE ingredients
    DROP TABLE
    ```

    Check the table

    ```postgresql
    recipeguru=# \d
    Did not find any relations.
    ```
    Earlier we had these relations

    ```shell
                      List of relations
    Schema |        Name        |   Type   |  Owner
    --------+--------------------+----------+----------
    public | ingredients        | table    | postgres
    public | ingredients_id_seq | sequence | postgres
    (2 rows)
    ```

7. Drop the *database*

    Earlier we had these

    ```postgresql
    recipeguru=# \l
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

    Jump back one level to database **postgres**

    ```postgresql
    recipeguru=# \c postgres
    You are now connected to database "postgres" as user "postgres".
    ```

    Now drop the database **recipeguru**

    ```postgresql
    postgres=# DROP DATABASE recipeguru;
    DROP DATABASE
    ```

    Check for the databases, we have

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

    > [!TIP]
    > *recipeguru* is a *database*, not table<br>
    > `DROP TABLE recipeguru;` will show `ERROR:  table "recipeguru" does not exist`

    > [!TIP]
    > *statement* and *query* are used interchangeably

    > [!IMPORTANT]
    > *semi-colon* marks the end of a *statement* in PostgreSQL just like in JavaScript.
    > Yet, unlike in JavaScript, *semi-colon* is *required* in PostgreSQL *queries*