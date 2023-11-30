# InformationSetting Object Details

Load information settings. You can load server, application, method, and web application (MVC only) information.

_InformationSetting Object_

_Namespace_  

Roy.Logging.Domain.Settings.Attributes

_Parameters:_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| LogMethodInformation | bool|Flag that determinate whether to log the method information or not on the exception/log logging. |
| LogApplicationInformation| bool| Flag that determinate whether to load the application information or not. |
| LogMachineInformation | bool| Flag that determinate whether to load the machine/server information or not.  |


_Sample Code_

```cs
using Roy.Logging;

public void AmazingCode()
{
        // Log the method information for exceptions only.
        LogExtension.Settings.Exception.LoadInformationSettings.LogMethodInformation = true;
        // Log the machine/server information for logs only.
        LogExtension.Settings.Log.LoadInformationSettings.LogMachineInformation = true;
}
```