# IssueSetting Object Details

_IssueSetting Object_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| FolderLocation| string | Folder Location to save the application's exceptions/logs. If null or empty, the folder to use will be the running assembly location + exceptions/log. |
| FileName | string  | File to save the application's exceptions/logs. If null or empty, each exception/logs will have its own file. The file's name will be the exception/logs's Id. The Id is a Guid generated during the run time. |
| DefaultFolderName | string  | Folder's name to use in case the folder location is null or empty. Default value is "exceptions" for exceptions and "logs" for logs. If folder location is null, it will save the file within the assembly folder. |
| DefaultLevel | Level | Default notification level. The default value is Error. |
---