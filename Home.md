Welcome to the PerformanceCenter-TFS-Plugin wiki!

This plugin allows the Microsoft Team Foundation Server CI build process to trigger the execution of load tests designed in a Performance Center server. 

This extension currently supports:
* Performance Center 12.56

System prerequisites:
* Performance Center server designed to run load tests in Performance Center Hosts.
* PowerShell version 4.0 or higher.

Install the Performance Center Testing Extension
* You must have Administrator privileges to install the Extension.
* Download the .vsix file and upload it to your TFS Manage extension section (http://<tfs_server_and_port>/tfs/_gallery/manage). You can also access the extension from VisualStudio Marketplace.
* Install the extension to your team project collection.

Launch and execute a Performance Center test from TFS build process’s task:
* Go to the build definition of your TFS collection and add the Performance Center task.
![Task configuration](https://github.com/MicroFocus/PerformanceCenter-TFS-Plugin/blob/master/PC.TFS.BuildTask/resources/screenshots/PCTestExecutionTaskConfiguration.png)
* Provide the required input to the Performance Center task. To avoid conflicts with the way TFS manage secret input, this task does minimal validations to the input and it is therefore under end-user’s responsibility to make sure the input is correct.
* Run the Build.
![Build running](https://github.com/MicroFocus/PerformanceCenter-TFS-Plugin/blob/master/PC.TFS.BuildTask/resources/screenshots/PCTestExecutionTaskRunning.png)
* Review the reports from the artifact.
![Task report in build artifact](https://github.com/MicroFocus/PerformanceCenter-TFS-Plugin/blob/master/PC.TFS.BuildTask/resources/screenshots/PCTestExecutionTaskResult.png)