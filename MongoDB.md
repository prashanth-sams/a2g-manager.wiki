#### MongoDB export database

```
mongodump --uri 'mongodb://localhost:27017' --db manager --out .
```

#### MongoDB import database
```
mongoimport --db manager --collection manager
```

#### list databases, drop database
```
mongo

> show databases
> use manager
> db.dropDatabase()
```