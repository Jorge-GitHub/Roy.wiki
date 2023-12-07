# LogDTO Class Details


_LogDTO  Class_

_Namespace_  

Roy.Logging.Domain.Program

_Parameters:_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| Id | string | Id. | 
| LogValue | object | Log value (object or primitive). | 
| Date | DateTimeOffset | Date that the log was created. | 
| Level | string | Exception/Log level (Debug, Error, Warning, etc). | 
| Message | string | Custom message. | 
| MachineInformation | MachineDTO | Machine/Server information. | 
| ApplicationInformation | ApplicationDTO | Application's information. | 
| WebApplicationInformation | WebApplicationDTO | Web application's information. | 
| StackFrame | MethodDTO | Stack frame making the call to the method. | 
| CustomListOfParameters | object[] | list of parameters. | 