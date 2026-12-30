# monoch-releases

Releases of the `monoch` app

## Installing it on a phone

Open the latest release on your phone and download `monoch-<version>.apk`, listed under "Assets":

**<https://github.com/tainn/monoch-releases/releases/latest>**

It needs Android 8 or newer. monoch is not on Google Play, so the phone asks for permission the first time. The names
of buttons and menus differ a little between Android versions.

### Google Pixel

1. Open the downloaded file, from the browser's notification or in the Files app under "Downloads".
2. Android asks whether the browser may install apps. Tap "Always allow" or "Only this time". On older versions, tap
   "Settings", turn on "Allow from this source" and go back.
3. Tap "Install". If Play Protect warns about an unknown app, let it scan the app, or tap "More details" and "Install
   anyway".

If the installation is blocked altogether, check "Settings → Security & privacy → Advanced Protection". While it is on,
it allows no apps from outside Google Play. It can be paused for a while.

### Samsung Galaxy

1. Turn off "Settings → Security and privacy → Auto Blocker", which blocks apps from outside Google Play and the Galaxy
   Store. On newer phones, it is on from the start.
2. Install the app as on a Pixel.
3. Turn Auto Blocker on again, if you like. If it later blocks an update, turn it off for that moment.
4. Add monoch to "Settings → Battery → Background usage limits → Never auto sleeping apps", so that casts, buzzes
   and sound casts also arrive while the app is closed. On some versions, "Battery" is inside "Device care".

### If the phone blocks unverified developers

During 2027, Android starts to block apps whose developer is not registered with Google, and monoch's is not. Once
your phone does, allow such apps. This is needed only once, but takes a day:

1. Open "Settings → About phone", on a Galaxy also "Software information", and tap "Build number" seven times. That
   turns on the developer options.
2. Open "Settings → System → Developer options", on a Galaxy "Settings → Developer options". Turn on "Allow apps from
   unverified developers" and follow the instructions.
3. After 24 hours, choose to keep it on indefinitely. After only seven days, updates would be blocked again.
4. Install the app as described above, and tap "Install anyway".

You can then turn the developer options off again, which some banking apps ask for, and updates still work. The phone
now allows apps from every unverified developer, so be careful with what else you install.

### Updating

The app says when a new version is available, and installs it with a tap. The first time, Android asks whether monoch
may install apps.

Never uninstall the app to update it: that deletes your account and all casts, and there is no backup.

### Removing it

1. In the app, open "configs" and tap "erase this device". That deletes your account and all casts from the phone, and
   the relay forgets the phone.
2. Hold the app's icon, tap "App info", then "Uninstall". Android deletes everything else the app has stored.
3. Delete the downloaded `monoch-<version>.apk` in the Files app, under "Downloads".

Nothing of yours stays behind, since the app stores nothing elsewhere and leaves itself out of the phone's backups. If
you allowed unverified developers only for monoch, turn that off again in the developer options.
