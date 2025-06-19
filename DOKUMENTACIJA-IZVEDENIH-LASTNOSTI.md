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

### CI/CD
