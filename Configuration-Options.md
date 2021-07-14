| Name        | Type | Description | Required |
| :---       | :--- |    :---   | :--- |
| commands | String Array | An array of the command to be executed | Yes |
| workingDirectory | String | Specifies the working directory the script will execute in | No |
| wrapOutput  | Boolean | Option to control whether output of the command will be outputted to the command caller. Works with both console and players. Note: Automated scripts execute from the context of the "console" | No |
| logFileLocation | String path | Location that the log files will be saved to | Yes (If "logFile" configuration option is set to true) |
| logFile | Boolean | Controls whether if log files will be created with the results of the script's output | No |
