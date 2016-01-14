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

![](https://www.evernote.com/shard/s6/sh/088a2e71-8596-431e-873c-b2f262934b86/0a24d02ca5503ee196e452cb75909de0/deep/0/Screenshot%204/23/13%2010:20%20AM.jpg)

1. Select "Continue" and make sure that all the values were entered correctly. Push Notifications should be enabled, and the Identifier field should match your app's Bundle Identifier (plus App ID Prefix). Select "Submit" to finalize the registration of your new App ID.

#####1.3. Configuring your App ID for Development Push Notifications

Now that you've created an App ID (or chosen an existing Explicit App ID), it's time to configure the App ID for Push Notifications.

1. Select your newly created App ID from the list of iOS App IDs, then select "Settings".

![](https://www.evernote.com/shard/s6/sh/e1de2b43-71c3-4f96-ba72-c109afdadc2b/15ba546dba48b5c84c762d86af3935a0/deep/0/Screenshot%204/23/13%2010:28%20AM.jpg)

1. Scroll down to the Push Notifications section. Here you will be able to create both a Development SSL Certificate, as well as a Production SSL Certificate. Start by selecting "Create Certificate" under "Development SSL Certificate".

![](https://www.evernote.com/shard/s6/sh/9e2fbb56-ac52-433b-85d5-007563814584/e697d0a1883a83551ed1d434363b33a3/deep/0/Screenshot%204/23/13%2010:30%20AM.jpg)

1. The next screen will show instructions for creating a Certificate Signing Request (CSR). This is the same .certSigningRequest file you created earlier in Section 1.1. Select "Continue", then select "Choose File..." and locate the .certSigningRequest you created in Section 1.1.

2. Select "Generate". Once the certificate is ready, select "Done" and download the generated SSL certificate from the "iOS App ID Settings" screen.

![](https://www.evernote.com/shard/s6/sh/dfddfb66-87bb-47fd-beae-993c9a448b8a/e802be3f6680defc76b0a19f309b18ea/deep/0/Screenshot%204/23/13%2010:38%20AM.jpg)

1. Double click on the downloaded SSL certificate to install it in your Keychain.

2. In Keychain Access, under "My Certificates", find the certificate you just added. It should be called "Apple Development IOS Push Services: ".

![](https://www.evernote.com/shard/s6/sh/768d6cf4-c51b-46ff-82e8-ce583582c274/0211c15219f8d44bdd6478484e9f6eb5/deep/0/Screenshot%204/23/13%2010:43%20AM.jpg)

1. Right-click on it, select "Export Apple Development IOS Push Services:...", and save it as a .p12 file. You will be prompted to enter a password which will be used to protect the exported certificate. Do not enter an export password when prompted! Note that you might have to enter your OS X password to allow Keychain Access to export the certificate from your keychain.

![](https://www.evernote.com/shard/s6/sh/77be7fdf-748a-4067-b911-1c8b9ba59ecf/7bb6c6393a137fb22c5d2a5f9d1282df/deep/0/Screenshot%204/23/13%2010:45%20AM.jpg)

f the Personal Information Exchange (.p12) option is grayed out in the export sheet, make sure "My Certificates" is selected in Keychain Access. If that does not help, double check that your certificate appears under the login keychain. You can drag and drop it into login if needed. **Send the the exported .p12 file to support@invibe.me and wait for our confirmation that is enabled**

Note that you've just enabled Push Notification for your app in development mode. Prior to releasing your application on the App Store, you will need to repeat steps 1 through 7 of this section, but select "Production Push SSL Certificate" in step 2 instead, as covered in Section 7.

####2. Creating the Provisioning Profile

2.1. A Provisioning Profile authenticates your device to run the app you are developing. Whether you have created a new App ID or modified an existing one, you will need to regenerate your provisioning profile and install it. If you have trouble using an existing profile, try removing the App ID and setting it back. For this tutorial, we'll create a new one.

2.2. Navigate to the Apple Developer Member Center website, and select Certificates, Identifiers & Profiles.

2.3. Select Provisioning Profiles from the iOS Apps section.

2.4. Select the + button to create a new iOS Provisioning Profile.

2.5. Choose "iOS App Development" as your provisioning profile type then select "Continue". We will create Ad Hoc and App Store profiles later.

2.6. Choose the App ID you created in Section 1 from the drop down then select "Continue".

2.7. Make sure to select your iOS Development certificate in the next screen, then select "Continue".

2.8. You will be asked to select which devices will be included in the provisioning profile. Select "Continue" after selecting the devices you will be testing with.

2.9. Choose a name for this provisioning profile, such as "My Parse Push App Development Profile", then select "Generate".

2.10. Download the generated provisioning profile from the next screen by selecting the "Download" button.

2.11. Install the profile by double-clicking on the downloaded file.

2.12. This should open Xcode's Organizer in the Devices pane. Your new provisioning profile should appear in the Provisioning Profiles section of your Library. Make sure that the status for this profile is "Valid profile". If the profile is invalid, make sure that your developer certificate is installed in your Keychain.

2.13. Note that prior to submitting your app to the App Store, you will need to test push notifications in production. This will be covered in Section 7.


