1. Login in the Microsoft Azure, go the portal.
2. Create a resource group with a proper name. 
3. Create a function app in the resource group.
4. Enter the require information to create a function app.
5. After the deployment is successful, go to the resource group that you created.
6. Click the Deployments in the setting, and the click the deployment name.
7. In the overview, click download.
8. Unzip the file, you will get the template.json and parameters.json.
9. Go to this website. https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-powershell
10. Find the tile Deploy remote template.
11. Copy the code, and replace the given templateUri to correct templateUri. 
12. This is the Powershell script to deploying Azure function. 