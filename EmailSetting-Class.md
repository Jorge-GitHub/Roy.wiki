# EmailSetting Class Details

Email settings.

_EmailSetting Class_

_Namespace_  

Roy.Logging.Domain.Settings.Web.EmailAspect

_Parameters:_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| UserAccount | string | User account. |
| UserPassword | string | User's e-mail server password. |
| From | string | From e-mail. |
| DisplayNameFrom | string | Display from value. This is the name that will appear in the sender’s section. |
| DefaultEmailSubject| string | Default e-mail subject. |
| DefaultEmailBody | string | Default e-mail body. |
| DefaultIsTextBody | bool | Default flag indicating whether the e-mail should be sent as text or HTML. By default, e-mails will be sent as HTML. |
| EnableSSL| bool | Flag that indicates if the e-mail will be sent using SSL. |
| Server | [ServerSetting](https://github.com/Jorge-GitHub/Roy/wiki/ServerSetting-Object) | Server settings. |
| Receivers| List<[ReceiverSetting](https://github.com/Jorge-GitHub/Roy/wiki/ReceiverSetting-Object)> | E-mail receivers. |
| LevelsToReport | List<[Level](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Enum)>| Exception levels to report. If null or empty, all the exceptions will be e-mailed. |
| DisableEmailSending | bool | Flag that determines whether or not to disable sending the e-mails to the list. |
| Language | [Language](https://github.com/Jorge-GitHub/Roy/wiki/Language-Enum)| Language to use for the e-mail format. Roy currently supports English, Spanish, French, and German. **The default value is English**. |
| Culture | [CultureInfo](https://learn.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo?view=net-8.0)| Culture to apply to the logging. |


_Sample Code_

```cs
using Roy.Logging;

public void AmazingCode()
{
        EmailSetting settings = new EmailSetting();
        settings.Server.Host = "smtp.yourserver.email";
        settings.From = "roy@emailme.com";
        settings.DisplayNameFrom = "ROY Logger";
        settings.DefaultIsTextBody = false;
        settings.UserAccount = "youraccount@emailme.com";
        settings.UserPassword = "password";
        ReceiverSetting receiver = new ReceiverSetting();
        receiver.To = "royfriend@emailme.com";
        settings.Receivers.Add(receiver);

        LogExtension.Settings.Exception.Emails.Add(setting);
}

```
