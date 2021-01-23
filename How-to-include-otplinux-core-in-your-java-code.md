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

This automatically generate a TOTP password based on the system time with an interval of 30s.
You can also be more specific :