# SQL Practice

My SQL practice repository for the Data Engineer transition plan (Month 1).

## Database setup

- **Database:** PostgreSQL (local)
- **Client:** DBeaver Community
- **Sample data:** Pagila (DVD rental database), loaded into a database named `pagila`
- **Source:** https://github.com/devrimgunduz/pagila

## How I loaded Pagila

1. Created an empty database named `pagila` in DBeaver.
2. Opened SQL Shell (psql) and connected to the `pagila` database.
3. Ran `pagila-schema.sql` first, then `pagila-data.sql`.
4. Verified with `SELECT COUNT(*) FROM film;`.

## Tables I use most

`film`, `actor`, `customer`, `rental`, `payment`, `inventory`, `category`
