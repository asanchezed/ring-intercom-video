# 📞 Ring Intercom Video Camera

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://github.com/hacs/integration)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![GitHub release](https://img.shields.io/github/v/release/asanchezed/ring-intercom-video)](https://github.com/asanchezed/ring-intercom-video/releases)

> 🏠 Home Assistant custom integration that adds a **WebRTC live-stream camera** for the **Ring Intercom Handset Video** (2024/2025 model with built-in camera).

The official Ring integration only exposes lock and ding entities for intercoms. This component adds the missing **camera entity with native WebRTC live view** — the same streaming technology Ring uses for its doorbell cameras.

> 🍴 **This is a maintained fork** of the original [`cmos486/ring-intercom-video`](https://github.com/cmos486/ring-intercom-video) by Kilian Ubeda Cano. Active development continues here at **[`asanchezed/ring-intercom-video`](https://github.com/asanchezed/ring-intercom-video)** — install from and report issues against **this** repo.

---

## 🧩 The full picture: backend + frontend

This repository is the **backend integration**. There is a companion **Lovelace card** that pairs with it to give you the full intercom experience (video, two‑way audio, open door, hang up) from any HA dashboard.

| Piece | Repo | What it does |
|---|---|---|
| 🛰️ **Integration (this repo)** | [`ring-intercom-video`](https://github.com/asanchezed/ring-intercom-video) | Creates the `camera.*` entity and bridges WebRTC signaling between HA and Ring |
| 🎛️ **Lovelace card** | [`ring-intercom-video-card`](https://github.com/cmos486/ring-intercom-video-card) | UI with two‑way audio, pick‑up / hang‑up and open‑door buttons |

You can use this integration on its own (you'll get a working camera entity), but the card is what turns it into a real intercom on your dashboards or wallpanels.

---

## ✨ Why?

The Ring Intercom Video replaces analog intercoms (e.g. Fermax, Tegui, Comelit) and includes a camera that digitizes the analog CVBS video signal. However:

- ❌ The official HA Ring integration doesn't create camera entities for intercoms
- ❌ Standard Ring snapshot/recording APIs don't work for this device (they require Ring Protect)
- ✅ The device **does** support WebRTC live view, using the exact same protocol as Ring doorbells

This component bridges that gap.

---

## 🛠️ How it works

```
Lovelace (browser)  <-->  Camera Entity  <-->  Ring Signaling  <-->  Ring Intercom
   [WebRTC peer]         [SDP/ICE bridge]      [WebSocket]          [720x576 H.264]
```

1. 🖥️ You open the camera card in your dashboard
2. 🌐 Your browser creates a WebRTC connection (SDP offer)
3. 🔀 This component forwards it to Ring's signaling server via `python-ring-doorbell`
4. 📨 Ring returns the SDP answer and ICE candidates
5. 🎥 Your browser connects directly to the Ring device — live video at ~25fps

> ⚡ **No server‑side video processing.** No `aiortc`, no `ffmpeg`, no `Pillow` for the live stream. The browser handles all the WebRTC decoding natively.

---

## 🎛️ Companion Lovelace card

For a full intercom experience, install the companion card:

👉 **[ring-intercom-video-card](https://github.com/cmos486/ring-intercom-video-card)**

What the card adds on top of this integration:

- 📹 **Live video** in any Lovelace dashboard
- 🎤 **Two‑way audio** with a push‑to‑talk button (uses your browser's microphone)
- 📞 **Pick up / Hang up** buttons (clean WebRTC session teardown — releases mic and camera)
- 🔓 **Open door** button (calls `lock.unlock` or any custom service of your choice)
- 🪟 **Pop‑up on a wallpanel** — pairs nicely with [`browser_mod`](https://github.com/thomasloven/hass-browser_mod) so a ding can automatically open the card as a popup on your tablet / wallpanel
- 🌍 **Multi‑language UI** (Spanish, English, Catalan) with auto‑detection
- 🛠️ **Visual editor** — pick entities, no YAML needed

> 💡 **Suggested setup:** integration + card + `browser_mod` automation triggered on `binary_sensor.<intercom>_ding` → instant doorphone on every wallpanel in the house.

---

## 🔌 Device compatibility

| Device | Kind | Supported |
|--------|------|-----------|
| Ring Intercom Handset Video (2024/2025) | `intercom_handset_video` | ✅ Yes |
| Ring Intercom (audio only) | `intercom_handset_audio` | ❌ No (no camera) |

Tested with Fermax 3304/99139 (5‑wire) as the predecessor analog intercom.

---

## ⚠️ Important: camera behavior

The analog intercom camera (Fermax CVBS) only outputs video when activated:

- 🛎️ **During a ding** — someone presses the call button on the street panel
- 🖐️ **Manual activation** — pressing the camera button on the indoor handset

When the camera is not active, the stream shows a **black image**. This is normal — it's how analog intercoms work.

> 💡 **Tip:** If you have a Zigbee/Z‑Wave relay connected to the camera button on your indoor unit, you can trigger the camera via HA automation before opening the stream.

---

## 📥 Installation

### 🟢 HACS (recommended)

1. Open **HACS** in Home Assistant
2. Go to **Integrations** → click the **⋮ menu** (top right) → **Custom repositories**
3. Add this URL: `https://github.com/asanchezed/ring-intercom-video`
4. Category: **Integration**
5. Click **Add**, then search for *"Ring Intercom Video Camera"* and download it
6. **Restart** Home Assistant

### 🔧 Manual

1. Copy the `custom_components/ring_intercom_camera/` folder to your HA `custom_components/` directory
2. **Restart** Home Assistant

---

## ⚙️ Configuration

Everything is done from the UI — no YAML needed:

1. Go to **Settings → Devices & Services**
2. Click **➕ Add Integration** and search for *"Ring Intercom Video Camera"*
3. Confirm the dialog — no credentials are asked, the integration reuses the official Ring integration's auth

The component will **auto‑discover** `intercom_handset_video` devices from your existing Ring integration, and a new camera entity will appear: `camera.<device_name>_camera` 🎉

> 🔄 **Upgrading from YAML?** Existing `ring_intercom_camera:` entries in `configuration.yaml` are **imported automatically** into a UI config entry on the next restart. A repair issue will remind you to remove the now-obsolete YAML line.

---

## 🗑️ Removing the integration

1. Go to **Settings → Devices & Services**, open **Ring Intercom Video Camera**, and use the **⋮ menu → Delete**. This removes the camera entity and the config entry; your official Ring integration is untouched.
2. (Optional) Remove the integration files via **HACS → Ring Intercom Video Camera → ⋮ → Remove**, then restart Home Assistant.
3. If you ever used the legacy YAML setup, also delete the `ring_intercom_camera:` line from `configuration.yaml`.

---

## 📋 Prerequisites

- ✅ The official **[Ring](https://www.home-assistant.io/integrations/ring/)** integration must be configured and working in HA
- ✅ Your Ring account must have an **Intercom Handset Video** device
- ✅ HACS installed (for HACS installation method)

---

## 🔐 Authentication

> **You don't need to configure any credentials.** This component reuses the authentication from the official Ring integration already set up in your Home Assistant.

Under the hood:

- 🔑 The official Ring integration handles all login / OAuth / 2FA via its config flow (Settings → Integrations → Ring)
- 🔗 This component declares `ring` as a dependency and accesses the already‑authenticated Ring API client from `hass.data["ring"]`
- 🚫 No tokens, passwords, or API keys are stored or managed by this component

If your Ring integration is working (you can see your intercom's lock and ding entities), this component will work too — no extra login needed.

---

## 🎨 Dashboard setup

You have two options:

- 🎛️ **Use the companion [Ring Intercom Video Card](https://github.com/cmos486/ring-intercom-video-card)** *(recommended)* — full intercom UX with video + two‑way audio + open door + hang up.
- 📷 **Use a built‑in card** — any Picture Entity or Camera card. When you click the live view button, WebRTC streaming starts automatically. (Video only — no two‑way audio.)

---

## 🧪 Technical details

This component:

1. 🐒 **Monkey‑patches `RingOther`** (the intercom class in `python-ring-doorbell`) to add WebRTC streaming methods — the same methods that `RingDoorBell` has for doorbell cameras
2. 🎥 **Creates a camera entity** with `CameraEntityFeature.STREAM` that implements the HA WebRTC signaling interface (`async_handle_async_webrtc_offer`, `async_on_webrtc_candidate`, `close_webrtc_session`)
3. 🛰️ Uses `python-ring-doorbell`'s `RingWebRtcStream` for all signaling — no custom WebSocket/HTTP code needed

---

## 🎬 Services

### `ring_intercom_camera.record`

Records a clip server-side (no browser needed) and saves it as an MP4 file — the video track plus, **by default, the intercom's incoming audio** (the street-panel microphone, transcoded Opus → AAC), so the clip captures what the visitor says. The standard `camera.record` service **does not work** with this camera — it requires an RTSP/HLS `stream_source`, and this camera is WebRTC-only. This service opens the same server-side WebRTC session used for snapshots and writes the tracks to disk with `aiortc`'s `MediaRecorder`.

| Field | Required | Default | Description |
|---|---|---|---|
| `entity_id` (target) | ✅ | — | The intercom camera entity |
| `filename` | ✅ | — | Full path of the output MP4. Must be in an allowed path (e.g. under `/media`) |
| `duration` | ❌ | `20` | Clip length in seconds (1–300) |
| `enable_audio` | ❌ | `false` | Negotiate an **outgoing** audio channel so `say` / `play_media` can talk to the intercom **while this recording runs**. Off by default — a recording that sends nothing to the device. |
| `record_audio` | ❌ | `true` | Record the **incoming** audio (street-panel mic) into the MP4. Turn off for a video-only clip. Independent of `enable_audio` — the two are opposite directions of the same audio m-line, so recording the mic never sends anything to the device (the panel speaker stays muted unless `say`/`play_media` un-mutes it), and it never interferes with talk-down. If Ring doesn't deliver an audio track, the clip is saved video-only and a warning is logged. |

> 🎚️ **A/V sync.** The analog camera warms up 1–3 s after the mic is already streaming, so the recorder drops the leading audio that has no video yet and re-stamps the rest to the first video frame — the picture and sound stay aligned. The dropped amount is measured per session, so it adapts to a variable warm-up rather than assuming a fixed lag.

```yaml
# Example: record 20 s when someone rings
- action: ring_intercom_camera.record
  data:
    entity_id: camera.portal_camera
    filename: '/media/local/cameras/portal/video-{{ now().strftime("%Y%m%d-%H%M%S") }}.mp4'
    duration: 20
```

> 💡 Like the live view, the analog camera only outputs video while activated (ding or handset camera button) — trigger the recording on `binary_sensor.<intercom>_ding` for best results. If no video arrives, the service raises an error and no file is left behind.

### `ring_intercom_camera.play_media`

Plays an audio file or URL **through the intercom's speaker** (server-side, no browser needed). Opens a server-side WebRTC session with an **outgoing** audio track (`aiortc` decodes the source and encodes it to Opus, which is what Ring expects).

| Field | Required | Default | Description |
|---|---|---|---|
| `entity_id` (target) | ✅ | — | The intercom camera entity |
| `media` | ✅ | — | Path or URL of the audio (anything `ffmpeg` can read — MP3/WAV file or HTTP URL) |
| `timeout` | ❌ | `60` | Max length of the playback session in seconds (1–300) |
| `gain` | ❌ | `6` | Volume multiplier (hard-clipped, 0–32). The outgoing audio arrives quiet at the panel, so it's boosted by default; `1` = no boost |

### `ring_intercom_camera.say`

Speaks a text message through the intercom's speaker using Home Assistant's **text-to-speech**. Resolves the message with the TTS integration, then plays it like `play_media`.

| Field | Required | Default | Description |
|---|---|---|---|
| `entity_id` (target) | ✅ | — | The intercom camera entity |
| `message` | ✅ | — | Text to speak |
| `language` | ❌ | — | TTS language code (e.g. `es`, `en`) |
| `engine` | ❌ | default engine | TTS engine (entity id or platform) |
| `options` | ❌ | — | Engine-specific options (e.g. `voice`) |
| `timeout` | ❌ | `60` | Max length of the playback session in seconds (1–300) |
| `gain` | ❌ | `6` | Volume multiplier (hard-clipped, 0–32). TTS arrives quiet at the panel, so it's boosted by default; `1` = no boost |

```yaml
# Example: greet the visitor by TTS when someone rings
- action: ring_intercom_camera.say
  data:
    entity_id: camera.portal_camera
    message: "Hola, ahora mismo le atendemos."
    language: es
```

> 🔁 **Single session reuse.** The intercom allows only **one** live view at a time, so `say` / `play_media` never open a second session. If a recording started with `enable_audio: true` (or another play/say) is already running, the audio is injected into that same session; otherwise a dedicated audio-only session is opened. To talk **during** a recording, start the recording with `enable_audio: true`.

> ⚠️ **Routing of server-originated audio to the street panel** depends on the device honouring the outgoing audio m-line — the browser two-way audio proves the hardware supports it, but the server-side path should be validated on your unit.

#### Response (`response_variable`)

Both `say` and `play_media` return a response so automations can tell whether the audio actually went out:

| Field | Type | Meaning |
|---|---|---|
| `delivered` | bool | `true` if audio frames were actually sent to the intercom |
| `reason` | string \| null | `null` on success, else `recording_without_audio`, `no_audio_channel`, or `still_playing` |
| `frames_sent` | int | Number of audio frames pulled (diagnostic) |

`reason` values:
- **`recording_without_audio`** — a recording is in progress but was started **without** `enable_audio: true`, so there is no outgoing channel to inject into. Nothing was sent.
- **`no_audio_channel`** — a session ran but the intercom never pulled any audio (it did not accept the outgoing audio m-line).
- **`still_playing`** — the clip outlived `timeout` and is still playing in the host session (audio *was* delivered).

```yaml
# Notify when the greeting could not be delivered
- action: ring_intercom_camera.say
  data:
    entity_id: camera.portal_camera
    message: "Hola, ahora mismo le atendemos."
    language: es
  response_variable: tts_result
- if: "{{ not tts_result.delivered }}"
  then:
    - action: notify.mobile_app_phone
      data:
        message: >-
          No se pudo enviar el audio al portal ({{ tts_result.reason }}).
```

---

## 🔧 Troubleshooting

**❓ No camera entity appears after restart**
- Check that the official Ring integration is working (Settings → Integrations → Ring)
- Verify your device is an `intercom_handset_video` (not `intercom_handset_audio`)
- Check HA logs for `ring_intercom_camera` entries

**❓ Live view shows black / no video**
- This is expected when the Fermax camera is not active
- The analog camera only outputs video during a ding or manual activation
- Try pressing the call button on the street panel, then open the live view

**❓ Live view button doesn't appear**
- Make sure you're using a browser that supports WebRTC (Chrome, Firefox, Safari, Edge — all current versions)
- Check that `CameraEntityFeature.STREAM` is listed in the entity attributes

**❓ Two‑way audio doesn't work / microphone is silent**
- The browser requires a **secure context** (HTTPS) to access the microphone
- Use Nabu Casa, a reverse proxy with Let's Encrypt, or a native HA HTTPS certificate
- Also make sure you're using the [companion card](https://github.com/cmos486/ring-intercom-video-card) — built‑in HA camera cards do not implement two‑way audio

**❓ Ring Protect subscription**
- **Not required.** This component uses WebRTC live view which works without any subscription
- Snapshots and recordings stored in the cloud do require Ring Protect, but this component doesn't use those APIs

**❓ Outgoing audio (`say` / `play_media`) is sent but not heard on the panel**
- The services report `delivered: true` once audio frames are sent; whether the **street-panel speaker** plays them depends on the device honouring the outgoing audio m-line.
- Enable DEBUG logging to inspect the session (v0.7.2+):
  ```yaml
  logger:
    logs:
      custom_components.ring_intercom_camera: debug
  ```
  Then look for `[audio-diag]` lines on the next call:
  - **`SDP ANSWER`** — the audio codec and direction Ring negotiated (confirms Ring is accepting outgoing audio).
  - **`out frame #N peak=…`** — `peak` well above `0` means real audio is being emitted; `peak=0` would mean silence (a local pipeline bug).

**❓ A recorded clip is missing / unplayable and no notification arrived**
- Fixed in **v0.9.2**. Symptom in the logs: `Error finalizing recording` followed by `av.error.ArgumentError: … non monotonically increasing dts to muxer in stream 0`. The MP4 was never finalized (no `moov` atom), so it can't be played and the folder-watcher never fires a "closed" event.
- Cause: an occasional non-advancing frame timestamp from Ring's WebRTC feed (jitter / RTP retransmission / repeated key-frame) turned into a duplicate DTS at the muxer. v0.9.2 forces the recorded video's PTS strictly increasing, so the muxer always closes the file cleanly. Update to v0.9.2+.

**❓ `Setup failed … Requirements for ring_intercom_camera not found: ['aiortc>=1.9.0']`**
- As of **v0.8.2**, `aiortc` is **no longer a hard requirement**, so this no longer blocks setup — the camera and **live view load normally without it**. Update the integration to v0.8.2+.
- Root cause: Home Assistant **2026.7** pins `av==17.0.1`, and no released `aiortc` supports `av>=17` yet (the latest, `aiortc 1.14.0`, requires `av<17`). HA's core `av` pin overrides any integration requirement, so `aiortc` simply cannot be installed on 2026.7 — pip finds no compatible version.
- Consequence: the **optional server-side features** — snapshot (`camera.snapshot` / `async_camera_image`), `record`, and outgoing audio (`say` / `play_media`) — are **temporarily unavailable** until `aiortc` publishes an `av>=17`-compatible release. When invoked, they log a clear "aiortc not available" message instead of crashing.
- Everything else (live WebRTC view, two-way audio in the browser via the companion card, locks/dings from the official Ring integration) is unaffected.
- Want them back sooner? You can install `aiortc` manually inside the HA container (`pip install aiortc`), but it will conflict with HA's pinned `av==17.0.1`, so this is unsupported until upstream `aiortc` catches up.

---

## 🚀 Improvements in this fork

The following features were designed and developed by **Andoni Sánchez ([@asanchezed](https://github.com/asanchezed))** on top of the original integration:

| Version | Improvement | What it adds |
|---|---|---|
| **v0.5.0** | 🧭 **UI config flow** | Migrated from YAML to a guided **Settings → Devices & Services** setup (single config entry, no credentials). Existing `ring_intercom_camera:` YAML is **auto-imported** into a config entry, with a repair issue reminding you to remove the obsolete YAML. Includes `en`/`es` translations. |
| **v0.6.0** | 🎬 **`ring_intercom_camera.record` service** | Server-side **MP4 recording** with no browser open. Works around the standard `camera.record` service, which needs an RTSP/HLS `stream_source` this WebRTC-only camera doesn't have — uses `aiortc`'s `MediaRecorder` to write the video track to disk. |
| **v0.6.1** | ⏱️ **Snapshot timeout fix** | Bounds the server-side snapshot session so `camera.snapshot` / `async_camera_image()` reliably returns within HA's 10 s `CAMERA_IMAGE_TIMEOUT`. |
| **v0.6.2** | 🔗 **Shared WebRTC session** | The intercom only allows **one live-view session** at a time. The snapshot cache is now fed from the recording's own video track via a `MediaRelay`, so snapshots work *during* a recording instead of conflicting with it. |
| **v0.6.3** | 🧱 **Whole-session time budget** | Bounds the **entire** server-side session (ticket fetch + websocket handshake + signaling + frame decode) from the very start, with a bounded `recv()` tail and `pc.close()` teardown, keeping it safely under HA's 10 s budget. |
| **v0.7.0** | 🔊 **Outgoing audio (talk through the intercom)** | New `ring_intercom_camera.say` (TTS) and `ring_intercom_camera.play_media` (audio file/URL) services play **server-side** through the street-panel speaker — no browser, no card. `record` gains an `enable_audio` field so audio can be injected **while a recording runs**, reusing the single live-view session. Services return `delivered`/`reason`/`frames_sent` so automations can react. Default stays receive-only. |
| **v0.7.1** | 🩹 **Outgoing-audio teardown & off-loop fixes** | Fixes a crash on stop where the audio injector's `asyncio.Lock` shadowed the `threading` lock `pyee`'s `EventEmitter` needs to emit `"ended"`, and moves the blocking `ssl.create_default_context()` (CA-cert disk I/O) off the event loop into the executor. |
| **v0.7.2** | 🔎 **Outgoing-audio diagnostics** | Adds DEBUG-level `[audio-diag]` logging on the outgoing-audio path — the **SDP offer** and Ring's **SDP answer** (negotiated audio codec/direction) and the **peak amplitude** of emitted frames (silence vs real audio) — to diagnose why server-sent talk-down may not play on the panel. Debug-gated only; no behaviour change at the default log level. |
| **v0.7.3** | 🔊 **Outgoing-audio gain** | `say` / `play_media` gain a `gain` field (default **6×**, hard-clipped) that amplifies the outgoing audio — HA TTS arrives quiet at the panel (peaks measured ~10% of full scale), so it was often inaudible. Tune per call (`gain: 1` disables the boost). |
| **v0.7.4** | 🗣️ **Talk-down speaker un-mute** | Server-side outgoing audio now actually **plays on the panel speaker**. The Ring device keeps the speaker in *stealth* (muted) mode by default; on `camera_connected` the session now sends `camera_options {stealth_mode: false}` to un-mute it (only when sending audio), mirroring ring-client-api's `activateCameraSpeaker` / python-ring-doorbell. Before this, audio RTP was sent and accepted (Opus `sendrecv`) but the speaker stayed muted, so nothing was heard. `activate_session` alone is liveness only, not speaker-enable. |
| **v0.8.0** | 🧰 **Quality-scale hardening** | Adopts Home Assistant Gold-tier engineering standards (tracked in `quality_scale.yaml`): `has_entity_name` + `DeviceInfo` so the camera **groups under the existing Ring device** (same `entity_id`, same "… Camera" name), downloadable **diagnostics**, translatable service errors (`ServiceValidationError`), **entity / exception / icon** translations, `PARALLEL_UPDATES`, an `available` property tied to the Ring entry, typed `runtime_data`, `py.typed`, and **CI** (hassfest + HACS validation). No `entity_id` or service-name changes. |
| **v0.8.1** | 🔗 **Repo links point to this fork** | README badge, HACS install URL and the integration links — plus the manifest's `documentation` / `issue_tracker` (HA's *Documentation* and *Report an issue* buttons) — now point to **`asanchezed/ring-intercom-video`** instead of the upstream they were forked from. Adds a fork note crediting the original. Docs/metadata only — no code changes. |
| **v0.8.2** | 🩹 **`aiortc` no longer a hard requirement (HA 2026.7 fix)** | HA **2026.7** pins `av==17.0.1`, which **no released `aiortc` supports yet** (latest `1.14.0` needs `av<17`), so `aiortc>=1.9.0` couldn't be installed and the whole integration failed to set up (`Requirements … not found: ['aiortc>=1.9.0']`). `aiortc` is now **optional**: live view — which never needed it — always loads. Snapshot/`record`/`say`/`play_media` degrade gracefully with a clear log message until upstream `aiortc` ships an `av>=17`-compatible release. |
| **v0.9.0** | 🎙️ **Record incoming audio** | `record` now writes the intercom's **incoming audio** (the street-panel microphone, transcoded Opus → AAC) into the MP4 alongside the video, so a clip captures what the visitor says. Controlled by a new `record_audio` field, **on by default**; set it `false` for a video-only clip. It is the receive-side counterpart of `enable_audio` (send/talk-down) — the two are independent directions of the same audio m-line, so recording the mic never un-mutes the panel speaker and never interferes with `say`/`play_media`. If Ring doesn't deliver an audio track, the clip is saved video-only with a warning. |
| **v0.9.1** | 🎚️ **A/V sync for recorded audio** | Fixes the picture lagging the sound in recorded clips. Ring's analog camera warms up ~1–3 s **after** the microphone is already streaming, and aiortc normalizes each track's PTS independently, so the leading audio had no matching video and everything looked delayed. The recorder now **drops the pre-warm-up audio and re-stamps it to the first video frame**, aligning the two. The offset is measured per session (adapts to a variable warm-up), not a fixed value. |
| **v0.9.2** | 🩹 **Muxer fix — recordings no longer lost to a duplicate DTS** | Fixes intermittent clips that were **left unplayable** (and produced **no notification**). Ring's WebRTC feed occasionally emits a frame whose timestamp doesn't advance (jitter, an RTP retransmission, a repeated key-frame); aiortc re-encodes frames in arrival order, so that stalled PTS became a **duplicate DTS** the MP4 muxer rejects on flush (`non monotonically increasing dts to muxer`), aborting `recorder.stop()` and leaving the file with **no `moov` atom**. The recorder now passes the video through a guard that **forces strictly increasing PTS** (nudging any stalled timestamp forward one ~11 µs tick — imperceptible, no frame dropped or reordered), so the muxer always finalizes cleanly. |
| **v0.9.3** | 🧩 **Home Assistant 2026.11 compatibility** | HA 2026.11 no longer re-exports `RTCIceCandidateInit` from `homeassistant.components.camera`, so the camera platform failed to import and **`camera.*` disappeared** after updating. It is now imported from `webrtc_models` (the library HA itself uses), which works on 2026.10 and 2026.11 alike. No behaviour change. |
| **v0.9.4** | ⚡ **~5 s faster server-side sessions** | Snapshots, recordings and `say`/`play_media` used to spend **~5 s gathering ICE candidates** before signaling could even start, so the first frame of a ding arrived ~6 s after it. aiortc queries its default STUN server from **every** local interface, and aioice waits up to 5 s for each one to answer; a Home Assistant container attached to several Docker networks (macvlan + overlays + `docker_gwbridge`) reaches the internet through only one of them. The integration now gathers **only from the interface(s) that route to the internet** (~20 ms, measured on a real install: 5.00 s → 0.02 s), keeping that host candidate and its server-reflexive one. It is scoped to the integration's own sessions (a `ContextVar`), so other aiortc users in Home Assistant keep the default behaviour, and it falls back to every interface if no route can be determined. The gathering time is logged at debug level. |
| **v0.9.5** | 🖼️ **No more broken first snapshot of a ding** | Since v0.9.4 the session connects ~1 s after a ding, while the camera is still warming up: for the first ~0.8 s the device sends video that decodes to garbage (half-grey/half-noise frames and flat grey fills), and the first decoded frame became the first snapshot taken during a recording. The snapshot cache fed by a recording now **skips the warm-up**: it starts caching after 3 good frames in a row (neither half a flat fill, no noise, barely different from the previous frame), or after 3 s whatever arrives. Measured on real recordings: the ding that showed it settles 0.93 s after the first frame; 20 earlier calls, whose video arrived already settled, still cache from the 3rd frame (+0.07 s). The recorded clip is unchanged. |

> These build on the original WebRTC live-stream camera and server-side snapshot work by **Kilian Ubeda Cano ([@cmos486](https://github.com/cmos486))**.

---

## 🙏 Attribution

This integration builds on top of:

- 📚 **[python-ring-doorbell](https://github.com/python-ring-doorbell/python-ring-doorbell)** (LGPL‑3.0) — Python library for Ring devices. This component monkey‑patches its `RingOther` class at runtime to add WebRTC stream support for intercom devices.
- 🏠 **[Home Assistant Ring Integration](https://github.com/home-assistant/core/tree/dev/homeassistant/components/ring)** (Apache 2.0) — The camera entity's WebRTC signaling interface is modeled after the official Ring camera implementation in HA Core.

---

## 📄 License

[Apache License 2.0](LICENSE)

Copyright 2026 Kilian Ubeda Cano
