## Overview
The application uses the OSGi [Config Admin Service](https://osgi.org/javadoc/r4v42/org/osgi/service/cm/ConfigurationAdmin.html) for getting configuration properties. The following table shows the properties:

| Property name | Mandatory | Format | Default |
|---------------|-----------|--------|---------|
| username | yes | String, 1-255 characters | - |
| password | yes | String, 1-255 characters | - |
| dataRange | no | Long value in mills | 86.400.000 (24 hours) |
| deleteFileAfterUpload | no | "true" or "false" | true |
| importEngineUrl | no | valid URI | see below |
| firstUploadDate | no | yyyy-MM-dd HH:mm:ss | January 1, 1970 00:00:00.000 GMT |
| uploadInterval | no | Long value in mills | 86.400.000 (24 hours) |
| reportErrorChannelId | no | String | null |

## username and password
This properties are used for authentication at the Advantage Navigator import engine. In Advantage Navigator, the user credentials are called device user. An Advantage Navigator device user can be created by logging into the Advantage Navigator web front-end and browsing to "User Administration : My Devices : New Device User". Because data transfer to the import engine doesn't work without user credentials, this properties are mandatory.

## dataRange
This property specifies, which data range should be transfered to the import engine when the transfer will be started. It can be interpreted as "select the data of the last ...". For example, the property default value is 86.400.000 (which is 24 hours in mills) - this means the data from the last 24 hours will be transfered to the import engine. The value must be between 0 and [Long.MAX_VALUE](http://docs.oracle.com/javase/7/docs/api/java/lang/Long.html#MAX_VALUE). If the value is 0, only the last data record will be transfered to the import engine.
 
## deleteFileAfterUpload
While performing a import engine upload, a command file will be created in the default temporary-file directory. The file has the prefix "AdvantageNavigator" and the suffix "upload". This property specifies, if the temporary file should be deleted after upload. True means, the file will be deleted (default). Setting the property to false can be useful for debugging, but also can lead to a hugh amount of disc space necessary over time.

## importEngineUrl
The import engine URL will be used when starting the data transfer. The default value is https://eadvantage.siemens.com/ieg/2_0/import.html (see [import engine documentation](https://eadvantage.siemens.com/ieg/docs/ieg2.jsp)).

## firstUploadDate and uploadInterval
This properties are used to specify, when the upload should be started. The upload task will be performed periodically with the interval specified in uploadInterval (default is every 24 hours). To define the first execution time after a startup of the system, the property firstUploadDate is used. If the value is in the past, the uploadInterval will be added as many times necessary to get a timestamp in the future. This is useful to specify e.g. that the upload should be performed once a day at midnight. To do so, set the firstUploadDate property to a arbitrary date in the past with the timestamp 00:00:00.

## reportErrorChannelId
If any error occures during the upload, a OpenMUC binary channel can be used to indicate this error. This property specifies the channel id for reporting (by default, the value is empty). Application example: if the device running the appication has an error LED that can be set using an OpenMUC channel, this property can be used to connect the error state of the application with the output channel. The channel will be set to true if any error occurs during the upload. Each time the upload has been finished successfully, the channel will be set to false.