# ExceptionExtension Class Details

Exception extensions.

**Note**: Roy (SaveAsync/LogAsync) will return a [ProcessMessageDTO](https://github.com/Jorge-GitHub/Roy/wiki/ProcessMessageDTO-Class) object. You can use this object to know if there were any errors saving the exception/log on the database, system event, and or on a file. Or if failed sending the message to the email and APIs.  

_ExceptionExtension Class_

_Namespace_  

Roy.Logging

_Methods:_

_Methods:_

| Method | Return | Description                |
| -------- | ------- | ------------------------- |
| SaveAsync | [ProcessMessageDTO](https://github.com/Jorge-GitHub/Roy/wiki/ProcessMessageDTO-Class) object | Static method that saves an exception. |

_Methods Overrides_:

```cs

    /// <summary>
    /// Save the exception.
    /// </summary>
    /// <param name="exception">
    /// Exception.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> SaveAsync(this Exception exception,
        WebApplicationHttpContext? webApplicationHttpContext = null)

    /// <summary>
    /// Save the exception.
    /// </summary>
    /// <param name="exception">
    /// Exception.
    /// </param>
    /// <param name="frame">
    /// Stack frame containing the method calling the log.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> SaveAsync(
        this Exception exception, StackFrame frame,
        WebApplicationHttpContext? webApplicationHttpContext = null)

    /// <summary>
    /// Save the exception.
    /// </summary>
    /// <param name="exception">
    /// Exception.
    /// </param>
    /// <param name="settings">
    /// Settings.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> SaveAsync(this Exception exception,
        RoySetting settings, WebApplicationHttpContext? webApplicationHttpContext = null)

    /// <summary>
    /// Save the exception.
    /// </summary>
    /// <param name="exception">
    /// Exception.
    /// </param>
    /// <param name="level">
    /// Exception's level
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> SaveAsync(
        this Exception exception, Level level, 
        WebApplicationHttpContext? webApplicationHttpContext = null)


    /// <summary>
    /// Save the exception.
    /// </summary>
    /// <param name="exception">
    /// Exception.
    /// </param>
    /// <param name="level">
    /// Exception's level
    /// </param>
    /// <param name="frame">
    /// Stack frame containing the method calling the log.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> SaveAsync(
        this Exception exception, Level level, StackFrame frame,
        WebApplicationHttpContext? webApplicationHttpContext = null)

    /// <summary>
    /// Save the exception.
    /// </summary>
    /// <param name="exception">
    /// Exception.
    /// </param>
    /// <param name="level">
    /// Exception's level
    /// </param>
    /// <param name="settings">
    /// Settings.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> SaveAsync(
        this Exception exception, Level level, RoySetting settings, 
        WebApplicationHttpContext? webApplicationHttpContext = null)

    /// <summary>
    /// Save the exception.
    /// </summary>
    /// <param name="exception">
    /// Exception.
    /// </param>
    /// <param name="message">
    /// Custom message.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> SaveAsync(
        this Exception exception, string message, 
        WebApplicationHttpContext? webApplicationHttpContext = null)

    /// <summary>
    /// Save the exception.
    /// </summary>
    /// <param name="exception">
    /// Exception.
    /// </param>
    /// <param name="identity">
    /// Exception's Id.
    /// </param>
    /// <param name="message">
    /// Custom message.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> SaveAsync(
        this Exception exception, string message, string identity, 
        WebApplicationHttpContext? webApplicationHttpContext = null)


    /// <summary>
    /// Save the exception.
    /// </summary>
    /// <param name="exception">
    /// Exception.
    /// </param>
    /// <param name="identity">
    /// Exception's Id.
    /// </param>
    /// <param name="message">
    /// Custom message.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <param name="listOfParameters">
    /// List of parameters.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> SaveAsync(
        this Exception exception, string message, string identity,
        WebApplicationHttpContext? webApplicationHttpContext = null,
        params object[] listOfParameters)

    /// <summary>
    /// Save the exception.
    /// </summary>
    /// <param name="exception">
    /// Exception.
    /// </param>
    /// <param name="identity">
    /// Exception's Id.
    /// </param>
    /// <param name="message">
    /// Custom message.
    /// </param>
    /// <param name="frame">
    /// Stack frame containing the method calling the log.
    /// </param>
    /// <param name="webApplicationHttpContext">
    /// Optional: Web application HttpContext details.
    /// </param>
    /// <param name="listOfParameters">
    /// List of parameters.
    /// </param>
    /// <returns>
    /// Message returned by the logging service.
    /// </returns>
    public static async Task<ProcessMessageDTO> SaveAsync(
        this Exception exception, string message, string identity,
        StackFrame frame, WebApplicationHttpContext? webApplicationHttpContext = null, 
        params object[] listOfParameters)

    /// <summary>
    /// Save the exception.
    /// </summary>
    /// <param name="exception">
    /// Exception.
    /// </param>
    /// <param name="level">
    /// Exception's level
    /// </param>
    /// <param name="identity">
    /// Exception's Id.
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
    public static async Task<ProcessMessageDTO> SaveAsync(
        this Exception exception, Level level, string message,
        string identity, RoySetting setting, StackFrame frame,
        WebApplicationHttpContext webApplicationHttpContext,
        params object[] listOfParameters)

```

---

### Sample Code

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