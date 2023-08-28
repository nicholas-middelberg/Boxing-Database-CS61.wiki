Since I have no experience with machine learning, much of my time spent during the implementation of the predictive modeling was spent on researching ways to do so. The goal of the project was originally to construct a database in MySQL, and so the ML model had to utilize the MySQl database in some fashion. In my research, I came across 4 main ways of integrating a database with ML, though for sake of simplicity the method I ultimately chose is listed first:

#### Using MindsDB with a Connection to MySQL server
I came across the application MindsDB in [this article](https://www.infoworld.com/article/3607762/10-databases-supporting-in-database-machine-learning.html). It allows for easy connection to many different database services including MySQL and will automatically generate ML models after the user provides data via a SELECT statement. This approach takes advantage of the work already done to create the database, and did not have drawbacks, unlike the other options. Furthermore, MindsDB had extensive documentation online and tutorials from users that I could follow:

- [MindsDB website](https://docs.mindsdb.com/what-is-mindsdb)
- [Tutorial Generating Models with MindsDB using PHP and MySQL](https://techsch.com/tutorials/mindsdb-machine-learning-mysql-tables-php)
- [Recording of Workshop Hosted by MindsDB](https://mindsdb.com/events/hands-on-workshop-effective-machine-learning-inside-your-database)

<img width="1181" alt="Screenshot 2023-08-27 at 1 26 24 AM" src="https://github.com/nicholas-middelberg/Boxing-Database-CS61/assets/102709066/ed1855eb-2b83-4101-bdff-25419972b32e">



#### Establishing a Connection from MySQL to python
Python has popular ML libraries such as _sklearn_, and the ability to connect to MySQL databases with libraries like _pymysql_. Thus it would be easy to integrate a predictive model with MySQl and there would be a lot of online support. Although this method is effective and well supported, it would defeat the purpose of having a database, since the data would just be reimported into python.

- [Github for Project Using this Method](https://github.com/palashck/Prediction-of-Absenteeism-at-work)

#### Importing python code into MySQL
MySQL has the option to run python code, which theoretically means certain python libraries could be used in MySQL. I did not find a lot of information on this online and after reading about MindsDB, this was essentially replicating MindsDB with my own code, which likely would not provide as good of a result as MindsDB

#### MySQL Heatwave
MySQL Heatwave is another MySQL integrated ML tool that is actually provided by Oracle. This would have provided a similar outcome as MindsDB, but I chose MindsDB simply because I found examples of other people using it online. As a bonus MindsDB is compatible with many different database services including NoSQL services like MongoDB.