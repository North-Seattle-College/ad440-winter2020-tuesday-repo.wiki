# # Update machine details UI (form) and call PUT/machines/{uid} API task ui team

This task consist of four components:
* **MschinesButtons.js**
* **MachinesEditForm.js**
* **MachinesMain.js**
* **MachinesData.js**

In order for these components to work, we need to install the components below. The easiest way to do this is simply by adding them to the **package.json** file.

    "@progress/kendo-react-grid": "3.11.0",
    "@progress/kendo-react-intl": "3.11.0",
    "@progress/kendo-react-dateinputs": "3.11.0",
    "@progress/kendo-react-animation": "3.11.0",
    "@progress/kendo-data-query": "1.5.2",
    "@progress/kendo-react-popup": "3.11.0",
    "@progress/kendo-react-inputs": "3.11.0",
    "@progress/kendo-react-buttons": "3.11.0",
    "@progress/kendo-react-dropdowns": "3.11.0",
    "@progress/kendo-react-data-tools": "3.11.0",
    "@progress/kendo-react-pdf": "3.11.0",
    "@progress/kendo-react-excel-export": "3.11.0",
    "@progress/kendo-drawing": "1.6.0",
    "@progress/kendo-react-dialogs": "3.11.0",
    "@progress/kendo-react-layout": "3.11.0",
    "@progress/kendo-date-math": "1.5.1",

* **MachinesMain.js** is the main component in this task. this compnent not only generates the main table for the machines, but also import all the neighbhoring compnent reposible for generatingthis table, and column names.

* **MachinesEditForm.js** is the component in this task that is responsible for generating the pop-up form. This form is used for generating the pop-up to ADD and/or EDIT machines.

* **MachinesButtons.js** is the component responsible for generating the EDIT and REMOVE buttons on the table.

* **MachinesData.js** contains a sample data for populating the table.


