```mysql
CREATE USER 'x'@'localhost'
IDENTIFIED BY 'password';

GRANT ALL PRIVILEGES
TO *.*
TO 'x'@'localhost';

FLUSH PRIVILEGES;

CREATE DATABASE XXX;
```

1. Create a new user for a new project
2. Grant all privileges to the new user
3. Use the flush command to activate changes
4. Create new database for the new project