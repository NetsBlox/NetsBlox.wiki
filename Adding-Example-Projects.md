## **Note: This documentation is now self-hosted! Documentation for the latest release can be found [here](https://editor.netsblox.org/docs/).**
This page outlines the current method of adding example projects to NetsBlox. This method will be changing in favor of a simpler approach.

This is particularly useful after creating a custom RPC, as it is useful to create a project showcasing how the RPC can be used (assuming you have created a [Custom RPC](https://github.com/NetsBlox/NetsBlox/wiki/Custom-RPCs) and have also created an example project using the given RPC).

Example projects are currently stored in `src/server/examples/<room name>/`. Each role is added as its own xml file named after the given role name. An example is shown below.

![Example Directory Structure](./images/examplesDir.png)


## Adding the Example
After creating the project, shift-click on the project icon:
![Export Role](./images/shiftClickProjectIcon.png)

Then select "Export role....". It should download the code for the given role. If your project has multiple roles, you will need to do this for each role. Then you need to create a directory with the name of the desired example name and place these exported role xml files in the given directory. They should be named after the desired name of the given roles.