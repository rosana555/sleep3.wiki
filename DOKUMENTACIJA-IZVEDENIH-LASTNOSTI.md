### Prepoznanje namena pešca

Odločili smo se, da se bomo našega projekta lotili po izgledu, ki se nahaja na sledečem [Volvo-DataX](https://github.com/mjpramirez/Volvo-DataX) repozitoriju. Pri tem smo se odločili za model C, saj najbolj ustreza naši viziji in ideji za projekt. Sestavljen je iz:
* **Input**: Videoposnetek, ki ga hočemo analizirati.
* **YOLOv8** (Pedestrian tracking): Uporablja se za zaznavanje pešcev v vsakem okvirju in risanje njihovih bounding box-ov.
* **SORT** (Pedestrian association): Sledi zaznanim pešcem skozi več okvirjev in jim dodeli ID-je.
* **Pose Estimation** (Pedestrian skeleton tracking): Za vsakega pešca izračuna pozo oziroma skeleton na podlagi zaznanih točk.
* **Spatio-Temporal Densenet** (Intent classification): S pomočjo zaporedja skeletnih podatkov v času določi, ali ima pešec namen prečkati cesto ali ne.
* **Output**: Dobimo video okvirje z označenimi pešci in eno od binarne vrednosti Crossing ali Not Crossing.

![pipeline](https://github.com/user-attachments/assets/548e9daa-94d3-47b5-89fb-632bb4bcf7a1)



Model smo priredili tako, da smo nadomestili kodo, ki je uporabljala zastarelo verzijo YOLOv3 in jo nadomestili z YOLOv8.
Open Pose smo usposobili s funkcijo za ojačanje rezolucije slik in s tem, da smo slikam spremenili velikost na zahtevano šele za tem, ko je nanje Open Pose narisal skeleton. Ugotovili smo tudi, da ima naš OpenPose model zelo nizko samozavest, zato smo minimalno potrebno prepričanje v pravilnost lokacij točk oz. keypoint-ov nastavili na 0,1.

### Treniranje YOLO

Model smo trenirali skozi 50 epoh, kar je trajalo 2470 sekund (približno 41 minut). Treniranje je potekalo stabilno z naraščajočo učno krivuljo. Zaradi omejene strojne opreme smo treniranje opravili na Google Collab okolju. Vse skupaj smo za učne podatke uporabili 2612 slik (train - 2472, validation - 140). Slike smo pridobili in anotirali sami, za večjo število slik pa smo uporabili tudi [Roboflow dataset](https://universe.roboflow.com/shou-eejwn/person-detection-oahvf).

#### **Ključni kazalniki uspešnosti**

**Končni rezultati (50. epoha):**

* mAP50: 90.55% - odličen rezultat za detekcijo pri IoU pragu 0.5.
* mAP50-95: 61.62% - zelo dober rezultat pri različnih IoU pragovih.
* Precision: 89.52% - visoka natančnost zaznavanja.
* Recall: 80.91% - dobra pokritost vseh pešcev v sceni.

#### **Učni parametri**
Model je uporabljal adaptivno učno stopnjo, ki se je zmanjševala med treningom:
* Začetna: 0.000662.
* Končna: 0.0000596.
* Vsi parametri (pg0, pg1, pg2) so imeli enako učno stopnjo.

#### **Rezultati učenja**

![results](https://github.com/user-attachments/assets/5d589630-60d8-473d-9a5c-96084bfaf066)

### MQTT
Za povezovanje posameznih komponent sistema uporabljamo MQTT, lahek protokol za izmenjavo sporočil, ki dobro podpira asinhrono in realnočasovno komunikacijo.

Vzpostavili smo Docker MQTT broker, ki deluje kot osrednji vmesnik za pošiljanje in prejemanje podatkov med procesi, kot so detekcija, sledenje in napoved namere. Poleg tega smo razvili tudi lasten Docker image, ki deluje kot posredovalec in skrbi za zanesljivo komunikacijo med komponentami – tako lokalno kot v oblačnem okolju.

**Komponente, povezane prek MQTT**:
- videofeed – simulira kamero v živo in pošilja video okvirje (frame-e),
- server – prejme slike, jih obdela (detekcija, sledenje, analiza) in vrne rezultate,
- output – prikazuje obdelane slike in podatke o pešcih.


#### Monitoring in metrike

Za spremljanje delovanja sistema smo vključili Prometheus za zbiranje podatkov in Grafano za vizualizacijo. Na nadzorni plošči smo definirali ključne metrike, ki omogočajo vpogled v učinkovitost ter delovanje posameznih komponent, kakor tudi splošno statistiko:

*Kvantitativne metrike*:
- avg_detected_people_per_frame: povprečno število zaznanih oseb na sliko
- avg_track_duration: povprečen čas, koliko časa je osebi sledeno (v okvirjih)
- cur_crossing_prediction_accuracy: trenutna točnost modela za predikcijo namere prečkanja
- cur_detected_people_on_frame: trenutno število oseb v trenutnem okvirju
- num_actual_crossings: število dejanskih prečkanj sredinske osi (kot indikator dejanskega vedenja)

![image](https://github.com/user-attachments/assets/550e4a59-4dfb-4905-8753-841a08eec776)


*Časovne metrike*:

- avg_detection_time: povprečen čas zaznave oseb na okvir
- avg_tracking_time: povprečen čas določitve identitete posamezniku v gibanju
- avg_pose_time: povprečen čas izračuna poz za zaznane osebe
- avg_intent_time: povprečen čas, potreben za napoved namere prečkanja

![image](https://github.com/user-attachments/assets/5401209b-eca8-4c42-aeb4-e75af583fbc6)


### CI/CD

Za zagotavljanje stabilnosti in avtomatizacijo razvoja smo vzpostavili osnovni CI/CD sistem z uporabo GitHub Actions.

#### Testiranje

Implementirali smo štiri avtomatske teste, ki preverjajo osnovno delovanje aplikacije:
- *Preverjanje GUI elementov* za videoFeed in output, vključno z gumbi, platnom in metodami.
- *Test pošiljanja okvirjev* iz videoFeed v strežnik (simulirano z umetnim okvirjem).
- *Test obdelave povratnih MQTT sporočil* – preverimo prikaz anotiranih slik, napovedi in statistike.
- *Robustnost prenosa podatkov* – preverimo, da ni napak pri komunikaciji med komponentami.

Testi se izvajajo preko GitHub Actions, pri čemer mora biti vsak build uspešen na vejah dev in main.


#### Veje in integracija

CI/CD proces je nastavljen za dve glavni veji:
- *dev*: razvojna veja, kjer se izvajajo testi in preverjanja brez sprostitve v produkcijo.
- *main*: stabilna veja, kjer so testi strožji; šele po uspešnem buildu in vseh testih se omogoči nadaljnja obdelava ali deploy.

Build proces vključuje naslednje korake:
- kloniranje kode in nastavitev okolja (Python 3.10),
- namestitev vseh odvisnosti (vključno s podporo za tkinter),
- preverjanje prisotnosti requirenments.txt in nameščanje paketov,
- izvajanje enotnih testov z pytest,
- avtomatsko preverjanje uspešnosti builda na veji dev.