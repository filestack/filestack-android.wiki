Follow these steps to get the project running locally; It should take less than
an hour. After completing these steps you should be able to run the demo app.
You don't need prior Android experience if you want to get the demo running,
but not make any contributions. In that case, you may want to look at Google's
[intro docs][android-first-app], particularly the section on [running an
app][android-run-app].

- Download and install [Android Studio][android-studio].

- Clone this repo locally.
```
git clone https://github.com/filestack/filestack-android.git
```

- Create a [Filestack][filestack] account if you don't have one.

- Fill out the credentials for the demo app in an XML file located at
`demo/src/main/res/values/keys.xml`. If your "Filestack App" doesn't have
security enabled, you can leave the policy and signature empty. You can use the
default `return_url` value for development.
```xml
<resources>
    <string name="api_key">API_KEY</string>
    <string name="policy">SECURITY_POLICY</string>
    <string name="signature">SECURITY_SIGNATURE</string>
    <string name="return_url">https://demo.android.filestack.com/</string>
</resources>
```

- Select and run the "demo" configuration on a connected physical or emulated
device.

[android-first-app]: https://developer.android.com/training/basics/firstapp/index.html
[android-run-app]: https://developer.android.com/training/basics/firstapp/running-app.html
[android-studio]: https://developer.android.com/studio/index.html
[dev-portal]: https://dev.filestack.com
[filestack]: https://filestack.com
