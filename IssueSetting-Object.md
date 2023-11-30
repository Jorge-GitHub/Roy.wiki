# IssueSetting Object Details

_IssueSetting Object_

_Namespace_  

Roy.Logging.Domain.Settings.Attributes

_Parameters:_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| FolderLocation| string | Folder Location to save the application's exceptions/logs. If null or empty, the folder to use will be the running assembly location + exceptions/log. |
| FileName | string  | File to save the application's exceptions/logs. If null or empty, each exception/logs will have its own file. The file's name will be the exception/logs's Id. The Id is a Guid generated during the run time. |
| DefaultFolderName | string  | Folder's name to use in case the folder location is null or empty. Default value is "exceptions" for exceptions and "logs" for logs. If folder location is null, it will save the file within the assembly folder. |
| DefaultLevel | [Level](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Enum)| Default notification level. **The default value is _Error_**. |
| Append | bool | Flag that determinate whether to append or not the exception/log. |
| Disable | bool | Determinate whether the exception/log is enable or not. You can disable all the exception/logs' logging by settings this value to true. |
| SaveLogOnFile | bool | Flag that determinate whether to save the log in a file or not. **The default value is _true_**. |
| Emails | List<[EmailSetting](https://github.com/Jorge-GitHub/Roy/wiki/EmailSetting-Object)>| Email settings. You can send emails to multiple people based on multiple [Level](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Enum) conditions, such as Error or Trace. |
| APIs| List<[APISetting](https://github.com/Jorge-GitHub/Roy/wiki/APISetting-Object)>| API settings. You can call multiple APIs based on multiple [Level](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Enum) conditions, such as Error or Trace. |
| LevelsToSaveOnFile| List<[Level](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Enum)>| Logs to save on a file. If null or empty, it will log/save any issue. You can filter the values issues types that you do not want to log by adding values to this list. |
| LevelsToLogOnSystemEvent| List<[Level](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Enum)>| Logs to log into the system event log. If null or empty, it will log/save any issue. You can filter the values issues types that you do not want to log by adding values to this list. |
| LoadInformationSettings| [InformationSetting](https://github.com/Jorge-GitHub/Roy/wiki/InformationSetting-Object)| Load information settings. You can load server, application, method, and web application (MVC only) information. |

---