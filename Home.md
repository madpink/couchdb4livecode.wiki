Daybed - A Library for Apache CouchDB  version:  1.5.0  June 25, 2017

There are 3 methods to use the Daybed library:
1. [[The Main functions|Main-functions]] which give access to all CouchDB commands.
2. [[The Quick functions|Quick-functions]] which allow for quick access to essential functions.
3. [[The Sync functions|Sync-functions]] which synchronizes local documents with a database designated for the user.

Note:  FastJSON has been added to the library, with "fast." prefixed to the commands.

I recommend using FastJSON over MergJSON because:
* MergJSON doesn't reliably create JSON arrays.
* I've noted a number of problems with MergJSON in Ubuntu standalones.
* FastJSON is easier to use with Livecode-server.