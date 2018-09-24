# Ideas for future development

Each of the ideas presented can be developed independently of the others.

* an obvious potential improvement would be logging in and storing performance data. To maintain the current flexibility of the system, it might be a good idea to integrate as a component in a larger environment (e.g. moodle, or even wordpress). If users are identified, then it becomes possible to gamify the application, log and analyse its use (preferably in xAPI), apply learning analytics, etc.
* the SQL queries tested could be improved in multiple ways. The installation of a new database is cumbersome, and deserves an import tool. The detection of potential structures to use to generate queries is also poor - making the randomly selected queries uninteresting. Ideally, a database could be semantically annotated - to indicate which tables and columns are important to a human user and provide a vocabulary that can be used to generate better-chosen questions.
* a broader range of SQL queries and related questions is needed. By using transactions, it would be possible to test  database changes by learners (Create, drop and alter tables, insert, delete and update data... ). Introducing other questions than code may also matter.
* An ontology would make it possible to classify questions according to the topics they cover, their difficulty, and select questions to address a particular level of performance. The same ontology could also be used to model a student's ability and difficulties.
