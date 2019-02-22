```mysql
CREATE USER 'x'@'localhost'
IDENTIFIED BY 'password';

GRANT ALL PRIVILEGES
TO *.*
TO 'x'@'localhost';

FLUSH PRIVILEGES;

CREATE DATABASE XXX;
```

- Create a new user for a new project
- Grant all privileges to the new user
- Use the flush command to activate changes
- Create new database for the new project