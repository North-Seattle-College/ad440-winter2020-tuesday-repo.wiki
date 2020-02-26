### GET /machines returns all machines info from the database, read SQL connection string
Task: https://github.com/North-Seattle-College/ad440-winter2020-tuesday-repo/issues/155

**Prerequisites**: Postman, HTTP URL, JSON

Step 1: Open **Postman**

Step 2: Go to **File** > **New** > **Request**

Step 3: Change drop down to **GET**

Step 4: Paste URL `http://localhost:7071/api/getMachine` in text box next to GET button

Step 5: Click on **Body ** below

Step 6: Click on **raw** radio button 

Step 7: Click **JSON** in the **Text** drop down

Step 8: Paste JSON code in the body:
 
`{`

`"machines": [`

  `{"machineID" : 1, "machineName": "CoffeeCup", "vendorID" : "27"},`

  `{"machineID" : 2, "machineName": "CoffeeCupExpress", "vendorID" : "27"},`

  `{"machineID" : 3, "machineName": "CupOJoe", "vendorID" : "7"}`

  `]`

`}`

Step 9: Click the green Send button and you will see the data from the machines JSON file: `[{'machineID': 1, 'machineName': 'CoffeeCup', 'vendorID': '27'}, {'machineID': 2, 'machineName': 'CoffeeCupExpress', 'vendorID': '27'}, {'machineID': 3, 'machineName': 'CupOJoe', 'vendorID': '7'}]`

