Make sure you have an Oracle database user with privileges such as creating tables, sequences, PL/SQL routines, and directories, because Forms2PKG reads files directly from a previously set directory. I do recommend you to create all objects - including directories - under a new database user as this script needs to create some database objects.

After creating your database user, running "migracao_create.sql" should be enough to run the SQL files required to create the environment you need. A short explanation about the files:

- 1_migracao_ddl.sql: creates sequences, tables, packages and triggers needed for your conversions.
- 2_migracao_dml.sql: inserts data into tables. This data includes languages, keywords, and other useful data for internal processing.
- 3_migracao_dml_custom.sql: data inserted via this script can be customized (inserting, updating, etc.) according to your needs.
- f102.sql: Oracle APEX interface for migration. Use it if you prefer migrating via interface rather than doing it manually as demonstrated below.
- migracao_data_batch.sql: reads, imports TXT files and exports processing results - please notice your TXT files are Object List Report text files which must be saved in UTF-8 text format; this limitation will be addressed in a future release.

Note: before running "migracao_data_batch.sql" file, open a MS-DOS command line at the directory where you copied your TXT files and run the following command - it must be run again every time you send new TXT files to this directory:

dir /b /ogn *.txt > object_list_reports

- migracao_drop.sql: completely uninstall Forms2PKG script.
- migracao_recreate.sql: use this to drop and recreate all objects.
