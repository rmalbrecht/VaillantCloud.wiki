# Reverse Engineering Android Apps

Any Android app that makes HTTPS API requests (in this case to the myVAILLANT API), can be reverse engineered
with an Android device and a laptop / PC that runs ADB. Both need to be on the same network.
Creating a hotspot from the Android device also works.

1. Run mitmproxy
   ```shell
   brew install mitm
   mitmproxy -p 8080
   ```
2. In your Android WI-FI settings set a manual proxy to the IP of the device running mitmproxy on port 8080.
   Add a bypass for `identity.vaillant-group.com`
3. Visit [mitm.it](http://mitm.it/) on your Android device, download the CA cert & install it through the settings app
4. Install ADB on your laptop and connect your Android device to USB in debug mode
5. Look for the [myVaillant APK](https://apkpure.com/myvaillant/com.vaillantgroup.enduserapp.vaillant) online and download it
6. Install & run [apk-mitm](https://github.com/shroudedcode/apk-mitm) on the APK and install it with adb:

=== "apk-mitm myVAILLANT_3.0.0_APKPure.xapk"

    ```bash
    ➜  apk-mitm myVAILLANT_3.0.0_APKPure.xapk
    ╭ apk-mitm v1.3.0
    ├ apktool v2.9.3. 
    ╰ uber-apk-signer v1.3.0
    ✔ Checking prerequisities
    ✔ Decoding APK file
    ✔ Applying patches
    ✔ Encoding patched APK file
    ✔ Signing patched APK file
    Done!  Patched file: ./myVAILLANT-3.0.0-patched.apk
    ```

This will take some minutes.

=== "apk"

    ```bash
    apk-mitm myVAILLANT.apk
    adb install myVAILLANT-patched.apk
    ```

=== "xapk"

    ```bash
    apk-mitm myVAILLANT.xapk
    unzip ./myVAILLANT-patched.xapk
    adb install-multiple com.vaillantgroup.enduserapp.vaillant.apk config.mdpi.apk config.fr.apk config.en.apk config.arm64_v8a.apk
    ```

You should see all API calls in mitmproxy's web interface on [http://127.0.0.1:8081](http://127.0.0.1:8081) now. 
   
Possible Error:
* If you can't log in with SSO because of a certificate error, make sure you added the exception to the proxy settings.
* If you can log in, but the app reports an error, the unpinning didn't work.
* You can try [MagiskTrustUserCertson](https://github.com/NVISOsecurity/MagiskTrustUserCertson) if you have a rooted Android device.

![android-proxy](https://github.com/user-attachments/assets/be1c2eae-18ab-4650-bf00-95b7c5b709d9)

<figure markdown>

 <figcaption><a target="_blank" href="https://www.digitalcitizen.life/how-add-proxy-server-wireless-connection-android/">Source: digitalcitizen.life</a></figcaption>
</figure>

[^1]: The single-sign on gets handled in your browser, which uses certificate pinning as an added security measure