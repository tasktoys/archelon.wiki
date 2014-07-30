Archelon requires information of your database environment. The configuration format is Java Properties "key=value".

The keys and values of `database.properties` are:

```
db.driver=com.mysql.jdbc.Driver
db.url=jdbc:mysql://<HOST>:<PORT>/archelon?useUnicode=true&characterEncoding=UTF-8&zeroDateTimeBehavior=convertToNull&autoReconnect=true
db.username=<USERNAME>
db.password=<PASSWORD>
```

_NOTE:_ The MySQL default port number is **3306**.

Create your `database.properties` and place to:

> /WEB-INF/classes/

Restart context of archelon in your tomcat.