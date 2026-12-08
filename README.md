# Raspi5 RTL-SDR Multi Receiver – QO-100 DATV with 1–4 RTL-SDR sticks on a Raspberry Pi 5

> **Hinweis:** Getestet wurde der Empfang rein mit Webseiten (ohne Client am PC, also nur der Dienst am Raspberry Pi 5) und mit einem Client, der die 4 Signale in einem Fenster unter Ubuntu darstellt (der MultiPlayer wurde bisher nur unter Ubuntu getestet).
>
> Getestet wurde mit **4 Sticks**; dabei ist der Raspberry Pi 5 je nach Datenrate (Symbolrate der empfangenen Signale) schon gut ausgelastet. Im Zweifel weniger Sticks je Pi und lieber mehrere Pis (per MQTT) benutzen. Es ist eingebaut, dass man RTL-Sticks an beliebig vielen Raspis im Netz anschließen kann; das Programm nutzt sie dann als zusätzliche Receiver. Jeder Pi decodiert dabei selbst; ein Auslagern des Decodierens an andere Raspis ist (noch) nicht eingebaut.
>
> **Note:** Reception was tested purely with web pages (no client on a PC, only the service on the Raspberry Pi 5) and with a client that shows the 4 signals in one window on Ubuntu (the MultiPlayer has only been tested on Ubuntu so far).
>
> Tested with **4 sticks**; the Raspberry Pi 5 is already well loaded then, depending on the data rate (symbol rate of the received signals). When in doubt, use fewer sticks per Pi and several Pis (via MQTT) instead. RTL sticks can be connected to any number of Raspberry Pis on the network; the program then uses them as additional receivers. Each Pi decodes by itself; offloading the decoding to other Pis is not built in (yet).

**Receive several QO-100 narrowband DATV signals (DVB-S2) at once with 1–4 cheap RTL-SDR sticks (up to 10 with an active USB-3 hub)** on a headless Raspberry Pi 5 and serve them to your home network.
Each stick gets its own UDP multicast video stream; the service finds the signals itself (BATC spectrum), assigns them to free sticks, decodes call sign, MER and level, and watches the beacon.
Watch the streams in VLC, in the **MultiPlayer** (one player per stick) or in the **leandvb-GUI**.

*Deutsch:* Ein Raspberry Pi 5 empfängt mit 1–4 RTL-SDR-Sticks gleichzeitig mehrere QO-100-DATV-Signale und stellt sie im Heimnetz bereit. Ausführliche Anleitung: [`RTL-SDR-datvRX-Dienst/ANLEITUNG.html`](RTL-SDR-datvRX-Dienst/ANLEITUNG.html).

## Overview / Überblick

![Raspi5 RTL-SDR Multi Receiver: QO-100, Pi 5 with 4 sticks, web page](bilder/multiplayer_hinweis.png)

![Handy-Webseite: Tippen + VLC am Handy](bilder/handy_hinweis.png)

![MultiPlayer auf dem PC (nur unter Ubuntu getestet)](bilder/tesla_hinweis.png)

![One Raspberry Pi 5 with 1–4 sticks](bilder/pi_sticks.svg)

## Features

- Auto scan, auto distribution of new signals to free sticks, beacon offset per stick
- Web interface (`http://<Pi>:8554/`) with CPU load (system, service), temperature and min/max of the last 10 min, warning above 80 °C; JSON API (`/api/v1/sticks`), optional MQTT (`<prefix>/cpu`)
- UDP multicast stream per stick (`230.0.0.30:1234`, `…31`, …)
- **Several Pis**: each Pi announces its UDP base address via MQTT (`qo100/udp/<host>`) and takes the next free one (30, 40, 50 …); the client finds all of them
- Clients: `multiplayer.py` (Tk, several Pis), leandvb-GUI (sticks as tuners), VLC playlist `/qo100.m3u`
- Without MQTT everything works with config files / manual entry

![Two Pis, MQTT, client](bilder/mehrere_pis.svg)

## Quick start

```bash
# on the PC: install (or update) the service on a Pi (SSH key login, sudo on the Pi)
cd RTL-SDR-datvRX-Dienst
./install_dienst_pi.sh pi@<PI-IP> --lo <LNB LO in MHz> --ppm <correction> --mqtt <broker>   # with MQTT (several Pis)
# the same WITHOUT MQTT (single Pi, nothing else needed): add "--mqtt aus" instead of "--mqtt <broker>"
./install_dienst_pi.sh pi@<PI-IP> --lo <LNB LO in MHz> --ppm <correction> --mqtt aus          # no MQTT: no offloading to other Pis possible
./install_dienst_pi.sh pi@<PI-IP> --enable --start
./install_dienst_pi.sh pi@<PI-IP> --status      # also: --stop, --restart, --entfernen

# on the PC: MultiPlayer (needs python3-tk, vlc/mpv/ffplay)
./multiplayer.py --server <PI-IP>:8554 [--also <PI2-IP>] [--mqtt <broker>]
```

**Without MQTT** (`--mqtt aus`, or an empty `mqtt =` in `dienst.conf`) the service runs on its own on one Pi: web pages, JSON API and streams work as usual, but **no offloading to other Raspberry Pis is possible** and the function is switched off. / **Ohne MQTT** (`--mqtt aus` oder leeres `mqtt =` in der `dienst.conf`) läuft der Dienst allein auf einem Pi: Webseite, API und Streams funktionieren, aber es ist **keine Auslagerung an andere Raspis möglich**, die Funktion ist abgeschaltet. Ohne `--mqtt` bleibt der Broker der Vorlage eingetragen.

**MQTT broker (only needed for several Pis):** the broker can run on one of the Raspberry Pis, e.g. the first one. / Der MQTT-Broker (Mosquitto) wird nur bei mehreren Pis gebraucht und kann auf einem der Raspis laufen, z. B. dem ersten:

```bash
# on the Pi that should host the broker
sudo apt-get update
sudo apt-get install -y mosquitto mosquitto-clients
# Mosquitto 2.x only listens on localhost by default - allow the home network (no password, trusted LAN only):
printf 'listener 1883\nallow_anonymous true\n' | sudo tee /etc/mosquitto/conf.d/lan.conf
sudo systemctl enable --now mosquitto
sudo systemctl restart mosquitto
# test from another computer:
mosquitto_sub -h <BROKER-IP> -t 'qo100/#' -v
```

Then give every Pi / client the same broker: `--mqtt <BROKER-IP>` (installer, optional `:1883`). / Danach bei allen Pis und Clients denselben Broker angeben: `--mqtt <BROKER-IP>`.

Raspberry Pi 5 (64-bit) is required for real-time decoding (measured factor 0.29 on the beacon; a Pi 4 is too slow).

## Layout

| Path | Content |
|---|---|
| `RTL-SDR-datvRX-Dienst/` | the service (`datvrx_dienst.py`), installer, `dienst.conf.beispiel`, documentation |
| `zapper.py`, `datv_core.py`, `qo100_wacht.py`, … | engine, shared decoding core, beacon/signal watcher |
| `multiplayer.py`, `dienst_client.py` | clients |
| `bilder/` | figures (generated by `gen_installation.py`) |

`datvrx` / `dvbstool` (**DATVision by Daniel HB9IIU**, GPLv3, <https://github.com/HB9IIU/DATVision>) are not my work. Builds for the Raspberry Pi are included in `RTL-SDR-datvRX-Dienst/arm*/` for convenience - source, documentation and current versions are on HB9IIU's page; see `RTL-SDR-datvRX-Dienst/DATVRX-HINWEIS.md` and `arm/BAUEN.html`.

## Changes / Änderungen

**0.5.3**
- *Fix:* wide signals (beacon, 1.5 MS/s on the 2.88 MS/s window; 1 MS/s on 2.4 MS/s) are now centred in the window (`datvrx_rx.sh`: reserve 60 → 250 kHz). Before, the upper edge of the beacon touched the window edge: lock, but only bad frames (MER 4.3 dB).
- *Tip:* `verstaerkung_db = 0` (tuner auto gain) in `dienst.conf` decodes the beacon with R820T sticks (NooElec Nano 2) where fixed gain 40 gave too little level (QPSK 4/5, MER 8.0 dB, 2382 good / 0 bad frames).
- *Fix (optional decoder build):* `RTL-SDR-datvRX-Dienst/arm64/datvrx.fix` + `datvrx_fix_traegerwahl.patch` fix a wrong carrier pick (wrong symbol rate, no lock; DL1LQ case) - see `DATVRX-HINWEIS.md`. The installer still installs the unchanged `datvrx.generic`.
- *Deutsch:* Breite Signale (Bake 1,5 MS/s im 2,88-MS/s-Fenster, 1 MS/s bei 2,4 MS/s) liegen jetzt in der Fenstermitte (Reserve 60 → 250 kHz in `datvrx_rx.sh`); vorher Lock, aber nur fehlerhafte Frames. Tipp: `verstaerkung_db = 0` = Tuner-Automatik für die Bake mit R820T-Sticks. Optional: `datvrx.fix` behebt eine falsche Trägerwahl (falsche Symbolrate, kein Lock).

**0.5.2** – 2026-11-20 – see Git history.

## License

MIT – see [`LICENSE`](LICENSE). `datvrx` (DATVision, HB9IIU) is GPLv3 - see `RTL-SDR-datvRX-Dienst/DATVRX-LICENSE-GPLv3.txt`.

73 de DG7NDV
