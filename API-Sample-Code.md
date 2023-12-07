## API Sample Code

You can submit the logs and exceptions to multiple APIs to enable you to apply your custom business logic to them. They will be [POST](https://www.w3schools.com/tags/ref_httpmethods.asp) to your APIs. The API will receive an [ExceptionDTO](https://github.com/Jorge-GitHub/Roy/wiki/ExceptionDTO-Class) object or a [LogDTO](https://github.com/Jorge-GitHub/Roy/wiki/LogDTO-Class) object. See sample code on this page.

You can filter the exceptions and logs submitted to your API by [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) type. To do this, you will need to create an [APISetting](https://github.com/Jorge-GitHub/Roy/wiki/APISetting-Object) object and add it to the APIs list on the [IssueSetting](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Object) for the Exception (LogExtension.Settings.Exception) and Logs (LogExtension.Settings.Log) properties.

### Setting APIs for Exceptions

The code below adds two [APISetting](https://github.com/Jorge-GitHub/Roy/wiki/APISetting-Object)objects to the [IssueSetting](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Object) for the exception feature. The first object will submit all the exceptions to the APIs. The second will send it only on exceptions that are of the "Trace" [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) type.

```cs
    
    /// Submit all the exceptions to the API.
    public void AddingAPIToException()
    {
        List<APISetting> apis = new List<APISetting>();
        APISetting api = new APISetting();
        api.URL = "https://api.restful-api.dev/objects";
        LogExtension.Settings.Exception.APIs.Add(api);
    }

    /// Submit exceptions that are "Trace" level only.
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

### Setting APIs for Logs

The code below adds one [APISetting](https://github.com/Jorge-GitHub/Roy/wiki/APISetting-Object) object to the [IssueSetting](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Object) for the logs (LogExtension.Settings.Log) feature. It will only send logs that are of the "Emergency" and "Notice" [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) types.

```cs
    
    /// Submit logs to API that are "Emergency" and "Notice" levels type only.
    public void AddingAPIToLogWithFilter()
    {
        List<APISetting> apis = new List<APISetting>();
        APISetting api = new APISetting();
        api.URL = "https://jsonplaceholder.typicode.com/posts";
        api.LevelsToPost.Add(Level.Emergency);
        api.LevelsToPost.Add(Level.Notice);
        LogExtension.Settings.Log.APIs.Add(api);
    }
```
---

### Sample API Code

The code below will receive an [ExceptionDTO](https://github.com/Jorge-GitHub/Roy/wiki/ExceptionDTO-Class) object or a [LogDTO](https://github.com/Jorge-GitHub/Roy/wiki/LogDTO-Class) object.

```cs
using Microsoft.AspNetCore.Mvc;
using Roy.Logging.Domain.DTO;

namespace Roy.Mvc.UT.API;

[Route("api/[controller]")]
[ApiController]
public class RoyTestController : ControllerBase
{
    [HttpPost("SaveException")]
    public IActionResult SaveException([FromBody] ExceptionDTO exception)
    {
        // Run custom code here.
        return base.Ok();
    }

    [HttpPost("Log")]
    public IActionResult Log([FromBody] LogDTO log)
    {
        // Run custom code here.
        return base.Ok();
    }
}
```

---
**Note: If the LevelsToPost list is empty, Roy will not filter the logs and exceptions by [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum). 
You will be presented with all the [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) types.**


