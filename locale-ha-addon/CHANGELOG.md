# Changelog

## 0.19.0

- relay: pass Device State reads through the hub (LOC-350) (#214)

## 0.18.5

- Chem lab: a new pool volume corrects the pool instead of stopping its estimates (LOC-373) (#213)

## 0.18.4

- Chem lab: a pool is the body of water, not the flowsense that watches it (LOC-372) (#212)

## 0.18.3

- Chem lab: an upgrade to other estimators runs once, without waiting for a reading (LOC-221) (#211)

## 0.18.2

- The lab records the water temperature it was dropping (LOC-221) (#209)
- Chem lab: judge the pool by its own delivery scale and the day's sun (LOC-221) (#210)

## 0.18.1

- ci: move actions off Node 20 (#207)
- The hub's own subnet can read the chemistry lab under Supervisor (LOC-362) (#208)

## 0.18.0

- Deleting a device in Home Assistant removes it from the hub (LOC-64) (#205)
- The hub forgets the devices the owner removed on the phone (LOC-64) (#206)

## 0.17.2

- The owner's phone can unlock the setup page (LOC-63) (#204)

## 0.17.1

- A standalone setup page signs in with a one-time code, over HTTPS (LOC-63) (#203)

## 0.17.0

- Under Supervisor the setup page answers ingress only (LOC-63) (#202)

## 0.16.6

- The lab records every reading of a logged test, not only what a device takes (LOC-328) (#201)

## 0.16.5

- The lab does not run again over inputs its newest run already saw (LOC-329) (#200)

## 0.16.4

- The device's slot goes to the better reading, whichever arrived first (LOC-321) (#199)

## 0.16.3

- A person's reading seconds off the log's time is the same measurement (LOC-326) (#198)

## 0.16.2

- A logged test that will not go in no longer stalls the lab (LOC-326) (#197)

## 0.16.1

- A correction on the log reaches a reading from before its entry (LOC-326) (#196)

## 0.16.0

- Every logged water test reaches the lab, whatever the device took (LOC-326) (#195)

## 0.15.7

- A key's fingerprint comes from go-common (LOC-322) (#193)
- sibling pins: go-common with one P-256 key parse (LOC-322) (#194)

## 0.15.6

- journal: a company's entries survive a renewal; the owner retracts a visit's entry (LOC-295) (#192)

## 0.15.5

- journal: Home Assistant's entries name who in Home Assistant did it (LOC-294) (#191)

## 0.15.4

- journal: a recovered test names its writer by role, not by an opaque reference (LOC-294) (#190)

## 0.15.3

- journal: each body's latest readings and last-done actions, and Home Assistant's water tests (LOC-294) (#189)

## 0.15.2

- journal: water tests on the hub — forwarding to the flowsense, WaterGuru on the log, the device's history (LOC-293) (#188)

## 0.15.1

- journal: the hub's copy of the Home's log, its sync, and the chem lab on it (LOC-292) (#187)

## 0.15.0

- bodies: the hub reads the body list from the Home update it verifies (LOC-289) (#186)

## 0.14.1

- sibling pins: go-common 0c7e573, the mux race fixes (LOC-275) (#185)

## 0.14.0

- firmware command carries the build's digest; the image-push paths go (LOC-231) (#184)

## 0.13.19

- chemlab: full drive runs on the recorded flow switch (LOC-125) (#183)

## 0.13.18

- chemlab: record the site's UV and draw each interval's dose (LOC-212) (#182)

## 0.13.17

- chemlab: restate single-cell delivery to the stack's scale (LOC-197) (#181)

## 0.13.16

- chemistry, chemlab: record WaterGuru's TA, CH and salt (LOC-219) (#179)
- labui, setupui: a Readings page, and "Open chemistry lab" on the setup page (LOC-220) (#180)

## 0.13.15

- chemistry, chemlab: a reading a model does not want is still a reading (LOC-216) (#178)

## 0.13.14

- chemlab: the run input hash covers the ledger (LOC-208) (#174)
- chemlab: the ledger vocabulary comes from locale-contracts (LOC-207) (#175)
- chemlab: hold the ledger's actor CHECK to the generated vocabulary (LOC-207) (#176)
- devices, bootlog: an unknown previous uptime stays unknown; name the new abnormal resets (LOC-211) (#177)

## 0.13.13

- api: DELETE /chemlab/ledger/{id} takes back a wrong ledger entry (LOC-201) (#173)

## 0.13.12

- chemlab: delivered chlorine is metered from the charge counter, not assumed from the duty setting (LOC-201) (#169)
- chemlab: a recorded chlorine dose, and 48 h of its burn-off, are not decay (LOC-201) (#170)
- chemlab: E2 weighs a duty by how long it ran, and says which way its base is biased (LOC-201) (#171)
- api: POST /chemlab/ledger takes the owner's pool ledger entries; a ledger change is estimated at once (LOC-201) (#172)

## 0.13.11

- chemlab: estimate on a new free-chlorine reading, not on a fresh cell sample (LOC-198) (#166)
- chemlab: rank basins by the evidence they explain away, not by how many intervals (LOC-197) (#167)
- chemlab: E1 may pair a WaterGuru reading with a Taylor one (LOC-200) (#168)

## 0.13.10

- telemetry: retention runs at startup, so a device that goes quiet stops keeping everything (#164)
- telemetry: say what the logs cost, and name a device that stopped sending (#165)

## 0.13.9

- config: the switch comments outlived their fields — move them, and fix what went stale on the way (#163)

## 0.13.8

- chemlab: one source for device_type, and a not-a-pool line worth reading (#162)

## 0.13.7

- chemlab: a restart is not new evidence (#161)

## 0.13.6

- chemlab: a pool is what the log says it is, not what a config read implies (#160)

## 0.13.5

- chemlab: no estimate without a volume the board confirmed, and a pool is a (#159)

## 0.13.4

- chemlab: retry the device volume read on a pass that will not estimate (#158)

## 0.13.3

- chemlab: say which volume an estimate used, and when the device cannot be read (#157)

## 0.13.2

- hubconfig: merge the document, never overwrite it (LOC-162) (#155)
- chemlab: the pool's volume comes from the device that owns it (LOC-161) (#156)

## 0.13.1

- setupui: a mount registered beside "GET /" panics the add-on on boot (#154)

## 0.13.0

- docs: chemistry lab handoff — a replayable advisory loop beside the device loop (#126)
- docs: chemistry lab Phase 0 — the three series arrive live, nothing keeps them (#127)
- chemlab: the replayable log — schema, store, and one installation per database (#128)
- chemlab: ingest the exported platform history, collapsing the heartbeat (#129)
- chemlab: the action ledger, the volume history, and the cell's salt estimate (#130)
- chemlab: E0's estimator, ported and checked against the device's own output (#131)
- chemlab: E0's control law and rate limiter, and the guards the pool never tripped (#132)
- chemlab: uncertainty is proportional, with a floor (#135)
- chemlab: E1, which fits the baseline instead of the last pair (#134)
- docs: acceptance criteria someone can fail (#133)
- chemlab: the residual classifier, which has to work over windows (#136)
- chemlab: E2, the base duty the pool demonstrated rather than the one physics predicts (#137)
- chemlab: the pool is 10,000 gallons and always was (#138)
- the inline subject cert is a member phone's too (comment only) (#139)
- chemlab: wire the estimators together, and find out the physics was never broken (#140)
- chemlab: a ledger date is a bracket, and an instrument change reaches only so far (#141)
- chemlab: E1 was overconfident where its spans disagreed, not where its readings did (#142)
- docs: restate criteria 1 and 4 to test what the incidents actually taught (#143)
- chemlab: the residual series was nil at every point (#144)
- chemlab: a replay diff has to say what the difference can be blamed on (#145)
- chemlab: draw a run, and refuse to draw it as one confident number (#146)
- chemlab: one notification hook built, one refused with the number (#147)
- chemlab: run the lab in the add-on, off the telemetry it already holds (#148)
- chemlab: hold the readings the registry cannot price, instead of losing them (#149)
- chemistry: the fetch loop outlived the test that started it (#150)
- chemlab: what the device's own law concludes from the lab's numbers, and a page to read it (#151)
- chemlab: publish the advisory the way weather publishes an observation (#152)
- cloudtunnel: the home-scoped drain is not weather's alone (LOC-155, 3 of 3) (#153)

## 0.12.2

- relay advert: re-stand without a gap — the new responder before the old one is shut (#125)

## 0.12.1

- home update: the same revision republishes the copies; the records name the holders (LOC-109) (#124)

## 0.12.0

- pins: corpus v22 lockstep — the household maintenance tier (LOC-106) (#121)
- pins: corpus v23 lockstep — the Home update section (LOC-107) (#122)
- home update: the hub stores it, serves each member its copy, and adopts devices from it (LOC-109) (#123)

## 0.11.3

- pins: locale-contracts @ 4982321, locale-go-common @ 50b468c — corpus v21 (LOC-23) (#117)
- onboarding: pin the installation, tell a rotation from a move, and make a move explicit on /pair (LOC-96) (#118)
- docs: a bridged hub runs host-networked or is reinstalled — no re-pair, no move (LOC-101) (#119)
- firmware: the registry download names the device it is for (LOC-104) (#120)

## 0.11.2

- hub: record a device's refusal of the events subscription — log, back off, report in /hub/status (LOC-98) (#115)
- hub: the LAN /events stream emits a keepalive on an idle bus (LOC-99) (#116)

## 0.11.1

- hub: the LAN /events stream goes through the relay decision; requested scope from the contract (LOC-94) (#114)

## 0.11.0

- devices: follow otaflash's channel-less Registry.Builds (LOC-91) (#111)
- onboarding: owner-only on the cert edge, and no re-rooting without presence (#112)
- hub: honour revocation on the LAN edge (LOC-95) (#113)

## 0.10.6

- tempest: link the two live follow-ons to their Linear issues (#105)
- ci: pin contracts + go-common in sibling-pins.env, label images with the revs (#106)
- ci: shared checkout-siblings and signed-commit actions (#107)
- docs: TO BUMP is make bump-pin (#108)
- ci: re-pin the locale-docs actions, and install host deps via apt-ensure (#109)
- firmware: offer the newest build across the Home's channels, not the device's (#110)

## 0.10.5

- firmware: name the build's channel so a dev device can install a stable release (#104)

## 0.10.4

- ci: set cache: false on setup-go in the release workflow (#101)
- devices: reboot + crash-loop detection and a UDP boot-log ring (§6a+6b) (#102)
- relay: carry the inline subject cert (SubjectProof) on both edges (#103)

## 0.10.3

_No changes recorded._

## 0.10.2

- Pairing panel: load the Locale Cloud status on page load (#100)

## 0.10.1

- HA keeps log_level only; LAN knobs ride the phone's document; page shows Locale Cloud (#98)
- Config tests: options.json is not a source for endpoints (D1) (#99)

## 0.10.0

- Update port-sharing comments: reuse_port shipped upstream in pyweatherflowudp 1.6.0
- docs: tag open work with the estate TODO convention (#93)
- docs: TODO review 2026-09-03 (#94)
- docs: mark the Tempest train complete; split out the real follow-ons (#95)
- ci: sign the add-on store commits pushed to the public repo (#96)
- Hub configuration comes from the owner's phone; fail-closed without it (#97)

## 0.9.2

- weather: retry the listener with backoff; correct the coexistence claim (#92)

## 0.9.1

- weather: Tempest local collector + home-scoped acked drain (step 3) (#91)

## 0.9.0

- chemistry: typed source_type on reading writes; WaterGuru stamps sensor (#90)

## 0.8.6

- devices: prune the previous Home's roster on a Root swap (§8 task 21) (#89)

## 0.8.5

- cloudtrust: drop the pre-rebirth root from the embedded bundle (#87)
- release: clear the previous run's public clone before cloning (#88)

## 0.8.4

- ci: run all workflows on runner-linux-1 (#86)

## 0.8.3

- Setup UI: "Poll now" fetches a WaterGuru reading on demand (#85)

## 0.8.2

- Quieter INFO log + measurement-anchored WaterGuru polling (#83)
- Claude/addon info log review 0vftmt (#84)

## 0.8.1

- defaults: Locale endpoints come from the locale-contracts environment matrix (#81)
- cloudtrust: anchor the rebirth root alongside the legacy one (#82)

## 0.8.0

- feat(config): explicit feature switches, displayed defaults, injectable default source
- ci: mint sibling tokens from the GitHub App, retiring the PAT (#79)
- feat(config): rename platform mux ingress to mux.localesystems.com

## 0.7.6

- feat(platform): tokenless firmware registry reads

## 0.7.5

- fix(chemistry): send the source attribute with the value

## 0.7.4

- refactor(chemistry): a file seam between fetching and writing

## 0.7.3

- fix(chemistry): retry device resolution alongside delivery

## 0.7.2

- perf: cross-compile the arm64 image instead of emulating the build
- feat(waterguru): auth + fetch spike — SRP, SigV4, and a scrubbed golden capture
- feat(waterguru): parse getDashboardView into a domain model
- fix(waterguru): temperature is Fahrenheit, measDoseTimes is UTC
- feat(chemistry): poll WaterGuru and write readings to the mapped device

## 0.7.1

- refactor(devices): forward the whole SetValueRequest instead of its parts (#71)

## 0.7.0

- LMUX v2 cutover: bump go-common + contracts; 64 KiB telemetry grant
- Bump go-common to 2238a74 — mux write-completion fix

## 0.6.19

- telemetry: decouple the send pointer from the ack cursor; drain all acks

## 0.6.18

- cloudtunnel: address home-scoped streams by installation_id

## 0.6.17

- cloud tunnel: idle on "not linked to an account" instead of backing off

## 0.6.16

- onboarding: drop the retired credential fields from the grant codec

## 0.6.15

- config: apply the 7-day telemetry retention default

## 0.6.14

- telemetry: segment the local log and expire it on a time limit

## 0.6.13

- retire the cloud credential plane and the HTTP telemetry forwarder
- retire the /cloud API surface and the stored credential id

## 0.6.12

- telemetry: drain the durable log over an acked cloud-tunnel stream

## 0.6.11

- telemetry: classify the platform's refusal codes as drop or defer

## 0.6.10

- telemetry: forward the device's factory certificate with each envelope

## 0.6.9

- cloud: report held credential state over GET /cloud/status

## 0.6.8

- config: default platform_mux_addr to production; publish translations
- telemetry: consume the device TELEMETRY stream at register (§8b)
- telemetry: delete the HTTPS receiver + telemetry_advertise (Ph4)

## 0.6.7

- firmware: run the shared orchestrator; accept a flash COMMAND from the cloud
- api: serve the flash COMMAND on the LAN mobile edge too

## 0.6.6

- test(cloudtrust): assert the embedded Locale root is valid, not a placeholder

## 0.6.5

- Add root certificate

## 0.6.4

- cloudtunnel: validate the platform against the Locale CA root

## 0.6.3

- devtunnel: present the role:ha carrier leaf, not the server cert

## 0.6.2

- devtunnel: resolve device addresses via mDNS discovery, not the OS resolver

## 0.6.1

- devtunnel: flip device link from acceptor to dialer

## 0.6.0

- Flip both tunnel legs from tunnelwire-over-WebSocket onto LMUX (#56)

## 0.5.16

- deps: locale-go-common b654af2 (streamChunkSize 32K for device PSRAM)

## 0.5.15

- chore(deps): repin locale-contracts + locale-go-common (corpus v13)
- home-wire-v1 + device-outbound-hub: verbatim relay edges; accept the device-dialed tunnel (#55)

## 0.5.14

- feat(relay): actionable log for a stale relay-grant refusal (#54)

## 0.5.13

- fix(cloudtunnel): route device-read GETs to dispatch, not serveEvents (#53)

## 0.5.12

- feat(relay): VOUCHED config reads over cloud + LAN edge (#52)

## 0.5.11

- feat(cloudtunnel): relay config-write + reboot over the tunnel
- chore: pin locale-go-common to merged mgmt-grammar rev

## 0.5.10

- addon: use go-common VerifyRaw / ParseP256SPKI / DecodePayload
- addon: shared relay refusal rendering + target-device header constant

## 0.5.9

- addon: whole-home multiplexed tunnel /events (home-events-multiplexing step 1)
- addon: tunnel dispatch reads device_id from AddonService body

## 0.5.8

- refactor(relay): use shared gorelay.EventsForwardDecision

## 0.5.7

- feat(cloudtunnel): stream device /events over the add-on tunnel (Phase 2)

## 0.5.6

- cloudtunnel: use shared tunnelwire frame codec

## 0.5.5

- api: connect-cloud over the mobile mTLS edge (no QR)

## 0.5.4

- cloudtunnel: quiet idle when no HA credential + dispatch log

## 0.5.3

- cloudtunnel: add-on WS tunnel to platform (platformsse Phase 1, add-on side)

## 0.5.2

- refactor(relay): collapse prepare/prepareProven onto shared ForwardDecision
- chore(deps): repin locale-go-common (ForwardDecision)

## 0.5.1

- fix(devices): cap management transport at one connection per device
- feat(relay): forward OTA as the relayed owner (PROVEN ota)

## 0.5.0

- Revise addon documentation to reflect current state
- chore(deps): repin locale-contracts + locale-go-common (role:agent)
- feat(relay): carry subject_token + forward PROVEN management ops

## 0.4.3

- go.mod: bump contracts pin to cc6b63a
- ci(release): generate store CHANGELOG.md from tags

## 0.4.2

- Add standalone local-handshake bearer release; stop logging API token

## 0.4.1

- release: generate contracts authz constants (go-common dep)

## 0.4.0

- Add SPAKE2+ pairing: PAKE engine, setup UI, responder
- Add integration auto-discovery (zeroconf + Supervisor)
- ci: generate contracts authz constants (go-common dep)

## 0.3.12

- refactor(mobileauth,api): consume go-common observable edge
- build: bump locale-go-common pin to the merged observable-edge commit

## 0.3.11

- fix(devices): canonicalize UUID in manager device lookups

## 0.3.10

- api: structured Twirp errors for relay/device failures (caller no longer blind)

## 0.3.9

- devices/relay: log the relay->device forward outcome
- addon: force HTTP/1.1 on the mobile mTLS edge (test the h2 -1206 hypothesis)

## 0.3.8

- mobileauth: full handshake observability (ClientHello, full fp, http errors)
- mobileauth: add negotiated ALPN + per-request path/source-IP trace

## 0.3.7

- mobileauth: request (not hard-require) the client cert so no-cert is observable

## 0.3.6

- mobileauth: log mTLS handshake diagnostics (why a client cert is rejected)

## 0.3.5

- mobileauth: cap the mobile->addon mTLS edge at TLS 1.2

## 0.3.4

- go.mod: bump go-common pin to the v7-cascade master (85c77f2)
- relaymdns/onboardlan: advertise an explicit LAN A record (fix unresolvable SRV)

## 0.3.3

- bump contracts pin to relay-seam Phase 0 (dfddd38)
- addon: LAN relay + fan-out (relay-seam Phase 2)
- go.mod: bump contracts to corpus v7 and go-common to the merged relay rev

## 0.3.2

- devices: retire the per-request Bearer (mandatory mTLS)

## 0.3.1

_No changes recorded._

## 0.3.0

- addon: Root-anchored mTLS on both LAN edges via locale-go-common
- ci: check out locale-go-common sibling for build + image

## 0.2.2

- devices: tolerate missed mDNS cycles before evicting a live session

## 0.2.1

- logging: route hashicorp/mdns chatter through slog at Debug/Warn
- devices: classify and log SSE termination reasons

## 0.2.0

- config: default platform_url to the Locale cloud
- config: surface recommended sntp/telemetry advertise values
- onboarding: parse haCredentialId from the grant batch (HA-bridged tier A)
- onboarding: Go ONBOARD ECIES + surface haCredentialId (cloud-enrollment plumbing)
- onboardlan: LAN-direct grant receiver (mDNS + sealed /grant)
- cloud: add-on home-token client (HA-bridged tier A, auth only)
- onboarding: emit cloudPubkey in the request blob (HA-bridged tier A)
- telemetry: cloud forwarder under home-token (HA-bridged tier piece B)

## 0.1.12

- firmware: forward per-build publish time to the integration

## 0.1.11

- ota: size install from registry file_size, not download Content-Length

## 0.1.10

- firmware: own the OTA path in the add-on (provision-token auth)

## 0.1.9

- provision: set ntp + telemetry in one /appconfig write (single reboot)

## 0.1.8

- diag: log read-back values when telemetry host needs reprovisioning

## 0.1.7

- fix: graceful shutdown hangs on stop/restart (SSE keeps server active)
- feat: expose sntp_advertise + telemetry_advertise as add-on options

## 0.1.6

- fix: canonicalize device UUIDs (lowercase) + conformance-pin grant parsing

## 0.1.5

- fix: actually apply log_level (slog level + Supervisor options.json)

## 0.1.4

- observability: log onboarding request/grant + reconcile summary
- observability: log every mDNS entry + drop reason (discovery diagnosis)
- fix: query mDNS per-interface so HAOS host_network add-ons find devices

## 0.1.3

- ci: stop publishing images on master; release.yml owns GHCR
- ci: image build-check only when image mechanics change

## 0.1.2

- fix: pairing token is always the persisted one, never SUPERVISOR_TOKEN

## 0.1.1

- fix: run as root so Supervisor's bind-mounted /data is writable

## 0.1.0

- Scaffold locale-ha-addon — Go skeleton + dual distribution
- internal/sntp: SNTP server reflecting the host clock
- internal/mdns: LAN device discovery (hashicorp/mdns)
- internal/identity: HA Issuer keypair + request-token mint
- internal/devices: device client (pinned TLS + Twirp) + contracts build wiring
- internal/devices: grant store + onboarding blob codec
- internal/devices: SSE entity-event stream client
- internal/devices: orchestration Manager (discovery -> live sessions + events)
- api: haaddon AddonService + AddonEvent SSE; wire the manager into main
- api: HTTP onboarding endpoints (request/grant -> adopt)
- #2: sntp device-provisioning — point adopted devices at the add-on
- relay 3a-3c: offline telemetry hub (TLS server + receive + local store)
- relay: serve the Root-signed telemetry-hub leaf from onboarding
- relay: auto-provision the device telemetry host at adoption
- conformance tests: pin the JWS mint + envelope-sig verify against the locale-crypto corpus
- api: device GetVersion passthrough + OTA firmware proxy
- release: publish add-on store artifacts on v* tags
