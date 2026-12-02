# Pocket Master Custom Firmware (CFW) 1.0.3 STABLE

**STABLE, tested on our own unit.**

CFW 1.0.3 includes **everything we have developed so far** for the Pocket Master. Every feature is described on the site and in the manual: https://pocketmaster-cfw.guitar-training-generator.com/

> **⚠ USE AT YOUR OWN RISK. We do NOT guarantee that this firmware works on your device.** It is tested on our own units only (firmware V1.3.3). Sonicake may have shipped hardware revisions we have never seen, and the CFW may not work on them or may brick them. Provided "as is", without warranty of any kind; we accept no liability for damage to your device, lost data (presets, IRs, Clones) or any other loss. Unofficial firmware, not affiliated with or endorsed by Sonicake.

| | |
|---|---|
| **Base** | Sonicake Pocket Master firmware **V1.3.3** |
| **File** | `PocketMaster_CFW1.0.3_base1.3.3.bin`: one file, for the first install and for every later update |
| **SHA-256** | see `SHA256.txt` |
| **About screen** | `Firmware Version : V1.3.3-CFW1.0.3` |
| **App** | Sonicake CFW: web app, Windows app or Android app |

## New in 1.0.3

Fixed and improved since 1.0.2:

- **Pocket Control: A / B on bank P1 change presets again** (and B / D on bank P4 record / clear the looper). CFW 0.9.9.1 – 1.0.2 ignored these buttons, because the Pocket Control sends them with value 0. **MIDI change (Stock map): CC 22 / 23 (bank − / +), CC 24 / 25 (preset − / +), CC 60 (looper rec) and CC 64 (looper clear) act on any value again**, as on the stock firmware and up to CFW 0.9.9 (0.9.9.1 – 1.0.2: only values ≥ 64). A momentary controller that sends 127 on press and 0 on release steps twice on these CCs: use the Generic map or a Custom map (rows set to *any value* act once per press, at ≥ 64). Custom, Generic and Chocolate maps are unchanged. Check your controller against the MIDI map page.
- **New boot animation** with "1.0.3".
- **Importing a preset (app 1.0.3):** a file that cannot be imported now tells you why (it failed silently); Sonicake Manager `.prst` files import also when the app cannot tell the pedal from its USB name (e.g. the Windows "USB Audio Device" driver), and more `.prst` variants are read.
- **Tuner (app 1.0.3):** Close always closes at once, also over a slow or lossy Bluetooth link.
- **NAM CFW support for the Pocket Master (app 1.0.3)**, works only with the separate [NAM CFW](../../namcfw/) firmware: 20 NAM model slots, model upload (`.nam` files, converted and checked in the app before they are sent), backup and restore with the NAM models, presets that carry their model. With this CFW nothing changes.
- **NAM CFW update (app 1.0.3, 2026-11-21):** supports [NAM CFW 0.9.1](../../namcfw/); the NAM block knobs are called Gain and Volume, as on the pedal; BOOST always shows its Gain and Tight controls, also on presets made for the normal CFW; TONE3000 into a NAM slot fixed (it could end without loading; a failure now says why); on a NAM pedal the Factory list is hidden, and after switching between the normal CFW and NAM CFW the app offers to clear the User presets (to NAM) or to reinstall the factory presets (back to the normal CFW); Firmware update on a NAM pedal: "Back to the normal CFW" moved to the bottom and asks for confirmation first.

## New in 1.0.2

Fixed and improved since 1.0:

- **Restore straight into memory.** With app 1.0.2, a whole-pedal restore writes each preset, with its scenes, MIDI pedals A–D and tempo sync, straight into its slot in one step: the pedal no longer switches through the presets, and knob values (also the Sync note values of delays) come back exactly as saved.
- **Restore across pedals** (app 1.0.2): a Pocket Master backup can also be restored onto a Smart Box.
- **Backup & restore in the app (1.0.2):** a progress bar shows each step and the percentage and tells you when to choose where the file goes; a backup on CFW 1.0 or newer only reads the pedal's memory, so the pedal no longer steps through its presets; in the Windows app the save / open windows now open over the app (they could open in a corner of the screen or on another monitor, so the backup seemed not to be saved).
- **New boot animation** with "1.0.2".
- **Firmware update in the app (1.0.2):** the update now stops by itself, with the pedal still in update mode, when the USB link damages the data, before anything bad is written (seen with an Amphonix 2 on Windows). On Windows the app tells you when the pedal's update-mode device has the Windows MIDI Services driver, which causes it, and links to the fix in the manual (driver "USB Audio Device").
- **Swapping pedals on USB (1.0.2):** after you unplug one pedal and plug in another, the app no longer keeps Connect greyed for a long time, and in the Windows app the new pedal answers again (it stayed silent until the app was restarted).
- **Windows app smoother (1.0.2):** turning knobs and scrolling no longer stutter.

## New in 1.0

- **Sonicake CFW app, now also native.** The web app (Chrome / Edge, installable as an app) is joined by a **Windows app** and an **Android app (APK)**: the same app, downloads on the site.
- **Firmware updater built into the app** (web, Windows and Android; USB cable): *Latest version* downloads the release from the site and checks size, SHA-256 and every checksum of the file before it sends anything; *Choose a .bin* takes a file you have. It recognises the pedal on the cable, refuses a file made for another pedal, tells you when you already have that version and asks before a downgrade.
- **Optimised upload:** the next block goes out as soon as the pedal confirms the previous one, with no fixed wait between blocks. A full Pocket Master image took about 2 minutes on Android in our test.
- **New boot animation** with a big "1.0".
- **Custom MIDI maps: a row with its own value acts on it.** A row set to *< 64* or *= 0* now fires any function, also preset / bank ±, tap, STOMP and scenes (in 0.9.9.1 they ignored values below 64): e.g. CC 3 = 127 → Preset + and CC 3 = 0 → Preset − on one controller button. Rows set to *any value* still act once per press (≥ 64); the built-in maps are unchanged.
- **One version on all three pedals:** Pocket Master, Smart Box and Amphonix 2 are all on CFW 1.0.

Everything else in 1.0 is the CFW you know, now in one release: every feature is described on the site and in the manual.

## Fixed in 1.0

Fixed since 0.9.9.1 (and since the first 1.0 test builds):

- **Whole-pedal backup now carries every scene.** Scenes that switch blocks on / off were left out of the backup since CFW 0.9.8, so a restore lost them. Fixed in the firmware; the app also reads them from older CFW versions.
- **Presets no longer change when you save them.** A factory or older preset loaded right after another preset could pick up a wrong Sync / Delay setting (e.g. Boost "+3dB" back to 0, a Delay depth changed), which a save then stored. Present since CFW 0.9.4.
- **Backup & restore of the whole pedal is more reliable** (app): the restore no longer stops halfway ("the pedal reads back a different preset") and picks up where it stopped, a scenes-only restore keeps the pedal's own preset names, tempo-synced Delay / FX settings come back exactly, IRs and Clones upload with safer pauses, and a progress bar shows each step.
- **Tuner view on phones in landscape:** Close is always on screen and the view no longer scrolls.

## Installing

1. **Firmware update in the Sonicake CFW app** (web app in Chrome / Edge, or the Windows / Android app; USB cable only): *Firmware update → Latest version* downloads and checks this file, or *Choose a .bin* takes the file you downloaded. **Sonicake Manager → Firmware Update** works too. Do not unplug the cable and do not let the computer sleep until it says Done.
2. If the update does not start, put the unit in update mode: switch the pedal off, hold footswitch 1, footswitch 2 and the VOL/VALUE knob, switch it on and keep holding until the update screen appears. Then run the update again.
3. **Coming from the stock Sonicake firmware: your user IRs and Clones WILL BE LOST** on the first boot and must be re-uploaded (keep your .wav / .nam / .clo files). Presets and settings are kept.
4. **Coming from an earlier CFW:** presets, settings, IRs, Clones and your Custom MIDI maps are kept. MIDI users: check your controller against the MIDI map page of the site.
5. After the update: About shows `V1.3.3-CFW1.0.3`. The boot animation shows "CFW 1.0.3".

## Going back

- **Back to the stock firmware:** set the tuner to **MUTE** first (the stock firmware keeps a saved BYPASS but cannot switch it back). Presets whose scenes switch blocks load without their scenes, MIDI pedal A–D assignments and saved tempo there: do not save them on the stock firmware and they come back complete with 1.0.

---

## Italiano

La CFW 1.0.3 per Pocket Master contiene tutto quello che abbiamo sviluppato finora: ogni funzione è descritta sul sito e nel manuale (https://pocketmaster-cfw.guitar-training-generator.com/). Aggiornamento: app Sonicake CFW → *Aggiornamento firmware* (web app in Chrome / Edge oppure app Windows / Android, solo via cavo USB) o Sonicake Manager. **Uso a tuo rischio**: testata solo sulle nostre unità, firmware non ufficiale, nessuna affiliazione con Sonicake.

**Novità della 1.0.3:**

- Pocket Control: A / B sul banco P1 cambiano di nuovo preset (e B / D sul banco P4 registrano / cancellano il looper); dalla 0.9.9.1 alla 1.0.2 questi tasti erano ignorati perché il Pocket Control li manda con valore 0. **Cambio MIDI (mappa Stock): CC 22 / 23 (banco − / +), CC 24 / 25 (preset − / +), CC 60 (rec looper) e CC 64 (cancella loop) reagiscono di nuovo a qualsiasi valore**, come il firmware stock e fino alla 0.9.9 (0.9.9.1 – 1.0.2: solo valori ≥ 64). Un controller momentaneo che manda 127 alla pressione e 0 al rilascio su questi CC fa due passi: usa la mappa Generic o una mappa Custom. Le mappe Custom, Generic e Chocolate non cambiano; controlla il tuo controller con la pagina delle mappe MIDI
- animazione di avvio con "1.0.3"
- import preset (app 1.0.3): un file che non si può importare ora dice perché (prima falliva in silenzio); i `.prst` di Sonicake Manager si importano anche quando l’app non riconosce il pedale dal nome USB (es. driver Windows "Dispositivo audio USB") e si leggono più varianti di `.prst`
- accordatore (app 1.0.3): Close chiude sempre subito, anche con un collegamento Bluetooth lento o che perde dati
- supporto NAM CFW per il Pocket Master (app 1.0.3), solo con il firmware separato NAM CFW: 20 slot per i modelli NAM, caricamento dei modelli (file `.nam`, convertiti e controllati nell’app prima dell’invio), backup e restore con i modelli, preset che portano il loro modello; con questa CFW non cambia niente
- aggiornamento NAM CFW (app 1.0.3, 2026-11-21): supporta [NAM CFW 0.9.1](../../namcfw/); le manopole del blocco NAM si chiamano Gain e Volume, come sul pedale; il blocco BOOST mostra sempre i controlli Gain e Tight, anche sui preset fatti per la CFW normale; TONE3000 in uno slot NAM corretto (poteva finire senza caricare; un errore ora dice perché); su un pedale NAM la lista Factory è nascosta e, dopo il passaggio tra CFW normale e NAM CFW, l’app propone di svuotare i preset User (verso NAM) o di reinstallare i preset di fabbrica (ritorno alla CFW normale); Aggiornamento firmware su un pedale NAM: "Back to the normal CFW" spostato in fondo, chiede conferma

**Novità della 1.0.2:**

- restore direttamente in memoria: con l’app 1.0.2 il restore dell’intero pedale scrive ogni preset, con scene, pedali MIDI A–D e tempo sync, direttamente nel suo slot in un solo passo; il pedale non scorre più i preset e i valori delle manopole (anche le note Sync dei delay) tornano esattamente come salvati
- restore tra pedali (app 1.0.2): un backup del Pocket Master si può ripristinare anche su uno Smart Box
- backup e restore nell’app (1.0.2): una barra mostra ogni passo e la percentuale e ti dice quando scegliere dove salvare il file; un backup su CFW 1.0 o più recente legge solo la memoria del pedale, che non scorre più i preset; nell’app Windows le finestre di salvataggio / apertura ora si aprono sopra l’app (potevano aprirsi in un angolo dello schermo o su un altro monitor, e il backup sembrava non salvato)
- animazione di avvio con "1.0.2"
- aggiornamento firmware nell'app (1.0.2): l'aggiornamento ora si ferma da solo, con il pedale ancora in update mode, quando il collegamento USB danneggia i dati, prima che venga scritto qualcosa di sbagliato (visto con un Amphonix 2 su Windows); su Windows l'app ti avvisa quando il dispositivo di update del pedale ha il driver Windows MIDI Services, che ne è la causa, e rimanda alla soluzione nel manuale (driver "Dispositivo audio USB")
- cambio pedale su USB (1.0.2): se stacchi un pedale e ne colleghi un altro, l'app non tiene più Connect grigio a lungo, e nell'app Windows il nuovo pedale risponde di nuovo (restava muto fino al riavvio dell'app)
- app Windows più fluida (1.0.2): girare le manopole e scorrere non scattano più

**Novità della 1.0:**

- app Sonicake CFW anche nativa: app Windows e app Android (APK), oltre alla web app
- aggiornamento firmware integrato nell’app (web, Windows, Android; cavo USB): ultima versione dal sito, controllata (dimensione, SHA-256, checksum, modello del pedale), oppure un tuo file .bin
- upload ottimizzato: il blocco successivo parte appena il pedale conferma, senza attese fisse
- nuova animazione di avvio con un grande "1.0"
- mappe MIDI Custom: una riga con un suo valore (< 64, = 0) agisce su quel valore per ogni funzione, anche preset / banco ±, tap, STOMP e scene (es. CC 3 = 127 → Preset +, CC 3 = 0 → Preset −); le mappe incorporate non cambiano
- una sola versione, 1.0, su Pocket Master, Smart Box e Amphonix 2

**Correzioni della 1.0:**

- il backup completo del pedale ora contiene tutte le scene: quelle che accendono / spengono blocchi mancavano dalla 0.9.8, quindi un restore le perdeva (corretto nel firmware; l’app le legge anche dalle CFW precedenti)
- i preset non cambiano più al salvataggio: un preset di fabbrica o vecchio caricato subito dopo un altro poteva prendere un Sync / Delay sbagliato (es. Boost "+3dB" tornato a 0), poi salvato (dalla 0.9.4)
- backup e restore dell’intero pedale più affidabili (app): il restore non si ferma più a metà e riprende da dove si era fermato, il restore delle sole scene tiene i nomi dei preset del pedale, i Delay / FX in sync col tempo tornano esatti, IR e Clone caricati con pause più sicure, barra di avanzamento
- accordatore su telefono in orizzontale: Close sempre visibile, la vista non scorre più

## Deutsch

Die CFW 1.0.3 für Pocket Master enthält alles, was wir bisher entwickelt haben: jede Funktion ist auf der Website und im Handbuch beschrieben (https://pocketmaster-cfw.guitar-training-generator.com/). Update: Sonicake-CFW-App → *Firmware-Update* (Web-App in Chrome / Edge oder die Windows- / Android-App, nur per USB-Kabel) oder Sonicake Manager. **Nutzung auf eigenes Risiko**: nur an unseren eigenen Geräten getestet, inoffizielle Firmware, nicht mit Sonicake verbunden.

**Neu in 1.0.3:**

- Pocket Control: A / B auf Bank P1 wechseln wieder das Preset (und B / D auf Bank P4 nehmen auf / löschen den Looper); von 0.9.9.1 bis 1.0.2 wurden diese Taster ignoriert, weil der Pocket Control sie mit Wert 0 sendet. **MIDI-Änderung (Stock-Map): CC 22 / 23 (Bank − / +), CC 24 / 25 (Preset − / +), CC 60 (Looper Aufnahme) und CC 64 (Loop löschen) reagieren wieder auf jeden Wert**, wie die Stock-Firmware und bis 0.9.9 (0.9.9.1 – 1.0.2: nur Werte ≥ 64). Ein Taster, der 127 beim Drücken und 0 beim Loslassen sendet, schaltet auf diesen CCs zwei Schritte: nimm die Generic- oder eine Custom-Map. Custom, Generic und Chocolate bleiben gleich; prüfe deinen Controller mit der Seite der MIDI-Maps
- Startanimation mit "1.0.3"
- Preset-Import (App 1.0.3): eine Datei, die sich nicht importieren lässt, sagt jetzt warum (vorher scheiterte es still); `.prst`-Dateien aus dem Sonicake Manager lassen sich auch importieren, wenn die App das Pedal nicht am USB-Namen erkennt (z. B. Windows-Treiber "USB-Audiogerät"), und mehr `.prst`-Varianten werden gelesen
- Stimmgerät (App 1.0.3): Close schließt immer sofort, auch über eine langsame oder verlustbehaftete Bluetooth-Verbindung
- NAM-CFW-Unterstützung für den Pocket Master (App 1.0.3), nur mit der separaten Firmware NAM CFW: 20 NAM-Modell-Slots, Modell-Upload (`.nam`-Dateien, in der App umgewandelt und geprüft), Backup und Restore mit den Modellen, Presets, die ihr Modell mitbringen; mit dieser CFW ändert sich nichts
- NAM-CFW-Update (App 1.0.3, 2026-11-21): unterstützt [NAM CFW 0.9.1](../../namcfw/); die Regler des NAM-Blocks heißen Gain und Volume, wie am Pedal; der BOOST-Block zeigt immer seine Regler Gain und Tight, auch auf Presets der normalen CFW; TONE3000 in einen NAM-Slot repariert (konnte ohne Laden enden; ein Fehler sagt jetzt warum); auf einem NAM-Pedal ist die Factory-Liste ausgeblendet, und nach dem Wechsel zwischen normaler CFW und NAM CFW bietet die App an, die User-Presets zu leeren (zu NAM) oder die Werkspresets neu zu installieren (zurück zur normalen CFW); Firmware-Update auf einem NAM-Pedal: „Back to the normal CFW“ ist nach unten gewandert und fragt vorher nach

**Neu in 1.0.2:**

- Restore direkt in den Speicher: mit der App 1.0.2 schreibt ein Komplett-Restore jedes Preset mit Szenen, MIDI-Pedalen A–D und Tempo-Sync in einem Schritt direkt in seinen Speicherplatz; das Pedal schaltet nicht mehr durch die Presets, und Reglerwerte (auch Sync-Notenwerte der Delays) kommen exakt so zurück, wie sie gespeichert wurden
- Restore zwischen Pedalen (App 1.0.2): ein Pocket-Master-Backup lässt sich auch auf eine Smart Box zurückspielen
- Backup & Restore in der App (1.0.2): ein Fortschrittsbalken zeigt jeden Schritt und den Prozentsatz und sagt, wann du den Speicherort wählst; ein Backup ab CFW 1.0 liest nur den Speicher des Pedals, das nicht mehr durch die Presets schaltet; in der Windows-App öffnen sich die Speichern- / Öffnen-Fenster jetzt über der App (sie konnten in einer Bildschirmecke oder auf einem anderen Monitor aufgehen, das Backup schien nicht gespeichert)
- Startanimation mit "1.0.2"
- Firmware-Update in der App (1.0.2): das Update hält jetzt von selbst an, mit dem Pedal noch im Update-Modus, wenn die USB-Verbindung die Daten beschädigt, bevor etwas Falsches geschrieben wird (gesehen mit einem Amphonix 2 unter Windows); unter Windows meldet die App, wenn das Update-Gerät des Pedals den Treiber Windows MIDI Services hat, der die Ursache ist, und verweist auf die Lösung im Handbuch (Treiber "USB-Audiogerät")
- Pedalwechsel über USB (1.0.2): ziehst du ein Pedal ab und steckst ein anderes an, bleibt Connect nicht mehr lange grau, und in der Windows-App antwortet das neue Pedal wieder (es blieb stumm bis zum Neustart der App)
- Windows-App flüssiger (1.0.2): Regler drehen und Scrollen ruckeln nicht mehr

**Neu in 1.0:**

- die Sonicake-CFW-App jetzt auch nativ: Windows-App und Android-App (APK), neben der Web-App
- Firmware-Update in der App (Web, Windows, Android; USB-Kabel): die neueste Version von der Website, geprüft (Größe, SHA-256, Prüfsummen, Pedalmodell), oder deine eigene .bin-Datei
- optimierter Upload: der nächste Block geht los, sobald das Pedal bestätigt, ohne feste Wartezeit
- neue Startanimation mit einer großen "1.0"
- Custom-MIDI-Maps: eine Zeile mit eigenem Wert (< 64, = 0) wirkt bei diesem Wert für jede Funktion, auch Preset / Bank ±, Tap, STOMP und Szenen (z. B. CC 3 = 127 → Preset +, CC 3 = 0 → Preset −); die eingebauten Maps bleiben gleich
- eine Version, 1.0, auf Pocket Master, Smart Box und Amphonix 2

**Behoben in 1.0:**

- das Komplett-Backup enthält jetzt alle Szenen: Szenen, die Blöcke ein- / ausschalten, fehlten seit 0.9.8, ein Restore verlor sie (in der Firmware behoben; die App liest sie auch von älteren CFW-Versionen)
- Presets ändern sich beim Speichern nicht mehr: ein Werks- oder älteres Preset, direkt nach einem anderen geladen, konnte eine falsche Sync- / Delay-Einstellung bekommen (z. B. Boost "+3dB" zurück auf 0), die dann gespeichert wurde (seit 0.9.4)
- Backup & Restore des ganzen Pedals zuverlässiger (App): der Restore bricht nicht mehr mittendrin ab und macht dort weiter, wo er stand, ein Restore nur der Szenen behält die Preset-Namen des Pedals, tempo-synchrone Delay- / FX-Einstellungen kommen exakt zurück, IRs und Clones werden mit sichereren Pausen hochgeladen, mit Fortschrittsbalken
- Stimmgerät auf dem Handy im Querformat: Close immer sichtbar, die Ansicht scrollt nicht mehr
