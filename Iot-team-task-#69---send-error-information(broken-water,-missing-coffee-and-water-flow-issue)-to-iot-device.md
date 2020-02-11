Required: copy of ad440-winter2020-tuesday-repo

login to Azure and open the cloud shell
Add extension to Azure CLI (cloud shell)
 - az extension add --name azure-cli-iot-ext


Run on Azure CLI (cloud shell)
 - az iot hub monitor-events --hub-name bet-rg-feat-usw2-task2 --device-id MyPythonDevice

When prompted - Update dependency (y/n)
 - Y

Navigate to the folder that has the SimulatedDevice.py code in it
Run on local command line
 - python SimulatedDevice.py

The code should Begin in the command line. 

Check Azure and make sure you are seeing the results
