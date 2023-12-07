# Database Class Details

Database settings.

_DatabaseSetting Class_

_Namespace_  

Roy.Logging.Domain.Settings.Database

_Parameters:_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| DatabaseName | string | Database's name. | 
| StringConnection | string | String connection. | 
| TableName | string | Table's name. Set this value if you need to change the table name. Otherwise, Roy will use the default tables names ([RoyException](https://github.com/Jorge-GitHub/Roy/wiki/RoyException-Table-Schema)/RoyLog). | 
| Disable | bool | Flag that determinate whether to disable or not the logging of the issue on the database. | 
| LevelsToSave | List<[Level](https://github.com/Jorge-GitHub/Roy/wiki/Level-Enum)> | Issues levels to save. If null or empty, it will save all the issues. | 
| Query | string | Query to run (Leave this one in blank). It will be override it by Roy. | 