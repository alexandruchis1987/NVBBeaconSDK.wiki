###Preparing the app to receive push notifications

####1. Creating the SSL certificate

The first step is to create an App ID and the associated SSL certificate on the Apple Developer website. This certificate will allow the Parse server to send push notifications to the application identified by the App ID.

#####1.1. Generating a Certificate Request

To begin, we'll need a certificate signing request file. This will be used to authenticate the creation of the SSL certificate.

1. Launch the Keychain Access application on your Mac.

2. Select the menu item Keychain Access > Certificate Assistant > Request a Certificate From a Certificate Authority…

3. Enter your email address and name.

4. Select "Saved to disk" to download the .certSigningRequest file to your desktop.

![](https://www.evernote.com/shard/s6/sh/62a8478d-8136-4f3f-8484-5f4939ee6763/c4e75c123c1ca3a999f9e6ef74424874/deep/0/Screenshot%204/23/13%2010:09%20AM.jpg)

#####1.2. Creating an App ID

Every iOS application installed on your developer device needs an App ID. As a convention, these are represented by reversed addresses (ex. com.example.MyParsePushApp). For this push app, you can use an App ID you've already created, but make sure it does not contain a wildcard character ("*"). The following instructions cover the creation of a new App ID.

1. Navigate to the Apple Developer Member Center website, and select Certificates, Identifiers & Profiles.

2. Select Identifiers from the iOS Apps section.

3. You will see a list of your iOS App IDs. Select the + button to register a new App Id.

![](https://www.evernote.com/shard/s6/sh/6be0efeb-d7e8-4fd7-acfc-b79badde1b17/db5a741bac5cd8441c59a93e212930ff/deep/0/Screenshot%204/23/13%2010:15%20AM.jpg)

1. Enter a name for your new App ID, then make sure to select the checkbox next to Push Notifications under App Services.

![](https://www.evernote.com/shard/s6/sh/e5a60f5f-02e2-4165-b774-05a65381a54e/d2025ba4854a0c18a03872f7b22c279c/deep/0/Screenshot%204/23/13%2010:19%20AM.jpg)

1. Choose an App ID Prefix. The default selection should be correct in most cases.

2. Under App ID Suffix, select Explicit App ID. Enter your iOS app's Bundle ID. This string should match the Bundle Identifier in your iOS app's Info.plist.

https://www.evernote.com/shard/s6/sh/088a2e71-8596-431e-873c-b2f262934b86/0a24d02ca5503ee196e452cb75909de0/deep/0/Screenshot%204/23/13%2010:20%20AM.jpg

1. Select "Continue" and make sure that all the values were entered correctly. Push Notifications should be enabled, and the Identifier field should match your app's Bundle Identifier (plus App ID Prefix). Select "Submit" to finalize the registration of your new App ID.
