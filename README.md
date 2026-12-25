WEIGHT SLIP - ONLINE ACTIVATION

One-time setup (administrator only)
1. Make https://github.com/MrWorldWide3355/WeightSlip a public repository with a main branch.
   Only signed activation files should be uploaded to its licenses folder.
2. Build and run LicenseIssuer\LicenseIssuer.csproj on the administrator's computer.
3. Enter a private-key password of at least 12 characters, then click Create key.
   Save the encrypted private key outside the WeightSlip project and customer installation.
   Keep a safe backup of both the private key file and password; never upload or share either.
   Never name the private key ActivationPublicKey.pem.
4. Click Export public key. Save it as ActivationPublicKey.pem alongside WeightSlip.csproj.
   Do not overwrite the private key. The build rejects files containing private-key material.
   Rebuild WeightSlip.csproj and distribute the rebuilt application. The customer application
   cannot start before the public key is configured and embedded.
5. Keep using the same private key for future customers and renewals. A different private key
   requires a new application build and invalidates existing activation keys in that new build.

Activate a customer computer
1. Run the rebuilt app. Copy its Device ID and send it to the administrator.
2. In the admin tool, select the encrypted private key and enter its password.
3. Paste the Device ID, choose the expiry date, and click Generate activation key.
4. Click Save for GitHub. Upload the resulting DEVICEID.txt file into the repository's
   licenses folder on the main branch. Do not upload the private key or its password.
5. On the customer computer, connect to the internet and click Activate Online. GitHub may
   take a few minutes to serve a newly uploaded file. The signed key is verified and saved.
6. The app checks GitHub at every startup and every five minutes while open. If the device's
   activation file is removed, invalid, or expired on GitHub, the app closes at the next check.
   The internet must remain available for revocation checks; without internet, a running app
   retries the check and cannot confirm whether a key was removed. For renewal, replace that
   device's file on GitHub with a newly generated key; the running app accepts it at the next check.

Important
- The public repository exposes device identifiers, signed keys, and expiry dates.
- The key is tied to the Windows installation; reinstalling Windows may require a new key.
- Existing saved keys stay valid until expiry, even if deleted from GitHub. Revocation is not immediate.
- Expiry uses the local system date; changing the clock can affect enforcement.
- Offline use cannot prevent a determined user from modifying the executable.
- Never distribute the admin private key, its password, or the admin tool to customers.
