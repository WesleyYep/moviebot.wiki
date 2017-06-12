### Endpoint

https://search-moviebot-squiezr3n3t55xzc3c46awndia.us-east-1.es.amazonaws.com/

Currently I either need to set the IP address or add in the aws account id & user to the policy for access.

### For accessing through the browser/postman/chrome extension at home

Let me know your IP address and I'll add it in.

Recommend chrome extension: https://chrome.google.com/webstore/detail/sense-beta/lhjgkmllcaadmopgmanpapmpjgmfcfig?hl=en

### For accessing in lambda function

Just give me your lambda function role arn, looks something like this
`arn:aws:sts::231755972326:assumed-role/lambda_basic_execution/moviebotFunction`

Then in Lambda, the template code is 

```
var AWS = require('aws-sdk')

var endpoint = new AWS.Endpoint('search-moviebot-squiezr3n3t55xzc3c46awndia.us-east-1.es.amazonaws.com')

var creds = new AWS.EnvironmentCredentials('AWS');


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