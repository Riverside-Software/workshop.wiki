An OpenEdge project without a database connection is almost pointless! We'll configure a connection to a local sports2000 database. Open the project configuration file, and add this line:

```json
  "dbConnections": [
    {
      "name": "sp2k",
      "connect": "-db target/db/sports2000 -ld sp2k -RO",
      "dumpFile": "dump/sports2000.df",
      "aliases": [
        "sports"
      ]
    }
  ]
```

Restart the language server ; an error will be shown:

[[img/05-01.png]]

Follow the instructions, and open .builder/clientlog0.log. The log output clearly states what the error is:
```
P-005436 T-001420 1 4GL -- Logging level set to = 1
P-005436 T-001420 1 4GL APPL           Connecting to DB 'sp2k': '-db target/db/sports2000 -ld sp2k -RO'
P-005436 T-001420 1 4GL APPL           Unable to connect to 'sp2k'
P-005436 T-001420 1 4GL APPL           ** Cannot find or open file C:\workshop\Chapter3\target\db\sports2000.db, errno = 2. (43)
```

This message is expected, as the local database has not been created. We can use the integrated Terminal to create the databse. Switch to the terminal tab, then click on the « + » button and select Proenv 

[[img/05-02.png]]

The proenv matching the version number of your project is automatically opened, and directly in the root directory of the project. An Ant buildfile is available, so you can execute `%DLC%\ant\bin\ant db` to create a sports2000 database.

[[img/05-03.png]]

Restart the language server, then modify src/test1.p to include a reference to a sports table. Save the file, and check that the file is compiled successfully. Hovering the cursor over the table name in a `find` or `for each` statement will show the full table name as well as the index being used in the query. Code completion should also be active with table names and field names.

ℹ️ Note about the dumpFile attribute: The compilation is done by the AVM, so it requires a DB connection, with the right database name and aliases.
However, code completion is done by the language server, written in Java, which doesn’t connect to the database. Its only source of knowledge of the schema is from the dump files. It is anyway a good practice to always have the database schema in your code repository.

---

[Next chapter](06-Propath)
