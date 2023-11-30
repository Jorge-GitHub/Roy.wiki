# EmailSetting Object Details

_EmailSetting Object_

_Namespace_  

Roy.Logging.Domain.Settings.Web.EmailAspect

_Parameters:_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| UserAccount | string | User email server account's name. |
| UserPassword | string | User's email server password. |
| From | string | From email. |
| DisplayNameFrom | string | Display from value. This is the name that will appear on the senders section. |
| DefaultEmailSubject| string | Default email's subject. |
| DefaultEmailBody | string | Default email's body. |
| DefaultIsTextBody | bool | Default flag indicating whether the be send as text or HTML. By default it will be send as HTML. |
| EnableSSL| bool | Flag that indicate if the email will be send by using SSL. |
| Server | [ServerSetting](https://github.com/Jorge-GitHub/Roy/wiki/ServerSetting-Object) | Server settings. |
| Receivers| List<[ReceiverSetting](https://github.com/Jorge-GitHub/Roy/wiki/ReceiverSetting-Object)> | Email receivers. |
| LevelsToReport | List<[Level](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Enum)>| Exception levels to report. If null or empty, it will email all the exceptions. |
| DisableEmailSending | bool | Flag that determinate whether to disable or not sending the emails to the list. |
| Language | [Language](https://github.com/Jorge-GitHub/Roy/wiki/Language-Enum)| Language to use for the email format. Currently Roy supports English, Spanish, French, and German. **The default value is _English_**. |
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
