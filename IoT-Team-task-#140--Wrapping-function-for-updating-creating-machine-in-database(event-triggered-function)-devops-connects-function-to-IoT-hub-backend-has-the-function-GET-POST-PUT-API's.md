- Every step in this task had to be carefully staged and troubleshooted 
- Created a function app in Azure
- Created an Event Grid Topic 
- Created an Event Grid Subscription within Event Grid Topic 
- Connected EventGridTriggerDeviceIdentification to function app
- This way the function gets triggered with the right message coming from the simulated IoT device
- EventGridTriggerDeviceIdentification has a python and json file that get deployed into Azure being monitoring the device 
  activity 