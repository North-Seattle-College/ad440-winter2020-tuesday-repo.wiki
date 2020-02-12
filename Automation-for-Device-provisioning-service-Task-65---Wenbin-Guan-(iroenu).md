1. Login in the Microsoft Azure, go the portal.
2. Click Create a resource at the top menu.
3. Type: IoT Hub Device Provisioning Service in the search bar.
4. Click create.
5. Give a proper name for your provisioning service, select your subscription, select your resource group or create a new one, select West US for the location.
6. Before you click the Create button, there is Automation options button next to Create button.
7. Click the Automation options button.
8. Click download. 
9. Unzip the file, you will get the template.json and parameters.json.
10. Go to this website. https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-powershell
Find the title Deploy remote template.
11. Copy the code, and replace the given templateUri to correct templateUri.
12. For the templateUri, you can upload your template.json to github, and copy the raw github URI. 
13. My templateUri is https://raw.githubusercontent.com/iroenu/hello-world/master/dps-template.json. You can replace the given templateUri to my templateUri.
14. This is the Powershell script to deploying IoT Hub Device Provisioning Service.