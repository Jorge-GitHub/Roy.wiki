# ReceiverSetting   Object Details

Email receiver.

_ReceiverSetting Object_

_Namespace_  

Roy.Logging.Domain.Settings.Web.EmailAspect

_Parameters:_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| To | string | To emails divided by semi-colon (";"). |
| BCC | string |Blind courtesy copy to emails divided by semi-colon (";"). |
| CC | string | Courtesy copy emails divided by semi-colon (";").|
| Subject | string | Email's subject. |
| Body | string | Email's body. |
| IsTextBody| bool|Flag that determinate whether the message would be send as text or HTML. By default it will be send as HTML.|