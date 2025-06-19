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

