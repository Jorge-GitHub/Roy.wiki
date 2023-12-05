# ReceiverSetting Object Details

Email receiver.

_ReceiverSetting Object_

_Namespace_  

Roy.Logging.Domain.Settings.Web.EmailAspect

_Parameters:_

| Parameter | Type     | Description                |
| -------- | ------- | ------------------------- |
| To | string | E-mails are divided by a semi-colon (";"). |
| BCC | string | Blind courtesy copy to e-mails divided by semi-colon (";"). |
| CC | string | Courtesy copy e-mails divided by semi-colon (";"). |
| Subject | string | E-mail subject. |
| Body | string | E-mail body. |
| IsTextBody| bool| Flag that determines whether the message would be sent as text or HTML. By default, it will be sent as HTML. |