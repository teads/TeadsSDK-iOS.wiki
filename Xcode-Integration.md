Note the TeadsSDK is targeted to run on devices with iOS 7.0 or newer.

##Incorporate the Teads iOS SDK##

TeadsSDK distribution package is a downloadable archive that contains the following resources:
  * `TeadsSDK.framework` 
  * `TeadsSDKResources.bundle` 

First, copy `TeadsSDK.framework` and `TeadsSDKResources.bundle` file inside your project's directory. 

* Open Xcode and load your target application project to start configuring the integration.

* In the **Project Navigator**,

  * Right-click on your Resources group (or any group of your project where you locate the resources) and select **"Add files to... "** and choose **TeadsSDKResources.bundle**.

  [[addbundle.png]]

  * Right-click on the Frameworks group and select **"Add files to... "** and choose **TeadsSDK.framework**.

  [[addframework.png]]


Check that `TeadsSDK.framework` and `TeadsSDKResources.bundle` both appears in the **Build Phases** tab of your project, respectively in the **Link Binaries With Libraries** list and the **Copy Bundle Resources** list.

[[build_phases_framework.png]]

###Configure Build Phases###
Now add all the required iOS Frameworks listed below if your application is not already using them:

* `libsqlite3.0.dylib`
* `libxml2.dylib`

If you are using Xcode 7, the frameworks extensions are a bit different : 
* `libsqlite3.0.tbd`
* `libxml2.tbd`

###Configure Build Settings###
The TeadsSDK requires the -ObjC linker flag to be set. Open the "Build Settings" tab, in the "Linking" section, locate the "Other Linker Flags" setting and add the "**-ObjC**" flag:

[[obj-c.png]]

##iOS 9 specific parameters##

Even if Teads SDK if fully compliant with iOS 9 network restrictions (SSL ready), our partners are not all ready yet. This is why we highly recommend to allow non-ssl connexions until all ad servers and tracking vendors are ssl compliant too.

Add **in your project `.plist` file** the following parameters, in source code view : 

```
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```

Property List view : 

[[plist.png]]

##Using the Teads iOS SDK in your app##

After all setup steps are completed, the TeadsSDK is ready to be used within an iOS application.
Since the TeadsSDK is a Framework, the header import should look like this:

  ```objective-c 
#import <TeadsSDK/TeadsSDK.h>
  ```

Go to your any view controller and add these to lines to check everything has been set up correctly : 

  ```objective-c 
// Set the debug level to verbose 
[TeadsLog setLevelType:TeadsDebugLevelVerbose];

// Set the debug level to verbose 
TeadsLogInfo(@"Framework has been set up correctly");
  ```     
Launch your app and check the output logs. If you see ```Teads_Info: Framework has been set up correctly```, you should now be ready to implement one of our [[Ad Format Types|Ad-Format-Types]].

Next step : [[Ad Format Types|Ad-Format-Types]]