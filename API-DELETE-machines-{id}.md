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
6. To run the function locally, run the command --> func start
7. Next, deploy the function to Azure. Make sure your function has already been created in Azure. The CLI did not work for me. I used the VS Code to deploy the function to Azure. The instructions I used cane be found here --> https://docs.microsoft.com/en-us/azure/python/tutorial-vs-code-serverless-python-05

