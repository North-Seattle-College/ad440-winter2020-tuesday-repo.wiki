Requirements: Wifi that has been configured on the Raspberry Pi - It is currently set up to use my hot spot. 

 - Login to Azure and open the cloud shell Add extension to Azure CLI (cloud shell)

 - az extension add --name azure-cli-iot-ext Run on Azure CLI (cloud shell)

 - az iot hub monitor-events --hub-name Iot-Hub-S3 --device-id MyPythonDevice 

 - When prompted - Update dependency (y/n)
 Y


 - Turn on my hot spot
 - Plug in Raspberry pi
 - Wait about 60 seconds
 - Check Azure and make sure you are seeing the results