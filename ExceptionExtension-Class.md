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
---