# datvrx / dvbstool (HB9IIU DATVision) – Hinweis / Notice

**Deutsch:** Die Programme `datvrx` und `dvbstool` in den Ordnern `arm/` und `arm64/` (Raspberry Pi) sind **nicht von mir**. Sie sind Builds von
**DATVision von Daniel HB9IIU**, das den DVB-S/S2-Code von OnAir nutzt: <https://github.com/HB9IIU/DATVision> (Stand des Builds: Commit `d4d2d79`, 07.11.2026).
Dort liegen der Quelltext, die Dokumentation und die neuesten Versionen – bitte dort nachsehen und ihm danken. Lizenz: GNU GPL v3 (Text: `DATVRX-LICENSE-GPLv3.txt`).
Für den Raspberry Pi (ARMv7 mit NEON) habe ich einen kleinen Patch dazu gelegt: `arm/datvrx-armv7-neon.patch`; Bauanleitung: `arm/BAUEN.html`.
Die Programme werden unverändert „wie sie sind“ ohne Gewähr weitergegeben; Fragen zu `datvrx` selbst bitte an den Autor.

**English:** `datvrx` and `dvbstool` in `arm/` and `arm64/` (Raspberry Pi) are **not my work**. They are builds of **DATVision by Daniel HB9IIU**, which uses OnAir's
DVB-S/S2 code: <https://github.com/HB9IIU/DATVision> (build from commit `d4d2d79`, 2026-11-07). Source code, documentation and current versions are there.
License: GNU GPL v3 (`DATVRX-LICENSE-GPLv3.txt`). An ARMv7/NEON patch is included (`arm/datvrx-armv7-neon.patch`); build instructions: `arm/BAUEN.html`.
Provided as is, without warranty. If you can, please build `datvrx` yourself from the upstream source.

---

**Deutsch (0.5.3):** Zusätzlich liegt `arm64/datvrx.fix` (Build von `arm64/build_pi5.sh` mit dem Patch `arm64/datvrx_fix_traegerwahl.patch`, Basis weiter Commit `d4d2d79`). Der Patch (GPLv3, wie das Original) behebt einen Fehler der Trägerwahl: nach dem Ausblenden eines gefundenen Trägers wurde manchmal ein Rest als „Träger“ über das ganze Band gewählt (z. B. 1,4 Msym/s um einen echten 0,33-Msym/s-Träger), Folge: falsche Symbolrate, kein Lock (Test: 0 → 8711 Pakete, fünf andere Kanäle unverändert). Außerdem neue, optionale Optionen `--survey-sec` / `--search-segs` (sparen CPU) und `DATVRX_DEBUG=1`; ohne Optionen verhält sich das Programm wie das Original. `datvrx.generic` bleibt unverändert und ist weiterhin das, was der Installer installiert. Zum Ausprobieren: auf dem Pi `~/datvrx-dienst/datvrx` sichern und durch `datvrx.fix` ersetzen. Vorher mit dem Vergleich gegen eine zweite Empfangsquelle prüfen, dass keine Locks verloren gehen.

**English (0.5.3):** Also included: `arm64/datvrx.fix`, built with `arm64/datvrx_fix_traegerwahl.patch` (GPLv3 like the original; base still commit `d4d2d79`). It fixes the carrier selection: after blanking a found carrier, a residue spanning the whole band could be picked (e.g. 1.4 Msym/s around a real 0.33 Msym/s carrier), giving a wrong symbol rate and no lock (test: 0 → 8711 packets, five other channels unchanged). It also adds optional `--survey-sec` / `--search-segs` (save CPU) and `DATVRX_DEBUG=1`; without options it behaves like the original. `datvrx.generic` is unchanged and is still what the installer installs. To try it: back up `~/datvrx-dienst/datvrx` on the Pi and replace it with `datvrx.fix`.
