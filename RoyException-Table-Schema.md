# RoyException Table Schema Details

**Note**: You need to have this table to be able to save the exceptions in your database.  
**Note**: You can change the name of the table but not the columns. To change the name of the table set the "TableName" on the [DatabaseSetting](https://github.com/Jorge-GitHub/Roy/wiki/DatabaseSetting-Class) object.

You can create the table manually or by running the script below.

[https://github.com/Jorge-GitHub/Roy/blob/main/source/database/schema/Create%20RoyException%20Table.sql](https://github.com/Jorge-GitHub/Roy/blob/main/source/database/schema/Create%20RoyException%20Table.sql)

_Schema :_

| Column Name| Type     | Allow Nulls | Default Value |
| -------- | ------- | ------------------------- | ------- |
| Id | varchar(32) | NOT NULL | |
| Level |  varchar(11) | NOT NULL | |
| Message | varchar(32) | NULL | |
| Date | datetimeoffset(7) | NULL | |
| CustomListOfParametersJSON | text | NULL | |
| ExceptionMessage | text | NULL | |
| ExceptionStackTrace | text | NULL | |
| ExceptionSource | text | NULL | |
| ExceptionHelpLink | varchar(250) | NULL | |
| ExceptionJSON | text | NULL | |
| MethodCallerFileName | varchar(1000) | NULL | |
| MethodCallerMethodName | varchar(500) | NULL | |
| MethodCallerLineNumber | int | NULL | |
| MethodParametersJSON | text  | NULL | |
| MachineCLRVersion | varchar(50) | NULL | |
| MachineDomainName | varchar(500) | NULL | |
| MachineName | varchar(500) | NULL | |
| MachineOperativeSystemVersion | varchar(250) | NULL | |
| MachineUserAccountName | varchar(250) | NULL | |
| MachineOperativeSystem | varchar(10) | NULL | |
| ApplicationIsDebuggingEnabled | bit | NULL | |
| ApplicationPhysicalPath | varchar(500) | NULL | |
| ApplicationAssemblyLocation | varchar(500) | NULL | |
| ApplicationFriendlyName | varchar(100) | NULL | |
| ApplicationIsFullyTrusted | bit | NULL | |
| ApplicationUserDomainName | varchar(500) | NULL | |
| ApplicationUserName | varchar(250) | NULL | |
| WebApplicationCurrentURL | varchar(1000) | NULL | |
| WebApplicationCurrentURLParameters | varchar(1000) | NULL | |
| WebApplicationPreviousURL | varchar(1000) | NULL | |
| WebApplicationUserHostIP | varchar(250) | NULL | |
| WebApplicationIsSecureConnection | bit | NULL | |
| WebApplicationDomainName | varchar(500) | NULL | |
| WebApplicationCookiesValues | varchar(1000) | NULL | |
| WebApplicationHeadersValues | varchar(1000) | NULL | |
| WebApplicationUserLanguagePreferences | varchar(100) | NULL | |
| CreatedDate | datetimeoffset(7) | NOT NULL  | getdate()|