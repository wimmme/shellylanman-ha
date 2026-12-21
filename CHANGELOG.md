# Changelog of the integration

The app has its own changelog in `shellylanman/CHANGELOG.md`. Up to 0.9.12 the app and the integration had the
same version; since then the integration gets a new version only when it changes.

## 1.2.0

Works with ShellyLanMan 0.5.0 or newer (1.4.0 for the status *Certificate not trusted*); Home Assistant 2026.9 or newer.

- **Status *Certificate not trusted***: ShellyLanMan 1.4.0 speaks HTTPS to Shellys with enhanced security (firmware 2.0+); one whose certificate waits for you gets this status (it showed as unknown).
- *Add Shellys to Home Assistant* also offers such a device: it answers, and Home Assistant's Shelly integration does not check the certificate.

## 1.1.0

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

- The integration is now called **ShellyLanMan Integration** in the Marketplace, HACS and *Settings → Updates*, so it stands apart from the ShellyLanMan app. Nothing else changes: the entry, its devices and entities keep their names.
- Version 1.1.0, the same as the app and ShellyLanMan at this release; from here on the integration's version still changes only when the integration does.

## 1.0.0

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

The first stable integration: Home Assistant's quality scale Gold and Platinum (self-assessed, `QUALITY_SCALE.md`).

- **Home Assistant 2026.11's Marketplace** lists it under *Computers & network → Monitoring* and *Plugs & switches*, reached over the network; the README's button opens it in the Marketplace.
- **Diagnostics**: *Settings → Devices & services → ShellyLanMan → ⋮ → Download diagnostics* gives ShellyLanMan's version, the last poll, the devices and the checklist, without the MCP token.
- **Error messages in your language**: a failed backup or rescan, an Assist tool that fails, ShellyLanMan not reachable or asking for its MCP token.
- **Czech**: the integration now speaks ShellyLanMan's 9 languages, the *Add Shellys* dialog included; the app's options do too.
- **Icons** for every entity; the status and the checklist items change icon with their state.
- The code is fully typed and checked with strict mypy in the tests and CI, against the oldest and the newest supported Home Assistant.
- README: supported Shellys, how and how often the data is updated, use cases, example automations, known limitations and troubleshooting. `QUALITY_SCALE.md`: Bronze to Platinum met.

## 0.9.12

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

- No changes to the integration; same version as the app (ShellyLanMan 0.9.12). README: MCP is on by default.

## 0.9.11

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

- **In HACS's default list** (since 2026-10-21): search for ShellyLanMan in HACS, no custom repository needed. From Home Assistant 2026.11 you find it in the Marketplace (*Settings → Marketplace*), which replaces HACS.
- **Asks for a new MCP token** when ShellyLanMan refuses the token, or when ShellyLanMan got a UI password after the integration was set up. Before, the integration kept retrying or Assist failed, and you had to use *Reconfigure*.
- **In ShellyLanMan's 8 languages**: German, French, Spanish, Italian, Bulgarian and Chinese (simplified) next to English and Dutch, the *Add Shellys* dialog included.
- The set-up and reconfigure forms explain each field.
- One backup at a time when several *Back up configuration* buttons are pressed together.
- Home Assistant's integration quality scale: Bronze and Silver met, self-assessed in `QUALITY_SCALE.md`; what comes next in `ROADMAP.md`. Tests now cover 99 % of the code.
- README: removal instructions, more badges.

## 0.9.10

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

- No changes to the integration; same version as the app (ShellyLanMan 0.9.10).

## 0.9.9

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

- No changes to the integration; same version as the app (ShellyLanMan 0.9.9).

## 0.9.8

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

- An error from ShellyLanMan without a message is reported with its code instead of an empty text.

## 0.9.7

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

- Reads ShellyLanMan's coded errors (`{"error": {"code", "message"}}`, ShellyLanMan 0.9.7) and still the
  plain ones of earlier versions; a password-protected ShellyLanMan is recognised by the code `login_required`.

## 0.9.6

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

- No code changes; released with the app.

## 0.9.5

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

- No code changes; released with the app.

## 0.9.4

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

- No code changes; released with the app.

## 0.9.3

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

- Next to the app, the integration finds the app's local access itself, also when its
  port was changed (option `mcp_local_port`).

## 0.9.2

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

- No code changes; released with the app.

## 0.9.1

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

- No code changes; released with the app.

## 0.9.0

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords, 0.9.0 for a ShellyLanMan with a UI password); Home Assistant 2026.9 or newer.

- A ShellyLanMan protected with a password: the integration sends the MCP token with
  every call, and asks for it when it is missing.
- Next to the Home Assistant app it needs no token: it then uses the app's own local
  address.

## 0.8.0

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords); Home Assistant 2026.9 or newer.

- No code changes. With ShellyLanMan 0.8.0, BLU devices that a gateway only relays
  appear as devices with their status; *Add Shellys* leaves them out, as it does all
  BLU devices.

## 0.7.0

Works with ShellyLanMan 0.5.0 or newer (0.7.0 for passwords); Home Assistant 2026.9 or newer.

- **Add Shellys to Home Assistant** (Configure, and a repair notice while Shellys are
  missing): the Shellys ShellyLanMan knows that are not in the Shelly integration,
  with the reason for each; the ticked ones are added through the Shelly integration's
  own flows — confirming Home Assistant's own discoveries, or its manual flow for the
  ones it missed — and a protected Shelly gets the password ShellyLanMan stores when
  it may hand it out.

## 0.6.4

Works with ShellyLanMan 0.5.0 or newer; Home Assistant 2026.9 or newer.

- No changes; same version as the app.

## 0.6.3

Works with ShellyLanMan 0.5.0 or newer; Home Assistant 2026.9 or newer.

- No changes; same version as the app.

## 0.6.2

Works with ShellyLanMan 0.5.0 or newer; Home Assistant 2026.9 or newer.

- No changes; same version as the app.

## 0.6.1

Works with ShellyLanMan 0.5.0 or newer; Home Assistant 2026.9 or newer.

- No changes; same version as the app.

## 0.6.0

Works with ShellyLanMan 0.5.0 or newer; Home Assistant 2026.9 or newer.

- Name, maker and model of a device are set directly instead of the `default_*`
  fields, which Home Assistant deprecated (warning in the log; removed in 2027.9).
- Since Home Assistant 2026.8 a device belongs to one integration: ShellyLanMan's
  device for a Shelly is its own device, linked to the Shelly integration's one by MAC
  address.
- Shellys that ShellyLanMan has not identified yet (listed by address) get no device;
  such devices made by 0.5.0 are removed.
- A device that ShellyLanMan no longer lists can be deleted in Home Assistant.
- Status `searching` (ShellyLanMan 0.6.0: listed before a rescan, not found again yet).
- The counters are called *Devices online* and *Devices offline*.
- Manifest key order (hassfest).

## 0.5.0

Works with ShellyLanMan 0.5.0 or newer; Home Assistant 2026.9 or newer. First version
of the integration (`custom_components/shellylanman`).

- ShellyLanMan status, last configuration backup and a *Back up configuration* button
  for every Shelly device, matched by MAC address.
- The settings checklist as diagnostic sensors, disabled by default.
- A *ShellyLanMan* device with counters, version and a *Scan the network again* button.
- Set up from the app's discovery with one click, or by hand with ShellyLanMan's
  address.
- With the MCP token: ShellyLanMan's MCP tools as an LLM API for Assist.
