The django-postgres-copy project tagged version 2.10.1 on January 1. Its GitHub changelog records a fix for filtered CSV exports using psycopg2. A query could match the expected rows in Django, yet exporting that query through to_csv could yield an empty report or raise a Unicode encoding error when the filter contained non-ASCII text.

The fix makes psycopg2 adapt filter values using the active database connection before PostgreSQL runs the COPY query. The problem occurs when encoding the filter sent to the database, so changing the character encoding of the output file is a separate setting. The project lists Python 3.11 or later and Django 5.2 through 6.1 for this version.

For a scheduled export that filters on a customer or city name, compare the CSV data rows with the IDs returned by the same Django queryset. Use matching and nonmatching records, including a name with an accented letter and one in a non-Latin script. Run the check in an environment that actually uses psycopg2. A test that checks only that a file appeared can pass even when the file contains just its header.

https://github.com/palewire/django-postgres-copy/commit/4fce2d931d66af74c23e6e8953633fc41a1791f2
