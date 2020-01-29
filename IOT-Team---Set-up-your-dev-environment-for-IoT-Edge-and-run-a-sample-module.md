**## Prerequisites:**

Install Docker on your PC - I had trouble with this because I do not have Windows Pro. I will be working on getting the Windows 10 Student that Peter has, because that works. So, if you also just have Windows 10 Home you will have to expect future errors.

Install Visual Studio Code on your PC: https://code.visualstudio.com/

**## Begin with Visual Studio Code:**
1. Once the installation of VS Code is finished, select View > Extensions.

2. Search for Azure IoT Tools, which is actually a collection of extensions that help you interact with IoT Hub and IoT devices, as well as developing IoT Edge modules.

3. Select Install. Each included extension installs individually.

4. When the extensions are done installing, open the command palette by selecting View > Command Palette.

5. In the command palette, search for and select Azure: Sign in. Follow the prompts to sign in to your Azure account.

6. In the command palette again, search for and select Azure IoT Hub: Select IoT Hub. Our Azure subscription is: TODDYSM DIRECTORY (LIVE). It will prompt you to select the Hub, ours is: IoT Hub

7. Open the explorer section of Visual Studio Code by selecting the top option in your left hand menu(It will look like 2 sheets of paper).

8. At the bottom of the explorer section, expand the collapsed Azure IoT Hub Devices menu. You should see the devices and IoT Edge devices associated with the IoT hub that you selected through the command palette.

**## Creating Your Python Module:**

Back in the command palette( Remember to get there you will click 'View'), search for and select Azure IoT Edge: New IoT Edge Solution. It will give you these prompts:

    Select folder - Choose the location on your development machine for VS Code to create the solution files.

    Provide a solution name - Choose your name or accept the default EdgeSolution.

    Select module template - Choose **Python** Module.

    Provide a module name - Choose your module name or accept the default SampleModule.

    Provide Docker image repository for the module - We will not be using a container registry like it asks for. Your 
    container image is prepopulated from the name you provided in the last step (after the slash). Replace localhost:5000 
    with the name of your choice. We will be using a local repository. Note: If you do not change the 'localhost:5000', it 
    will exclude an important file when creating the module that you will need later. So, make sure this is changed.

**## Provide Credentials to Storage:**
Now that your Module has been create you need to make a few changes. 

Open the .env file  - this will be directly below your modulesd folder in your Explorer.
Add the username and password values that you copied from the storage container Kiara made. You should have access to these. Note: I need to double check that these are the right values to put here. 

**## Select your target architecture**
This determines how your container builds and runs. 
Open the command palette and search for Azure IoT Edge: Set Default Target Platform for Edge Solution

I selected the default Linux AMD64, but will research this more to make sure it is the best option.

**## Customize Your Python Module**
You now have a python module built. In order to customize it I simply used the code found here:
https://docs.microsoft.com/en-us/azure/iot-edge/tutorial-python-module
Youu do not need to follow the beginning steps as you have already done those. Simply change the code where it indicates.
You can also modify the module by writing your own custom python code if you wish.

**## Build and Push**
Full Disclosure: This is where I ran into trouble because I could not connect to docker. However, if you make it this far, the next steps should be...

Open the VS Code integrated terminal by selecting View > Terminal.

Sign in to Docker by entering the following command in the terminal:
docker login -u <ACR username> -p <ACR password> <ACR login server>

In the VS Code explorer, right-click the deployment.template.json file and select Build and Push IoT Edge solution.

**## Deploy Module to Device**
If you make it this far, and wish to keep going ther is more documentation found here(It will be towords the bottom of the page and under Deploy Module to Device):
https://docs.microsoft.com/en-us/azure/iot-edge/tutorial-python-module

However, it is worth noting that because I was not able to make it this far, it is not tested, and everything after logging into Docker is unknown. 


