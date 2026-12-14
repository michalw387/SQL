# SQL

PostgreSQL exercises from a databases course: two schema designs and a set of analytical queries, including queries on JSON data.

## Files

| File | Contents |
|------|----------|
| `create_country_database.sql` | Schema of a world database: countries, cities, languages and a `countryinfo` table that keeps country details as JSON documents |
| `insert_country.sql` | Data for the world database |
| `tasks.sql` | 13 tasks with their queries (task descriptions in Polish) |
| `create_customers_database.sql` | Schema of a shop database: customers, products, categories, orders, payments and reviews, with keys, constraints and an `ENUM` type |

## What the queries cover

- Joins across relational tables and JSON documents
- Reading nested JSON fields with `->` and `->>`, with casting
- Aggregation and grouping (`GROUP BY`, `min`, `max`, `avg`, `count`)
- Subqueries, `UNION`, sorting and `LIMIT`

## Running

```bash
psql -d <database> -f create_country_database.sql
psql -d <database> -f insert_country.sql
psql -d <database> -f tasks.sql
```

Note: `create_country_database.sql` creates the `country_db` schema, while `insert_country.sql` and `tasks.sql` use the `lista4` schema name from the course assignment. Rename the schema in one of them before running.

## Stack

PostgreSQL
