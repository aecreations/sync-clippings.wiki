## Requirements
1. Build the installer package, and sign the executable, supporting program files and the installer package itself, by running the shell scripts `prep-pyinstaller-app.sh` and either `build-macos-x64.sh` (for Intel Macs) or `build-macos-arm64.sh` (for Apple Silicon Macs)
2. Sign in to your Apple Account and create an app-specific password.  Make note of it for the steps below
3. Also make note of your Apple Developer team ID.  This can be obtained from the Apple Developer website by logging in and then navigating to "Membership Details"

## Instructions

Navigate to the folder where the signed installer package is located, then execute:

`xcrun notarytool submit <package filename> --apple-id <your Apple ID> --team-id <your Apple Developer team ID> --password <app-specific password> --wait`

The `--wait` argument will cause the tool to wait until results of the notarization process are returned from Apple.

It's recommended to check the results of notarization to confirm that it was successful, even if the status returned by the preceding command is "Accepted."  To do this, note the submission ID (a GUID) in the output from the above command, then run:

`xcrun notarytool log <submission ID> --apple-id <your Apple ID> --team-id <your Apple Developer team ID> --password <app-specific password>`

Finally, run the following command to embed the notarization info into the installer package:

`xcrun stapler staple <package filename>`
