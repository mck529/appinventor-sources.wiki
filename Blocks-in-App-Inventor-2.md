This page serves to explain the various blocks able for use in the Blocks page of App Inventor.

If you would like to learn about the various designer properties that need to be configured, please click the link below.
[Designer Properties](https://github.com/mck529/appinventor-sources/wiki/Designer-Properties-in-App-Inventor-2)

Control Blocks

UploadDataSetSucceeded
- Event triggers when there is a successful data set upload or append. (See UploadDataSet and AppendDataSet below)
- Has one variable to be accessed, DataSetID. When you use UploadDataSet and it succeeds, you will get back the Data Set ID associated with that particular upload. This DataSetID can then be used with the AppendDataSet block to add additional rows to a data set.

UploadDataSetFailed
- Event triggers when there is a failed attempt of data set upload or append. (See UploadDataSet and AppendDataSet below)
- Note that this event is NOT flagged when the app is attempting to upload without a signal. This only occurs when the uploading has been attempted with a signal, and there is an error in code blocks or in the way the iSENSE project is configured.

Procedure Blocks


