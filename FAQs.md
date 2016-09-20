#### Question
I don't see any reference of where the model-config.json is modified

#### Answer
Let's say your model-config looks like:
```
{
    "_meta": {
        "sources": [
            "../common/models",
            "./models"
        ]
    },
    "User": {
        "dataSource": "db"
    },
    "AccessToken": {
        "dataSource": "db",
        "public": false
    },
    "ACL": {
        "dataSource": "db",
        "public": false
    },
    "RoleMapping": {
        "dataSource": "db",
        "public": false
    },
    "Role": {
        "dataSource": "db",
        "public": false
    },
    "UserModel": {
        "dataSource": "db"
    }
}
```

Since each of the following sample datasource files define the name of the datasource to be `db` ... there is nothing for you to change!
- https://github.com/strongloop-community/loopback-connector-elastic-search/blob/master/examples/server/datasources.json#L2
- https://github.com/strongloop-community/loopback-connector-elastic-search/blob/master/examples/server/datasources.sample-es-plain-1.js#L2
- https://github.com/strongloop-community/loopback-connector-elastic-search/blob/master/examples/server/datasources.sample-es-plain-2.js#L2
- https://github.com/strongloop-community/loopback-connector-elastic-search/blob/master/examples/server/datasources.sample-es-ssl-1.js#L2