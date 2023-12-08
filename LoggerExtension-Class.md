# LoggerExtension Class Details

Exception extensions.

**Note**: LogAsync method will return a [ProcessMessageDTO](https://github.com/Jorge-GitHub/Roy/wiki/ProcessMessageDTO-Class) object. You can use this object to know if there were any errors saving the exception/log on the database, system event, and or on a file. Or if failed sending the message to the email and APIs.  

_LoggerExtension Class_

_Namespace_  

Roy.Logging

_Methods:_

| Method | Return | Description                |
| -------- | ------- | ------------------------- |
| LogAsync| [ProcessMessageDTO](https://github.com/Jorge-GitHub/Roy/wiki/ProcessMessageDTO-Class) object | Static method that logs an object or a primitive. |


---
_Methods Overloads_:

```cs

    /// <summary>
    /// Log async.
    /// </summary>
    /// <typeparam name="TValue">
    /// Value type to log.
    /// </typeparam>
    /// <param name="value">
    /// Value type to log.
    /// </param>
    /// <param name="level">
    /// Optional: Log's level. Default value is Log.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <param name="listOfParameters">
    /// Optional: List of parameters.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> LogAsync<TValue>(
        this TValue value, Level level = Level.Log, 
        WebApplicationHttpContext? webApplicationHttpContext = null,
        params object[] listOfParameters)

    /// <summary>
    /// Log async.
    /// </summary>
    /// <typeparam name="TValue">
    /// Value type to log.
    /// </typeparam>
    /// <param name="value">
    /// Value type to log.
    /// </param>
    /// <param name="frame">
    /// Stack frame containing the method calling the log.
    /// </param>
    /// <param name="level">
    /// Optional: Log's level. Default value is Log.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <param name="listOfParameters">
    /// Optional: List of parameters.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> LogAsync<TValue>(
        this TValue value, StackFrame frame, Level level = Level.Log, 
        WebApplicationHttpContext? webApplicationHttpContext = null,
        params object[] listOfParameters)

    /// <summary>
    /// Log async.
    /// </summary>
    /// <typeparam name="TValue">
    /// Value type to log.
    /// </typeparam>
    /// <param name="value">
    /// Value type to log.
    /// </param>
    /// <param name="level">
    /// Optional: Log's level. Default value is Log.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <param name="listOfParameters">
    /// Optional: List of parameters.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> LogAsync<TValue>(
        this TValue value, RoySetting settings, Level level = Level.Log, 
        WebApplicationHttpContext? webApplicationHttpContext = null,
        params object[] listOfParameters)

    /// <summary>
    /// Log async.
    /// </summary>
    /// <typeparam name="TValue">
    /// Value type to log.
    /// </typeparam>
    /// <param name="value">
    /// Value type to log.
    /// </param>
    /// <param name="message">
    /// Log's message.
    /// </param>
    /// <param name="level">
    /// Optional: Log's level. Default value is Log.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <param name="listOfParameters">
    /// Optional: List of parameters.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> LogAsync<TValue>(
        this TValue value, string message, Level level = Level.Log,
        WebApplicationHttpContext ? webApplicationHttpContext = null,
        params object[] listOfParameters)

    /// <summary>
    /// Log async.
    /// </summary>
    /// <typeparam name="TValue">
    /// Value type to log.
    /// </typeparam>
    /// <param name="value">
    /// Value type to log.
    /// </param>
    /// <param name="identity">
    /// Log's Id.
    /// </param>
    /// <param name="message">
    /// Custom message.
    /// </param>
    /// <param name="level">
    /// Optional: Log's level. Default value is Log.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <param name="listOfParameters">
    /// Optional: List of parameters.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> LogAsync<TValue>(this TValue value,
        string message, string identity, Level level = Level.Log,
        WebApplicationHttpContext? webApplicationHttpContext = null,
        params object[] listOfParameters)


    /// <summary>
    /// Log async.
    /// </summary>
    /// <typeparam name="TValue">
    /// Value type to log.
    /// </typeparam>
    /// <param name="value">
    /// Value type to log.
    /// </param>
    /// <param name="level">
    /// Optional: Log's level. Default value is Log.
    /// </param>
    /// <param name="identity">
    /// Log's Id.
    /// </param>
    /// <param name="message">
    /// Custom message.
    /// </param>
    /// <param name="setting">
    /// Log's settings.
    /// </param>
    /// <param name="frame">
    /// Stack frame containing the method calling the log.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <param name="listOfParameters">
    /// Optional: List of parameters.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> LogAsync<TValue>(
        this TValue value, string message, string identity, 
        RoySetting setting, StackFrame frame, Level level = Level.Log, 
        WebApplicationHttpContext? webApplicationHttpContext = null,
        params object[] listOfParameters)


```

---

### Sample Code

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