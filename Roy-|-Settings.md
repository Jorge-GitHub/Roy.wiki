# Roy - Settings.

### How to Start
To start using Roy just add just add Roy.Logging to your using statements. 
Now you can run "SaveAsync" method to save the any exception or log any object or primitive data injection.

```cs
using Roy.Logging;

public void AmazingClass()
{
     ...
}
```
---

### Changing the Settings on Code

You can change Roy's behavior by making changes to the LogExtension.Settings object. 
This is a static object and can be changed on code or compilation time.

```cs
using Roy.Logging;

public void AmazingClass()
{
    public void AnyMethod()
    {
        LogExtension.Settings.Exception.SaveIssueOnEventSystem = true;
    }
}
```
---








