# Tutorial: Querying PostgreSQL

This folder contains the sample application written as part of the _Querying PostgreSQL_ tutorial.

## Test locally with Prisma Postgres

The tutorial uses NEON, and the sample works with any PostgreSQL database that the application can reach. If you want a database without creating an account first, you can create a temporary [Prisma Postgres](https://www.prisma.io/postgres) database from the command line:

```bash
npx create-db@latest
```

The command prints a connection string in the form `postgres://<USER>:<PASSWORD>@db.prisma.io:5432/postgres?sslmode=require`, and a link to claim the database if you want to keep it.

Save the SQL scripts below to a file named `seed.sql` and use `psql` to run them against the database:

```bash
psql "<YOUR_CONNECTION_STRING>" -f seed.sql
```

Run the Spin application and pass the user and password from the connection string as variables:

```bash
spin up --build \
  --variable pg_host=db.prisma.io \
  --variable pg_user=<USER> \
  --variable pg_password=<PASSWORD> \
  --variable pg_db=postgres
```

The manifest allows outbound connections to `pg_host` on port `5432`, so `spin.toml` needs no changes. Prisma Postgres only accepts TLS connections, and Spin negotiates TLS without an `sslmode` parameter in the connection string.

Send a request to verify that the application can query the database:

```bash
curl localhost:3000/products
```

## SQL Scripts

To provision the necessary `Products` table, use the following SQL command:

```sql
CREATE TABLE IF NOT EXISTS Products (
  Id varchar(36) PRIMARY KEY,
  Name TEXT NOT NULL,
  Price DOUBLE PRECISION
);
```

Use the following SQL commands to seed sample data:

```sql
INSERT INTO Products (Id, Name, Price)
SELECT 'faac630e-a645-4459-9d7e-751df4016a6e', 'V-Neck T-Shirt', 19.99
WHERE NOT EXISTS (SELECT Id FROM Products WHERE Id = 'faac630e-a645-4459-9d7e-751df4016a6e');

INSERT INTO Products (Id, Name, Price)
SELECT 'c01dce8a-3a50-4ef6-a0f1-7f9f48a238c8', 'Hoodie with Logo', 79.99
WHERE NOT EXISTS (SELECT Id FROM Products WHERE Id = 'c01dce8a-3a50-4ef6-a0f1-7f9f48a238c8');

INSERT INTO Products (Id, Name, Price) 
SELECT '6f062dc2-bbf2-4c6c-8169-3511462cd54b', 'Belt', 14.99
WHERE NOT EXISTS (SELECT Id FROM Products WHERE Id = '6f062dc2-bbf2-4c6c-8169-3511462cd54b');
```

## Building the Spin Application

Once you've cloned the repository, move into the tutorial folder ([./tutorials/postgresql-tutorial](/tutorials/postgresql-tutorial)) and run `spin build`:

```console
cd tutorials/postgresql-tutorial
spin build
```
