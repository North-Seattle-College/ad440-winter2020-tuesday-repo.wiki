1. Create a folder for the file and the data - you can use these command lines
    - mkdir blob-filestorage
    - cd blob-filestorage
    - mkdir data
2. Make sure you have python installed 2.7, 3.5 or above
3. Install the Azure dependency below (for MAC, put sudo in front)
    - pip install azure-storage-blob
4. To connect the app to the Azure storage account, enter the following in the command line.  	You can find the connection string in the Azure storage account. It is also in the Python file.
    - Windows
	setx AZURE_STORAGE_CONNECTION_STRING "<yourconnectionstring>"
    - Linux
	export AZURE_STORAGE_CONNECTION_STRING=“<yourconnectionstring>"
    - macOS
	export AZURE_STORAGE_CONNECTION_STRING=“<yourconnectionstring>”
5. Restart any running programs you have
6. To check your azure installation, enter the command below. It will list your dependencies.
    - pip list
7. Run the python code in the folder. You should see a file blob added to the container in the Azure Storage account (kia-prod-usw2-storage)
