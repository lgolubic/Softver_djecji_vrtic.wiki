## Opis problemske domene
  &nbsp;&nbsp;&nbsp;&nbsp; Mali privatni dječji vrtić trenutno se suočava s izazovima u upravljanju podacima zbog neučinkovitog sustava temeljenog na papirnatim dokumentima i Excel tablicama. Ovakav pristup otežava brzo pretraživanje, ažuriranje podataka i praćenje ključnih informacija o djeci i zaposlenicima. Kako bi se povećala učinkovitost rada, vrtić želi implementirati specijaliziranu desktop aplikaciju koja će omogućiti digitalizaciju i automatizaciju administrativnih procesa. 

  &nbsp;&nbsp;&nbsp;&nbsp; Aplikacija treba podržati različite razine pristupa za korisnike. Ravnateljica vrtića imat će potpuni pristup svim funkcionalnostima, dok će odgojiteljice imati ograničene ovlasti fokusirane na upravljanje podacima vezanim uz njihove odgojne skupine. Sustav će omogućiti sigurno pohranjivanje i upravljanje osobnim podacima djece i zaposlenika. 

  &nbsp;&nbsp;&nbsp;&nbsp; Ključni poslovni procesi u vrtiću uključuju upravljanje upisima djece, raspoređivanje djece po skupinama prema dobi, evidenciju dolazaka, planiranje odgojno-obrazovnih aktivnosti te financijsko upravljanje. Vrtić organizira djecu u četiri dobne skupine: jasličku (1-3 godine), mlađu (3-4 godine), srednju (4-5 godina) i stariju skupinu (6-7 godina). Svaka skupina ima definiran maksimalni kapacitet koji se ne smije prekoračiti: jaslička skupina može primiti do 12 djece, mlađa do 14, srednja do 16, a starija do 20 djece. 

  &nbsp;&nbsp;&nbsp;&nbsp; Proces upisa djece započinje prikupljanjem prijava za novu pedagošku godinu, nakon čega se prijave rangiraju prema ostvarenom broju bodova na natječaju. Djeca s najviše bodova upisuju se u odgovarajuće skupine prema dobi i raspoloživim mjestima, dok ostala djeca ostaju na listi čekanja do oslobođenja mjesta ili brisanja s liste. Za pedagošku godinu 2025/2026. već su definirani kapaciteti slobodnih mjesta po skupinama. 

  &nbsp;&nbsp;&nbsp;&nbsp; Financijsko upravljanje uključuje generiranje računa za roditelje prema definiranom cjeniku. Cijena usluge varira ovisno o dobi djeteta, trajanju boravka i posebnim potrebama. Za jaslice, cijena redovitog 10-satnog boravka iznosi 119 EUR, dok za djecu s teškoćama u razvoju koja borave do 6 sati cijena iznosi 92 EUR. Za ostale skupine, cijena 10-satnog boravka je 92 EUR, odnosno 66 EUR za djecu s teškoćama u razvoju. Roditeljima se odobrava umanjenje računa od 1 EUR po danu za dane kada dijete zbog bolesti nije prisutno u vrtiću. 

  &nbsp;&nbsp;&nbsp;&nbsp; Odgojiteljice svakodnevno prate napredak djece kroz bilješke, planiraju mjesečne aktivnosti i prate njihovu realizaciju. Njihova je odgovornost i evidencija dolazaka djece, koja služi kao osnova za obračun umanjenja cijene usluge. Također, odgojiteljice održavaju komunikaciju s roditeljima putem e-mail obavijesti o planiranim aktivnostima i događajima u vrtiću. 

  &nbsp;&nbsp;&nbsp;&nbsp; Ravnateljica, kao glavna administratorica sustava, upravlja podacima o zaposlenicima, dodjeljuje im uloge (odgojiteljica, spremačica, kuharica i sl.) i definira raspored njihovog rada. Ona također ima pregled svih podataka o djeci, mogućnost filtriranja prema različitim kriterijima i uvid u statistiku popunjenosti skupina. 

  &nbsp;&nbsp;&nbsp;&nbsp; Implementacija novog informacijskog sustava omogućit će vrtiću učinkovitije upravljanje podacima, olakšati svakodnevne administrativne procese i poboljšati komunikaciju između vrtića i roditelja, što će u konačnici rezultirati kvalitetnijom uslugom i zadovoljnijim korisnicima.

## 1. UVOD
### 1.1. Svrha
&nbsp;&nbsp;&nbsp;&nbsp; Svrha ovog dokumenta je definiranje i specificiranje zahtjeva potrebnih za implementaciju nove desktop aplikacije za upravljanje podacima malog privatnog dječjeg vrtića, koja će zamijeniti trenutni sustav vođenja evidencije putem papirnatih dokumenata i Excel tablica. Dokument detaljno opisuje funkcionalnosti aplikacije, module za upravljanje podacima o djeci i zaposlenicima, postupke upisa i raspoređivanja djece po skupinama, sustav naplaćivanja usluga, kao i različite razine pristupa i ovlasti korisnika.

&nbsp;&nbsp;&nbsp;&nbsp; Dokument je namijenjen razvojnom timu radi razumijevanja potreba i zahtjeva klijenta te definiranja tehničkih specifikacija za razvoj softverskog rješenja, testerima za provjeru ispunjenja zahtjeva, ravnateljici i odgojiteljicama vrtića kako bi bile upoznate s funkcionalnostima aplikacije i načinima njenog korištenja, te projektnom menadžeru za planiranje resursa, vremena i troškova implementacije.

&nbsp;&nbsp;&nbsp;&nbsp; Aplikacija će omogućiti učinkovito upravljanje administrativnim procesima vrtića, što će rezultirati povećanjem produktivnosti zaposlenika, boljom organizacijom rada, preciznim praćenjem financija i unaprjeđenjem komunikacije s roditeljima. Implementacijom ovog sustava, vrtić će ostvariti digitalnu transformaciju svog poslovanja u skladu sa suvremenim standardima upravljanja predškolskim ustanovama.

&nbsp;&nbsp;&nbsp;&nbsp; Struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications, prilagođenom specifičnim potrebama ovog projekta.

### 1.2. Opseg
&nbsp;&nbsp;&nbsp;&nbsp; Problemska domena kojom se aplikacija bavi je digitalizacija i automatizacija administrativnih procesa u malom privatnom dječjem vrtiću kroz uvođenje cjelovitog informacijskog sustava. Ovo rješenje primarno će se koristiti u kontekstu upravljanja podacima o djeci i zaposlenicima, provođenja procesa upisa, evidencije dolazaka, planiranja aktivnosti te upravljanja financijama vrtića.

&nbsp;&nbsp;&nbsp;&nbsp; Softversko rješenje nazvali smo "Tiny Explorers" te je riječ o potpuno novom softverskom rješenju, namijenjenom povećanju učinkovitosti rada vrtića i unaprjeđenju komunikacije s roditeljima. Aplikacija će zamijeniti postojeći sustav vođenja evidencije putem papirnatih dokumenata i Excel tablica, što će značajno olakšati pretraživanje i upravljanje podacima.

&nbsp;&nbsp;&nbsp;&nbsp; Softver će omogućiti ravnateljici vrtića upravljanje podacima o djeci (pregled, dodavanje, ažuriranje, brisanje), upravljanje dječjim skupinama i raspoređivanje djece, vođenje procesa upisa za pedagošku godinu 2025/2026, upravljanje podacima o zaposlenicima i njihovim radnim rasporedom, te generiranje računa za roditelje prema definiranom cjeniku. Odgojiteljicama će biti omogućen pregled popisa djece u njihovoj skupini, dodavanje bilješki o napretku svakog djeteta, unos i praćenje realizacije mjesečnih planova aktivnosti, slanje obavijesti roditeljima putem e-maila, te evidencija dolazaka djece koja služi kao osnova za izračun umanjenja cijene zbog izostanaka.

&nbsp;&nbsp;&nbsp;&nbsp; Softver neće podržavati kompleksnije financijske operacije poput vođenja cjelokupnog knjigovodstva vrtića, upravljanje inventarom i nabavom, niti će omogućavati direktnu komunikaciju s roditeljima kroz aplikaciju (već samo putem e-maila). Također, softver nije namijenjen praćenju pedagoškog programa i ishoda učenja, već se primarno fokusira na administrativne procese.

&nbsp;&nbsp;&nbsp;&nbsp; Od softverskog rješenja očekujemo da će se povećati produktivnost zaposlenika kroz brži pristup potrebnim informacijama, poboljšati točnost evidencije podataka i financijskih izračuna, olakšati proces upisa nove djece, omogućiti bolji pregled raspoloživih kapaciteta po skupinama te osigurati pravovremeno informiranje roditelja o aktivnostima u vrtiću. Sve navedeno trebalo bi rezultirati kvalitetnijom uslugom vrtića i većim zadovoljstvom korisnika.


### 1.3. Definicije, akronimi i skraćenice
  * Ravnateljica- stručna osoba odgovorna za cjelokupno upravljanje vrtićem, uključujući administraciju, zaposlenike, upise i financije; ima najviše ovlasti u aplikaciji

* Odgojiteljica- stručna osoba koja radi direktno s djecom u odgojno-obrazovnoj skupini; ima ograničene ovlasti u aplikaciji, fokusirane na svoju skupinu

* Dijete- polaznik dječjeg vrtića

* TUR (Teškoće u razvoju)- oznaka za dijete s posebnim potrebama ili teškoćama u razvoju, može utjecati na uvjete boravka i cijenu

* Skupina- organizacijska jedinica unutar vrtića koja okuplja djecu slične dobi (jaslička, mlađa, srednja, starija)

* Kapacitet skupine- maksimalan broj djece koji se može upisati u određenu skupinu

* Upisna lista – popis djece prijavljene za upis u akademsku godinu

* Lista čekanja- popis djece koja čekaju slobodno mjesto u vrtiću

* Račun- dokument koji se izdaje roditeljima za plaćanje usluga vrtića

* Plan aktivnosti- mjesečni plan odgojno-obrazovnih aktivnosti, izleta i događanja koje pripremaju odgojiteljice

* Obavijest roditeljima – informacija koju odgojiteljice šalju roditeljima putem e-maila o važnim događanjima u vrtiću

* Evidencija dolazaka – sustav praćenja prisutnosti djece u vrtiću radi korekcije plaćanja

* Napomena- dodatna informacija ili bilješka vezana uz dijete (npr. napredak, specifične potrebe)

* Ovlast- razina pristupa i mogućnosti korištenja funkcionalnosti aplikacije dodijeljena korisniku (npr. ravnateljici, odgojiteljici)

* EUR- službena valuta za izražavanje cijena usluga vrtića


### 1.4. Reference
1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841 

### 1.5. Struktura dokumenta
&nbsp;&nbsp;&nbsp;&nbsp; U poglavlju 2 stavljamo aplikaciju Tiny Explorers u kontekst i detaljno opisujemo trenutno stanje u dječjem vrtiću, izazove s kojima se suočavaju zbog vođenja evidencije putem papirnatih dokumenata i Excel tablica te potrebu za digitalnom transformacijom. Opisujemo interakciju s korisnicima (ravnateljicom, odgojiteljicama i neizravno roditeljima), a zatim na sažet način opisujemo osnovne funkcije koje će Tiny Explorers izvršavati, karakteristike korisnika koji će koristiti softver te ograničenja koja mogu utjecati na sam razvoj softverskog rješenja.

&nbsp;&nbsp;&nbsp;&nbsp; U poglavlju 3 definiramo funkcionalne zahtjeve za aplikaciju Tiny Explorers na onoj razini detalja koja je dovoljna dizajnerima i programerima da započnu s osmišljavanjem i implementacijom rješenja te testerima da osmisle testne slučajeve. Zahtjevi su organizirani prema korisničkim ulogama (ravnateljica i odgojiteljice) i ključnim modulima (upravljanje podacima o djeci, upravljanje upisima, upravljanje skupinama, upravljanje zaposlenicima, financije, planiranje aktivnosti, evidencija dolazaka i komunikacija s roditeljima). Za svaki funkcionalni zahtjev definirat ćemo identifikator, opis, prioritet i kriterije prihvaćanja.

&nbsp;&nbsp;&nbsp;&nbsp; U poglavlju 4 definiramo nefunkcionalne zahtjeve za aplikaciju Tiny Explorers koje dizajneri i programeri trebaju uzeti u obzir prilikom osmišljavanja arhitekture, odabira implementacijskih tehnologija i pristupa. Za svaki nefunkcionalni zahtjev definirat ćemo identifikator, opis, prioritet i kriterije prihvaćanja.

&nbsp;&nbsp;&nbsp;&nbsp; U poglavlju 5 vizualiziramo način interakcije korisnika s aplikacijom Tiny Explorers na način da skiciramo grafičko korisničko sučelje. Prikazujemo modele ekrana za ključne funkcionalnosti aplikacije, uključujući prikaz popisa djece, upravljanje upisima, evidenciju dolazaka, upravljanje skupinama, generiranje računa i planiranje aktivnosti. Za svaki model ekrana detaljno opisujemo elemente korisničkog sučelja i njihovu funkcionalnost.


## 2. OPĆENITI OPIS
### 2.1. Perspektiva proizvoda

&nbsp;&nbsp;&nbsp;&nbsp; Tiny Explorers je zamišljen kao samostalno desktop softversko rješenje koje je zamjena za postojeći sustav (temeljen na papirnatim dokumentima i Excel tablicama) upravljanja podacima u dječjem vrtiću. Aplikacija predstavlja cjelovito rješenje za administrativne poslove koje će digitalizirati i automatizirati ključne procese poput upravljanja podacima o djeci i zaposlenicima, vođenja evidencije dolazaka, planiranja aktivnosti i generiranja računa.

&nbsp;&nbsp;&nbsp;&nbsp; Softversko rješenje sadržavat će klijentsku aplikaciju koja će se izvoditi na računalima ravnateljice i odgojiteljica, dok će baza podataka biti centralizirana zbog potrebe pristupa i dijeljenja podataka između ovlaštenih korisnika. Ova arhitektura omogućit će ravnateljici i odgojiteljicama istovremeni pristup i rad s aplikacijom, uz poštivanje definiranih ovlasti i ograničenja pristupa ovisno o korisničkoj ulozi.

&nbsp;&nbsp;&nbsp;&nbsp; Tiny Explorers će biti razvijen kao desktop aplikacija s intuitivnim grafičkim korisničkim sučeljem prilagođenim krajnjim korisnicima bez naprednih informatičkih znanja. Aplikacija neće zahtijevati povezivanje s drugim vanjskim sustavima, već će funkcionirati kao zatvoreno rješenje koje uključuje sve potrebne funkcionalnosti za učinkovito upravljanje procesima u dječjem vrtiću.

&nbsp;&nbsp;&nbsp;&nbsp; Sigurnost podataka bit će osigurana kroz sustav autentikacije i autorizacije koji će omogućiti pristup samo ovlaštenim korisnicima, uz različite razine pristupa ovisno o njihovoj ulozi. Podaci će se pohranjivati u relacijskoj bazi podataka. 

### 2.2. Funkcije proizvoda

Budući korisnici softverskog rješenja Tiny Explorers očekuju od softvera sljedeće mogućnosti:

* Ograničavanje pristupa podacima - sustav autentikacije i autorizacije koji omogućuje različite razine pristupa ovisno o korisničkoj ulozi (ravnateljica ili odgojiteljica)
* Upravljanje podacima o djeci - unos, pregled, ažuriranje i brisanje podataka o djeci uključujući osobne podatke, kontakte roditelja, zdravstvene informacije i bilješke o napretku
* Upravljanje dječjim skupinama - kreiranje skupina prema dobnim kategorijama, raspoređivanje djece po skupinama i praćenje popunjenosti kapaciteta svake skupine
* Vođenje procesa upisa - evidencija prijava za upis, rangiranje prema bodovima, upravljanje listom čekanja i konačni upis djece u odgovarajuće skupine
* Upravljanje podacima o zaposlenicima - unos, pregled, ažuriranje i brisanje podataka o zaposlenicima, dodjela uloga i definiranje radnog rasporeda
* Evidencija dolazaka djece - svakodnevno bilježenje prisutnosti djece u vrtiću i praćenje izostanaka zbog bolesti
* Planiranje aktivnosti - kreiranje mjesečnih planova aktivnosti, praćenje realizacije planiranih aktivnosti i evidencija posebnih događaja
* Generiranje računa - automatsko kreiranje mjesečnih računa za roditelje prema definiranom cjeniku, uz umanjenje za dane izostanka zbog bolesti
* Komunikacija s roditeljima - slanje e-mail obavijesti roditeljima o aktivnostima u skupini i drugim važnim informacijama
* Izrada izvještaja - generiranje različitih izvještaja poput popunjenosti skupina, financijskih izvještaja, evidencije dolazaka i statistike upisa


### 2.3. Karakteristike korisnika
&nbsp;&nbsp;&nbsp;&nbsp; Korisnici koji će koristiti softversko rješenje Tiny Explorers su zaposlenici dječjeg vrtića. S obzirom na različite uloge i razine ovlasti u vrtiću, dvije su glavne korisničke uloge, a to su ravnateljica i odgojiteljica.

&nbsp;&nbsp;&nbsp;&nbsp; **Ravnateljica vrtića** je glavni administrator sustava s potpunim pristupom svim funkcionalnostima aplikacije, budući da upravlja ključnim procesima i ima uvid u sve podatke. Njene primarne odgovornosti u sustavu uključuju:

* Upravljanje podacima o djeci (pregled, unos, izmjena, brisanje)
* Upravljanje dječjim skupinama i raspoređivanje djece
* Vođenje procesa upisa i upravljanje listom čekanja
* Upravljanje podacima o zaposlenicima i njihovim radnim rasporedom
* Generiranje računa za roditelje
* Pregled izvještaja i statistika

_Ravnateljica će se prijavljivati u aplikaciju s vlastitim korisničkim podacima koji joj omogućavaju najvišu razinu pristupa te posjeduje osnovnu razinu računalne pismenosti._




&nbsp;&nbsp;&nbsp;&nbsp; **Odgojiteljice** imaju ograničeni pristup sustavu, fokusiran prvenstveno na podatke vezane uz djecu u njihovoj skupini i aktivnosti koje provode. Njihove primarne odgovornosti u sustavu uključuju:
* Pregled popisa djece u svojoj skupini
* Dodavanje bilješki o napretku svakog djeteta
* Unos i praćenje realizacije mjesečnih planova aktivnosti
* Evidencija dolazaka djece
* Slanje obavijesti roditeljima putem e-maila

_Svaka odgojiteljica će se prijavljivati u aplikaciju s vlastitim korisničkim podacima koji joj omogućavaju pristup samo podacima relevantnim za njenu skupinu. Očekuje se da odgojiteljice posjeduju osnovnu razinu računalne pismenosti, koja je dovoljna za svakodnevno korištenje aplikacije._


### 2.4. Ograničenja
&nbsp;&nbsp;&nbsp;&nbsp; S obzirom da softversko rješenje Tiny Explorers podrazumijeva rad s privatnim podacima djece i njihovih roditelja, potrebno je osigurati da samo ovlaštene osobe imaju pristup navedenim podacima. Posebna pozornost mora se posvetiti zaštiti osjetljivih podataka kao što su zdravstvene informacije djece (alergije, podaci o djeci s teškoćama u razvoju) i kontakt podaci roditelja.

&nbsp;&nbsp;&nbsp;&nbsp; Aplikacija će biti razvijena kao desktop rješenje koje zahtijeva instalaciju na računalima korisnika, što znači da korisnici neće moći pristupiti podacima s mobilnih uređaja ili izvan prostorija vrtića. Važno je napomenuti da aplikacija Tiny Explorers nije zamišljena kao sustav za sveobuhvatno financijsko upravljanje vrtićem, već samo za generiranje osnovnih računa prema definiranom cjeniku. Za kompleksnije financijske operacije bit će potrebno koristiti zasebni računovodstveni program.

&nbsp;&nbsp;&nbsp;&nbsp; Od izvođača se očekuje da razvoj softverskog rješenja Tiny Explorers bude u skladu s dobrim praksama struke, uz poseban naglasak na jednostavnost korištenja i intuitivnost korisničkog sučelja, prilagođenog korisnicima s osnovnom razinom računalne pismenosti. Naručitelj ne postavlja specifična ograničenja s obzirom na metodološki pristup, alate i tehnologiju izrade, ali očekuje pouzdano rješenje koje će biti lako održavati i eventualno nadograđivati u budućnosti.

### 2.5. Pretpostavke i ovisnost
&nbsp;&nbsp;&nbsp;&nbsp; Uspješna implementacija digitalnog sustava za upravljanje dječjim vrtićem pretpostavlja postojanje adekvatne računalne opreme i internetske veze u ustanovi te barem osnovnu razinu digitalne pismenosti među korisnicima. Pretpostavlja se da će podaci uneseni u sustav biti točni i pravovremeno ažurirani, a sigurnost osobnih podataka djece i zaposlenika bit će osigurana sukladno važećim zakonima o zaštiti podataka.

&nbsp;&nbsp;&nbsp;&nbsp; Sustav upravljanja dječjim vrtićem ovisan je o važećim zakonskim regulativama vezanim uz predškolski odgoj koje mogu utjecati na kriterije upisa i organizaciju skupina. Funkcionalnost aplikacije također je ovisna o fizičkim kapacitetima vrtića, važećem cjeniku usluga te organizacijskoj strukturi ustanove koja definira uloge i ovlasti korisnika. Dugoročna održivost sustava ovisi o tehnološkom razvoju platformi na kojima je aplikacija implementirana te o promjenama u zahtjevima korisnika koje mogu proizaći iz novih poslovnih procesa.


### 2.6. Ostalo
&nbsp;&nbsp;&nbsp;&nbsp; Ostali aspekti problemske domene i budućeg softverskog rješenja za upravljanje dječjim vrtićem koje smatramo važnima uključuju modularnost sustava koja će omogućiti postupno uvođenje novih funkcionalnosti prema prioritetima vrtića. 

&nbsp;&nbsp;&nbsp;&nbsp; Posebnu pozornost potrebno je posvetiti intuitivnosti korisničkog sučelja s obzirom da dio korisnika možda nema napredne računalne vještine. Važan aspekt je i sigurnosna arhitektura koja će osigurati različite razine pristupa podacima ovisno o ulozi korisnika te zaštitu osjetljivih osobnih podataka djece te također predlažemo implementaciju sustava za automatsko sigurnosno kopiranje podataka kako bi se spriječio potencijalni gubitak informacija. 

## 3. SPECIFIČNI FUNKCIONALNI ZAHTJEVI

* 1-prvi prioritet, visoki prioritet
* 5-zadnji prioritet, najniži prioritet

### F01: Login

| **Stavka**           | **Opis** |
|----------------------|----------|
| **Identifikator**    | F01 |
| **Zahtjev**          | Sustav će omogućiti prijavu korisnika (ravnateljice ili odgojiteljice) u sustav putem korisničkog imena i lozinke. |
| **Obrazloženje**     | Prijava je osnovna sigurnosna funkcionalnost koja omogućuje autentikaciju korisnika prije pristupa osjetljivim podacima o djeci i vrtiću. Svaki korisnik dobiva jedinstveno korisničko ime i lozinku koji se povezuju s njegovom ulogom u sustavu (ravnateljica ili odgojiteljica). Ovisno o ulozi, korisnik dobiva različite razine pristupa i mogućnosti unutar aplikacije. Ravnateljica ima potpuni pristup svim funkcionalnostima, dok odgojiteljice imaju ograničeni pristup funkcijama vezanim uz njihovu skupinu. |
| **Način provjere**   | Proces provjere uključuje testiranje korisničkog sučelja za prijavu kroz koje korisnik unosi svoje podatke. Provjerava se uspješnost prijave s ispravnim i neispravnim podacima, kao i odgovarajuće poruke o greškama. Nakon uspješne prijave, potrebno je provjeriti da su dostupne samo one funkcionalnosti koje su predviđene za ulogu prijavljenog korisnika. |
| **Prioritet [1-5]**  | 1 |
| **Izvor**            | Ravnateljica vrtića |
| **Zaduženi**         | Kaja |

<p align="center">
<img src="https://github.com/user-attachments/assets/02047a09-d155-41f0-9b30-d3dea7750ef7" alt="FZ-1" width="300"/>
</p> 




### F02: Upravljanje djecom

| **Stavka**           | **Opis** |
|----------------------|----------|
| **Identifikator**    | F02 |
| **Zahtjev**          | Sustav će omogućiti ravnateljici dodavanje, ažuriranje i brisanje podataka o djeci, uključujući ime, datum rođenja, podatke o roditeljima, alergije i upisanu skupinu. |
| **Obrazloženje**     | Ravnateljica treba imati mogućnost upravljanja kompletnim podacima o djeci upisanoj u vrtić. To uključuje unos novih podataka prilikom upisa djeteta, ažuriranje postojećih podataka kada dođe do promjena (npr. kontakt podaci, alergije) i brisanje podataka kada dijete više ne pohađa vrtić. Sustav treba čuvati sljedeće podatke za svako dijete: ime i prezime, datum rođenja, imena i prezimena roditelja, kontakt podatke roditelja (broj telefona, e-mail adresa), alergije, oznaku je li dijete s teškoćama u razvoju, upisanu dječju skupinu i prostor za dodatne napomene. Ovi podaci su ključni za pravilno funkcioniranje vrtića i brigu o svakom djetetu. |
| **Način provjere**   | Testiranje uključuje provjeru svih aspekata CRUD operacija nad podacima o djeci: unos novog djeteta sa svim potrebnim podacima, izmjenu postojećih podataka, pregled detalja o pojedinom djetetu i brisanje djeteta iz sustava. Potrebno je provjeriti validaciju svih obaveznih polja i formata podataka. Također treba provjeriti da su promjene pravilno pohranjene i vidljive. |
| **Prioritet [1-5]**  | 1 |
| **Izvor**            | Ravnateljica vrtića |
| **Zaduženi**         | Lana |
<p align="center">
<img src="https://github.com/user-attachments/assets/02c77711-8d18-468f-8c11-82fa1c14aa71" alt="FZ-2" width="800"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/1f2f6a87-c378-4666-80f2-4ff71368835c" alt="FZ-2-2" width="400"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/28c1400e-41c2-4b76-9ccb-7d426eb083da" alt="FZ-2-3" width="400"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/cdc20427-99f3-4b97-8a67-08414acbe840" alt="FZ-2-4" width="400"/>
</p> 









### F03: Upravljanje skupinama

| **Stavka**           | **Opis** |
|----------------------|----------|
| **Identifikator**    | F03 |
| **Zahtjev**          | Sustav će omogućiti ravnateljici pregledavanje skupina, dodavanje djece u skupine prema dostupnim mjestima te ažuriranje i brisanje podataka o skupinama. |
| **Obrazloženje**     | Sustav treba podržati četiri osnovne dobne skupine: jaslička (1-3 godine), mlađa (3-4), srednja (4-5), starija (6-7). Svaka skupina ima definiran maksimalni kapacitet: jaslička 12 djece, mlađa 14 djece, srednja 16 djece i starija 20 djece. Ravnateljica treba imati mogućnost pregleda trenutnog stanja popunjenosti svake skupine, ažuriranja podataka o skupinama, dodavanje novih skupina i brisanje postojećih skupina. |
| **Način provjere**   | Testiranje uključuje provjeru funkcionalnosti za upravljanje skupinama: pregledavanje postojećih skupina i njihove popunjenosti, bažuriranje podataka o skupinama, dodavanje novih skupina i brisanje postojećih skupina. |
| **Prioritet [1-5]**  | 1 |
| **Izvor**            | Ravnateljica vrtića |
| **Zaduženi**         | Vili |

<p align="center">
<img src="https://github.com/user-attachments/assets/153effd1-5a5f-4749-a999-828ba8bb8f5d" alt="FZ-3" width="550"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/d40fa441-02ba-4ba6-8d50-0ef65322b389" alt="FZ-3-2" width="400"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/12877128-0bc7-465f-a9a3-5fbd17c99631" alt="FZ-3-3" width="400"/>
</p> 





### F04: Evidencija dolazaka djece

| **Stavka**           | **Opis** |
|----------------------|----------|
| **Identifikator**    | F04 |
| **Zahtjev**          | Sustav će omogućiti odgojiteljicama evidenciju dolazaka djece u skupinu, što omogućuje automatsko umanjenje računa za izostanak. |
| **Obrazloženje**     | Odgojiteljice trebaju svakodnevno evidentirati prisutnost ili odsutnost svakog djeteta u svojoj skupini. Kod evidentiranja odsutnosti, treba biti moguće označiti razlog izostanka (bolest ili drugi razlog) kako bi se umanjila cijena vrtića 1 EUR po danu izostanka. Ova evidencija služi kao temelj za izračun mjesečne cijene vrtića za svako dijete, omogućujući pravedno naplaćivanje usluge roditeljima. Sustav treba omogućiti brz i jednostavan unos podataka o prisutnosti za cijelu skupinu odjednom.|
| **Način provjere**   | Testiranje uključuje provjeru funkcionalnosti za evidentiranje dolazaka: unos prisutnosti/odsutnosti za cijelu skupinu, unos razloga izostanka i provjeru da se izostanci pravilno bilježe u sustavu. |
| **Prioritet [1-5]**  | 2 |
| **Izvor**            | Odgojiteljice vrtića |
| **Zaduženi**         | Kaja |
<p align="center">
<img src="https://github.com/user-attachments/assets/b54a04ca-14fd-4885-a1e7-2c678950ad67" alt="FZ-4" width="800"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/b775704a-ed01-4efa-aa8f-28a7fc8dbba9" alt="FZ-4-1" width="400"/>
</p> 






### F05: Generiranje računa

| **Stavka**           | **Opis** |
|----------------------|----------|
| **Identifikator**    | F05 |
| **Zahtjev**          | Sustav će izračunavati i generirati račune za roditelje, uz mogućnost umanjenja cijene za dane izostanka djeteta. |
| **Obrazloženje**     | Sustav treba omogućiti ravnateljici generiranje mjesečnih računa za roditelje prema sljedećim pravilima: cijena jaslica za redoviti 10-satni boravak je 119 EUR, a za djecu s teškoćama u razvoju koja borave do 6 sati cijena je 92 EUR. Za ostale dječje skupine (mlađa, srednja, starija) cijena 10-satnog boravka iznosi 92 EUR, a za djecu s teškoćama u razvoju 66 EUR. Kod izostanka djeteta, cijena se umanjuje za 1 EUR po danu izostanka. Sustav treba izračunati cijenu za svako dijete na temelju upisane skupine, statusa djeteta s teškoćama u razvoju i evidencije izostanaka. Generirani računi trebaju sadržavati sve potrebne podatke: ime i prezime djeteta, razdoblje za koje se plaća, osnovnu cijenu, umanjenje za izostanke i konačni iznos za plaćanje. |
| **Način provjere**   | Testiranje uključuje generiranje računa za djecu iz različitih skupina, s različitim statusima (redovni program / program za djecu s teškoćama u razvoju) i različitim brojem izostanaka. Provjerava se točnost izračuna osnovne cijene prema skupini i statusu djeteta, točnost umanjenja za izostanke i ispravnost konačnog iznosa. Također se provjerava i formatiranje generiranog računa i prisutnost svih potrebnih podataka. |
| **Prioritet [1-5]**  | 2 |
| **Izvor**            | Ravnateljica vrtića |
| **Zaduženi**         | Lana |
<p align="center">
<img src="https://github.com/user-attachments/assets/a9a57bbf-21f3-4ee0-9231-948779f07daa" alt="FZ-5" width="550"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/2017da7f-5135-4df1-9c5b-ec59dcdc46f3" alt="FZ-5-2" width="900"/>
</p> 






### F06: Upravljanje zaposlenicima

| **Stavka**           | **Opis** |
|----------------------|----------|
| **Identifikator**    | F06 |
| **Zahtjev**          | Sustav će omogućiti ravnateljici pregledavanje, ažuriranje i brisanje podataka o zaposlenicima te dodjeljivanje uloga i smjena rada. |
| **Obrazloženje**     | Ravnateljica treba imati mogućnost upravljanja svim podacima o zaposlenicima vrtića. To uključuje unos novih zaposlenika sa svim relevantnim osobnim i profesionalnim podacima, ažuriranje postojećih podataka, dodjelu uloga (odgojiteljica, spremačica, kuharica i dr.) te brisanje podataka o zaposlenicima koji više ne rade u vrtiću. Osim toga, ravnateljica treba imati mogućnost kreiranja i upravljanja rasporedom rada zaposlenika, što uključuje definiranje smjena, zamjena i godišnjih odmora. |
| **Način provjere**   | Testiranje uključuje provjeru svih aspekata upravljanja zaposlenicima: unos novog zaposlenika sa svim potrebnim podacima, izmjenu postojećih podataka, dodjelu različitih uloga, brisanje zaposlenika iz sustava te kreiranje i izmjenu rasporeda rada. Potrebno je provjeriti da su sve promjene pravilno pohranjene u bazi podataka i odmah vidljive nakon ažuriranja. |
| **Prioritet [1-5]**  | 2 |
| **Izvor**            | Ravnateljica vrtića |
| **Zaduženi**         | Vili |

<p align="center">
<img src="https://github.com/user-attachments/assets/5ff88729-973e-4fc2-8ae1-fb043548f592" alt="FZ-6" width="550"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/c2e8f70d-6a40-499c-97e5-d01e6f66a6c6" alt="FZ-6-2" width="400"/>
</p> 

<p align="center">
<img src="https://github.com/user-attachments/assets/e28526ac-15fa-4cfe-8da2-40e10d692a13" alt="FZ-6-3" width="400"/>
</p> 

<p align="center">
<img src="https://github.com/user-attachments/assets/f115fbeb-eb2b-402f-991b-900d54b7349b" alt="FZ-6-4" width="550"/>
</p> 




### F07: Bilješke o napretku djece

| **Stavka**           | **Opis** |
|----------------------|----------|
| **Identifikator**    | F07 |
| **Zahtjev**          | Sustav će omogućiti odgojiteljicama unos i pregledavanje bilješki o napretku djece u skupini. |
| **Obrazloženje**     | Odgojiteljice trebaju imati mogućnost unosa bilješki o napretku i razvoju svakog djeteta u svojoj skupini. Ove bilješke trebaju biti kronološki organizirane i mogu se odnositi na različite aspekte razvoja djeteta: motorički razvoj, kognitivni razvoj, socijalizacija, jezični razvoj, kreativnost i dr. Odgojiteljice trebaju moći pregledavati sve prethodne bilješke za svako dijete kako bi pratile njegov razvoj kroz vrijeme. Bilješke služe kao temelj za praćenje napretka djeteta, za planiranje individualnog pristupa i kao osnova za razgovore s roditeljima. Sustav treba omogućiti unos detaljnih zapisa koji mogu uključivati i posebna postignuća ili izazove u razvoju djeteta. |
| **Način provjere**   | Testiranje uključuje unos novih bilješki za odabrano dijete, pregled povijesti bilješki za pojedino dijete te filtriranje bilješki prema djetetu ili kategoriji razvoja. Potrebno je provjeriti da su sve unesene bilješke pravilno pohranjene i kronološki prikazane. |
| **Prioritet [1-5]**  | 3 |
| **Izvor**            | Odgojiteljice vrtića |
| **Zaduženi**         | Vili |

<p align="center">
<img src="https://github.com/user-attachments/assets/a681bdd2-295d-489a-afee-018eeb7e37e0" alt="FZ-7" width="550"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/be73607b-8bd9-47a9-a008-c232b35a04ca" alt="FZ-7" width="550"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/9149918e-b734-45f6-8bf5-978085ad452a" alt="FZ-7-3" width="550"/>
</p> 






### F08: Planiranje aktivnosti

| **Stavka**           | **Opis** |
|----------------------|----------|
| **Identifikator**    | F08 |
| **Zahtjev**          | Sustav će omogućiti odgojiteljicama unos plana aktivnosti te označavanje realiziranih stavki. |
| **Obrazloženje**     | Odgojiteljice trebaju imati mogućnost kreiranja plana aktivnosti za svoju skupinu. Plan može uključivati svakodnevne odgojno-obrazovne aktivnosti (učenje boja, brojeva, slova, godišnjih doba, životinja), kreativne radionice (izrada kostima, crtanje, modeliranje), tematske aktivnosti vezane uz blagdane ili godišnja doba, te posebne događaje poput poludnevnih izleta, predstava ili roditeljskih sastanaka. Za svaku aktivnost treba biti moguće definirati naziv, opis, planirani datum izvođenja i potrebne materijale. Nakon što je aktivnost provedena, odgojiteljica treba moći označiti je kao realiziranu, uz mogućnost dodavanja komentara o uspješnosti provedbe. |
| **Način provjere**   | Testiranje uključuje kreiranje plana aktivnosti, dodavanje različitih vrsta aktivnosti u plan, označavanje aktivnosti kao realiziranih, dodavanje komentara o provedbi te pregled i filtriranje aktivnosti prema vrsti i statusu (realizirano/nerealizirano). Potrebno je provjeriti da su svi elementi plana pravilno pohranjeni i prikazani. |
| **Prioritet [1-5]**  | 3 |
| **Izvor**            | Odgojiteljice vrtića |
| **Zaduženi**         | Lana |

<p align="center">
<img src="https://github.com/user-attachments/assets/f72ab1dc-21e4-4a12-9f3f-6375ec67cf58" alt="FZ-8-1" width="1000"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/d0d41ca3-4676-451c-8c35-ba66bdd5f627" alt="FZ-8" width="550"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/322cc9e0-dd23-49d9-ab4b-bdb5f5be62a6" alt="FZ-8-2" width="550"/>
</p> 










### F09: Slanje obavijesti roditeljima

| **Stavka**           | **Opis** |
|----------------------|----------|
| **Identifikator**    | F09 |
| **Zahtjev**          | Sustav će omogućiti odgojiteljicama slanje e-mail obavijesti roditeljima o aktivnostima i događajima u skupini. |
| **Obrazloženje**     | Odgojiteljice trebaju imati mogućnost slanja različitih vrsta obavijesti roditeljima putem e-maila. Obavijesti mogu biti informativne (o redovnim aktivnostima u skupini), organizacijske (o potrebnim materijalima, odjeći za izlete), o posebnim događajima (predstave, izleti, priredbe) ili pozivi na roditeljske sastanke. Sustav treba omogućiti slanje obavijesti svim roditeljima ili onima čija djeca pohađaju određenu skupinu. Obavijesti trebaju sadržavati primatelja, naziv, opis i datum. Sustav treba čuvati povijest poslanih obavijesti s informacijama o primateljima i vremenu slanja. |
| **Način provjere**   | Testiranje uključuje kreiranje novih obavijesti različitih vrsta, odabir primatelja (roditelji iz određene skupine, svi roditelji), slanje obavijesti, provjeru isporuke na e-mail adrese primatelja i pregled povijesti poslanih obavijesti. Potrebno je provjeriti da su sve poslane obavijesti pravilno formatirane i da sadrže sve potrebne informacije. |
| **Prioritet [1-5]**  | 3 |
| **Izvor**            | Odgojiteljice vrtića |
| **Zaduženi**         | Kaja |

<p align="center">
<img src="https://github.com/user-attachments/assets/12f2e1d7-3923-486e-ad20-f8ff91470200" alt="FZ-9" width="650"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/0f5d8dad-609a-4f00-be95-cff194177d77" alt="FZ-9-1" width="650"/>
</p> 





### F10: Prikaz statističkih podataka

| **Stavka**           | **Opis** |
|----------------------|----------|
| **Identifikator**    | F10 |
| **Zahtjev**          | Sustav će omogućiti ravnateljici generiranje statističkih izvještaja o upisima, dolascima djece i popunjenosti skupina. |
| **Obrazloženje**     | Ravnateljica treba imati pristup različitim statističkim podacima i izvještajima koji pomažu u donošenju odluka i planiranju resursa. To uključuje izvještaje o trenutnoj popunjenosti skupina (broj upisane djece, broj slobodnih mjesta), statistiku dolazaka djece (prosječna prisutnost po mjesecima u skupinama) te izvještaje o strukturi upisane djece (broj djece s teškoćama u razvoju, broj djece s alergijama). Izvještaji trebaju biti dostupni za pregled na ekranu te izvoz u PDF ili Excel format. |
| **Način provjere**   | Testiranje uključuje provjeru točnosti prikazanih podataka u izvještaju usporedno s podacima u sustavu te njihov izvoz u različite formate. |
| **Prioritet [1-5]**  | 4 |
| **Izvor**            | Ravnateljica vrtića |
| **Zaduženi**         | Vili |

<p align="center">
<img src="https://github.com/user-attachments/assets/54393090-a8d8-45fb-bb54-c152f2760721" alt="FZ-10" width="400"/>
</p> 

<p align="center">
<img src="https://github.com/user-attachments/assets/2e781642-ca4c-4ca9-81e9-af17f8aa60ff" alt="FZ-10-2" width="400"/>
</p> 

<p align="center">
<img src="https://github.com/user-attachments/assets/1d1b74fd-09a9-4a65-a357-25872fe9ee61" alt="FZ-10" width="400"/>
</p> 




### 3.1. Dinamika realizacije zahtjeva

U inicijalnoj verziji softvera bit će realizirani samo zahtjevi s najvišim prioritetom (prioritet 1). To uključuje:

* **F01** - Sustav će omogućiti prijavu korisnika (ravnateljice ili odgojiteljice) u sustav putem korisničkog imena i lozinke.
* **F02** - Sustav će omogućiti ravnateljici dodavanje, ažuriranje i brisanje podataka o djeci, uključujući ime, datum rođenja, podatke o roditeljima, alergije i upisanu skupinu.
* **F03** - Sustav će omogućiti ravnateljici pregledavanje skupina, dodavanje djece u skupine prema dostupnim mjestima te ažuriranje i brisanje podataka o skupinama.

U drugoj fazi razvoja, implementirat će se zahtjevi s prioritetom 2:

* **F04** - Sustav će omogućiti odgojiteljicama evidenciju dolazaka djece u skupinu, što omogućuje automatsko umanjenje računa za izostanak.
* **F05** - Sustav će automatski izračunavati i generirati račune za roditelje, uz mogućnost umanjenja cijene za dane izostanka djeteta.
* **F06** - Sustav će omogućiti ravnateljici pregledavanje, ažuriranje i brisanje podataka o zaposlenicima te dodjeljivanje uloga i smjena rada.

U trećoj fazi razvoja bit će implementirani zahtjevi s prioritetom 3:

* **F07** - Sustav će omogućiti odgojiteljicama unos i pregledavanje bilješki o napretku djece u skupini.
* **F08** - Sustav će omogućiti odgojiteljicama unos plana aktivnosti za sljedeći mjesec te označavanje realiziranih stavki.
* **F09** - Sustav će omogućiti odgojiteljicama slanje e-mail obavijesti roditeljima o aktivnostima i događajima u skupini.

U završnoj fazi razvoja bit će implementiran zahtjev s prioritetom 4:

* **F10** - Sustav će omogućiti ravnateljici generiranje statističkih izvještaja o upisima, dolascima djece i popunjenosti skupina.


## 4. NEFUNKCIONALNI ZAHTJEVI
### 4.1. Izgled softvera
* **NFZ-1** – Sustav će interakciju s korisnikom provoditi preko intuitivnog grafičkog sučelja prilagođenog različitim ulogama (ravnateljica, odgojiteljice).
* **NFZ-2**– Sustav će koristiti vizualno prijateljski dizajn primjeren okruženju dječjeg vrtića, uz jasne ikonografije i simbole koji olakšavaju orijentaciju i rad.
* **NFZ-3** – Sustav će primjenjivati konzistentan dizajn kroz sve ekrane aplikacije uz poštivanje standardnih UI elemenata Windows platforme.

### 4.2. Upotrebljivost softvera
* **NFZ-4**– Sustav će omogućiti jednostavno kretanje kroz različite funkcionalnosti s minimalnim brojem klikova (ne više od 3 klika za pristup glavnim funkcijama).
* **NFZ-5** – Sustav će ponuditi mehanizme za validaciju unosa podataka koji će smanjiti mogućnost pogrešaka prilikom unosa (npr. validacija datuma rođenja, formata email adresa, brojeva telefona).

### 4.3. Performanse softvera
* **NFZ-6**– Sustav će osigurati brzo učitavanje podataka, s vremenom odziva do maksimalno 2 sekunde za standardne operacije.
* **NFZ-7** – Sustav će omogućiti generiranje izvještaja i pregleda u roku do 5 sekundi za jednostavnije te do 10 sekundi za složenije izvještaje.
* **NFZ-8** – Sustav će omogućiti istovremeni rad najmanje 10 korisnika bez degradacije performansi.

### 4.4. Izvođenje softvera i okruženje
* **NFZ-9** – Sustav će raditi na računalima s instaliranim Windows 10 ili novijim operacijskim sustavom.
* **NFZ-10** – Sustav neće zahtijevati više od 4GB RAM-a i 500MB prostora na disku za instalaciju (isključujući prostor za pohranu podataka).

### 4.5. Sigurnost i privatnost
* **NFZ-11** – Sustav će omogućiti pristup samo autentificiranim korisnicima s odgovarajućim razinama pristupa baziranim na ulozi.
* **NFZ-12** – Sustav će upotrebljavati podatke o djeci i roditeljima u skladu s odredbama GDPR-a.

### 4.6. Ostalo
* **NFZ-13** – Sustav će omogućiti izvoz podataka u standardne formate (PDF, Excel) za potrebe vanjskog korištenja i arhiviranja.

## 5. SKICE ZASLONA
### 5.1. Skica zaslona za prijavu u sustav 
<p align="center">
<img src="https://github.com/user-attachments/assets/6d397043-1cc1-485a-99db-7afea60bebbe" alt="FZ-1" width="300"/>
</p> 




### 5.2. Skice zaslona za prikaz upisane djece u vrtić
<p align="center">
<img src="https://github.com/user-attachments/assets/9c27c842-6f9b-41d1-bdc3-9079f10d38e9" alt="FZ-2" width="800"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/d50635a7-9215-4d13-aac1-1c41610b9c6e" alt="FZ-2-2" width="400"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/09e3ac93-b9e9-4dfc-afa9-c11a02472b02" alt="FZ-2-3" width="400"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/8403e4b0-6775-4bd6-b349-0c9c9d4e33d4" alt="FZ-2-4" width="400"/>
</p> 




### 5.3. Skice zaslona za prikaz osnovnih dječjih skupina

<p align="center">
<img src="https://github.com/user-attachments/assets/5c9bb86e-9cd3-41bc-8ddb-708fb0be8c11" alt="FZ-3" width="550"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/2e8aed3d-ce17-4b58-9730-95e88c6a6e8a" alt="FZ-3-2" width="400"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/ac5941d1-4e3d-4a0b-9de4-9ffe27d34f0c" alt="FZ-3-3" width="400"/>
</p> 





### 5.4. Skice zaslona za prikaz evidencije dolazaka djece
<p align="center">
<img src="https://github.com/user-attachments/assets/20b810d8-947c-48a1-9af8-b0fbaf59ed30" alt="FZ-4" width="800"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/2c9c7f01-728a-43ab-bfa1-62380dec1f6d" alt="FZ-4-1" width="400"/>
</p> 




### 5.5. Skice zaslona za prikaz generiranja računa
<p align="center">
<img src="https://github.com/user-attachments/assets/d2fee3a8-16be-44d0-8702-7cbfd2d67e8f" alt="FZ-5" width="550"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/5dce3c74-df5f-4633-82cb-bb0e87363f2f" alt="FZ-5-2" width="900"/>
</p> 



### 5.6. Skice zaslona za prikaz podataka o zaposlenicima

<p align="center">
<img src="https://github.com/user-attachments/assets/6948b7d3-d7c9-4209-a7bc-9514b9802a08" alt="FZ-6" width="550"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/7c1022d9-a146-41d3-8885-b90717b59451" alt="FZ-6-2" width="400"/>
</p> 

<p align="center">
<img src="https://github.com/user-attachments/assets/1509a2a0-f291-46d4-9591-d4101911611a" alt="FZ-6-3" width="400"/>
</p> 

<p align="center">
<img src="https://github.com/user-attachments/assets/bcd7b0b6-3651-4644-b79c-018b7d7d3bbb" alt="FZ-6-4" width="550"/>
</p> 


### 5.7. Skice zaslona za prikaz bilješki o napretku djece

<p align="center">
<img src="https://github.com/user-attachments/assets/e4bfdb1d-35e0-425a-b194-78f9329acd11" alt="FZ-7" width="550"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/41b02853-6602-4219-8ef6-911cc4d974ce" alt="FZ-7" width="550"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/c600d761-1ffc-45c7-9a87-e95cd8ae1192" alt="FZ-7-3" width="550"/>
</p> 



### 5.8. Skice zaslona za prikaz planiranih aktivnosti
<p align="center">
<img src="https://github.com/user-attachments/assets/650b3df5-4161-4abf-a2e6-2a32f3ee8f9c" alt="FZ-8-1" width="1000"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/42799080-1ffb-442b-b35f-fea68f26467e" alt="FZ-8" width="550"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/a64641a3-f635-472f-9c3f-bb942497e03a" alt="FZ-8-2" width="550"/>
</p> 


### 5.9. Skice zaslona za prikaz slanja obavijesti roditeljima
<p align="center">
<img src="https://github.com/user-attachments/assets/bdc89a11-b93c-4c2a-8d82-c376f95ba07f" alt="FZ-9" width="650"/>
</p> 
<p align="center">
<img src="https://github.com/user-attachments/assets/f9af816a-35a1-4ead-aee5-bc12a0eb9a47" alt="FZ-9-1" width="650"/>
</p> 



### 6.0. Skice zaslona za prikaz statističkih podataka

<p align="center">
<img src="https://github.com/user-attachments/assets/78815e57-e96a-4a45-b7cd-203bf0323f3f" alt="FZ-10" width="400"/>
</p> 

<p align="center">
<img src="https://github.com/user-attachments/assets/46421bae-2e13-4d39-803f-13850558909b" alt="FZ-10-2" width="400"/>
</p> 

<p align="center">
<img src="https://github.com/user-attachments/assets/c041f230-7bc1-4a07-8f39-007669914b96" alt="FZ-10" width="400"/>
</p> 



### LITERATURA UZ KOJU JE IZRAĐENA SPECIFIKACIJA ZAHTJEVA 

[1] Fakultet organizacije i informatike. Nastavni materijal na kolegiju Razvoj Windows aplikacija (ak.god.2024/25)