# Sample Code

**Note**: Roy (SaveAsync/LogAsync) will return a [ProcessMessageDTO](https://github.com/Jorge-GitHub/Roy/wiki/ProcessMessageDTO-Class) object. You can use this object to know if there were any errors saving the exception/log on the database, system event, and or on a file. Or if failed sending the message to the email and APIs.  

_Basic Call_

```cs
using Roy.Logging;

public void AmazingCode()
{
    try
    {
        // Evil code fails.
    }
    catch (Exception ex)
    {
        ex.SaveAsync();
    }
}
```
---
_Passing Web Application Details_

You can log the current web user’s details by passing a [WebApplicationHttpContext](https://github.com/Jorge-GitHub/Roy/wiki/WebApplicationHttpContext--Class) object.   

**Note:** You will need to set the LogApplicationInformation property for the Exception and/or Log settings to true. This property is located in the LoadInformationSettings property.

```cs
using Roy.Logging;
using Roy.Logging.MVC.Extensions;

public class YourClass 
{

  public void AmazingCode(HttpContext context)
  {
       // Log application details on exceptions.
       LogExtension.Settings.Exception.LoadInformationSettings.LogApplicationInformation = true;
       // Log application details on logs calls.
       LogExtension.Settings.Log.LoadInformationSettings.LogApplicationInformation = true;
       try
       {
           Artist singer = new Artist();
           singer.Name = "Roy";
           singer.LastName = "Orbinson";
           singer.Description = "Roy Kelton Orbison was an American singer, songwriter, and musician.";
           singer.LogAsync();
           // Evil code fails.
       }
       catch (Exception ex)
       {
          // 1. Add using Roy.Logging.MVC.Extensions;
          // 2. Get the HttpContext and call the ToWebApplicationHttpContext method.
          WebApplicationHttpContext webContext = context.ToWebApplicationHttpContext();
          ex.SaveAsync(webContext);
       }
   }
}
```

---
_Passing Custom RoySettings Object_

You can pass custom settings to the log method. You can create a new one by calling the constructor or LogExtension.CopySettings method.

```cs
using Roy.Logging;

public class YourClass 
{

  public void AmazingCode()
  {
       // Roy settings with the default values created.
       RoySetting settings = new RoySetting();
       settings.Exception.LoadInformationSettings.LogMethodInformation = true;
       // Roy settings with the values set by the application.
       RoySetting copySettings = LogExtension.CopySettings();
       copySettings.Exception.LoadInformationSettings.LogMachineInformation = true;

       try
       {
           // Evil code fails.
       }
       catch (Exception ex)
       {
          ex.SaveAsync(settings);
          ex.SaveAsync(copySettings);
       }
   }
}
```
---

_Passing Exception/Log Level_

You can set the level of exception/log by passing an enum [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) to the method.

```cs
using Roy.Logging;

public class YourClass 
{

  public void AmazingCode()
  {
       try
       {
           Artist singer = new Artist();
           singer.Name = "Roy";
           singer.LastName = "Orbinson";
           singer.Description = "Roy Kelton Orbison was an American singer, songwriter, and musician.";
           // Log message as information type.
           singer.LogAsync(Level.Information);
           // Evil code fails.
       }
       catch (Exception ex)
       {
          // Log exception as critical type.
          ex.SaveAsync(Level.Critical);
       }
   }
}
```
---

_Passing Custom Values_

You can also pass a custom message, exception/log ID, and parameters.   

**Note:** Roy will create a unique ID (GUID) if no ID is provided.

```cs
using Roy.Logging;

public class YourClass 
{
  public void AmazingCode()
  {
       try
       {
           Artist singer = new Artist();
           singer.Name = "Roy";
           singer.LastName = "Orbinson";
           singer.Description = "Roy Kelton Orbison was an American singer, songwriter, and musician.";
           singer.LogAsync("Saving an Artist", "artist1", null, "parameter 1", "parameter 2");
           // Evil code fails.
       }
       catch (Exception ex)
       {
          ex.SaveAsync("Evil Exception Happens", "exception2", null, "parameter A", "parameter B");
       }
   }
}
```
---

_Passing StackFrame_

You can pass a [StackFrame](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.stackframe?view=net-8.0) to the exception/log method.    

**Note:** Roy will log the method information if a [StackFrame](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.stackframe?view=net-8.0)  is passed and the LoadInformationSettings.LogMethodInformation is set to true.

```cs
using Roy.Logging;

public class YourClass 
{
  public void AmazingCode()
  {
       try
       {
          LogExtension.Settings.Exception.LoadInformationSettings.LogMethodInformation = true;
       }
       catch (Exception ex)
       {
          StackTrace trace = new StackTrace(new StackFrame(1, true));
          ex.SaveAsync(trace);
       }
   }
}
```
---

