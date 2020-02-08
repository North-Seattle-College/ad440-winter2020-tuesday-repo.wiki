1. Login in the Microsoft Azure, go the portal.
2. Create a resource group with a proper name. 
3. Create a function app in the resource group.
4. Enter the require information to create a function app.
5. After the deployment is successful, go to the resource group that you created.
6. Click the Deployments in the setting, and the look at the deployment name, find the resource that you just create and click it.
7. In the overview, click download.
8. Unzip the file, you will get the template.json and parameters.json.
9. Go to this website. https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-powershell
10. Find the title Deploy remote template.
11. Copy the code, and replace the given templateUri to correct templateUri.
12. My templateUri is https://raw.githubusercontent.com/iroenu/hello-world/master/template.json. You can replace the given templateUri to my templateUri.
13. This is the Powershell script to deploying Azure function. 