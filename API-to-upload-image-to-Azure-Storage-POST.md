Task: https://github.com/North-Seattle-College/ad440-winter2020-tuesday-repo/issues/257

Requirements: Azure Subscription, Postman, Blob Storage

Step 1: Open Postman program

Step 2: Go to File > New > Request

Step 3: Change dropdown to POST

step 4: you need to encode an image base 64, https://base64.guru/converter/encode/image

step 5; MAKE SURE THE JSON BODY IS CORRECT WHEN SENDING THE POST REQUEST
{
   "name":"add a string name here plea ",
   "image":"Encoded image data here......" 
}

Step 6: Paste the Azure Function App URL https://jos-rg-fun-usw2-task257.azurewebsites.net/api/v1/images
in the text box.

Step 7: Click the green Send button and you will see a successful response.

Step 8: Log into your Azure portal

Step 9: Click on Resource Group for rg-azfun-sqldb-usw2-dev, click on stblwestusdev2257, click on the Container and finally machineimages. you will find your new picture with the name and time created.



