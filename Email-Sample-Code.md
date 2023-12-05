## E-mail Sample Code


You can send the logs and exceptions to multiple accounts by e-mail. You can filter the exceptions and logs that would be sent to the users by [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) type. You need to create an E-[EmailSetting](https://github.com/Jorge-GitHub/Roy/wiki/EmailSetting-Object) object and add it to the e-mail list on the [IssueSetting](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Object) for the Exception (LogExtension.Settings.Exception) and Logs (LogExtension.Settings.Log) properties.


### Setting E-mails for Exceptions

The code below adds two [EmailSetting](https://github.com/Jorge-GitHub/Roy/wiki/EmailSetting-Object) objects to the [IssueSetting](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Object) for the exception feature. The first object will submit all the exceptions to the users. The second object will send it only on exceptions that are of the "Warning" [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) type.

```cs
    
    /// Submit all the exceptions to the users
    public void AddingEmailToException()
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
        LogExtension.Settings.Exception.Emails.Add(settings);
    }

    /// Send it exceptions that are "Warning" level only
    public void AddingEmailWithLevelFilterToException()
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
        settings.LevelsToReport.Add(Level.Warning);
        LogExtension.Settings.Exception.Emails.Add(settings);
    }
```
---

### Setting E-mails for Logs

The code below adds one [EmailSetting](https://github.com/Jorge-GitHub/Roy/wiki/EmailSetting-Object) object to the [IssueSetting](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Object) for the logs (LogExtension.Settings.Log) feature. It will only send logs that are of the "Notice" and "Trace" [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) types.

```cs
    
    /// Submit logs to the users that are "Notice" and "Trace" type level only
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

**Note: If the LevelsToReport list is empty, Roy will not filter the logs and exceptions by level. You will be presented with all the [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) types**

