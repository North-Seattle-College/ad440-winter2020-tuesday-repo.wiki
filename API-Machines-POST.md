https://github.com/North-Seattle-College/ad440-winter2020-tuesday-repo/issues/60

Prerequisite: IoT Hub resource

Test POST request using Postman
_______________________________
Step 1: Paste URL into Postman

* https://ken-fun-feat-usw2-task60.azurewebsites.net/api/postrequest?code=j6x7Br2k3VLjoFakea3fWXG35G6vZJnal/uFWmO7kbv2S141bbLczg==

Step 2: Write test JSON file

* Write test code in the body of JSON

Step 3: Select request and send
* Select POST request and click Send

Step 4: Navigate to Function Apps
** Sign in Azure portal > search and select **Function Apps** > **ken-fun-feat-usw2-task60** > **Monitor** (located on the left).

Step 5: Select function logs
* To see the logs for a particular function invocation, select the **Date** column link for that invocation

Step 6: View logs in App Insights
* Under "Invocation Details" click **Run in Applications Insights**
Log should look something similar to this:


	2/11/2020, 12:58:51.334 AM	Executing 'Functions.postRequest' (Reason='This function was programmatically called via the host APIs.', Id=a03fce95-6812-467c-8575-c3eae3a4aa4c)	Information	
	2/11/2020, 12:58:51.344 AM	Python HTTP trigger function processed a request.	Information	
	2/11/2020, 12:58:51.345 AM	{'name': 'testing-ken', 'machine': '22'}	Information	
	2/11/2020, 12:58:51.346 AM	Executed 'Functions.postRequest' (Succeeded, Id=a03fce95-6812-467c-8575-c3eae3a4aa4c)	Information	

