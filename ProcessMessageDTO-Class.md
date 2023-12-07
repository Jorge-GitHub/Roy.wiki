# ProcessMessageDTO Class Details

Data transfer object (DTO) returned by the logging service.

_ProcessMessageDTO Class_

_Namespace_  

Roy.Logging.Domain.DTO.Communicatio

_Parameters:_
| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| Succeed | bool | Flag that indicates whether the process succeeded. |
| Errors | List<[Exception](https://learn.microsoft.com/en-us/dotnet/api/system.exception?view=net-8.0)> | Errors throw while saving/logging the object. |