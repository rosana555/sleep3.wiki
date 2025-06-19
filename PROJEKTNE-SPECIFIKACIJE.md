## Povzetek projektnih specifikacij

### Namen študentskega dela

Namen študentskega dela je razvoj sistema za prepoznavanje pešcev na cestišču ter njihovega namena. Sistem bo prav tako prikazoval namen pešca nad njegovim okvirjem. Ciljna skupina tega projekta so:
* vozniki, ki želijo izboljšati svojo odzivnost in varnost,
* avtošole, ki želijo podrobneje spremljati napake kandidatov med vožnjo,
* zavarovalnice, ki želijo oceniti odgovornost v prometnih nesrečah z vključitvijo pešcev,
* podjetja za izposojo vozil, ki želijo nadzirati vedenje svojih uporabnikov.

### Opis rešitve

Rešitev je sestavljena iz treh Python skript, ki skupaj tvorijo modularen sistem z uporabo MQTT komunikacije. Komponente so:
* **Producer**: zajema video (simulacija kamere) in pošilja slike na strežnik.
* **Server**: z uporabo modelov YOLOv8, SORT, OpenPose in DenseNet analizira slike, prepozna pešce, njihovo pozicijo, gibanje in napoveduje, ali bodo prečkali cesto.
* **Consumer**: prikazuje rezultate, statistiko in omogoča vizualni vpogled.

Vključene so tudi metrike uspešnosti, kot so natančnost napovedi, število zaznanih oseb in trajanje sledenja.


### Funkcionalne zahteve
#### Ključne zahtevnosti
1. Cevovod modelov za prepoznavo pešcev in njihovega namena​.
2. Obdelava podatkov in izpis statistike​.
3. Prikaz namena pešca v vsakem frame-u videoposnetka.

#### Sistemske zahteve
1. Strojna oprema:
    * Kamera ali mobilni telefon za zajemanje videoposnetka.
    * Procesna enota za izvajanje našega sistema (npr. CPU).
    * Zaslon za prikaz informacij uporabniku.
2. Programska oprema:
    * Python skripte s podporo za modele YOLO, SORT, OpenPose, DenseNet.
    * MQTT za komunikacijo med komponentami.
    * Uporabniški vmesnik za prikaz priporočil in statistike.
3. Drugo:
    * Zanesljiv vir napajanja​.
    * Stabilna montaža kamere v vozilu.