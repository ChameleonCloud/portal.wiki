Gleaned from [this comment](http://stackoverflow.com/a/25083031), we can migrate the MySQL database from production MySQL to local development SQLite.

Here are the steps:

1. Dump the database

   ```
   mysqldump --skip-create-options --compatible=ansi \
       --skip-extended-insert --compact --single-transaction \
       -h $DB_HOST -u $DB_USER -p $DB_NAME > database.mysqldump
   ```

2. Substitute unsupported SQL

   ```
   cat database.mysqldump | grep -v 'PRIMARY KEY' | grep -v 'KEY' > database.mysqldump.1
   vim database.mysqldump.1
   ```

   Then, in Vim, run the following substitutions:

   ```
   :%s:,$\n):):
   :%s:\\':'':g
   :%s:unsigned::
   ```
   Save and quit.

3. Create SQLite database

   ```
   sqlite3 db.sqlite3 < database.mysqldump.1
   ```

4. (Extra credit) Migrate CMS media from production to local to fix broken images/files

   ```
   cd /path/to/local/chameleon/django/media
   rsync -avz --delete chameleoncloud.org:/path/to/chameleon/django/media/ .
   ```