# Out Run HD (openMSX)

> [!WARNING]
> **FUNZIONA SOLO SU openMSX, NON SU UN MSX VERO.** È un esperimento, fatto per vedere fin dove si può spingere l'emulatore.<br><br>**RUNS ONLY ON openMSX, NOT ON A REAL MSX.** This is an experiment, made to see how far the emulator can be pushed.

*(English below)*

Remake amatoriale e gratuito di Out Run per MSX2 (1988), pensato per l'emulatore **openMSX**.
Tutte e 15 le tappe sono state ridisegnate a 32768 colori e girano a 60 fotogrammi al secondo.

![Out Run HD](schermata.png)

> **Qui trovi solo la patch.** La ROM del gioco e i BIOS non li posso includere, quindi serve la tua copia. Grazie per la comprensione!

**Novità della v1.2:** tolti il lampo blu fra il titolo e la scelta della musica, il quadro nero all'inizio della gara e il taglio fra GAME OVER e mappa.

**Novità della v1.1:** le canzoni ora sono quelle giuste: Magical Sound Shower, Passing Breeze e Splash Wave. Prima i titoli erano questi, ma due canzoni su tre erano altre. Bordi e righe della strada sono più lisci.

## Scaricare

Scarica [OutRun_HD_v1.2_patch.zip](https://github.com/Z80Nomad/outrun-hd-openmsx/raw/main/OutRun_HD_v1.2_patch.zip).

## Come si avvia

> **La ROM di partenza è cambiata.** Ora serve quella con le tre canzoni classiche: la versione MSX2 del 1988 con la patch *Enhanced SMS BGM* di ToughkidCST (`OutRun_SMSBGMEnhanced_20240919.ips`). *Enhanced SMS 3D BGM*, usata prima, ha altre canzoni e non va bene.

1. Scompatta lo zip in una cartella.
2. Con [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js) applica il file `.bps` alla tua copia di:
   `Outrun - Sega (1988) [Enhanced SMS BGM].rom` (409600 byte, CRC32 `DE4514C0`)
3. Salva il risultato nella stessa cartella col nome `OutRun_HD_32MB.rom` (CRC32 `4BF46F60`).
4. Doppio clic su `Avvia OutRun HD.bat`. Se va a scatti, usa `Avvia OutRun HD - PC lento.bat`.

## Cosa serve

- openMSX 20 o più recente
- le ROM di sistema del Panasonic FS-A1GT
- `yrw801.rom` per la musica MoonSound. Senza, usa `Avvia OutRun HD senza MoonSound.bat`

Non può funzionare su un MSX vero.

## Cosa c'è di nuovo

- Traffico visto dall'angolo giusto e paesaggi che scorrono su più livelli
- Paesaggi che sfumano da una tappa all'altra
- Autoradio per scegliere la musica, partenza con tribuna e pubblico
- Strade che si stringono, si allargano e si dividono
- Cinque finali diversi, mappa e classifica ridisegnate
- Si gioca anche con il joypad

---

## English

A free, non-commercial fan remake of Out Run for MSX2 (1988), made for the **openMSX** emulator.
All 15 stages have been redrawn in 32768 colours and run at 60 frames per second.

> **This page contains the patch only.** I can't include the game ROM or the BIOS files, so you will need your own copy. Thanks for understanding!

**New in v1.2:** the blue flash between the title and the music selection, the black frame at the start of the race and the cut between GAME OVER and the map are gone.

**New in v1.1:** the songs are now the right ones: Magical Sound Shower, Passing Breeze and Splash Wave. The titles were these before, but two songs out of three were different ones. Road edges and lines are smoother.

**Download:** [OutRun_HD_v1.2_patch.zip](https://github.com/Z80Nomad/outrun-hd-openmsx/raw/main/OutRun_HD_v1.2_patch.zip).

**How to start**

> **The base ROM has changed.** You now need the one with the three classic songs: the 1988 MSX2 version with the *Enhanced SMS BGM* patch by ToughkidCST (`OutRun_SMSBGMEnhanced_20240919.ips`). *Enhanced SMS 3D BGM*, used before, has other songs and will not work.

1. Unpack the zip into a folder.
2. Use [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js) to apply the `.bps` file to your own copy of
   `Outrun - Sega (1988) [Enhanced SMS BGM].rom` (409600 bytes, CRC32 `DE4514C0`)
3. Save the result in the same folder as `OutRun_HD_32MB.rom` (CRC32 `4BF46F60`).
4. Double-click `Avvia OutRun HD.bat`, or `Avvia OutRun HD - PC lento.bat` on a slow PC.

**You need** openMSX 20 or later, the Panasonic FS-A1GT system ROMs and `yrw801.rom` for the MoonSound music
(without it, use `Avvia OutRun HD senza MoonSound.bat`). It cannot run on a real MSX.

---

## Crediti / Credits

- Gioco originale / original game: Out Run, Sega / Pony Canyon (1988)
- Remake: Livio, con l'aiuto di Claude (AI) / with the help of Claude (AI)
- Musica FM / FM music: "Enhanced SMS BGM", ToughkidCST (2024)
- Intonazione MoonSound / MoonSound tuning: Clemens Ladisch (BSD)

Out Run è un marchio di Sega. Progetto amatoriale, non affiliato a Sega.
Out Run is a trademark of Sega. Fan project, not affiliated with Sega.
