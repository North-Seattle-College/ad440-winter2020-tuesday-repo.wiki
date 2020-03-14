### Microsoft Documentation
https://docs.microsoft.com/en-us/azure/python/tutorial-vs-code-serverless-python-01
https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-azure-function-azure-cli

## Prerequisites
* Azure subscription with a function app created in Azure
* The Azure Functions Core Tools.
* Visual Studio Code with the Azure Functions extension.
* Python 3.7 or 3.6


## Steps
1. Install Azure Functions Core Tools. Follow the instructions for Window, Mac, or Linux here - > https://docs.microsoft.com/en-us/azure/azure-functions/functions-run-local?tabs=windows.
2. Open command line window.
3. Create a local functions project with the command -—> func init <project_name>
4. Change into the directory you created with the command --> cd <project_name>
5. Use this command to create a default python function --> func new --name deleteRequest --template "HttpTrigger"
6. Update the function to reflect an HTTP delete request and the function.json file to be a delete request. See the repo under backend/deleteRequest for more details.
7. To run the function locally, run the command --> func start
8. Next, deploy the function to Azure. Make sure your function has already been created in Azure. The CLI did not work for me. I used the VS Code to deploy the function to Azure. The instructions I used can be found here --> https://docs.microsoft.com/en-us/azure/python/tutorial-vs-code-serverless-python-05
9. Once the function is deployed to your function in Azure, run the function in Azure to test if it is running (it can also be tested in Postman with the function URL below). Enter "DELETE" in the HTTP Method and the database sample below to the Request Body.

          {
               "MachineID":1,
	       "Model": "kdjfkd;sa",
	       "ModelNum":"5u5i392",
	       "ModelPhoto": null,
	       "SerialNum":"HKE1234",
	       "VendorID":0,
	       "LocationID":1010
          }

### Testing
* Enter the function URL below into Postman for testing
     
          https://maria-fun-usw2-task141.azurewebsites.net/api/deleteRequest? 
          code=pb5Wq8/9LrN8lKTQRy8WLc68njol832zKmlcrhux641pMw6jUJOszg==