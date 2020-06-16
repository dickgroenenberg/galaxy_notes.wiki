For some reason activation of user accounts sometimes fails.
### To manually activate a user account:
Log in as user _postgres_\
`sudo -i -u postgres`\
\
Start psql\
`psql`\
\
Connect to the galaxy database (use `\l` to show all databases):\
`\c galaxydb`\
\
Show table 'galaxy_user' (use `\d` to show all tables in db):\
`TABLE galaxy_user;`\
\
Show row(s) in 'galaxy_user' that have _fozzy.bear_ in email-address:\
`SELECT * FROM galaxy_user WHERE email LIKE '%fozzy.bear%';`\
\
Activate user fozzy bear:\
`UPDATE galaxy_user SET active='t' WHERE email='fozzy.bear@naturalis.nl';`\
***
### About PSQL
With multipage output use:\
`f` to scroll forward\
`b` to scroll back\
`q` to return to the command prompt\
\
Show all column names of table:\
`SELECT column_name FROM information_schema.columns WHERE table_name='galaxy_user';`