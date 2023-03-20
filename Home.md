# 1.UVOD
## 1.1 Svrha
Svrha ove dokumentacije je prikaz faze specifikacije korisničkih zahtjeva i faze dizajna softverskog sustava. Specifikacija zahtjeva izrađena je prema korisničkim zahtjevima dostavljenih od strane vlasnice obrta za usluge čišćenja. Ova dokumentacija služit će kao orijent programerima koji će napraviti softversko rješenje, dizajnerima koji će implementirati dizajn za aplikaciju te testerima koji će testirati aplikaciju.
## 1.2 Opseg
Vlasnica obrta  rasporede čišćenja trenutno evidentira u exel tablicama i ručno upisivanje podataka o klijentu u bilježnicu. Nakon što vlasnica kreira raspored svakom zaposleniku javlja koje usluge, u koje vrijeme, i gdje treba izvršiti posao. Međutim zbog niza problema i nedostataka vlasnica želi prijeći na određeni softver koji bi joj olakšao posao. Neki od problema su: radnje se teško automatiziraju, kriva procjena vremena za čišćenje, prilagodba u slučaju neke izmjene, nepostojane evidencije o slobodnim terminima i zaposlenicima.
Zbog niza određenih problema predlaže se kreiranje softvera Cleaning tool koji bi zamijenio upisivanje klijenta u exel tablice te jednostavnije kreiranje tjednog rasporeda. Softver će također imati sljedeće funkcionalnosti: uvid u trenutne zaposlene, evidenciju trenutnih klijenata, pretraživanje slobodnih termina i zaposlenika. Radi se u potpunosti  novom softveru koji bi vlasnici obrta za čišćenje olakšalo posao.
## 1.3 Reference
“830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
## 1.4 Struktura dokumenta
* U  drugom poglavlju prikazan je opis sofverskog rješenja , karakteristike korisnika, perspektiva proizvoda i ograničenja te pretpostavke i ovisnosti
* U trećem poglavlju deifinirani su funkcionalni zahtjevi za softversko rješenje
* U četvrtom poglavlju definirani su nefukcionalni zahtjevi za softversko rješenje
* U petom poglavlju prikazane su skice grafičkog poglavlja
## 2. Općeniti opis
## 2.1 Perspektiva proizvoda
Cleaning tool napravljen je kao softversko rješenje koja je zamjena za postojeći sustav (izrada rasporeda za zaposlenike u exel tablici i zapisivanje podataka o klijentima u bilježnicu). Nije previđena interakcija s drugim sustavima, a  softversko rješenje će se izvoditi na računalu ili mobitelima. Koristit će se i baza podataka u kojoj će se upisivati podatka klijent. Cleaning tool nema potrebu korištenja hardverskih ili komunikacijskih tehnologija. 
## 2.2 Ograničenja
Softvere Cleaning tool radi s privatnim podacima klijentima koji su podloži GDPR odredbama, stoga je potrebno odrediti tko ima pristup takvim podacima. Vlasnica nema ograničenja, a zaposlenici vide samo svoj raspored. Današnje karakteristike Hardvera su dovoljne za rad softvera.
## 2.3 Pretpostavke i ovisnosti
Pretpostavlja se u vremenskom razdoblju izrade sofvera Cleaning Tool neće biti izmjena zahtjeva koje bi izazvala premjene softverskog rješenja. Ukoliko se pronađe bolje i ostvarivo rješenje onda će biti izmjena zahtjeva.
# 3. Specifični funkcionalni zahtjevi
## 3.1 Funkcionalni zahtjevi
## Testna Tablica

Identifikator|FZ-1
-|-
Zahtjev | Sustav će dopustiti pristup podacima samo autentificiranim korisnicima
Obrazloženje | Cleaning tool mora ograničiti pristup osjetljiv podacima klijenata (lokacija, vrijeme čišćenja, fotografije) tako da ih samo ovlaštene osove(vlasnica i zaposlenici u obrtu za čišćenje) smiju unositi i čitati.
Način provjerene | Upis ispravnih korisničkih podataka treba realizirati uspješnom autentikacijom i omogućiti korisniku rad u sustavi. U slučaju neispravnih korisničkih podataka autentifikacija treba biti neuspješna i onemogućit će korisniku rad u sustavu.
Priroitet[1-5] | 1
Izvor | Vlasnica obrta

Identifikator|FZ-2
-|-
Zahtjev | Sustav će omogućiti ručni unos podataka o klijentu u sustav.
Obrazloženje | Vlasnica želi imati omogućen unos podataka (vrstu usluge, termin obavljanja usluge, njihove kontakt podatke, lokacija) o klijentu u sustav.
Način provjerene | Ručno uneseni klijent treba biti trajno zapisan i vidljiv u sustavu ili uz pomoć FZ-9.
Priroitet[1-5] | 1
Izvor | Vlasnica obrta

Identifikator|FZ-3
-|-
Zahtjev | Sustav će omogućiti dodjelu zadataka zaposlenicima
Obrazloženje | Vlasnica želi imati mogućnost dodjele zadatak zapeslenicima te se automatski kraira raspored za svakog zaposlenika. 
Način provjerene | Sustav prikazuje popis testnih podataka ili uz pomoć FZ-12.
Priroitet[1-5] | 1
Izvor | Vlasnica obrta

Identifikator|FZ-4
-|-
Zahtjev | Sustav će omogućiti izmjenu zadataka zaposlenicima
Obrazloženje | Zbog mogućnosti greške, promjene podataka klijenta ili drugih razloga, vlasnici moraju biti u mogućnosti mjenjati podatke.
Način provjerene | Sustav prikazuje popis testnih podataka.
Priroitet[1-5] | 1
Izvor | Vlasnica obrta

Identifikator|FZ-5
-|-
Zahtjev | Sustav će omogućiti automatsko slanje podsjetnika klijentima dan prije dogovorene usluge.
Obrazloženje | Vlasnica želi imati mogućnost automatsko slanje podsjetnika klijentu dan prije dogovorene usluge kako bi sustav podsjetio klijenta za održavanje određene usluge 
Način provjerene | Unjeti testni podatak nakon čega softvere treba poslati obavjest.
Priroitet[1-5] | 3
Izvor | Vlasnica obrta

Identifikator|FZ-6
-|-
Zahtjev | Sustav će omogućiti pretragu slobodnih termina
Obrazloženje | Vlasnica želi mogućnost u aplikaciji prikaz slobodni termina kako nebi došlo do preklapanjem s drugim terminima. 
Način provjerene | Nakon unosa testnih podataka vidljivo je koje su termini slobodni, a koji zauzeti.
Priroitet[1-5] | 2
Izvor | Vlasnica obrta

Identifikator|FZ-7
-|-
Zahtjev | Sustav će omogući zaposlenicima prijavu početka rada
Obrazloženje | Kada zaposlenici započnu sa obavljanje usluge prijavit će se za početak rada, kako bi mjerilo vrijeme potrebno za obavljanje određene usluge.
Način provjerene | Unjeti testne podatke.
Priroitet[1-5] | 5
Izvor | Vlasnica obrta

Identifikator|FZ8
-|-
Zahtjev | Sustav će omogućiti zaposnicima prijavu kraja rada
Obrazloženje | Kada zaposlenici završe obavljanje uslege prijavit će kraj rada, kako bi mjerilo potrebno vrijeme za obavljanje određene usluge.
Način provjerene | Unjeti testne podatke.
Priroitet[1-5] | 5
Izvor | Vlasnica obrta

Identifikator|FZ-9
-|-
Zahtjev | Sustav će omogućiti prikaz podataka trenutnih klijenata.
Obrazloženje | Vlasnica želi imati evidenticu svojih trenutnih klijenta, njihove kontakt podatke i lokaciju na kojoj se obavlja usluga. 
Način provjerene | Sustav prikazuje popis testnih podataka.
Priroitet[1-5] | 3
Izvor | Vlasnica obrta

Identifikator|FZ-10
-|-
Zahtjev | Sustav će omogućiti statistiku rada zaposlenika
Obrazloženje | Vlasnica želi imati mogućnost praćenje rada i napretka zaposlenika.
Način provjerene | Sustav treba prikazati stastistiku o radu zaposlenika, iz testnih podataka.
Priroitet[1-5] | 4
Izvor | Vlasnica obrta

Identifikator|FZ-11
-|-
Zahtjev | Sustav će omogućiti izradu izvještaja obavljenih svih usluga u zadnjih godinu dana.
Obrazloženje | Vlasnica želi imati mogućnost izrade izvještaja za obavljene usluge u zadnjh godinu dana kako bi vidjela za koje uslugu se klijenti najviše odluče.
Način provjerene | Sustav prikazu izvještaj testnih podataka.
Priroitet[1-5] | 4
Izvor | Vlasnica obrta

Identifikator|FZ-12
-|-
Zahtjev | Sustav će omogućiti prikaz trenutnih radnika.
Obrazloženje | Vlasnica želi imati evidenciju svojih trenutnih zaposlenika.
Način provjerene | Sustav prikazuje popis testnih podataka.
Priroitet[1-5] | 2
Izvor | Vlasnica obrta





















