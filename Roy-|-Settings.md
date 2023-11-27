# Roy - Settings.

### How to Start
To start using Roy just add just add Roy.Logging to your using statements. 
Now you can run "SaveAsync" method to save the any exception or log any object or primitive data injection.

```cs
using Roy.Logging;

public void AmazingClass()
{
     ...
}
```
---

### Changing the Settings on Code

You can change Roy's behavior by making changes to the LogExtension.Settings object. 
This is a static object and can be changed on code or compilation time.

```cs
using Roy.Logging;

public void AmazingClass()
{
    public void AnyMethod()
    {
        LogExtension.Settings.Exception.SaveIssueOnEventSystem = true;
    }
}
```
---
### Logging all the Exceptions (MVC only)

To log any exception on your MVC app, add the code below on the Program.cs class. Add it before the app.Run() method call.

```cs
    // Add the line below on Program.cs file, before the app.Run() method call.
    app.UseRoyExceptionHandler();

    ...
    app.Run();    
```
---

### Loading the Settings from Config File (MVC only)

Roy can load the settings from the appsettings.json file by calling the app.UseRoyExceptionHandler method on the Program.cs file.   

**Note at this time, this will log any error that is throw by the application.**

```cs
    var builder = WebApplication.CreateBuilder(args);
    ...
    // Pass the builder object to the UseRoyExceptionHandler method.
    app.UseRoyExceptionHandler(builder);
    ...
    app.Run();    
```

Roy Logging JSON sample object:

```js client
  "RoyLogging": {
    "Exception": {
      "DefaultFolderName": "exceptions",
      "SaveLogOnFile": true,
      "LogSettings": {
        "LogApplicationInformation": true,
        "LogMachineInformation": true
      },
      "Emails": [
        {
          "UserAccount": "youremail@email.com",
          "UserPassword": "password",
          "From": "me@yahoo.com",
          "DisplayNameFrom": "ROY Logger",
          "Server": {
            "Host": "smtp.yourserver.com"
          },
          "Receivers": [
            {
              "To": "roy@email.com",
              "BCC": "",
              "CC": "",
              "Subject": ""
            }
          ],
          "Language": "English"
        }
      ],
      "APIs": []
    },
    "Log": {
      "DefaultFolderName": "logs",
      "SaveLogOnFile": true
    }
  }
```
---

### Settings Detail

_LogExtension Object_

[RoySetting](https://github.com/Jorge-GitHub/Roy/wiki/RoySetting-Object)

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| Settings | [RoySetting](https://github.com/Jorge-GitHub/Roy/wiki/RoySetting-Object) | Log settings (Exception and Logs). |


| Method | Return | Description                |
| -------- | ------- | ------------------------- |
| CopySettings | [RoySetting](https://github.com/Jorge-GitHub/Roy/wiki/RoySetting-Object)| Create a copy of the log settings. |

---



