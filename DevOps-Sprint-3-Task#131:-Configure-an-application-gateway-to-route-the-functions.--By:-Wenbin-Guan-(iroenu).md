1. Login in the Microsoft Azure, go the portal.
2. Click Create a resource at the top menu.
3. Type: Application Gateway in the search bar. 
4. Click create.
5. Select your subscription, select your resource group or create a new one, give a proper name for your application gateway, select West US 2 for the region, Standard V2 for the tier, select yes for the Enable autoscaling, and 0 for Minimum autoscale instances, 10 for Maximum autoscale instances, None for Availability zone, disable HTTP/2. 
6. Click create new for the virtual network.
7. Give a proper name for your virtual network, and checked the box for Address range and Subnet name, and then click OK button.
8. Click Next:Frontends button.
9. Select public for the Frontend IP address type, and click create new for the Public IP Address, give a proper name for your Public IP Address, and then click OK button.
10. Click Next:Backends button.
11. Click Add a backend pool, give a proper name for the backend pool.
12. Select No for Add backend pool without targets. 
13. Select the target type and target that you want to add to the backend pool.
14. Click Next:Configurations button.
15. Click Add a rule.
16. Give a proper name for the routing rule, give a proper name for the Listener, select Public for the Frontend IP, select HTTP for the Protocol, give a proper name for Port, select basic for the Listener Type, select No for Error page url.
17. Click Backend targets.
18. Select Backend pool for the Target type, select the target you just created for the Backend target.
19. Click create new for the HTTP setting.
20. Give a proper name for the Http setting, select HTTP for the Backend protocol, give a proper number for the Backend port, select Yes for Override with new host name, select Pick host name from backend target for the Host name override, select Yes for the Create custom probes. 
21. Click Add button.
22. Click Add multiple targets to create a path-based rule.
23. For Path, type /put/*.For Path rule name, type put. For HTTP setting, select the http setting that you created. For Backend target, select put.Select Add to save the path rule and return to the Add a routing rule tab.Repeat to add another rule for post and get.
22. Click Next:Tags button. Give a proper information for tags.  
23. Click Next:Review+create button.
24. Click Create button.
25. After the resource is deploy successful, click Template, and click download. 
26. Unzip the file, you will get the template.json and parameters.json. 
This is configure an application gateway to route the functions. 

# Test
Run the power shell script, you can see the application gateway deployment.
Login in the Azure portal.
Go to the wenbin-rg-feat-usw2-task131 Resource group.
You can test the application gateway there. 
