**Instructions:**

1. On your mobile device, launch the SimplySign mobile app.  Tap "Generate Token"
2. In a Windows 7 VM, launch the SimplySign desktop app.  Right-click on the system tray icon and select Connect to SimplySign
3. In the login dialog that appears, enter the one-time passcode from the mobile app, and log in
4. Confirm that your currently-valid code signing certificate is listed; remove any expired certificates from the list.
5. Right-click on the code signing certificate to view its details.  Copy the value of the "Thumbprint" field (a SHA-1 hash).
6. Paste the thumbprint into a text editor, then remove all the spaces in it and then copy again.
7. Launch a command line window.  Change directory to the location of "signtool.exe"
8. Execute the following command to sign the installer:
```
signtool sign /sha1 "<thumbprint>" /tr http://time.certum.pl/ /td sha256 /fd sha256 /v <EXE file to sign>
```
9. Verify the signed file:
```
signtool verify /pa <Signed EXE file to verify>
```

Full instructions:

https://www.files.certum.eu/documents/manual_en/Signing_with_the_use_of_jarsigner_tool_and_signtool.pdf

Latest version of SmartSign software:
https://support.certum.eu/en/cert-offer-smart-sign/