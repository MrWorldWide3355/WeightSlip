WEIGHT SLIP - GITHUB ACCOUNT ACTIVATION

One-time setup (administrator only)
1. Keep https://github.com/MrWorldWide3355/WeightSlip public with a main branch.
   Only signed account activation files should be uploaded to the licenses folder.
2. Build and run LicenseIssuer\LicenseIssuer.csproj.
3. Create and retain an encrypted private key outside the project and customer installations.
   Never upload or share the private key or password.
4. Export the public key as ActivationPublicKey.pem beside WeightSlip.csproj and rebuild the app.
5. Keep using the same private key for future accounts and renewals.

Activate a GitHub account
1. Run the app and sign in with GitHub using the device login displayed by the app.
2. In the admin tool, enter the customer's GitHub username and click Resolve Account ID.
3. Select the expiry date and click Generate activation key.
4. Upload the generated ACCOUNTID.txt file into the repository's licenses folder on main.
5. The account can activate the app on multiple computers. The signed key is tied to the
   GitHub numeric account ID, not to a Windows installation.
6. GitHub account login is required for activation. The app checks the public license every
   startup and every five minutes while open.

Important
- Public license files expose GitHub account IDs, signed keys, and expiry dates.
- Deleting or replacing an account's file is used for revocation or renewal.
- Revocation is not immediate for an already running app.
- Offline use cannot prevent a determined user from modifying the executable.
- Never distribute the admin private key, password, or admin tool to customers.
