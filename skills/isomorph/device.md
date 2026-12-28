# Device apps

A device app is the app Isomorph already hosts, inside a native window: an Android app (an APK to install, an AAB for Play) or a Windows installer, which the company owns. Screens, data, access rules and releases stay the hosted app's, so a deploy changes what an installed app shows at its next open, with no new file. One rule for every kind of app.

## When

A web page is the default: a browser tab does camera, location and file pick, with no install. Build one only when the person needs an app file (an icon on the phone, device management, Play), a permission a page cannot get (`scan`, `nfc`, `notifications`), or hardware that needs native code (a vendor SDK or driver). On Windows a plain USB, serial, HID or Bluetooth device works through web device APIs, without native code.

## Settings

Ask the person for the name, icon and platforms, then add one block to `.isomorph/app.json`; the block alone makes it a device app:

```json
"device": { "name": "Attendance", "id": "com.acme.attendance", "icon": "device/icon.png", "platforms": ["android", "windows"], "permissions": { "camera": "Scan your badge" }, "frames": ["https://maps.example.com"] }
```

`name`: 1 to 30 characters, shown under the icon. `id`: reverse-domain, lower case, 2 to 5 parts, fixed at the first build (a deploy refuses a change, `DEVICE_ID_CHANGED`, or another app's id, `DEVICE_ID_TAKEN`), so confirm it with them. `icon`: a square PNG in the app, 512 px or more. `platforms`: `android`, `windows`. `permissions` (optional): any of `camera`, `microphone`, `location`, `notifications`, `nfc`, `scan`, `bluetooth`, each with the reason the device shows the person, 10 to 120 characters; list only what the app uses. `frames` (optional): the other https sites the app shows in a frame; any other frame is blocked. `isomorph check` refuses a block that breaks one, naming the field.

## Device code

A page reaches the device three ways: a web API (camera, location, files) once its permission is listed; a built-in plugin, called by dotted name (`scan.*`, `nfc.*`, `notifications.*`); the app's own native code. The window gives pages one global, `isomorphDevice`:

```js
if (typeof isomorphDevice === 'undefined') showMessage('Open the Attendance app.');
else {
  await isomorphDevice.ready;
  const badge = await isomorphDevice.call('scan.scan', {});
  if (isomorphDevice.platform === 'windows') await isomorphDevice.call('read_scale', { port: 'COM3' });
}
```

It is undefined in a browser tab: show a plain message or fall back there, never an error. For native code, with the block in place, `isomorph device add --app-root .` copies the shell into `device/`. Write commands in `device/native/src/lib.rs` and nowhere else: each is a function from JSON to JSON listed in its `COMMANDS` table, beside the example `device_info`, named in lower case letters, digits and underscores, called as `isomorphDevice.call('<name>', input)`. Only the app's own address can call them. Every other file under `device/` is the shell's; the build fills in the rest: `check` refuses a change to one, and `isomorph device add --app-root . --upgrade` brings a newer shell, keeping `device/native/` and the icon.

## Testing

You can verify `isomorph check` and the hosted page in a browser. You cannot tap through a phone: say so plainly, never call the phone app tested, and hand the person the install link the preview deploy prints. They open it, or scan the QR code on the app's console page, on an Android phone, sign in and install "<name> (Preview)". A deploy with `windows` listed also returns a Windows installer (`.exe`), on the app's Releases tab in the console and the install link on a Windows PC. It is not code-signed, so Windows warns of an unknown publisher: the person chooses "More info" then "Run anyway", or IT pushes it. You cannot run it: never call the Windows app tested. The preview app uses preview data and installs beside the production one. A deploy that says the app files failed still put the web app live: fix what its reason names and redeploy.

## Rollout

After promotion the release has the production files; company IT gives them out three ways: device management, Play (they upload the AAB; a company admin downloads the upload key from the console), or sharing the file. One Android channel per app: an app installed through Play cannot be updated by a directly installed file, nor the other way round.

## Not there yet

iPhone and Mac apps, push notifications sent from a server, and offline use (offline, the app shows a retry page).
