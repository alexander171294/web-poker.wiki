# Eclipse

First open the project with eclipse.

## Configure application run:

First, in run button, use configuration run options:

![run configurations](https://i.imgur.com/kmbadJj.png)

Select java application -> main class -> search and select app.java

![Java application](https://i.imgur.com/kh947Jr.png)

![Main class app.java](https://i.imgur.com/uNcReyf.png)

and is ready to run.

## Mysql

### Install

You need installed mysql server in your own pc or server where the server will run. In mi pc i use the xampp to start a simple mysql server and phpmyadmin for view the data.

### Configure connection and database name:

In the file src/main/resources/application.properties you can configure mysql data, the next lines:

´spring.datasource.url=jdbc:mysql://localhost:3306/test´

test is the database.

´spring.datasource.username=root´

root is the username of the connection.

´spring.datasource.password=´

here put the password as the next example:

´spring.datasource.password=mypasswordhere´

## Other data:

### Port:

you can change the port of the lobby here but by default is 7265