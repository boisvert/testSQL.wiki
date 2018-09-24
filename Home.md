# Some remarks about testSQL

TestSQL helps practice SQL by checking automatically whether your code is correct. It is not alone in that regard, but it is peculiar in that the database, and checking, is done in your browser, not in a separate database server.

# Testing SQL in the browser: advantages and drawbacks

## Advantages
* There is no need to configure a server with a database for every user. If you wish to install TestSQL for yourself (or your students), there is no server configuration needed.
* As each learner has a copy of the database on their browser, changes to the database made by learners as they experiment will never affect their colleagues work; neither are there any need to run complex processes on the server to check the client system.
* The system is easier to share openly and develop collaboratively; do not hesitate to contact the authors if you wish to use, fork or work with us on testSQL.

## Drawbacks
* The SQL engine to run queries in the browser is sql.js, a JavaScript port of SQLite. If you need a different dialect of SQL - e.g. if learning the workings of a Microsoft, or Oracle, system is important for you - the SQLite may not be right for you.
* There is no centralisation of your / your learners' progress and data (yet). So testSQL will eventually need a server-side database, though it will reamin lightweight as it will not require a separate trial database on the server for each learner.



