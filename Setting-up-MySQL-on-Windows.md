If you have any questions not addressed here ask Karan for a more detailed explanation.

# Installation and Setup

* Install the mysql zip file from the MySQL website.
* Move the MySQL server program to `C:\Program Files\MySQL\mysql`, and the data directory to `C:\Program Files\MySQL\data`.
* Add `C:\Program Files\MySQL\mysql` to PATH.
* Create an options file `my.ini` in `C:\Program Files\MySQL\mysql` [as shown here](https://dev.mysql.com/doc/refman/5.7/en/windows-create-option-file.html)

* Run [`bin\mysqld.exe --initialize-insecure`](https://dev.mysql.com/doc/refman/5.7/en/data-directory-initialization-mysqld.html) with administrator priveleges

# Using MySQL

## Running MySQL as a process
* `bin\mysqld --console`
    * `--console` adds console output
* you should see the following when the server finishes its startup sequence
    mysqld: ready for connections
    Version: '5.7.19'  socket: ''  port: 3306

## Interacting with the MySQL server

You have two options

1. Connecting to MySQL from another terminal
    * `bin\mysql -u root --skip-password`
2. Using the MySQL Workbench