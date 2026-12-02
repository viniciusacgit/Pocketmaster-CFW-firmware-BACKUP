# Pocket Master Custom Firmware (CFW) 1.1.1 STABLE

<!-- Single copy (docs, 2026-11-27). Cumulative (owner rule 2026-11-27): "Fixed in 1.1.1", then the 1.1 sections
     copied verbatim from releases/1.1/RELEASE_NOTES.md by _release_1.0/next_111_docs/make_notes_md_111.py
     (only the version facts of the install lines say 1.1.1). Edit the generator, not this file. -->

**STABLE.** Bug fixes, on top of everything that came with 1.1. Back up first (full backup in the app).

CFW 1.1.1 includes **everything we have developed so far** for the Pocket Master. Every feature is described on the site and in the manual: https://pocketmaster-cfw.guitar-training-generator.com/

> **⚠ USE AT YOUR OWN RISK. We do NOT guarantee that this firmware works on your device.** It is tested on our own units only (firmware V1.3.3). Sonicake may have shipped hardware revisions we have never seen, and the CFW may not work on them or may brick them. Provided "as is", without warranty of any kind; we accept no liability for damage to your device, lost data (presets, IRs, Clones) or any other loss. Unofficial firmware, not affiliated with or endorsed by Sonicake.

| | |
|---|---|
| **Base** | Sonicake Pocket Master firmware **V1.3.3** |
| **File** | `PocketMaster_CFW1.1.1_base1.3.3.bin`: one file, for the first install and for every later update |
| **SHA-256** | see `SHA256.txt` |
| **About screen** | `Firmware Version : V1.3.3-CFW1.1.1` |
| **App** | Sonicake CFW 1.1.1: web app, Windows app or Android app |

## Fixed in 1.1.1 (since 1.1)

- **Clone name on the home screen:** with a Clone on the AMP block, the AMP cell of the home screen and the chain line
  of the NAME home now show the name of the Clone. Before, they kept the name of the last normal amp.
- **Global EQ slot name on the pedal:** in Settings → G-EQ the **SLOT** row shows the number and the name of the slot,
  for example **2 SALA PROVE**. A slot without a name shows the number only.

### For app users (app 1.1.1)
- On a pedal that already runs the NAM CFW, the app no longer offers by mistake to replace your presets with Empty NAM
  presets.
- A firmware newer than the app only in its last number (a bugfix, e.g. 1.1.1 against app 1.1) no longer shows the
  "newer than this app knows" notice. A newer 1.2 or 2.0 still does.

## New in 1.1 (since 1.0.3)

1.1 also includes everything of 1.0.4, which was only a preview build (/next) and never a public release.

### Global EQ presets
- **4 named Global EQ slots** (names up to 10 characters), e.g. one per venue, rehearsal room, PA or pair of headphones.
  Recall one:
  - on the pedal: Settings → G-EQ, page 1 **G-EQ · SLOT · MODEL**. Turning SLOT recalls a slot at once;
  - in the app: the slot bar in Settings → Global EQ, with rename and *Copy to…*;
  - by MIDI: **CC 116**, value 0–3 = slot 1–4, in the Stock and Generic maps. In a Custom map, the new function
    *Global EQ slot* (F26) recalls by value or a fixed slot 1–4. **CC 86** switches the active slot on / off.
- Every Global EQ edit is stored in the active slot, and the active slot is kept at power-on.
- The full backup in the app includes the 4 slots, their names and the active slot. An older backup (one Global EQ)
  is restored into slot 1.

### A new look on the pedal
- **New main screen:**
  - a top bar with Bluetooth, the master volume and the battery;
  - a status line with the STOMP / SCENE badges (ST, SC, SC1, SC2), the tempo and the CPU load;
  - the preset number and name, and the whole chain as a 3 × 3 grid of blocks (on = colour, off = grey);
  - in STOMP mode each block shows its footswitch (FS1, FS2, 1+2); in SCENE mode dots mark the blocks a scene changes.
- **New "NAME" home:** the preset number and a big preset name, with a slim chain line at the bottom.
  - Choose it on the pedal (Settings → Display → **HOME: CHAIN / NAME**) or in the app (Settings → Display → Home
    layout).
  - It is saved, and it goes into the settings backup.
- **IN / OUT level meters on the NAME home:** input on the left edge, output on the right, with a peak hold.
  - The top lamp lights red on an input clip. On OUT, red means clipping and amber means the preset runs hot.
  - They show peak levels, not loudness: use them as a guide, not as a measurement.
- **Big tempo display while you tap:** from the first tap the main screen shows the BPM in big digits, with 4 dots
  for the taps counted (with TEMPO = GLOBAL also *G* and the global note).
  - It closes 1.5 s after the last tap, or at once when you press a key or turn the knob; the key still does its job.
  - A tempo set by MIDI (CC 69) or by the app shows *MIDI SET*.
- **New menu and restyled screens with bigger, crisper rows:**
  - the menu, every Settings tab, and the effect editor with 3 parameters per page;
  - the tuner: big note, ±50 cent scale with a needle (green when in tune), MUTE / BYPASS badge;
  - saving in **3 steps** (POSITION → NAME → SAVE) after SAVE CHANGES? (DISCARD / SAVE);
  - POWER OFF, and the **POWER ON?** confirmation (Anti-Touch on): NO / YES, the pedal switches off again after 15 s
    without an answer. Before, that one was still the stock screen.
- **The display themes now apply to all the new screens**; the contrast of a few colours was retouched.
- **New boot screen** in the same style, and a new **charging screen** when the pedal is off and charging.

### Scenes from the pedal
- In the effect editor, the **SCENE** cell next to FS picks what you edit: **SC OFF / SC B / SC1 / SC2** (B = the
  preset base). You can now set scene values without the app. **SC OLD** = the block has scene values of another
  model: they do not play, and SAVE removes them (set the previous model again before saving and they come back).
- Turning scenes off on a block with values asks for confirmation (**SCENES OFF?** "DELETE n SC1 + m SC2 VALUES?",
  CANCEL preselected). DELETE becomes final only when you save the preset.
- Changing a block's **model** while it has SC1 / SC2 values asks for confirmation (**MODEL**): with another model
  those values do not play, and SAVE deletes them.
- The VOL page is in the chain carousel, and MOVE is visible.

### Factory reset: really back to factory
- **Settings → Reset now returns the pedal to its factory state:**
  - presets P01–P50 = the factory presets F01–F50, with no scenes, no MIDI pedal A–D assignments and no STOMP
    assignments;
  - user IRs and Clones are deleted;
  - the Global EQ is off, and the 4 slots go back to "EQ 1"…"EQ 4", with slot 1 active;
  - the Custom MIDI map is erased;
  - every setting, the stock ones and the CFW ones, is back to its default: theme Default, brightness 100 %, master
    volume about 50 %, Direct Monitor ON, USB REC WET, PRESET mode, MIDI channel ALL, MIDI map Stock, Home CHAIN, ECO off;
  - the automatic reconnect of the Pocket Control is forgotten (connect it once again);
  - the language and the Bluetooth pairings are kept.

  Before 1.1, the reset left the CFW settings, the Global EQ slots and the Custom MIDI map as they were.
- **New confirmation screen** that lists what will be erased, with **CANCEL preselected**. At the end the pedal
  **restarts by itself**.
- **A reset started from an app** now opens the confirmation on the pedal: confirm it there.
- The reset no longer stays stuck near 98 % if the effects processor stops answering. In that rare case one IR or
  Clone may stay on the pedal: the app still lists it, delete it there.
- **Back up with the app before a reset.**

### For app users
- New setting **Home layout** (CHAIN / NAME): an older app does not show it.
- **Reset to factory settings** in app 1.1 opens the confirmation on the pedal (CANCEL preselected): turn to RESET
  and push. The pedal restarts by itself; tap Connect when it is back.
- When a tap or a tempo reaches the pedal by MIDI, the app shows the BPM in big digits for a moment.

### Known limits
- Drum, Looper and the Bluetooth list are still in the classic style.

## Installing

1. **Firmware update in the Sonicake CFW app** (web app in Chrome / Edge, or the Windows / Android app; USB cable only): *Firmware update → Latest version* downloads and checks this file, or *Choose a .bin* takes the file you downloaded. **Sonicake Manager → Firmware Update** works too. Do not unplug the cable and do not let the computer sleep until it says Done.
2. If the update does not start, put the unit in update mode: switch the pedal off, hold footswitch 1, footswitch 2 and the VOL/VALUE knob, switch it on and keep holding until the update screen appears. Then run the update again.
3. **Coming from the stock Sonicake firmware: your user IRs and Clones WILL BE LOST** on the first boot and must be re-uploaded (keep your .wav / .nam / .clo files). Presets and settings are kept.
4. **Coming from an earlier CFW:** presets, settings, IRs, Clones and your Custom MIDI maps are kept.
5. After the update: About shows `V1.3.3-CFW1.1.1`. The boot screen shows "SONICAKE CFW 1.1.1".

## Going back

- **Back to an earlier CFW:** your presets and settings stay. The Home layout setting is ignored there. An older CFW
  sees one Global EQ, the active slot; the other slots stay in the pedal until the older CFW saves the Custom MIDI map
  twice.
- **Back to the stock firmware:** set the tuner to **MUTE** first (the stock firmware keeps a saved BYPASS but cannot switch it back). Presets whose scenes switch blocks load without their scenes, MIDI pedal A–D assignments and saved tempo there: do not save them on the stock firmware and they come back complete with the CFW.

---

## Italiano

**Versione 1.1.1: correzioni, più tutto quello che è arrivato con la 1.1.** Fai prima un backup completo con l'app.
**Uso a tuo rischio**: testata solo sulle nostre unità, firmware non ufficiale, nessuna affiliazione con Sonicake.

Aggiornamento: app Sonicake CFW → *Aggiornamento firmware* (web app in Chrome / Edge oppure app Windows / Android, solo
via cavo USB) o Sonicake Manager. Arrivando da una CFW precedente preset, impostazioni, IR, Clone e mappe MIDI restano.

**Corretto nella 1.1.1**:

- **Nome del Clone sulla home:** con un Clone sul blocco AMP, la casella AMP della home e la linea della catena della
  home NAME mostrano il nome del Clone. Prima restava il nome dell'ultimo ampli normale.
- **Nome dello slot del Global EQ sul pedale:** in Settings → G-EQ la riga **SLOT** mostra numero e nome dello slot,
  per esempio **2 SALA PROVE**. Uno slot senza nome mostra solo il numero.
- **App 1.1.1:** su un pedale che ha già la NAM CFW l'app non propone più per errore di sostituire i preset con preset
  NAM vuoti; un firmware più nuovo dell'app solo nell'ultimo numero (una correzione, es. 1.1.1) non fa più comparire
  l'avviso "più nuovo di quanto l'app conosce".

**Novità della 1.1 (dalla 1.0.3)**. La 1.1 contiene anche tutto della 1.0.4, uscita solo in anteprima (/next).

- **Preset del Global EQ: 4 slot con nome** (fino a 10 caratteri), per esempio uno per locale, sala prove, impianto o
  cuffie. Si richiamano:
  - dal pedale: Settings → G-EQ, pagina 1 **G-EQ · SLOT · MODEL**;
  - dall'app: la barra degli slot in Settings → Global EQ, con rinomina e *Copy to…*;
  - via MIDI: **CC 116** con valore 0–3 = slot 1–4, nelle mappe Stock e Generic; in una mappa Custom con la funzione
    *Global EQ slot* (F26). Il **CC 86** accende e spegne lo slot attivo.

  Ogni modifica resta nello slot attivo, e lo slot attivo resta dopo lo spegnimento. Il backup completo contiene i
  4 slot; un backup vecchio va nello slot 1.

- **Nuovo aspetto sul pedale:**
  - nuova schermata principale: barra in alto (Bluetooth, volume master, batteria), riga di stato (badge STOMP /
    SCENE, tempo, carico CPU), numero e nome del preset e la catena come griglia 3 × 3 di blocchi (acceso = colore,
    spento = grigio); in STOMP ogni blocco mostra il suo footswitch (FS1, FS2, 1+2), in SCENE dei puntini segnano i
    blocchi che una scena cambia;
  - nuova home **"NAME"** con numero e nome del preset grandi e la catena in basso. Si sceglie dal pedale (Settings →
    Display → **HOME: CHAIN / NAME**) o dall'app (Settings → Display → Home layout); viene salvata ed entra nel
    backup delle impostazioni;
  - **misuratori IN / OUT** sulla home NAME, con picco trattenuto. La spia rossa in alto indica un clip in ingresso;
    su OUT il rosso indica il clipping e l'ambra un preset spinto. Mostrano i picchi, non il volume percepito;
  - tempo a cifre grandi mentre batti il tap: i BPM, 4 puntini e, con TEMPO = GLOBAL, *G* e la nota. Si chiude 1,5 s
    dopo l'ultimo tap. Un tempo impostato via MIDI (CC 69) o dall'app mostra *MIDI SET*;
  - nuovo menu e schermate rifatte con righe più grandi e nitide: menu, schede delle impostazioni, editor con
    3 parametri per pagina, accordatore, salvataggio in **3 passi** (POSITION → NAME → SAVE), POWER OFF e **POWER ON?** (con Anti-Touch: NO / YES, senza
    risposta il pedale si rispegne dopo 15 s);
  - i temi del display valgono anche per le nuove schermate, con il contrasto di alcuni colori ritoccato;
  - nuova schermata di avvio e nuova schermata di carica a pedale spento.
- **Scene dal pedale:**
  - nell'editor la cella **SCENE** sceglie cosa modifichi: **SC OFF / SC B / SC1 / SC2** (B = la base del preset);
  - **SC OLD** = valori di scena di un altro modello: non suonano e SAVE li toglie;
  - spegnere le scene di un blocco con valori chiede conferma (**SCENES OFF?** "DELETE n SC1 + m SC2 VALUES?",
    CANCEL preselezionato); DELETE diventa definitivo solo salvando il preset;
  - cambiare il modello di un blocco con le scene attive chiede conferma (**MODEL**);
  - la pagina VOL è nel carosello della catena e MOVE è visibile.
- **Reset di fabbrica, davvero come nuovo:** Settings → Reset riporta il pedale allo stato di fabbrica.
  - P01–P50 = F01–F50, senza scene, pedali MIDI A–D e assegnazioni STOMP;
  - IR e Clone utente cancellati;
  - Global EQ spento con i 4 slot "EQ 1"…"EQ 4";
  - mappa MIDI Custom cancellata;
  - tutte le impostazioni, stock e CFW, ai valori predefiniti: tema Default, luminosità 100 %, volume master circa 50 %,
    Direct Monitor ON, USB REC WET, modo PRESET, canale MIDI ALL, mappa Stock, Home CHAIN, ECO spento;
  - si dimentica la riconnessione automatica della Pocket Control; lingua e abbinamenti Bluetooth restano;
  - nuova schermata di conferma con **CANCEL preselezionato**, e alla fine il pedale **si riavvia da solo**;
  - un reset chiesto da un'app apre la conferma sul pedale;
  - il reset non resta più fermo verso il 98 % se il processore degli effetti non risponde (in quel caso raro un IR
    o un Clone può restare: l'app lo mostra ancora, cancellalo da lì);
  - **fai prima un backup con l'app.**
- Limiti noti: Drum, Looper e l'elenco Bluetooth restano nello stile classico.

## Deutsch

**Version 1.1.1: Bugfixes, dazu alles, was mit 1.1 kam.** Vorher ein komplettes Backup mit der App machen.
**Nutzung auf eigenes Risiko**: nur an unseren eigenen Geräten getestet, inoffizielle Firmware, nicht mit Sonicake
verbunden.

Update: Sonicake-CFW-App → *Firmware-Update* (Web-App in Chrome / Edge oder die Windows- / Android-App, nur per
USB-Kabel) oder Sonicake Manager. Von einer früheren CFW bleiben Presets, Einstellungen, IRs, Clones und MIDI-Maps
erhalten.

**Behoben in 1.1.1**:

- **Clone-Name auf dem Startbildschirm:** mit einem Clone im AMP-Block zeigen die AMP-Zelle des Startbildschirms und die
  Kettenzeile des NAME-Startbildschirms den Namen des Clones. Vorher blieb der Name des letzten normalen Amps stehen.
- **Name des Global-EQ-Slots am Pedal:** in Settings → G-EQ zeigt die Zeile **SLOT** Nummer und Namen des Slots, z. B.
  **2 SALA PROVE**. Ein Slot ohne Namen zeigt nur die Nummer.
- **App 1.1.1:** auf einem Pedal mit NAM CFW bietet die App nicht mehr irrtümlich an, die Presets durch leere
  NAM-Presets zu ersetzen; eine Firmware, die nur in der letzten Stelle neuer ist als die App (ein Bugfix, z. B.
  1.1.1), zeigt den Hinweis „neuer, als die App kennt“ nicht mehr.

**Neu in 1.1 (seit 1.0.3)**. 1.1 enthält auch alles aus 1.0.4, die nur als Vorschau (/next) erschienen ist.

- **Global-EQ-Presets: 4 Slots mit Namen** (bis 10 Zeichen), z. B. einer pro Club, Proberaum, PA oder Kopfhörer.
  Abruf:
  - am Pedal: Settings → G-EQ, Seite 1 **G-EQ · SLOT · MODEL**;
  - in der App: die Slot-Leiste in Settings → Global EQ, mit Umbenennen und *Copy to…*;
  - per MIDI: **CC 116** mit Wert 0–3 = Slot 1–4, in den Maps Stock und Generic; in einer Custom-Map mit der
    Funktion *Global EQ slot* (F26). **CC 86** schaltet den aktiven Slot an und aus.

  Jede Änderung bleibt im aktiven Slot, und der aktive Slot bleibt nach dem Ausschalten erhalten. Das komplette Backup
  enthält die 4 Slots; ein altes Backup landet in Slot 1.

- **Neues Aussehen am Pedal:**
  - neuer Hauptbildschirm mit oberer Leiste (Bluetooth, Master-Lautstärke, Akku), Statuszeile (STOMP- / SCENE-Badges,
    Tempo, CPU-Last), Preset-Nummer und -Name und der Kette als
    3 × 3-Raster aus Blöcken (an = Farbe, aus = grau); im STOMP-Modus zeigt jeder Block seinen Fußschalter (FS1, FS2,
    1+2), im SCENE-Modus markieren Punkte die Blöcke, die eine Szene ändert;
  - neue Startseite **„NAME“** mit großer Preset-Nummer, großem Namen und der Kette unten. Auswahl am Pedal
    (Settings → Display → **HOME: CHAIN / NAME**) oder in der App (Settings → Display → Home layout); sie wird
    gespeichert und ist Teil des Einstellungs-Backups;
  - **IN- / OUT-Pegelanzeigen** auf der NAME-Startseite, mit Spitzenwert-Halten. Die rote Lampe oben zeigt ein
    Clipping am Eingang; an OUT bedeutet Rot Clipping und Bernstein ein heiß laufendes Preset. Sie zeigen
    Spitzenpegel, nicht die Lautheit;
  - großes Tempo beim Tappen: die BPM, 4 Punkte und bei TEMPO = GLOBAL *G* und die Note. Es schließt 1,5 s nach dem
    letzten Tap. Ein per MIDI (CC 69) oder in der App gesetztes Tempo zeigt *MIDI SET*;
  - neues Menü und überarbeitete Bildschirme mit größeren, schärferen Zeilen: Menü, Einstellungs-Tabs, Editor mit
    3 Parametern pro Seite, Stimmgerät, Speichern in **3 Schritten** (POSITION → NAME → SAVE), POWER OFF und **POWER ON?** (mit Anti-Touch: NO / YES, ohne
    Antwort schaltet sich das Pedal nach 15 s wieder aus);
  - die Display-Themes gelten auch für die neuen Bildschirme, der Kontrast einiger Farben wurde nachgebessert;
  - neuer Startbildschirm und neuer Ladebildschirm bei ausgeschaltetem Pedal.
- **Szenen am Pedal:**
  - im Editor wählt die Zelle **SCENE**, was du bearbeitest: **SC OFF / SC B / SC1 / SC2** (B = die Preset-Basis);
  - **SC OLD** = Szenenwerte eines anderen Modells: sie spielen nicht, und SAVE entfernt sie;
  - Szenen eines Blocks mit Werten ausschalten fragt nach (**SCENES OFF?** „DELETE n SC1 + m SC2 VALUES?“, CANCEL
    vorausgewählt); DELETE wird erst beim Speichern des Presets endgültig;
  - das Modell eines Blocks bei aktiven Szenen ändern fragt nach (**MODEL**);
  - die VOL-Seite ist im Ketten-Karussell, MOVE ist sichtbar.
- **Werksreset, wirklich wie neu:** Settings → Reset setzt das Pedal auf den Werkszustand zurück.
  - P01–P50 = F01–F50, ohne Szenen, MIDI-Pedale A–D und STOMP-Zuweisungen;
  - eigene IRs und Clones gelöscht;
  - Global EQ aus, mit den 4 Slots „EQ 1“…„EQ 4“;
  - Custom-MIDI-Map gelöscht;
  - alle Einstellungen, Stock und CFW, auf Standard: Theme Default, Helligkeit 100 %, Master-Lautstärke etwa 50 %, Direct
    Monitor ON, USB REC WET, Modus PRESET, MIDI-Kanal ALL, Map Stock, Home CHAIN, ECO aus;
  - die automatische Wiederverbindung der Pocket Control wird vergessen; Sprache und Bluetooth-Kopplungen bleiben;
  - neuer Bestätigungsbildschirm mit **CANCEL vorausgewählt**, und am Ende **startet das Pedal von selbst neu**;
  - ein aus einer App gestarteter Reset öffnet die Bestätigung am Pedal;
  - der Reset bleibt nicht mehr bei etwa 98 % hängen, wenn der Effektprozessor nicht antwortet (in diesem seltenen
    Fall kann ein IR oder Clone bleiben: die App listet ihn noch, lösche ihn dort);
  - **vorher ein Backup mit der App machen.**
- Bekannte Grenzen: Drum, Looper und die Bluetooth-Liste bleiben im klassischen Stil.
