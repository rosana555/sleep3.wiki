## Namestitev na osebni računalnik

### Pridobitev projekta

Pod releases se izbere poljubni release ter se naloži izvorna koda.

### Namestitev Python in pip
Če še na računalniku ni nameščen Python ter pip, ga je potrebno inštalirati z naslednjim ukazom:

**LINUX:**

`sudo apt install python3 python3-pip python3-venv`

**WINDOWS:**

[Povezava za Python](https://www.python.org/downloads/)

### Priprava razvojnega okolja (Pycharm)

Potrebno je dodati konfiguracije za zagon, posamezno za vsako skripto.

**Videofeed:**

Dodamo skripto na lokaciji input/videoFeed.py ter interpreter (po možnosti nov interpreter):

![image](https://github.com/user-attachments/assets/930a2645-0e28-49a3-baa1-9c410eeaf8ed)


**Server:**

Enako storimo za server, skripta na lokaciji server/tempServer/serverRoutine.py (POZOR! doda se skripta serverRoutine.py in NE server.py):

![image](https://github.com/user-attachments/assets/6be87dcc-e2d7-4721-91d9-0c5ff354d7c6)


**Output:**

Na koncu pa še enako za output, skripta na lokaciji output/output.py:

![image](https://github.com/user-attachments/assets/65d77ab5-d0ad-46d0-afb4-19ab190b2b77)


### Namestitev MQTT broker-ja

V direktoriju sleep3_broker se nahaja konfiguracija za  MQTT broker. Za vzpostavitev odrpi direktorij v ukazni vrstici ter zaženi ukaz:

`docker-compose up -d`

Če se želiš povezati med več računalniki, boš moral uporabiti kakšen VPN kot je Zerotier. Zapomni si IP naslov od kje se zaganja broker za kasneje.

### Namestitev requirenments.txt

Za uspešno delovanje je potrebna inštalacija določenih knjižnic, za to je potrebno v python interpreter-ju za videofeed ter output zagnati naslednji ukaz:
`pip install -r requirenments.txt`

### Navodila za vzpostavitev server-ja

Po vseh datotekah je potreben popravek  IP naslova (na naslov na katerem je MQTT broker). Po tem se lahko zaženeje vse zagonske ("run") konfiguracije.

![image](https://github.com/user-attachments/assets/ce0af9ab-e483-4bc1-bdd5-d87832c3f8f1)
