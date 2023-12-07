# ApplicationDTO Class Details

Application details data transfer object (DTO).

_ApplicationDTO Class_

_Namespace_  

Roy.Logging.Domain.DTO.Program

_Parameters:_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| IsDebuggingEnabled | bool | Flag that indicates whether the current application is in debug mode or not. | 
| PhysicalApplicationPath | string | Physical file system location of the current executing server application. | 
| AssemblyLocation | string |  Assembly that the current code is running from. | 
| FriendlyName | string | Application friendly name. | 
| IsFullyTrusted | bool | Flag that determinate whether the application is executing in full trust or not. | 
| UserDomainName | string | Network domain name associated with the current user. | 
| UserName | string | User name of the current thread. | 