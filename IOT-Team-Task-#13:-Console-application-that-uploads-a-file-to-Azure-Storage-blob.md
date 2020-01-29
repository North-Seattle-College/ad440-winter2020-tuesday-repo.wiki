1. Create a folder for the file and the data - you can use these command lines
    - mkdir blob-filestorage
    - add the python code below to this folder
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

`import os, uuid, sys
from azure.storage.blob import BlockBlobService, BlobPermissions
##To install Azure, go to Terminal and enter the following command: "sudo pip install azure"

# ---------------------------------------------------------------------------------------------------------
# Method that creates a test file in the 'Documents' folder.
# This sample application creates a test file, uploads the test file to the Blob storage,
# lists the blobs in the container, and downloads the file with a new name.
# ---------------------------------------------------------------------------------------------------------
# Documentation References:
# Associated Article - https://docs.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-python
# What is a Storage Account - http://azure.microsoft.com/en-us/documentation/articles/storage-whatis-account/
# Getting Started with Blobs-https://docs.microsoft.com/en-us/azure/storage/blobs/storage-python-how-to-use-blob-storage
# Blob Service Concepts - http://msdn.microsoft.com/en-us/library/dd179376.aspx
# Blob Service REST API - http://msdn.microsoft.com/en-us/library/dd135733.aspx
# ----------------------------------------------------------------------------------------------------------


def run_upload():
    try:
        connect_str = os.getenv('DefaultEndpointsProtocol=https;AccountName=kiastrfeatusw2task3;AccountKey=3unpNwpWrLeyP2iUrXTTZV+HF7ti+ehD8gdwdZrck3AwhgbQl180nKlI4dSZoR8+L9V+26PisvCCMhDL7/Pt9w==;EndpointSuffix=core.windows.net')
        # Create the BlockBlockService that is used to call the Blob service for the storage account
        block_blob_service = BlockBlobService(account_name='kiastrfeatusw2task3', account_key='3unpNwpWrLeyP2iUrXTTZV+HF7ti+ehD8gdwdZrck3AwhgbQl180nKlI4dSZoR8+L9V+26PisvCCMhDL7/Pt9w==')
        #blob_service_client = BlobServiceClient.from_connection_string(connect_str)
        container_name='kia-prod-usw2-storage'

        BlobPermissions(read=False, add=False, create=False, write=False, delete=False, _str=None)

        # Create a file in local Documents directory to upload and download
        local_path = "./data"
        local_file_name = "test" + str(uuid.uuid4()) + ".txt"
        upload_file_path = os.path.join(local_path, local_file_name)

        # Write text to the file
        file = open(upload_file_path, 'w')
        file.write("test")
        file.close()

        print("\nUploading to Azure Storage as blob:\n\t" + local_file_name)

        #Upload the created file, use local_file_name for the blob name
        block_blob_service.create_blob_from_path(container_name, local_file_name, upload_file_path)
      

        # List the blobs in the container
        print("\nList blobs in the container")
        generator = block_blob_service.list_blobs(container_name)
        for blob in generator:
            print("\t Blob name: " + blob.name)

    except Exception as e:
        print(e)

# Main method.
if __name__ == '__main__':
    run_upload()
`