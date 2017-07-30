The sync functions save all the data to a property set of an external/invisible stack for storge, and keeps the data in a property set on the main stack while the app is running.

The Sync commands:

dbdb.local.newuser pURL pPrefix pUser pPass pOther pConflict pAuth
This is the first command that needs to be run. It creates the save stack, saves all the necessary settings and creates the CouchDB user, user's database, installs the necessary design documents, and/or if there is already existing documents they are downloaded.
* pURL - the URL including port number of the CouchDB installation, e.g. http://127.0.0.1:5984
* pPrefix - 
* pUser - User's username
* pPass - User's password
* pOther - 
* pConflict - 
* pAuth - base64 encoded string for an administrator's username:password

dbdb.stack.load pFileName pStackName pMainFolder pSubFolder
Should be put in the "openStack" handler.
Opens save stack in the background and copies its contents to the main stack.
* pFileName - file name to use for the save stack
* pStackName - name of the stack
* pMainFolder - the main folder or specialFolder that the save stack will be saved in, for example "documents", "desktop", or "". Defaults to "".
* pSubFolder - a folder to be created in the main folder for the save file, defaults to pStackName above

dbdb.stack.save pStackName pPropSet
Should be put at least in the "closeStack".
Copies the user data from the main stack to the save stack and saves it.
* pStackName - name of the save stack
* pPropSet

dbdb.local.sync
Begins the sync process between the data saved in the local stack and the user's CouchDB database.

dbdb.local.setdoc pDoc
Saves a document to the 

dbdb.local.deletedoc pDocID

dbdb.local.getdoc pDocID

