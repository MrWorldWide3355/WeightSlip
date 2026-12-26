Activate a customer computer
1. Run the rebuilt app. Copy its Hardware ID (TLSM-XXXX-XXXX-XXXX-XXXX) and send it to the administrator.
2. In the admin tool, select the encrypted private key and enter its password.
3. Paste the Hardware ID, choose the expiry date, and click Generate activation key.
4. Enter the customer name and click Save for GitHub. The app uploads
   CustomerName_HWID.lic directly to the repository's licenses folder on the main branch.
   Authentication uses GITHUB_TOKEN/GH_TOKEN, GitHub CLI (gh), or a prompted fine-grained
   PAT with Contents write permission. Do not upload or share the private key or password.
5. On the customer computer, connect to the internet and click Activate Online. GitHub may
   take a few minutes to serve a newly uploaded file. The signed key is verified and saved.
6. The app checks GitHub at every startup and every five minutes while open. It looks up the
   license filename once per app run and downloads the signed file directly for later checks.
   If the activation file is removed, invalid, or expired on GitHub, the app closes at the next check.
   The internet must remain available for revocation checks; without internet, a running app
   retries the check and cannot confirm whether a key was removed. For renewal, replace that
   device's file on GitHub with the newly generated key; the running app accepts it at the next check.

Important
- The public repository exposes device identifiers, signed keys, and expiry dates.
- Hardware ID uses the BIOS system UUID and motherboard serial number. Replacing the motherboard
  or changing these values requires a new license. Windows and WMI must report both values, and the
  UUID must not be all zeros or all Fs. Some manufacturers use generic serials or duplicate UUIDs,
  so hardware IDs are not guaranteed to be unique or tamper-proof.
- Licenses created for the earlier Windows Device ID must be reissued for the new Hardware ID.
- The app requires the GitHub activation file at startup; removal is checked while it is running.
- Expiry uses the local system date; changing the clock can affect enforcement.
- Offline use cannot prevent a determined user from modifying the executable.
- Never distribute the admin private key, its password, or the admin tool to customers.
