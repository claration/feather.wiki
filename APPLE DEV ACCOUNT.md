To acquire your p12 and mobile provision files from your apple developer account, you will need to follow the steps below.

1. First, open up keychain access on your macOS device, and from the menu bar select Keychain Access, Certificate Assistant, and lastly Request a Certificate from a Certificate Authority
    
    Input a personal email address into the user email address section, enter a common name, and enter the email associated with your apple developer account under the CA address section. Select saved to disk, and then proceed.
2. Head over to the apple developer portal, go to the certificates section, select apple distribution, continue, and then upload your certificate request (we generated this in the previous step), and now download your .cer file.
3. Import this file into keychain access (drag and drop works fine)- you will now be able to select the certificate and export as a p12 file. 

Congratulations, you're halfway done. Now to get the .mobileprovision.

1. Go back to the apple developer profile and under identifiers, create a new app id. Make this app id explicit rather than wildcard, land enter your preferred reverse-domain name string (com.blank.yourshere as an example), enable the push notification capability, and now you've got your app id.
2. If you haven't already, add your iOS device under the devices section with your UDID, this can be obtained via iTunes.
3. Under profiles, register one under ad hoc distribution, select your app id that you have created previously, and select your iOS device of which you have added under the devices tab. Click continue and there you have your .mobileprovision
