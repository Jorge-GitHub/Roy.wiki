# APISetting  Object Details

API settings.

_APISetting Object_

_Namespace_  

Roy.Logging.Domain.Settings.Web.APIAspect;

_Parameters:_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| LevelsToPost | List<[Level](https://github.com/Jorge-GitHub/Roy/wiki/IssueSetting-Enum)>| Issues levels to post. If null or empty, it will post all the issues. |
| DisablePost| bool | Flag that determinate whether to disable or not the posting of the messages. |
| URL | string | API's URL to post the message. |

_Sample Code_

```cs
using Roy.Logging;

public void AmazingCode()
{
        List< APISetting> apis = new List<APISetting>();
        apis.Add(new APISetting() { URL = "https://api.restful-api.dev/objects" });
        apis.Add(new APISetting() { URL = "https://jsonplaceholder.typicode.com/posts" });
        LogExtension.Settings.Exception.APIs.AddRange(apis);
}
```