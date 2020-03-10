## Make API Calls the Smart Way

With projects of larger sizes, where many calls to URLS and API URLS are made, it is better to have one file where the developer can go in and make edits to any of the URLS.  From this file, other files can call it for the needed URL.  The reason this is a smarter way is that instead of finding all instances of an API URL and editing them in every file it's mentioned, one can just edit the API URL in the base file and it will automatically be called by the other files.

**Steps**

* create a new file (for example: ApiUrl.js)
* save it to project location (for example: inside the components folder)
* within ApiUrl, create different api urls and assign them to variable names
* for class project, create api call and save within curly brackets assigned to "export default" with:
  * Base: "https://kiara-fun-feat-usw2-task155.azurewebsites.net/api/getMachine?code=14B1U2/gQPU6sRlIfwDt2iaVsaSCfTuccDvM1YgEDAbQrDzLQjWQyQ==",
* within code that originally calls the api url (for example: MachinesMain.js), import ApiUrl with:
  * import ApiUrl from "./ApiUrl";
* wherever api url is called within code, insert "ApiUrl.Base" or any of the other variables assigned to the needed URL



**Resource:**
https://codeburst.io/how-to-call-api-in-a-smart-way-2ca572c6fe86