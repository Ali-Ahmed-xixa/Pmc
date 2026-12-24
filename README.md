# PMC Companion Android app

This companion app uses the Android phone's own WhatsApp and SIM. It does not use Twilio or a third-party messaging API.

## Current capabilities
- Enter a customer's phone number and reminder text.
- Open WhatsApp with the chat and a prefilled message. The operator must tap **Send** in WhatsApp.
- Send an SMS through the phone's SIM after granting Android's SMS permission.
- Convert Pakistan local numbers beginning with `0` to the `+92` country code.

## Build an APK online (GitHub Actions)
1. Sign in to GitHub and create a **new private repository**: https://github.com/new
2. Extract this ZIP on your computer, open the `android-companion` folder, and upload all its contents (including the hidden `.github` folder) to the repository's `main` branch. GitHub's web uploader may not show hidden folders; if so, use GitHub Desktop or upload the project from a computer with Git.
3. In the repository, open **Actions**. If prompted, enable workflows.
4. Select **Build PMC Companion APK** and click **Run workflow**. (A push to `main` also starts a build.)
5. Wait for the workflow to finish successfully. Open that workflow run and download the **PMC-Companion-debug-apk** artifact.
6. Extract the downloaded artifact ZIP. It contains `app-debug.apk`. Transfer it to your Android phone and install it. Android may ask you to allow installation from that source.

The workflow builds a debug APK for private testing; it is not a Play Store release-signed APK.

## Important limitations
- This is a manual sender app, not yet a background-connected queue client for PMC. It does not automatically fetch website reminders.
- WhatsApp cannot be silently sent by this app; the user must tap Send in WhatsApp.
- SMS may incur normal carrier charges and depends on SIM balance, signal, and operator support.
- The app requests the Android `SEND_SMS` permission. Keep the repository private and distribute the APK only to trusted devices.
