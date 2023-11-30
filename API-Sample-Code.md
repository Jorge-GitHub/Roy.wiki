## API Sample Code

You can submit the logs and exceptions to multiple APIs so you can apply your custom business logic to them. They will be [POST](https://www.w3schools.com/tags/ref_httpmethods.asp) to your APIs.

You can filter the exceptions and logs submitted to your API by [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) type. You have to create an [APISetting](https://github.com/Jorge-GitHub/Roy/wiki/APISetting-Object) object and add it to the APIs list on the [IssueSetting](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Object) for the Exception (LogExtension.Settings.Exception) and Logs (LogExtension.Settings.Log) properties.

### Setting APIs for Exceptions

The code below, adds two [APISetting](https://github.com/Jorge-GitHub/Roy/wiki/APISetting-Object) object to the [IssueSetting](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Object) for the exception feature. The first one will submit all the exceptions to the APIs, and the other one will send it only on exceptions that are "Trace" [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) type.

```cs
    
    /// Submit all the exceptions to the API
    public void AddingAPIToException()
    {
        List<APISetting> apis = new List<APISetting>();
        APISetting api = new APISetting();
        api.URL = "https://api.restful-api.dev/objects";
        LogExtension.Settings.Exception.APIs.Add(api);
    }

    /// Submit exceptions that are "Trace" level only
    public void AddingAPIToExceptionWithFilter()
    {
        List<APISetting> apis = new List<APISetting>();
        APISetting api = new APISetting();
        api.URL = "https://jsonplaceholder.typicode.com/posts";
        api.LevelsToPost.Add(Level.Trace);
        LogExtension.Settings.Exception.APIs.Add(api);
    }
```
---

### Setting Emails for Logs

The code below, adds one [EmailSetting](https://github.com/Jorge-GitHub/Roy/wiki/EmailSetting-Object) objects to the [IssueSetting](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Object) for the logs (LogExtension.Settings.Exception) feature that will send logsthat are only "Notice" and "Trace" [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) types.

```cs
    
    /// Submit logs to the users that are "Notice" and "Trace" level only
    public void AddingEmailToLogSettingsWithLevelFilterToException()
    {
        EmailSetting settings = new EmailSetting();
        settings.Server.Host = "smtp.youremail.server";
        settings.From = "roy@email.me";
        settings.DisplayNameFrom = "ROY Logger";
        settings.UserAccount = "royrocks@email.me";
        settings.UserPassword = "yourpassword";
        ReceiverSetting receiver = new ReceiverSetting();
        receiver.To = "royorbinson@email.me";
        settings.Receivers.Add(receiver);
        // Add level to the LevelsToReport list.
        settings.LevelsToReport.Add(Level.Notice);
        settings.LevelsToReport.Add(Level.Trace);
        LogExtension.Settings.Log.Emails.Add(settings);
    }
```
---

**Note: If LevelsToReport list is empty, then Roy will not filter the logs and exceptions by level. You will get all the [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) types**


