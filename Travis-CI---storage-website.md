**Task 1:**

Deploy Travis CI for the website (API team)

Steps: 

1. Create a travis account linked to the github repo 
	a. go to Travis-ci.com and link github repo
	b. select language (python)
2. Create a travis.yml file in the github repo
3. Use travis website to run repo
4. Customize the .yml file to work with the website
	a. basic setup, successful launch



**Task 2:**

Deploy react app to azure storage website to:
https://www.1edusite.com/

Steps:

1. Launch UI site locally
2. Create storage resource
	a. blob storage for website
3. Update .yml file to launch UI remotely
	a. Create blob storage with Travis ci
	b. Create a service priniciple for GUID login
	c. Assign the service priniciple to the storage rg
	d. Deploy the website into blob
4. Launch website from www.1edusite.com
