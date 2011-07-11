
## The current state of StatesLege
Right now, this project is simply a pure code repository from TexLege for iOS.  Over the next couple of months, we'll be reworking this project to target the Open States API from the Sunlight Foundation with it's data from over thirty state legislatures (and growing!).  However, until the project moves completely over to the Open States API, it makes a few assumptions:  

1. (And this is a big one...) The Texas legislature is the only state legislature you are interested in, for now.  

2. You have a REST-friendly web server somewhere that serves up-to-date data for the Texas legislature. (It will complain, but still work if you don't have this.)  

3. You have a folder in the branch's root directory titled "PrivateData", with a file named "TexLegePrivateStrings.h".  That file should have something like the following contents:  

     #define RESTKIT_BASE_URL  @"http://SomeRestServer.SomeDomain.com/LocationOfRestDataDirectory"  
     #define RESTKIT_HOST      @"SomeRestServer.SomeDomain.com"  
     #define RESTKIT_USERNAME  @"SomeRestUser"  
     #define RESTKIT_PASSWORD  @"SomeRestPwd"  
     #define SUNLIGHT_APIKEY   @"YourAPIKeyFromSunlightFoundation"  
