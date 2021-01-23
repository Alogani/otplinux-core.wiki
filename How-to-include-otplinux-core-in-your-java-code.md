Welcome to the otplinux-core wiki!

# Download

A jar file is provided in this repository.
See your IDE documentation for importation.

# How one-time passwords (OTPs) work ?

In OTP-based authentication methods, the user's OTP app and the authentication server rely on shared secrets. Values for one-time passwords are generated using the Hashed Message Authentication Code (HMAC) algorithm and a moving factor, such as time-based information (TOTP) or an event counter (HOTP). (https://searchsecurity.techtarget.com/definition/one-time-password-OTP)

This means that to generate a OTP password, you need :
* A secret key
* A moving factor

In TOTP, the moving factor is the current time, but because it changes too frequently, we also a time delimiter : an interval. This means that during the interval, the password doesn't change.

For HOTP, the moving factor is a counter, which is incremented at each use.


## Generate your first OTP

`Token token = new Token("mysecretKey");`

`System.out.println(token.getOTP());`

This automatically generate a TOTP password based on the system time with an interval of 30s (and with a length of 6 digits and based on SHA1 algorithm).

_You can also be more specific :_

`Token token = new Token("secretKey", OTPType.TOTP, interval: 30, length: 6, HashFunction.SHA512);`

`Token token = new Token("issuer", "account", OTPType.HOTP, counter: 625, length: 10, HashFunction.SHA256);`

The last line generate an HOTP entry, with a moving factor of 625, and the password generated has a length of 10 digits. The issuer of the secret key and the account (generally a mail) are also informed, but it is optional.

## Synchronize your tokens with internet clock

It's generally not necessary, but here is how to do it :
(Warning, be reasonnable to not overload ntpserver who offers this service freely)

`TimeProvider timeProvider = new TimeProvider();`

Example 1 : `timeProvider.updateTime(new String[]{"ntpserver_url"}, multithreading : false);`
The preceding code tries to synchronize timeProvider with a NTP server clock, if the server doesn't respond in 2000ms, it retries (up to 5 times after a 1000ms pause)

However this will block your program because it will wait the synchronization entirely finish

Example 2 : `timeProvider.updateTime(new String[]{"ntpserver1_url", "ntpserver2_url"}, multithreading: true, numberOfTries: 5, timeOut(ms): 2000, retryDelay(ms): 200);`

**And then :**

`Token.timeProvider = timeProvider;`

## Play with QRCodes

Generally secretKeys and other informations about OTP are shared via QRCodes

### Create a token from a QRCode

`Token token = QRCode.getTokenfromQRCodeFile("path_on_tour_computer");`

### Create a QRCode image from a token

`BufferedImage bufferedImage = QRCode.generateQRCode(token, width: 300, height: 300);`


You can then easily save it to a file :
`ImageIO.write(bufferedImage, "extension", "outputfile_path");`


Or show it on a javafx app :

`ImageView qrView = new ImageView();`

`qrView.setImage(SwingFXUtils.toFXImage(bufferedImage, null));`

`StackPane root = new StackPane()`

`root.getChildren().add(qrView);`

`myStage = new Stage();`

`myStage.setScene(new Scene(root, 300, 350));`

`myStage.show();`