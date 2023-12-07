# MethodDTO Class Details

Stack frame making the call to the method data transfer object (DTO).

_MethodDTO Class_

_Namespace_  

Roy.Logging.Domain.DTO.Program

_Parameters:_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| CallerFileName | string | File name containing the code being executed. This information is normally extracted from the debugging symbols for the executable. | 
| CallerMethodName | string | Method name making the call. | 
| CallerLineNumber | int | Line number in the file containing the code being executed. This information is normally extracted from the debugging symbols for the executable. | 
| Parameters | List<[ParameterDTO](https://github.com/Jorge-GitHub/Roy/wiki/ParameterDTO-Class)> | Method's parameters. | 