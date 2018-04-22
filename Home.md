# Welcome to the Performance Center-TFS Plugin

## Run a Performance Center Test task from Microsoft Team Foundation Server CI build process

1. Go to the build definition of your TFS collection and add the Performance Center Test task.
![Adding Task](https://github.com/MicroFocus/PerformanceCenter-TFS-Plugin/blob/master/PC.TFS.BuildTask/resources/screenshots/PCTestExecutionTaskAddingTask.png)
2. Provide the required input for the Performance Center Test task. To avoid conflicts with the way TFS manages secret input, this task performs minimal validations to ensure the input is correct.
![Task configuration](https://github.com/MicroFocus/PerformanceCenter-TFS-Plugin/blob/master/PC.TFS.BuildTask/resources/screenshots/PCTestExecutionTaskConfiguration.png)
3. Run the Build.
![Build running](https://github.com/MicroFocus/PerformanceCenter-TFS-Plugin/blob/master/PC.TFS.BuildTask/resources/screenshots/PCTestExecutionTaskRunning.png)
4. Review the reports from the artifact.
![Task report in build artifact](https://github.com/MicroFocus/PerformanceCenter-TFS-Plugin/blob/master/PC.TFS.BuildTask/resources/screenshots/PCTestExecutionTaskResult.png)