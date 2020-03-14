### Microsoft Documentation
https://docs.microsoft.com/en-us/azure/azure-functions/functions-host-json
https://docs.microsoft.com/en-us/azure/azure-functions/functions-monitoring

### Prerequisites
* For the initial setup of delete machine, follow the wiki below.
            
     https://github.com/North-Seattle-College/ad440-winter2020-tuesday-repo/wiki/API-DELETE-machines-%7Bid%7D

### Testing
* Function URL

      https://maria-fun-usw2-task141.azurewebsites.net/api/deleteRequest? 
      code=pb5Wq8/9LrN8lKTQRy8WLc68njol832zKmlcrhux641pMw6jUJOszg==

### Steps
1. Add the following configuration to the host.json file:

        "logging": {
             "fileLoggingMode": "always",
             "logLevel": {
                 "default": "Information",
                 "Host.Results": "Error",
                 "Function": "Trace",
                 "Host.Aggregator": "Trace"
             }
        }

2. 