# Load Setting From appsettings.json

For a MVC app, you can load the Roy settings from the appsettings.json file. 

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