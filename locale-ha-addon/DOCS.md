# Locale Add-on

The Locale add-on is the always-on **hub** between your Locale devices
(pool controllers, chlorinators — anything built on locale-core) and Home
Assistant. It discovers devices on the LAN, holds Home Assistant's signing
identity, serves devices time, receives their telemetry, optionally bridges
telemetry to the Locale cloud, and exposes everything to the thin **Locale
integration** (installed separately via HACS) over a local API.

The integration is presentation only — it talks **exclusively** to this
add-on and never contacts devices directly. Install both pieces.

The one authority in the system is your phone: the **Locale Home iOS app**
holds the installation Root key. The add-on is just another principal the
phone enrolls — like a device. All management (adopting devices, rotating
keys, removing grants) lives on the phone; the add-on serves only a minimal,
setup-only pairing page, not a management console.

---

## Installation

The add-on ships the same prebuilt image two ways:

- **Home Assistant OS / Supervised:** add this repository to the Supervisor
  add-on store, install **Locale**, and start it. Supervisor pulls the
  prebuilt image and maps `/data` for you.
- **HA Core / Container (or any Docker host):** run it alongside Home
  Assistant with `docker compose -f deploy/docker-compose.yaml up -d`.

Then install the **Locale** integration via HACS. In most setups you will
not type a host, port, or token — see [Connecting the integration](#connecting-the-integration).

**Networking matters.** The add-on uses host networking so it has L2 reach
for mDNS discovery, for serving SNTP, and for same-subnet pairing. On a
Docker bridge (common on macOS/Windows) mDNS and same-subnet detection both
fail together. The manual fallback still enrolls the hub and re-grants it under
the same Home, but a hub on a bridge can never be re-paired after its Home's
Root key is replaced, nor moved to another Home — both need the pairing
handshake, which does not cross a bridge. A host-networked install (the HAOS
add-on, or the recommended compose file) is the supported configuration; use a
bridge only for a hub you are prepared to reinstall.

---

## Signing in to a standalone hub

Under Home Assistant (HAOS / Supervised) there is nothing to do here: the
**Locale Pairing** panel is behind your Home Assistant sign-in, and it is the
only way to the setup page.

A standalone hub (plain Docker beside HA Container or Core) has no Home
Assistant in front of its page, so the page opens **locked**. Anyone on your
network can see the hub's status there, but arming pairing, showing the
integration token, and changing the WaterGuru account need you to sign in.

1. On the machine running the hub, run:

   ```
   docker exec <container> locale-ha-addon ui-login
   ```

   (With the bundled compose file, `docker compose exec locale-ha-addon
   locale-ha-addon ui-login` from its directory.)

   Or, from the **Locale app** on the Home owner's phone, on your home Wi-Fi:
   open the Hub screen and tap **Open setup page**. The app opens the page
   signed in, and shows the code to type on a computer.
2. Open the link it prints in a browser on your network, or open the page and
   type the code. A code works **once**, for **five minutes**; run the command
   again for another.
3. Your browser warns that the page's certificate isn't trusted: the hub made
   it itself, because no public authority issues certificates for a home
   network address. `ui-login` prints the certificate's SHA-256 fingerprint;
   compare it with the one your browser shows if you want to be sure you
   reached your hub. The browser remembers your choice, so the warning comes
   back only when the certificate changes (a new LAN address, or about once a
   year).

A session ends after 30 minutes without use, after 12 hours regardless, when
you click **Sign out**, or when the hub restarts. Being able to run
`docker exec` is what proves you own the hub, so this also works when you have
lost your phone or your Home's Root key changed.

The page is served over HTTPS, so the session and your WaterGuru password are
encrypted on the network. Plain `http://` to the setup port no longer works.

---

## Pairing the add-on to your phone (enrollment)

Before the add-on can adopt any devices it must be **enrolled** by your
phone's Root key. This is a one-time ceremony that establishes the add-on's
identity and installs its certificates. It substitutes for the physical
BLE-presence proof a device uses, reconstructing "presence" from three terms
that must all hold: a deliberate arm action, being on the same subnet, and a
short-passcode PAKE.

1. **Open the setup page.** Under Supervisor, open the **Locale Pairing**
   panel in the HA sidebar (served over ingress, so HA-admin auth is free —
   no host or port to type). Under Supervisor the panel is the only way to
   this page: `http://<host>:8088/` from another machine gets a refusal. (The
   chemistry lab's read-only pages are the one thing that port shows your
   network: see **Water chemistry** below.)
   Standalone, browse to the add-on host directly over HTTPS on the setup
   port (e.g. `https://locale.local:8088/`, advertised over mDNS). The page
   opens locked: see **Signing in to a standalone hub** below.
2. **Arm pairing.** Click **Arm pairing**. The add-on generates a short,
   single-use, time-boxed passcode (~5 min) and renders a **QR code** plus
   the code. The QR carries the add-on's mDNS instance id, LAN endpoint
   hints, its self-generated Issuer public-key fingerprint, and the passcode.
3. **Scan with the Locale Home app.** The iOS app scans the QR (or you type
   the code), finds the add-on on the LAN, and runs a **SPAKE2+ PAKE** over
   the passcode. The PAKE turns the un-anchored first contact into a
   mutually-authenticated channel and binds *passcode ↔ add-on pubkey ↔
   phone* — this is what proves "this is **my** add-on, not a rogue on the
   subnet." Same-subnet is also enforced server-side as defense-in-depth.
4. **The phone mints the grant.** Over that channel the Root mints one grant
   **batch** and seals it to the add-on's now-verified key. Applying it
   installs the add-on's whole identity (see
   [Identity & certificates](#identity--certificates)) and adopts the devices
   you selected.
5. **Enrolled.** The mobile↔add-on mTLS edge goes live, the integration's
   bearer is issued locally, and the page shows success. From here on the
   phone manages everything over mTLS; the pairing window disarms.

**Pairing again.** A hub belongs to one Home. Arming pairing again from the
**same** Home — to re-issue the hub's certificate after an update that needs
more scope, or to add devices — is an ordinary pairing and changes nothing
else. The page says which Home the hub is enrolled in and how many devices it
adopted.

**Moving the hub to another Home.** Pairing from a *different* Home is a
reset, not an addition, and the hub refuses it unless you asked for it: open
**Move this hub to another Home…** on the setup page, read what it drops
(every adopted device, the settings the Locale app wrote — Locale Cloud,
firmware updates, weather, device time — and its revocation list; the devices
themselves are untouched), tick the acknowledgement and arm pairing from
there. The new Home's grant then completes the move. A grant from another Home
sent through an ordinary pairing window is refused with the reason shown on
the phone and on the page. Re-pairing from the same Home after its Root key
was replaced (a recovery, or an installer handing the Home over to its owner)
is not a move and needs no acknowledgement.

**Bridged / NAT fallback.** When mDNS and same-subnet detection fail (Docker
bridge, segmented VLANs), the `/pair` page still renders the QR/code, but the
handshake cannot reach the hub; pairing then goes through the integration's
**Adopt devices** flow (request blob out, grant blob pasted back). That path
enrolls a hub for the first time and re-grants it under the same Home. It
cannot re-pair a hub whose Home replaced its Root key, and it cannot move a
hub to another Home — both need the handshake, which does not cross a bridge.
That is by decision, not a gap: host networking is the supported
configuration, and a bridged hub that needs either is reinstalled (its data
directory removed) and enrolled afresh.

---

## Identity & certificates

The add-on generates two independent, **firewalled** keypairs on first start
and persists them under its data directory. Enrollment layers Root-signed
certificates on top of the first one.

**Device-plane Issuer key (`role:ha`).** A P-256 keypair generated at first
start — the add-on's signing identity (this is the key the integration's
`auth.py` held before the two-piece split). One Issuer key covers every
device this add-on onboards. During enrollment the phone's Root mints, and
the add-on installs:

- a Root-signed **`role:ha` Issuer cert** — the add-on acting as itself
  (residual control, time-sync);
- a Root-signed **`role:relay` Issuer cert** — the add-on acting as a conduit
  that forwards an owner's phone request to a device;
- the installation **Root SPKI** and, from the Issuer cert, the
  `installation_id` + `root_epoch`. Together these form the **installation
  anchor** the add-on uses to validate a connecting phone's client cert.

From the two Issuer certs the add-on builds **mTLS carrier leaves** (one per
role) that it presents on the **addon→device** edge. Device trust keys to the
embedded, Root-signed Issuer cert — not the leaf signature — so the device
authenticates the connection against the Root it already anchors. The device
edge is **mandatory mTLS**; the old per-request bearer path is retired on
both device and add-on.

**Server TLS leaf.** The mobile mTLS edge is served
with a certificate keyed to that same `role:ha` key. It is **self-signed**
until enrollment delivers a **Root-signed X.509 leaf**, which then replaces it
live (no restart). Devices validate it against the installation Root anchor
they already hold — no per-peer pinning.

**Cloud-plane identity.** A **separate** P-256 keypair, kept distinct from the
Issuer key so cloud auth and device authz never cross. Its public half is what
you register as the Home's **HA service credential** (via the iOS Root) to
enable the cloud tier; the add-on signs platform challenges with the private
half to mint short-lived home-tokens. Nothing forwards to the cloud until this
credential is registered.

**Integration bearer token.** Distinct from all of the above — it is a local
API key for the HACS integration only (see below), not part of the crypto
identity. It grants the **operational** API surface only; grant-changing
operations (re-pair, renew key, remove grant) always require the Root via the
iOS app.

---

## Connecting the integration

Getting the integration talking to the add-on is a **separate, local**
concern from phone enrollment, and in the common cases involves no typing:

- **HAOS / Supervised:** the add-on publishes a Supervisor **discovery**
  message over the private Supervisor channel; the integration is
  offered/auto-configured with host, ingress, and bearer — nothing pasted.
- **HA Core / Container:** the integration finds host/port via **zeroconf**
  (`_locale-addon._tcp`) and obtains its bearer from the co-resident add-on
  via a local handshake gated by the arm action / local origin. The `/pair`
  page can also reveal/copy the bearer.
- **Manual fallback (bridged networks):** enter the host, port `8099`, and
  the bearer token by hand. The token is persisted at `<data>/api_token` and
  its location (never the value) is printed in the add-on log on first start.

Once connected, use the integration's **Configure → Adopt devices** menu to
run the grant exchange described above with the iOS app.

---

## Cloud tier (optional)

The add-on works fully offline — it is an always-on local hub with no cloud
dependency. Whether this Home shares anything with Locale Cloud is decided
in ONE place: the **Locale Cloud** switch in the Locale app on the owner's
phone. The app writes this hub's configuration over your home network
(`/data/home_config.json`); nothing about cloud behavior is configured here
in Home Assistant, and the platform never decides it either.

With no configuration from the phone yet — a fresh install, or an upgrade
from a version that kept these switches in HA — the add-on is **fail-closed**:
it does not dial Locale Cloud, forwards no telemetry, and contacts no
firmware registry. Open the Locale app on your home network and turn Locale
Cloud on for the Home to enable them. The add-on log says so while it waits
(`cloud tunnel idle: Locale Cloud is off for this Home`).

What the phone's configuration controls:

- **Locale Cloud** (`cloud_consent`): the add-on holds one persistent LMUX
  session to the platform's mux ingress at `platform_mux_addr`
  (authenticated by its role:ha carrier identity once the Home is enrolled
  and linked to a Locale account) and serves remote entity/management
  requests relayed down it. Turning it off closes the session within a
  second; telemetry forwarding and weather forwarding ride this tunnel and
  stop with it. The platform ingests forwarded telemetry only for accounts
  entitled to it (`telemetry.cloud_ingest`, an operator-side entitlement).
- **Firmware updates** (`ota_enabled`, set with the Locale Cloud switch
  today): the add-on reads the firmware registry at `platform_url` and can
  offer OTA. It mints its own device-scoped provision token — no platform
  credential is stored in the add-on or the integration.
- **Weather station (Tempest)** (`weather_enabled`, default on): passive
  listener for a WeatherFlow Tempest station's LAN broadcast (UDP `:50222`),
  recorded into the local telemetry log and forwarded beside device
  telemetry when Locale Cloud is on. **Port note:** Home Assistant's own
  WeatherFlow integration binds the same UDP port without port sharing, so
  the two cannot listen at once — disable that integration to collect here.
- **Device time (NTP)** (`ntp_provision_enabled`, default on): adopted
  devices are pointed at this add-on as their time source.
- **Telemetry retention** (`telemetry_retention_days`, default 7).

Local-only features keep their defaults with no configuration; only the
cloud-contacting ones wait for the owner's decision.

Re-pairing the hub under a different Home's Root drops the configuration:
the new Home's owner decides afresh.

> **Upgrading from older versions:** the `remote_access_enabled`,
> `telemetry_forward`, `ota_enabled`, `weather_enabled`,
> `ntp_provision_enabled` and `telemetry_retention_days` options are gone
> from the Configuration tab; any values still saved there are ignored. The
> Locale Cloud switch in the app replaces them. Until you turn it on, the hub
> stays local-only — that is the intended posture, not a fault.

---

## Options

`log_level` is the only option. Everything else about this hub is decided in
the Locale app on the owner's phone (see *Cloud tier*); the platform
endpoints are part of the build.

| Option | Default | Description |
|--------|---------|-------------|
| `log_level` | `info` | `debug` / `info` / `warn` / `error`. At `info` the log carries startup/shutdown, configuration changes, and rare events (pairing, adoption, firmware installs); per-request and per-device tracing (mobile mTLS handshakes/requests, relayed calls, device tunnel connect/disconnect) lives at `debug`. |

The **Locale Pairing** panel shows the Home's Locale Cloud state as the
phone set it — "on", "off", or "waiting for the Locale app" for a hub the
phone has not configured yet — next to the pairing controls.

## Water chemistry (WaterGuru)

The WaterGuru connector is configured from the add-on's **web UI** (the
Locale Pairing panel under Supervisor; `https://locale.local:8088`
standalone, once signed in), not from the options
above — it needs your WaterGuru sign-in, and a password does not belong
in the add-on configuration. Enter the account there and the hub fetches
water chemistry about once a day; remove the credentials there to turn
the connector off. The sign-in is stored only on this hub, in a file
readable by nothing else, and can't be read back out of the page.

The hub follows the pod's own daily test time. If you run a test by hand
from the WaterGuru app — after the pump was off when the scheduled one
fired, say — press **Poll now** on the same page to fetch it rather than
waiting for tomorrow. It reads what WaterGuru already has (it never starts
a test), and each poll counts toward the daily sign-in limit the hub
keeps to protect your WaterGuru account; once that is spent the button
says when the next poll can run.

If you enter a test result by hand — a drop-kit titration, say — before
the hub has fetched that day's WaterGuru reading, the device keeps your
entry, because it is newer. The WaterGuru reading is not lost: it goes
into the chemistry lab's record beside yours, and the add-on log says at
Info level that the device kept the newer value. The same is true of a
reading the hub will not send to the device at all (out of range, or too
old to act on): the lab records it, with the reason, and the log says why.

The hub also records WaterGuru's total alkalinity, calcium hardness and salt
in the lab, as WaterGuru reports them. It never sends those to the device:
they are not inputs the device controls on. (Saturation index and total
hardness are not recorded — WaterGuru computes them from the others.)

**The chemistry lab** has its own pages: what it concludes from your pool's
readings, a chart per run, and a **Readings** table of every reading it
holds — including the ones the device did not take, and any it set aside,
with the reason. Open it with **Open chemistry lab** on the Locale Pairing
panel (it opens in a new tab). It is also at the hub's own address, with no
sign-in: `http://<host>:8088/lab/` under Supervisor, and
`https://<host>:8088/lab/` standalone. `/lab/advisory.json` there is the
latest conclusion for a script to read. Under Supervisor that address answers
only devices on the hub's own network (IPv4), so anyone on that network, a
guest on the same subnet included, can read your pool's readings and logged
doses. The lab is read-only: nothing in it changes the device, and it shows no
account or password.

---

## Data directory

The add-on persists everything under its data dir (`/data` under Supervisor;
a named volume in compose). Notable files:

| File | Contents |
|------|----------|
| `api_token` | integration bearer token |
| `ha_issuer_key.pem` | device-plane `role:ha` Issuer keypair |
| `cloud_key.pem` | cloud-plane identity keypair (firewalled) |
| `ha_root_spki.der` | installation Root SPKI (from the grant) |
| `ha_issuer_cert.jws`, `relay_issuer_cert.jws` | Root-signed Issuer certs |
| `ha_server_cert.der` | Root-signed server TLS leaf |
| `adopted_devices.json` | adopted-device store (deleting an offline device in Home Assistant removes it here too) |
| `telemetry/` | local telemetry store + forward queue |
| `setup_ui_cert.pem`, `setup_ui_key.pem` | standalone only: the setup page's own HTTPS certificate |
| `setup-ui-codes/` | standalone only: unspent one-time sign-in codes (by hash) |

Wiping the data dir resets the add-on to an un-enrolled state — you would
re-pair from scratch.

---

## Support

Issues: https://github.com/Locale-Systems/locale-homeassistant/issues
