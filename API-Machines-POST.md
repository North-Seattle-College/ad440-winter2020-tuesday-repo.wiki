https://github.com/North-Seattle-College/ad440-winter2020-tuesday-repo/issues/60

Prerequisite: IoT Hub resource

Test request using Postman
_______________________________
Step 1: Paste URL into Postman
   * https://ken-fun-feat-usw2-task60.azurewebsites.net/api/postrequest?code=j6x7Br2k3VLjoFakea3fWXG35G6vZJnal/uFWmO7kbv2S141bbLczg==

Step 2: Write test JSON file
   * Write test code in the body of JSON

Step 3: Select request and send
   * Select **POST** request and click **Send** (can take about 5 mins for log to update in Application Insight)

Step 4: Navigate to Function Apps
   * Sign in Azure portal > search and select **Function Apps** > **ken-fun-feat-usw2-task60** > **Monitor** (located on the left).

Step 5: Select function logs
   * To see the logs for a particular function invocation, select the **Date** column link for that invocation

Step 6: View logs in App Insights
   * Under "Invocation Details" click **Run in Applications Insights**
