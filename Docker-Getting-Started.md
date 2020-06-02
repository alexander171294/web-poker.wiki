# Backend

First of all, we recommend to you create an instance of mysql, for example:

`docker run -d -p 3307:3306 --name mysql-db -e MYSQL_ROOT_PASSWORD=321654987 -e MYSQL_DATABASE=poker mysql`

## Api Server

### Ports

| Name | Port | Reason |
| --- | --- | --- |
| RestApi | 8083 | Exposing rest api |

### Parameters

| Name | Default value | Values | Description |
| --- | --- | --- | --- |
| SERVER_PORT | 8083 | | The port used by backend |
| LOGGING_LEVEL | WARN | [log4j levels](https://javapapers.com/log4j/log4j-levels/) | Output logging level |

### Example

## Orchestrator

### Ports

### Parameters

### Example

## RoomServer

### Ports

### Parameters

### Example