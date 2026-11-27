# Sports Monster Sync Remote (test tool)

A one-page Bluetooth LE remote for bench-testing the Sports Monster Sync radio's
BLE test firmware (branch `test/ble-control`, version 1.0.2-ble2 or later).
It's a rough draft of the future iPhone app's main screen, not the real app.

- iPhone: open the page in the **Bluefy** browser (Safari has no Web Bluetooth).
- Mac: open it in Chrome.
- Add `#demo` to the address to try the controls against a pretend radio.

Local test on a Mac (localhost counts as secure for Web Bluetooth):

    python3 -m http.server 8000   # run in this folder, then open http://localhost:8000

The source of truth is `ble-remote/index.html` on the firmware's test branch;
copy it here and push to update the hosted page.
