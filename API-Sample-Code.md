## API Sample Code

You can submit the logs and exceptions to multiple APIs so you can apply your custom business logic to them. They will be [POST](https://www.w3schools.com/tags/ref_httpmethods.asp) to your APIs.

You can filter the exceptions and logs submitted to your API by [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) type. You have to create an [APISetting](https://github.com/Jorge-GitHub/Roy/wiki/APISetting-Object) object and add it to the APIs list on the [IssueSetting](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Object) for the Exception (LogExtension.Settings.Exception) and Logs (LogExtension.Settings.Log) properties.

### Setting APIs for Exceptions

The code below, adds two [APISetting](https://github.com/Jorge-GitHub/Roy/wiki/APISetting-Object) object to the [IssueSetting](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Object) for the exception feature. The first one will submit all the exceptions to the APIs, and the other one will send it only on exceptions that are "Trace" [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) type.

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

The code below, adds one [APISetting](https://github.com/Jorge-GitHub/Roy/wiki/APISetting-Object) object to the [IssueSetting](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Object) for the logs (LogExtension.Settings.Log) feature that will send logs that are only "Emergency" and "Notice" [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) types.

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

**Note: If LevelsToPost list is empty, then Roy will not filter the logs and exceptions by level. You will get all the [Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum) types**


