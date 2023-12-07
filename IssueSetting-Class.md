# IssueSetting Class Details

Settings.

_IssueSetting Class_

_Namespace_  

Roy.Logging.Domain.Settings.Attributes

_Parameters:_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| FolderLocation| string | Folder Location to save the application's exceptions/logs. If null or empty, the exceptions/logs will be saved in the running assembly location + exceptions/log. |
| FileName | string  | File in which to save the application's exceptions/logs. If null or empty, each exception/logs will have its own file. The exception/logs ID will be the file's name. The ID is GUID generated during the run time. |
| DefaultFolderName | string  | Folder Name: This is the name to use if the folder location is null or empty. The default value is "exceptions" for exceptions and "logs" for logs. If the folder location is null, files will be saved within the assembly folder. |
| DefaultLevel | [Level](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Enum)|Default Notification [Level](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Enum): **The default value is "_Error_."**. |
| Append | bool | Append Flag: This flag determines whether to append the exception/log or not. |
| Disable | bool | Enable Flag: This flag determines whether the exception/log is enabled or not. Setting this value to true will disable all exception/log logging. |
| SaveLogOnFile | bool | File Saving Flag: This flag determines whether to save the log in a file or not. **The default value is _true_**. |
| Emails | List<[EmailSetting](https://github.com/Jorge-GitHub/Roy/wiki/EmailSetting-Object)>| E-mail Settings: You can send e-mails to multiple recipients based on various [Level](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Enum) conditions, such as Error or Trace. |
| APIs| List<[APISetting](https://github.com/Jorge-GitHub/Roy/wiki/APISetting-Object)>| API Settings: You can call multiple APIs based on various [Level](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Enum) conditions, such as Error or Trace. |
| LevelsToSaveOnFile| List<[Level](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Enum)>| Logs to Save in a File: If null or empty, all issues will be logged/saved. You can filter specific issue types that you do not want to log by adding values to this list. |
| LevelsToLogOnSystemEvent| List<[Level](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Enum)>| Logs for System Event Log: If null or empty, all issues will be logged/saved. You can filter specific issue types that you do not want to log by adding values to this list. |
| LoadInformationSettings| [InformationSetting](https://github.com/Jorge-GitHub/Roy/wiki/InformationSetting-Object)| Load Information Settings: You can load server, application, method, and web application (MVC only) information. |
| Databases | List<[DatabaseSetting](https://github.com/Jorge-GitHub/Roy/wiki/DatabaseSetting-Class)> | Database settings. You can save the log into multiple databases based on multiple Level conditions, such as Error or Trace. |

---