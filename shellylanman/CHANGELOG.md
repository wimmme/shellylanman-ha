# Changelog

## 1.4.2

Runs ShellyLanMan 1.4.2.

- Newer Shelly Pro 3EM units (Pro 3EM with Matter) are recognised instead of showing as *Generic G2*.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 1.4.1

Runs ShellyLanMan 1.4.1.

- Library updates (WebSocket library and TypeScript); nothing else changes.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 1.4.0

Runs ShellyLanMan 1.4.0.

- Shellys that speak HTTPS only (firmware 2.0 and newer with enhanced security) work: ShellyLanMan notices it by
  itself. *Settings → Security → Device certificates*: trust a certificate the first time it is seen (on by default)
  or through your own CA; a changed certificate always waits for you (*Certificate…* on the Devices page).
- A Shelly locked after wrong passwords (*Too Many Requests*) shows as *not logged* and is asked less and less often,
  so it no longer stays locked for your own login.
- New devices from ShellyScanner 1.3.5 beta: Shelly Nolu Floor, Mosaic, Hexo, Trigon, Bars and the IR Controller.
- A restore also sets RPC over UDP and the web interface's data.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 1.3.0

Runs ShellyLanMan 1.3.0.

- A Shelly with a wrong password is no longer kept locked: ShellyLanMan asks it less and less often, and the status
  says whether the password was refused or none is set.
- Settings → Firmware warns when the address for phones is not ShellyLanMan's own (for example Home Assistant's port
  8123, where the wizard's QR code opened Home Assistant's start page).
- New devices: Shelly i4 Gen4, LOQED Gateway and new BLU models.
- A restore also sets Modbus as in the backup.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 1.2.0

Runs ShellyLanMan 1.2.0.

- Firmware updates keep going when Shelly's update server is slow or the Wi-Fi is weak: the update mark stays, an
  update is followed as long as the device reports progress, and *Current FW* is no longer empty.
- Links to Shelly's release notes on the Firmware page.
- A right-click on Devices or Checklist acts on that one device only.
- Devices: the spinner on archived devices while ShellyLanMan is still looking for them after a start.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 1.1.0

Runs ShellyLanMan 1.1.0.

- **Everything in the log**: every action (who asked: the sidebar, the integration, MCP, …) and what the devices
  do (off line and back, restarts, new firmware offered); firmware updates followed to the end. Also kept on disk.
- **Betas through ShellyLanMan** and a re-flash of the same version through the access-point wizard.
- Devices, Checklist and Firmware as cards on a phone; on the desktop only the table scrolls, with Status and the
  device's name first on all three.
- Czech in ShellyLanMan, and the app's options explained in all 9 languages of ShellyLanMan.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 1.0.0

Runs ShellyLanMan 1.0.0.

- The first stable release: the same as 0.10.0, which was installed and tested on a production Home Assistant.
  Nothing changes when you update from 0.10.0.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.10.0

Runs ShellyLanMan 0.10.0.

- **Firmware updates for Shellys without internet access**: in *Settings → Firmware*, let ShellyLanMan check Shelly's
  index and serve the verified firmware; *Update* has the device download it from ShellyLanMan. The devices must
  reach ShellyLanMan on its web port (3082).
- A newer firmware shows as an orange ring and ⚡ on the status, on Devices, Checklist and Firmware alike; a turning
  circle while a device is read or updated.
- Firmware page: a copy button for each available version's download link; the status follows the device live.
- Access-point wizard: a QR code to continue on your phone, clearer texts, and a last step that notices the device
  is back when the phone returns to your Wi-Fi.
- Fixed: after an update a device could stay on its old version with the ⚡ until the next check; switching on the
  access point of a device on firmware 2.x without a password failed.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.9.13

Runs ShellyLanMan 0.9.13.

- The app and the integration now have their own versions: Home Assistant shows an integration update only when
  the integration changed, no longer with every app update.
- ShellyLanMan's release check (opt-in) follows the app's versions and links to this changelog.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.9.12

Runs ShellyLanMan 0.9.12.

- Home Assistant offers *Model Context Protocol* (Assist with ShellyLanMan's tools) only while ShellyLanMan's MCP
  server is on; before, adding it failed with "unexpected error" when MCP was off.
- MCP is on by default in a new installation, read only.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.9.11

Runs ShellyLanMan 0.9.11 (no changes to ShellyLanMan itself).

- The integration is in HACS's default list: search for *ShellyLanMan* in HACS, or from Home Assistant 2026.11 in
  the Marketplace.
- The integration asks for a new MCP token when ShellyLanMan refuses it, and speaks ShellyLanMan's 8 languages.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.9.10

Runs ShellyLanMan 0.9.10.

- Firmware wizard: *Download* shows a progress bar and says when the file is saved; it also works in the app
  installed on a phone and behind an HTTPS reverse proxy.
- Firmware page: a box per row follows the ticked version, "-" where there is nothing newer, and a new column
  *Local update* with the ⚡ for the access-point wizard.
- About checks for a new release when you open it, and ↻ checks at once.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.9.9

Runs ShellyLanMan 0.9.9.

- Firmware through a device's access point: from the sidebar the download link no longer answers 404; it uses
  the app's own port (option `port`), with a tip where to set the address for phones if your phone cannot open it.
- The firmware wizard works on the phone itself: a Download button next to the QR code, a clickable device address,
  and texts that say when to scan and when to tap.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.9.8

Runs ShellyLanMan 0.9.8.

- Stability only, no new features.
- A broken data file no longer costs you your notes or deferred tasks: it is kept aside as `<name>.broken-<time>`.
- A ShellyLanMan page left open during an update shows a banner to reload it.
- *Create profile…* stops reading the device when you close the dialog.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.9.7

Runs ShellyLanMan 0.9.7.

- **Create profile…** opens at once and shows that the device is being read; a device that does not answer
  is shown in the dialog.
- Groundwork for 1.0: every data file carries a version, and the REST API's errors carry a code.
- Before release the changes were checked with an automated code review (Claude Code's *ultrareview*); what it
  found is fixed.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.9.6

Runs ShellyLanMan 0.9.6.

- New **Create profile…** on the Devices page: make a profile from the settings of a Shelly you
  already set up, with a tick per setting (the ones that differ from the factory are ticked).
- The update notice inside ShellyLanMan now follows this app's releases, and has no
  "Skip this version" (Home Assistant shows the update anyway).
- *Check for new ShellyLanMan versions* is the first setting under *Settings → General*.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.9.5

Runs ShellyLanMan 0.9.5.

- **Security:** a device's live log could be opened without the ShellyLanMan password; it is
  now behind the login. The raw RPC endpoint asks for confirmation for risky methods and
  refuses a factory reset.
- New wizard **Set up a new Shelly** with profiles (*Settings → Profiles*), and a wizard to
  update firmware through a device's own access point (Firmware page), both with QR codes.
- A device with a newer stable firmware shows ↑ after its status.
- The REST API is described in OpenAPI 3.1 (`/api/v1/openapi.json`).

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.9.4

Runs ShellyLanMan 0.9.4.

- New **Log** page in ShellyLanMan, above Settings: its own log in the browser, live, with
  a filter by level and text, pause, clear and copy. The app's log in Home Assistant is
  unchanged.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.9.3

Runs ShellyLanMan 0.9.3.

- Fixes a start failure ("ingress listener … address already in use") when another app
  on the same host used port 8099: Home Assistant now chooses a free port for the
  sidebar.
- New options in the Configuration tab: `port` (ShellyLanMan's web UI on your LAN,
  3082) and `mcp_local_port` (the local access for Home Assistant, 8097).
- A port that is taken: the log says which one and where to change it.
- ShellyLanMan's *Settings → General → Ports* shows the ports in use.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.9.2

Runs ShellyLanMan 0.9.2.

- ShellyLanMan's sidebar can be full or minimal, with the same button as Home
  Assistant's sidebar: more room for the pages inside Home Assistant.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.9.1

Runs ShellyLanMan 0.9.1.

- Forgot ShellyLanMan's password? Open it in Home Assistant's sidebar: in *Settings →
  Security* you can change or switch it off there without the current one.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.9.0

Runs ShellyLanMan 0.9.0.

- Optional password for ShellyLanMan (*Settings → Security*, off by default). In Home
  Assistant's sidebar nothing changes: Home Assistant's login applies there. The
  password protects the app's own port on your LAN.
- The ShellyLanMan integration keeps working next to the app when a password is set.
- Two security fixes found by code scanning.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.8.0

Runs ShellyLanMan 0.8.0.

- BLU devices that a gateway only relays (such as a BLU RC Button 4) get a row of
  their own, with battery, buttons and sensors; read only.
- *Identify*: a wizard in which a gateway listens while you put a BLU device in
  pairing mode, and tells its model. Nothing changes on the device or the gateway.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.7.0

Runs ShellyLanMan 0.7.0.

- With the ShellyLanMan integration 0.7.0: *Configure → Add Shellys to Home Assistant*
  adds the Shellys ShellyLanMan knows to Home Assistant's Shelly integration in one
  go. The app hands the integration the passwords of protected Shellys on its own
  host only (its loopback listener).

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.6.4

Runs ShellyLanMan 0.6.4.

- The script editor opens at once and says it is reading the script, also on a device
  with weak Wi-Fi; a second double-click does not open it twice.
- When the device cannot send the code, the editor shows the error with *Retry*
  instead of an empty editor, and *Upload* stays off, so a failed read can never wipe
  the script on the device.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.6.3

Runs ShellyLanMan 0.6.3.

- The script editor follows the app's light or dark look; Settings → Script editor →
  *Editor colours* can fix it to dark or light.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.6.2

Runs ShellyLanMan 0.6.2.

- The script editor shows the code again (it showed only line numbers).
- A "Reading the script from the device…" dialog while a slow device sends its code.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.6.1

Runs ShellyLanMan 0.6.1.

- Charts follow the selection too: devices ticked on Devices, Checklist or Firmware are
  charted when you open Charts from the menu.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.6.0

Runs ShellyLanMan 0.6.0.

- One selection for Devices, Checklist and Firmware: tick devices on one page, the
  others show them (or all, with one click). Checklist has checkboxes.
- Every button says what it does, and a grey button says why it is not available.
- *Rescan*: known devices show *searching* until they are found again, instead of
  *archived* at once.
- Firmware shows its rows at once and fills them in per device.
- The Home Assistant look is the default everywhere; on phones the navigation is a ☰
  menu.
- Device web pages open in a new tab or in this tab (Settings → Appearance), for wall
  tablets with a kiosk browser.
- The app's log says when it announced itself to Home Assistant.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.5.0

Runs ShellyLanMan 0.5.0.

- Announces itself to Home Assistant: the ShellyLanMan integration and Home
  Assistant's own MCP client (Assist) are offered as discovered.
- Option *MCP for Home Assistant without token* (on by default): ShellyLanMan's MCP
  server also on `127.0.0.1:8097` without token, for Home Assistant on this host.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).

## 0.4.0

Runs ShellyLanMan 0.4.0. First version of the app.

- ShellyLanMan inside Home Assistant OS, in the sidebar through ingress.
- On the host network, so discovery by mDNS works.
- Its data is part of Home Assistant's backups.

All changes: [ShellyLanMan changelog](https://github.com/wimmme/shellylanman/blob/main/CHANGELOG.md).
