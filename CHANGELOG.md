> This changelog covers this fork (silentnoodle3/smartbed-mqtt) starting at v1.1.22-reverie.1, when it diverged
> from upstream. For the original project's history before the fork, see
> [richardhopton/smartbed-mqtt](https://github.com/richardhopton/smartbed-mqtt/blob/main/CHANGELOG.md).

## v1.1.22-reverie.29

**Changes**

- (Common) Mask the Bluetooth proxy `encryptionKey` in the add-on Configuration tab. It was declared as a plain validated string, so Home Assistant showed the proxy's API encryption key in clear text; it's now a password field like the proxy `password` next to it. Saved keys carry over unchanged. Home Assistant has no way to combine a password field with the old base64 format check, so a mistyped key is no longer rejected on save - it shows up in the log as a failed proxy connection instead
- (Docs) README: how to connect to an encrypted ESPHome proxy (new ESPHome installs encrypt the API by default), where to find the key, and what `Bad format: Encryption expected` in the log means

## v1.1.22-reverie.28

**Bug Fixes**

- (Common) Fix the add-on crash-looping on `Connection refused: Not authorized` whenever the Supervisor doesn't have the MQTT broker's login available at the instant it starts, even with the Mosquitto add-on running fine. With the MQTT settings left on `<auto_detect>`, the startup script checked the Supervisor's MQTT service exactly once and, if it wasn't there, silently fell back to an anonymous connection, which the broker refuses, so the add-on exited and was restarted into the same thing. It now retries the lookup for up to a minute before falling back, and logs what the Supervisor actually answered on each failed attempt (result and message only - never the returned data, which contains the password), so a persistent failure says why instead of just "No Home Assistant MQTT service found"

## v1.1.22-reverie.27

**Bug Fixes**

- (Common) Fix the add-on connecting to, and endlessly reconnecting to, other people's Bluetooth devices it was never configured for - in one case a Govee light strip it dropped and reconnected to every ~10 seconds for 12+ hours straight (2,400+ cycles), and a ResMed CPAP it held a connection to the whole time. On startup, discovery builds a device object for every named device the proxy hears advertising, not just the configured bed, and each of those registered the proxy event listeners that drive automatic reconnection. The `.25` change to retry promptly once the proxy link is re-established then made every one of them try to connect the first time that happened, and the existing unsolicited-disconnect handling kept them reconnecting from then on. Besides spamming the log, each one held one of the ESP32 proxy's very few connection slots. Devices now only start reacting to proxy events once something has actually asked to connect to them, so only the configured bed ever auto-reconnects

## v1.1.22-reverie.26

**Bug Fixes**

- (Common) Fix the bed never reconnecting after being powered off for a while (~10 minutes) - a short power blip healed on its own, but a longer one stayed disconnected until the Bluetooth proxy itself was power-cycled. ESPHome's proxy silently ignores a connect request for an address whose connection slot isn't idle (still searching for / connecting to the device from an earlier request) - no response at all, just a client-side timeout. Retrying against an absent device could leave that slot wedged mid-attempt, after which every retry was ignored the same way, forever. The add-on now sends a DISCONNECT for the address after every failed connect attempt, which is what makes the proxy tear that slot down, so each retry starts clean
- (Common) Fix a failed connect being treated as a successful one. `esphome-native-api` resolves a connect request with whatever connection response the proxy sends - including one reporting the attempt failed (`connected: false`, e.g. the device isn't powered). That was taken as success, marking the device connected while nothing worked until the next health check noticed. It's now treated as a failed attempt and retried

## v1.1.22-reverie.25

**Bug Fixes**

- (Common) Fix the bed never reconnecting after the Bluetooth proxy is unplugged or rebooted - entities stayed unavailable, with every reconnect attempt timing out on `BluetoothDeviceConnectionResponse`, until the add-on was restarted. `esphome-native-api` transparently re-establishes the proxy's API link once it's reachable again, but that's a brand new session on the proxy, and the Bluetooth advertisement subscription - which is what registers this add-on as the proxy's Bluetooth subscriber (see the `.14` unsubscribe regression) - was only ever sent once, at startup. Without it the proxy silently ignores BLE connect requests. The add-on now re-subscribes whenever a proxy link is re-authorized
- (Common) Once the proxy link comes back, the bed now reconnects within ~5s instead of waiting out whatever backoff built up while the proxy was down (up to 5 minutes)

## v1.1.22-reverie.24

**Bug Fixes**

- (Reverie RevCB) Fix live position display going blank on a Home Assistant Core restart (not an add-on restart, and not a BLE problem - confirmed by writes continuing to work throughout). MQTT retain support was added back in `.6`, but only ever wired up for the memory-slot position sensors, never for the *live* Head/Foot Position sensors, the Head/Foot Target number entities, or the position covers themselves - all of which only ever change via a BLE notify, so without retain there's nothing to repopulate them until the bed happens to move again after HA comes back. Turned retain on for all four. `PositionalCover` and `NumberSlider` gained the same opt-in `retain` support `Sensor`/`StatefulEntity` already had; default stays off for every other caller
- (Common) The three new `.23` BLE diagnostic sensors had the identical gap from day one - only changing on a connection-state event, which may legitimately not happen for a long time, so an HA restart in between wiped them to `unknown`. Now retained too

## v1.1.22-reverie.23

**New Features**

- (Reverie RevCB) Notification watchdog. The periodic health check proves the *connection* is alive, but nothing proved *notifications* were - and they fail independently and completely silently, with writes still working while every live-feedback entity quietly freezes (exactly the `.21`/`.22` failure mode). Anything that moves the bed should produce position notifications within a moment, so after each movement command the add-on now checks that one arrived, and re-enables notifications if not. Rate-limited to at most once a minute, since a command that moves nothing (a preset the bed is already in) legitimately produces no notifications; re-subscribing is idempotent, so a false positive costs nothing
- (Common) BLE connection diagnostics as Home Assistant entities: **BLE Disconnects** (count since the add-on started), **BLE Connected Since**, and **BLE Last Disconnect** (both `timestamp` sensors). Filed under the diagnostic category so they stay out of the way. Makes "how often does this actually drop?" answerable from a dashboard rather than by grepping add-on logs before they rotate. Added automatically for any persistently-connected device, so every BLE bed type gets them
- (Common) `EntityConfig` now supports an optional `deviceClass`, passed through to MQTT discovery as `device_class` - used by the timestamp sensors above, available to any entity

## v1.1.22-reverie.22

**Bug Fixes**

- (Common) Re-enable notifications after a reconnect. Notification state is per-connection, not per-device: the proxy's notify registration belongs to the GATT connection that just died, and a non-bonded peripheral resets its CCCD to `0` on disconnect. `subscribeToCharacteristic` was only ever called once, at controller construction, so after the automatic reconnect added in `.13` the link came back with notifications silently off - writes kept working perfectly (they need no per-connection state) while every live-feedback entity quietly stopped updating until the add-on was restarted. Observed in the wild as "worked at bedtime, position display dead by morning". `BLEDevice` now remembers which characteristic handles it was asked to notify on and re-registers plus re-writes their CCCD after every successful reconnect, logging each one

## v1.1.22-reverie.21

**Bug Fixes**

- (Common) Fix live position/feedback entities never updating, while commands to the bed worked fine. Registering for notifications only tells the *proxy* to route a characteristic's notifications to this client - a local registration, which is why it succeeded and logged "Subscribed" even though nothing ever arrived. What actually tells the *peripheral* to start sending them is writing its Client Characteristic Configuration descriptor (CCCD, `0x2902`), and the connect type this add-on now has to use ("v3 without cache", the plain connect having been removed from the ESPHome protocol in `.14`) doesn't necessarily leave the proxy a descriptor table to find that CCCD in. `subscribeToCharacteristic` now writes the descriptor explicitly after registering, which is protocol-correct regardless of connect/cache mode and harmless if the proxy already did it. If no CCCD can be found for a characteristic it now says so in the log instead of silently never notifying. Affects every bed type that uses notifications, not just Reverie

## v1.1.22-reverie.20

**Diagnostics**

- (Common) Stop silently swallowing BLE notification-subscription failures. Both `BLEController` and `RevCBController` registered notify subscriptions as floating promises (`void ...`), so if enabling notifications on a characteristic failed, the error was discarded with nothing logged - and everything downstream (live position sensors, a position cover's reported position, Reverie memory-slot capture) just quietly never updated, indistinguishable from the bed not reporting anything. Both now log success and failure per notify key
- (Reverie RevCB) Log the first notification received on each notify key, so "notifications were enabled" and "the bed is actually sending data on them" can be told apart - they previously failed in exactly the same silent way

## v1.1.22-reverie.19

**Bug Fixes**

- (Common) Fix every bed command stalling for ~36 seconds and then failing, with nothing happening in between. Controllers call `bleDevice.connect()` defensively before each write (for non-persistent devices the link may have dropped since the last command). That was free when the old library sent the now-removed V1 `CONNECT` request, which the proxy answered immediately for an already-connected device - but the `1.3.6` upgrade sends the V3 connect types, which aren't necessarily answered for an address that's already connected, so every single command sat through the full response timeout plus this add-on's connect retries before giving up. `BLEDevice.connect()` now returns immediately when already connected; real drops still clear that state (proxy notification, proxy connection loss, or the periodic health check), so reconnects are unaffected
- (Reverie RevCB) Log each command as it's written. Previously a successful write logged nothing and only failures logged, which made "I pressed a button and nothing happened" indistinguishable from "the press never reached the add-on" - both were completely silent

## v1.1.22-reverie.18

**Bug Fixes**

- (Common) Fix the real cause of the bed going unresponsive that `.13`'s watchdog could detect but never recover from: the pinned `@2colors/esphome-native-api` client library (`1.3.1`) had a bug in its frame parser. On an unparseable incoming message it silently returned `undefined` instead of throwing, crashing the next line (`Cannot set properties of undefined (setting 'length')`), and never cleared its read buffer afterward - not even on reconnect. So the same corrupted bytes at the head of the buffer failed identically forever, leaving the proxy connection stuck in a `HelloResponse` timeout / parse-error loop every ~30s for hours. `.13`'s reconnect logic couldn't route around it, because the thing actually broken was the ESPHome proxy connection underneath, not the BLE link to the bed. Bumped to `@2colors/esphome-native-api@^1.3.6`, which fixes this upstream (clears its buffer on connect/close/end, closes the socket instead of corrupting parser state) and adds the newer `AuthenticationRequest`/`AuthenticationResponse` handshake current ESPHome firmware expects in place of the legacy `ConnectRequest`/`ConnectResponse` this add-on was still sending. Also resolves the `bluetoothProxyFeatureFlags` `as any` cast in `ESPHome/connect.ts`, a TODO that was explicitly waiting on this library update
- (Common) A single device failing to connect no longer takes down the whole add-on. `BLEDevice.connect()` retries a transient failure up to 3 times (3s apart) before giving up, and `index.ts` catches per-device setup failures instead of letting them become an uncaught exception that killed the process - MQTT and any already-working devices now stay up

**Note on `.14`-`.17`**

Those releases carried a regression introduced by this fork and are superseded by `.18`; don't run them. Alongside the library fix, `.14` also added an `unsubscribeBluetoothAdvertisementService()` call after the one-time startup device scan, on the assumption the advertisement stream was just wasted traffic once the scan finished. It isn't: in ESPHome's `bluetooth_proxy`, that subscription is what registers the API client as the proxy's Bluetooth subscriber. Unsubscribing tells the proxy the client is done with Bluetooth entirely, so it tears down that client's BLE connections - including ones still mid-handshake. Every connect attempt from `.14` onward therefore hung until timeout (`sendMessage timeout waiting for BluetoothDeviceConnectionResponse`), with the proxy's own debug log showing it scheduling a disconnect ~75ms into each attempt with nothing client-side having asked for one, plus the repeated-disconnect busy loop from esphome/esphome#9332. `.15`-`.17` were attempts to diagnose that symptom from the wrong end (connect-v3 cache mode, proxy firmware, the bed itself); `.18` removes the unsubscribe, which was the actual cause. Dropping the local listener is enough to ignore advertisements we no longer care about - the proxy-side subscription has to stay for the life of the connection.

## v1.1.22-reverie.13

**Bug Fixes**

- (Common) Fix the BLE connection to a bed silently going stale after a few hours - the underlying GATT link to the bed can drop (ESP32 Bluetooth proxy or the bed itself) without ever firing a clean disconnect event, leaving the add-on's process and MQTT connection up while entities keep showing their last known value and the bed stops responding. Only a manual add-on restart used to fix it. `BLEDevice` now: (1) reacts to real disconnect/error events from the proxy connection and from the BLE peripheral link itself, kicking off an automatic reconnect; (2) runs a periodic health check (a cheap characteristic read every few minutes, opt-in via `startHealthMonitoring()`) that tears down and re-establishes the connection if it times out or fails, since that's the only way to catch a drop that never announces itself; and (3) backs off exponentially (5s up to a 5 minute cap) between repeated reconnect failures instead of hammering the proxy. Applies to every bed type that keeps its BLE connection open persistently, not just Reverie - wired through the same `stayConnected` concept Richmat/MotoSleep already had (and fixed it actually reaching `BLEController` for Richmat, where it was silently dropped before reaching the connection)
- (Common) Home Assistant now shows entities as `unavailable` when the BLE link to the bed is actually down, instead of only reflecting whether the add-on's MQTT client is connected. Each persistently-connected device publishes a retained per-device availability topic reflecting real BLE health (`BLE/setupConnectionAvailability`), and every entity's HA discovery config now gates on both its own topic and this one (`availability_mode: "all"`). This also gives Home Assistant something real to automate against - e.g. restarting the add-on after N minutes of genuine unavailability - instead of a blind timer

## v1.1.22-reverie.12

**Bug Fixes**

- (Docs) Fix the "Preset: Memory 1-4" recall buttons in the dashboard template not doing anything when tapped - same `tap_action: toggle` gap as the Program buttons, just missed on this set when the dashboard was first built. Dashboard-only change, no add-on code affected

## v1.1.22-reverie.11

**Bug Fixes**

- (Common) Properly fix `MQTTConnection.publish()` for primitive (non-object) payloads - a number/boolean now gets stringified like everything else, instead of reaching the mqtt client raw and throwing `ERR_INVALID_ARG_TYPE`. This was the underlying gap behind the position-sensor crash fixed back in `1.1.22-reverie.2`, worked around locally there at the time rather than fixed at the source; fixed properly here now

## v1.1.22-reverie.10

**New Features**

- (Docs) Add a ready-made Home Assistant dashboard template under `dashboards/` - position sliders, exact-value number entries, presets, and a dedicated page per memory slot for adjusting/saving/viewing what's stored there. Templated with `{{TOKEN}}` placeholders (entity IDs vary per install) with a full walkthrough for finding your own IDs and importing it

## v1.1.22-reverie.9

**New Features**

- (Reverie RevCB) Add "Head Target"/"Foot Target" number entities - a numeric text box alternative to dragging the position cover's slider, for typing an exact value directly. Stays in sync with the bed's actual position regardless of how it was actually moved (this box, the cover slider, a preset, or a memory recall), since it listens to the same live position notify events as everything else
- (Common) Add an optional `mode` option to `NumberSlider` (`'slider' | 'box' | 'auto'`, matching the MQTT `number` entity's own mode config), defaulting to `'slider'` - zero behavior change for every existing caller

## v1.1.22-reverie.8

**New Features**

- (Reverie RevCB) Head/foot motor covers now support driving directly to an absolute position (drag the slider to a value, the bed drives there and stops on its own) instead of only open/close/stop. Discovered via a live capture of the official app's position slider: the same GATT characteristic used for position feedback is also writable, and writing a target byte there makes the device close the position loop itself - no polling or client-side stop timing needed on the add-on's side. The hold-to-move up/down/stop commands remain available and are still used to interrupt an in-progress move.

## v1.1.22-reverie.7

**Bug Fixes**

- (Common) Fix every entity (not just Reverie's) showing as permanently "Unavailable" in Home Assistant after a Home Assistant restart, if it happened to coincide with the add-on's own restart. Root cause: an entity's "online" availability is published exactly once, ~500ms after it's created, and is never retained on the broker - if Home Assistant's MQTT connection wasn't fully back up and subscribed at that exact moment, the message was lost forever with nothing to resend it. There was already a mechanism for "Home Assistant came back online" (re-announcing each entity's discovery config), it just never also replayed availability. Now it does - replaying whatever the entity's last real availability was, not blindly forcing "online" regardless of legitimate offline states elsewhere in the codebase (a couple of Sleeptracker features use those for real reasons)

## v1.1.22-reverie.6

**New Features**

- (Reverie RevCB) Track what position is saved in each Program Memory slot. The bed never reports what's stored in a slot - the add-on now captures its own live head/foot position sensors at the moment you press Program, publishes it as a "Memory N Head/Foot Position" sensor pair, and persists it to the add-on's `/data` volume so it survives a restart
- (Common) Add optional MQTT retain support to `MQTTConnection.publish()`/`StatefulEntity` (opt-in, defaults to off - no behavior change for any existing entity), used by the new memory-position sensors so they survive a Home Assistant restart too

## v1.1.22-reverie.5

**New Features**

- (Reverie RevCB) Add Program Memory 1-4 buttons - saves the bed's current position into a memory slot. Confirmed via a live BLE capture: each is the matching recall code with the high bit set (e.g. Memory 1 recall `0x04` -> program `0x84`); only Memory 1 was individually captured, 2-4 are extrapolated from that pattern.

## v1.1.22-reverie.4

**New Features**

- (Tools) Add `tools/` - the standalone BLE reverse-engineering scripts used to build RevCB support (`capture.js`, a one-shot GATT dumper; `prober.js`, an interactive BLE read/write console; `parse-btsnoop.js`, a parser for Android BLE traffic captures), plus a README documenting what each does and how to use them, linked from the end of the main README

**Bug Fixes**

- (Tools) Fix the btsnoop parser misattributing traffic to the target device after it disconnected - Android reuses BLE connection-handle numbers across unrelated devices, and the parser now drops a handle from its active set on that connection's Disconnection Complete event instead of tracking "ever seen" indefinitely

## v1.1.22-reverie.3

**New Features**

- (Docs) Rewrite the README as a self-contained install guide for this fork specifically - prerequisites, step-by-step add-on installation, two methods for finding a Reverie control box's BLE broadcast name (this add-on's own built-in scanner mode, or the nRF Connect phone app), exact configuration, and what entities to expect once it's running

**Config**

- (Config) Trim the add-on's configuration UI down to `type` (now just `reverie`/`scanner`, down from a dozen brands), `bleProxies`, `reverieDevices`, `scannerDevices`, and the MQTT fields. This only hides the other brands' fields from the Configuration tab - their implementation code under `src/` is untouched and fully intact

## v1.1.22-reverie.2

**Bug Fixes**

- (Reverie RevCB) Fix the add-on crashing shortly after any command that produces motor position notifications (e.g. clicking Anti-Snore or Zero-G moved the bed, then the whole add-on died). Root cause: `MQTTConnection.publish()` only `JSON.stringify()`s a payload if it's `instanceof Object`, which a primitive number is not - so the raw position byte from the new head/foot sensors reached the underlying MQTT client unstringified and threw an uncaught exception, crashing the entire process. Fixed locally by publishing position as a string instead of a raw number.

## v1.1.22-reverie.1

**New Features**

- (Reverie RevCB) Add support for a second Reverie control box variant - the "RevCB" module (BLE service UUID `db801000-f324-29c3-38d1-85c0c2e86885`, seen on a Reverie 3EMT king adjustable base), which upstream's existing `simple` Reverie variant doesn't support. Reverse engineered from a live BLE capture (Android HCI snoop log) of the official Reverie Nightstand app, since GATT dumps and known command-byte guesses from a related control box got nowhere. Adds Zero-G/Anti-Snore/Flat/Memory 1-4 preset buttons, head/foot motor covers (open/close/stop only - no absolute positioning at the protocol level), an under-bed light switch, and raw head/foot position sensors.
- (Branding) Rebrand this fork as "Smartbed MQTT Reverie" (slug `smartbed-mqtt-reverie`) so it installs as a completely distinct Home Assistant add-on alongside the official one, with no name/slug collision risk
