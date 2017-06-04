### Endpoint

https://search-moviebot-squiezr3n3t55xzc3c46awndia.us-east-1.es.amazonaws.com/

Currently I either need to set the IP address or add in the aws account id & user to the policy for access.

### For accessing through the browser/postman/chrome extension at home

Let me know your IP address and I'll add it in.

Recommend chrome extension: https://chrome.google.com/webstore/detail/sense-beta/lhjgkmllcaadmopgmanpapmpjgmfcfig?hl=en

### For accessing in lambda function

I need your aws account id and user. To find it.

1. Go to IAM service
2. Click on `User` on the left side menu
3. Select the User that you have the access key id and access secret
4. I need something like this `arn:aws:iam::644402692986:user/Wal`

Then in Lambda, the template code is 

```
var AWS = require('aws-sdk')

var endpoint = new AWS.Endpoint('search-moviebot-squiezr3n3t55xzc3c46awndia.us-east-1.es.amazonaws.com')

var creds = new AWS.EnvironmentCredentials('ES_AWS');


exports.handler = (event, context, callback) => {
    var req = new AWS.HttpRequest(endpoint);
    req.method = 'GET';
    req.path = '/_cat/indices';
    req.region = 'us-east-1';
    req.headers['presigned-expires'] = false;
    req.headers['Host'] = endpoint.host;
    
    var signer = new AWS.Signers.V4(req, 'es');
    signer.addAuthorization(creds, new Date());
    
    var send = new AWS.NodeHttpClient();
    send.handleRequest(req, null, function(httpResp) {
        var body = '';
        httpResp.on('data', function (chunk) {
            body += chunk;
        });
        
        httpResp.on('end', function (chunk) {
            console.log(body);
        });
    }, function(err){
        console.log('Error: ' + err);
        context.fail();
    });

    callback(null, 'Hello from Lambda');
};
```

You need to set your environment variable as  
ES_AWS_ACCESS_KEY_ID: *your_access_key_id*  
ES_AWS_SECRET_ACCESS_KEY: *your_secret_access_key*