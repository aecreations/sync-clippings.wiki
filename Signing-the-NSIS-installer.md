**Instructions:**

1. On your mobile device, launch the SimplySign mobile app.  Tap "Generate Token"
2. In a Windows 7 VM, launch the SimplySign desktop app.  Right-click on the system tray icon and select Connect to SimplySign
3. In the login dialog that appears, enter the one-time passcode from the mobile app, and log in
4. Confirm that your currently-valid code signing certificate is listed; remove any expired certificates from the list.  You may close the window, but keep SimplySign Desktop running
5. Launch a command line window.  Change directory to the location of "signtool.exe"
6. Execute the following command to sign the NSIS installer:
```
signtool sign /n "<Name of certificate owner>" / t http://time.certum.pl/ /fd sha1 /v <EXE file to sign>
```
7. Verify the signed file:
```
signtool verify /pa <Signed EXE file to verify>
```

Full instructions:

https://www.support.certum.eu/en/wp-content/uploads/2020/08/Instrukcja_podpisywania_kodu_przy_uzyciu_narzedzi_signtool_i_jarsigner_ANG.pdf