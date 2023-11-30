# Load Setting From appsettings.json

For a MVC app, you can load the Roy settings from the appsettings.json file. 

### Loading the Settings from Config File (MVC only)

Roy can load the settings from the appsettings.json file by calling the builder.LoadRoySettings method on the Program.cs file.   

**Note passing the builder to app.UseRoyExceptionHandler method will load the settings and log any error that is throw by the application.**

```cs
    var builder = WebApplication.CreateBuilder(args);
    builder.LoadRoySettings();
    ...
    var app = builder.Build();
    app.UseRoyExceptionHandler();
    // Passing the builder to the UseRoyExceptionHandler is similar to 
    // calling both the LoadRoySettings and UseRoyExceptionHandler methods.
    //app.UseRoyExceptionHandler(builder);
    ...
    app.Run();    
```

Roy Logging JSON sample object:

The JSON below will set the Roy settings. It will set Email for all the Exceptions, but for Logs it will only send the ones that are "Warning" [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) type. In addition, it will call an API for exceptions that are "Critical" [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) type.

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
          "UserAccount": "shania60@ethereal.email",
          "UserPassword": "wK2jPUxzqdnsDBNCUj",
          "From": "roy@yahoo.com",
          "DisplayNameFrom": "ROY Logger",
          "Server": {
            "Host": "smtp.ethereal.email"
          },
          "Receivers": [
            {
              "To": "royorbinson@gmail.com",
              "BCC": "",
              "CC": "",
              "Subject": ""
            }
          ],
          "Language": "English"
        }
      ],
      "APIs": [
        {
          "URL": "https://api.restful-api.dev/objects",
          "LevelsToPost": [
            "Critical"
          ]
        }
      ]
    },
    "Log": {
      "DefaultFolderName": "logs",
      "Emails": [
        {
          "UserAccount": "shania60@ethereal.email",
          "UserPassword": "wK2jPUxzqdnsDBNCUj",
          "From": "roy@yahoo.com",
          "DisplayNameFrom": "ROY Logger",
          "Server": {
            "Host": "smtp.ethereal.email"
          },
          "Receivers": [
            {
              "To": "royorbinson@gmail.com",
              "BCC": "",
              "CC": "",
              "Subject": ""
            }
          ],
          "Language": "English",
          "LevelsToReport": [ "Warning" ]
        }
      ]
    }
  }
```
---