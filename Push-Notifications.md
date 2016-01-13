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

