* coded in Python
* DB backend via [SQLAlchemy](http://www.sqlalchemy.org/) - Python SQL toolkit and Object Relational Mapper
* connection to mySQL in Python: use SQLAlchemy engine

mysql+mysqldb://<user>:<password>@<host>[:<port>]/<dbname>

or

mysql+mysqlconnector://<user>:<password>@<host>[:<port>]/<dbname>

engine = create_engine('mysql+mysqldb://...', pool_recycle=3600)