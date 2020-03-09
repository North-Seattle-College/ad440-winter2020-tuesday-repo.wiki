For the time when the API DNS path is not working correctly, the GET request is done by calling the Azure function endpoint inside the ComponentDidMount method using JavaScript fetch API. 

The URL fetch is `'https://kiara-fun-feat-usw2-task155.azurewebsites.net/api/getMachine?code=14B1U2/gQPU6sRlIfwDt2iaVsaSCfTuccDvM1YgEDAbQrDzLQjWQyQ=='` and is located in the WIKI getMachine.

The componentDidMount()  method in React lifecycle runs after the component output has been rendered to the DOM. Placing calls to the database inside this method prevents them from being done before the elements render. The fetch method returns the promise that is resolved into JSON and is passed to set the table state to this array of machines. 

Currently, the data retrieving does not take a path route parameter and is done this way 

 `const response = await fetch('https://kiara-fun-feat-usw2-task155.azurewebsites.net/api/getMachine?code=14B1U2/gQPU6sRlIfwDt2iaVsaSCfTuccDvM1YgEDAbQrDzLQjWQyQ=='`
        `, {method: "GET"})`
             `// resolving promise into json format`
             `const responseJson = await response.json()`
             `this.setState({machines: responseJson})`

