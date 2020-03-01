https://github.com/North-Seattle-College/ad440-winter2020-tuesday-repo/issues/154

Prerequisites:

Install Postman

IoT Hub resource

-------------------------------------------
Step 1: Open Postman and start new tab

   * In Postman click "+" tab to start a new tab
   * Select POST in drop down menu to the left of parameter field

Step 2: Paste URL into Postman

    * https://ken-fun-feat-usw2-task60.azurewebsites.net/api/postrequest?code=j6x7Br2k3VLjoFakea3fWXG35G6vZJnal/uFWmO7kbv2S141bbLczg==


Step 3: Write test JSON file in Postman

   * Click Body tab under URL field
   * Select raw option located under "Body" tab
   * In the orange drop down bar located to the right of "GraphQL" change text to JSON
   * Write test code in the body of JSON following this format
   * * `{
        "MachineID":_int_,
	"Model":"_string_",
	"ModelNum":"_string_",
	"ModelPhoto": null,
	"SerialNum":"_string_",
	"VendorID":0,
	"LocationID":1010
       }`

Step 4: Select request and send
   * Select POST request and click **Send**

Step 5: Navigate to SQL Server
   * Sign in Azure portal > search and select SQL databases > yoz-sql-feat-usw2-task2 (yoz-sql-server-task2/yoz-sql-feat-usw2-task2) > Query editor (preview) (located on the left) > Sign in to SQL server

Step 6: Write test query
   * Write test query
   * Click **Run**
