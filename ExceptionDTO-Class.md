# ExceptionDTO Class Details

Exception details data transfer object (DTO).

_ExceptionDTO  Class_

_Namespace_  

Roy.Logging.Domain.DTO

_Parameters:_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| Id | string | Id. |
| Date | DateTimeOffset | Date that the log was created. | 
| Level | string | Exception/Log level (Debug, Error, Warning, etc). | 
| Message | string | Custom message. | 
| MachineInformation | [MachineDTO](https://github.com/Jorge-GitHub/Roy/wiki/MachineDTO-Class) | Machine/Server information. | 
| ApplicationInformation | [ApplicationDTO](https://github.com/Jorge-GitHub/Roy/wiki/ApplicationDTO-Class) | Application's information. | 
| WebApplicationInformation | [WebApplicationDTO ](https://github.com/Jorge-GitHub/Roy/wiki/WebApplicationDTO-Class) | Web application's information. | 
| StackFrame | [MethodDTO](https://github.com/Jorge-GitHub/Roy/wiki/MethodDTO-Class)| Stack frame making the call to the method. | 
| CustomListOfParameters | object[] | list of parameters. | 
| ExceptionMessage | string | Exception message. |
| StackTrace | string | Exception StackTrace. |
| ExceptionTrace | [Exception](https://learn.microsoft.com/en-us/dotnet/api/system.exception?view=net-8.0)| Full exception error. |