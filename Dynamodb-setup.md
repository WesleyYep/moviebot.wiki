The command to create a dynamodb table that store movielist
```
aws dynamodb create-table \
--attribute-definitions AttributeName=requestId,AttributeType=S AttributeName=createdAt,AttributeType=S \
--table-name tempMovieList \
--key-schema AttributeName=requestId,KeyType=HASH AttributeName=createdAt,KeyType=RANGE \
--provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
```

This will create a table with a requestId (string) as hash key and createdAt as the sort key (to delete older list)

**To read/update dynamodb from lambda, you must assign dynamodbAccess policy to the lambda role**

Here is the node js lambda code to insert
```
var AWS = require("aws-sdk");

exports.handler = (event, context, callback) => {
    
    AWS.config.update({
      region: "us-east-1",
      endpoint: "dynamodb.us-east-1.amazonaws.com"
    });
    
    var docClient = new AWS.DynamoDB.DocumentClient();
    
    var table = "tempMovieList";
    
    var requestId = "random_request_id";
    
    var params = {
        TableName:table,
        Item:{
            "requestId": requestId,
            "createdAt": "2016-02-15",
            "list":[
                {
                    "Title": "Toy Story"
                },
                {
                    "Title": "The Dark Knight"
                },
                {
                    "Title": "Get Out"
                }
            ]
        }
    };
    
    console.log("Adding a new item...");
    docClient.put(params, function(err, data) {
        if (err) {
            console.error("Unable to add item. Error JSON:", JSON.stringify(err, null, 2));
        } else {
            console.log("Added item:", JSON.stringify(data, null, 2));
        }
    });


    callback(null, 'Hello from Lambda');
};
```