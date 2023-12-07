# WebApplicationHttpContext Object Details

Web application HttpContext details.

_WebApplicationHttpContext  Object_

_Namespace_  

Roy.Logging.Domain.Program

_Parameters:_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| CurrentURL | string | Current page. | 
| CurrentURLParameters | string | Current page parameters. |
| PreviousURL| string | Previous URL. |
| UserHostIP | string | User's IP. |
| IsSecureConnection | bool | Flag that indicates whether the application is running via a secure connection. |
| UserDomainName | string | Network domain name associated with the current user. |
| CookiesValues | List<string> | Cookies values. |
| HeadersValues | List<string> | Headers values.|
| UserLanguagePreferences | string | User preference language. |

_Sample Code_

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
**Note**: you can create a WebApplicationHttpContext object by calling extension ToWebApplicationHttpContext on a [HttpContext](https://learn.microsoft.com/en-us/dotnet/api/system.web.httpcontext?view=netframework-4.8.1&viewFallbackFrom=net-8.0) object.

