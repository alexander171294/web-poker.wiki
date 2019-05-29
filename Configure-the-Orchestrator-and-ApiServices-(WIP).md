# Eclipse

We use Eclipse, then open eclipse and import as maven project the backend folder.
You can see four maven projects, as is explained in "How work the backend" document.

## Configure application run:

First, in run button (or right click in project->run->run configurations), use configuration run options:

![run configurations](https://i.imgur.com/kmbadJj.png)

Select java application -> main class -> search and select app.java

![Java application](https://i.imgur.com/kh947Jr.png)

![Main class app.java](https://i.imgur.com/uNcReyf.png)

and is ready to run. You need click run buttton for these projects, but first, we configure the persistence.

## Mysql

### Install

You need installed mysql server in your own pc or server where the server will run. In mi pc i use the xampp to start a simple mysql server and phpmyadmin for view the data.

### Configure connection and database name:

In the next files backend/ApiServer/src/main/resources/database.properties and backend/orchestrator/src/main/resources/database.properties you need to configure mysql data, the next lines:

`spring.datasource.url=jdbc:mysql://localhost:3306/test`

test is the database.

`spring.datasource.username=root`

root is the username of the connection.

`spring.datasource.password=`

here put the password as the next example:

`spring.datasource.password=mypasswordhere`

## Create tables:

You can take as reference the diagram in wiki homepage, but if you trying to do fast, you can connect to Test Server and export database structure:

server: rdbs1.tandilserver.com:3306

db: tst_poker

username: poker_tst

password: Test_Area3578

## Configurations Available

- WIP -

## Run Order

To start all infrastructure, you need run Orchestrator first (because it receive all connection request of the rooms), then you can run all Room Servers. In other hand, you can launch ApiServer in any order.