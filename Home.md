<h1 align="center">Specifikacija softverskih zahtjeva </h1>
<h2 align="center"> Sustav za praćenje narudžbi u studentskom restoranu <h2>

<p align="right">
Kolegij: Programsko inženjerstvo <br>
Akademska godina: 2023/2024 <br>
Autor: Luka Kačarik <br>
Datum: 23/3/2024 <br>
</p>

## 1. Uvod
### 1.1. Svrha

Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za Sustav za praćenje narudžbi u studentskom restoranu. Specifikacija zahtjeva je izrađena na temelju korisničkih zahtjeva dostavljenih od strane Studentskog centra Varaždin (SCVZ). Ciljana skupina specifikacije zahtjeva su projekt menadžeri koji će upravljati izradom rješenja, dizajneri i programeri koji će osmisliti i implementirati softversko rješenje, te testeri koji će provjeriti da rješenje ispunjava zahtjeve.

### 1.2. Opseg

Studentski restoran trenutno ima informacijski sustav namijenjen isključivo praćenju potrošnje subvencije studenata i evidentiranju kupljenih obroka te slanju navedenih podataka sustavu ISVU. Komunikacija između blagajne i kuhinje prilikom narudžbe studenta odrađuje se direktnom komunikacijom zaposlenika. Studenti nemaju mogućnost recenzije obroka te digitalnom naručivanju jela.

Predlaže se izrada softverske aplikacija koja bi omogućila recenzije jela u studentskom restoranu te naručivanje pomoću aplikacije. U aplikaciji će biti moguće recenzirati svako jelo koje je student konzumirao, naručiti određene menije obijavljene od strane studentskog restorana te će zaposlenicima restorana biti omogućen pregled najpopularnijih obroka i brzina pripreme svakog jela. Aplikacija obuhvaća isključivo Studentski restoran Varaždin te se dobavljanje hrane i ostalog pribora u studentski restoran odvija van aplikacije.

Aplikacija studentskog restorana će imati mogućnosti praćenja preference studenata te bilježenja povratnih informacija ocijenjivanjem obroka od strane studenata. Dodatno, kako bi se smanjilo vrijeme čekanja narudžbi, u aplikaciji će biti moguće stvarati narudžbe u studentskom restoranu. U aplikaciji studentskog restorana studentima će biti moguće ocijenjivanje obroka na ljestvici od 1 do 5. Recenziju će biti moguće objaviti samo za obrok ili narudžbu koju su studenti konzumirali. Obrok ili narudžba ne smije biti starija od 24 sata. Ocjenjivati će se ukus i količina hrane te će studenti moći ostaviti komentar. Nakon objavljivanja narudžbe studentima će biti darovani poklon bonovi koje će moći iskoristiti za plaćanje u menzi. Ukoliko se u određenom periodu za određeno jelo pojavi veliki broj niskih recenzija, voditelj menze će biti obaviješten. U aplikaciji će biti omogućeno naručivanje određenih menija (ali ne i pojedinih stavki). Zaposlenici će imati mogućnost dodavanja menija na katalog. Svaki meni mora sadržavati stavke iz tablice 1.  

**Stavke menija** |
-|
-Juha | 
-Glavno jelo | 
-Prilog |  
-Desert | 

Tablica 1. 

Narudžbe studenata će biti povezane sa njihovim brojem X-ice. Studentima će u aplikaciji biti omogućeno praćenje statusa narudžbe. Narudžba mora imati jedan od statusa navedenih u tablici 2.  

**Status** |
-|
-Narudžba zadana |
-U obradi | 
-Jelo pripremljeno | 
-Posluženo | 

Tablica 2.

Prijava u aplikaciju će se izvršavati brojem X-ice i odabrane lozinke. Zaposlenicima studentskog restorana biti će omogućeno praćenje najpopularnijih narudžbi i brzine pripreme svakog obroka. Aplikacija se izrađuje sa svrhom poboljšanja kvalitete rada studentskog restorana te većem zadovoljstvu studenata. 

### 1.3. Definicije, akronimi i skraćenice

* _Meni_ - pojedine stavke koje nudi studentski restoran kombiniraju se u menije koje studenti mogu odabrati. U aplikaciji studenti prilikom naručivanja mogu birati do 3 menija svaki dan. Menije za određeni dan slažu zaposlenici restorana.  

* _SCVZ_ - Studentski centar Varaždin  

* _X-ica_ - identifikacijski dokument kojim se dokazuje status studenta. Služi za ostvarenje povoljnije cijene prehrane u studentskom restoranu (menzi) za redovite studente. Svaki redoviti student ima određenu svotu novaca (subvencija) na X-ici te se subvencija koristi za ostvarivanje povoljnijih cijena prehrane.  

* _JMBAG_ - (Jedinstveni Matični Broj Akademskog Građana) je broj od 10 znamenki koji određuje svaku osobu akademske zajednice to jest svaku osobu koja je upisana u neku visokoobrazovnu ustanovu.  

* _ISSP_ - (Informacijski Sustav Studentskih Prava) omogućuje pojedinim pravnim osobama pristup podacima radi provjere studentskih prava te služi za evidenciju potrošnje subvencije za prehranu studenata.  

### 1.4. Reference

1. Korisnički zahtjevi za Sustav za praćenje narudžbi u studentskom restoranu
2. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841

### 1.5. Struktura dokumenta

U poglavlju 2 opisuje se aplikacije i njene funkcije. Opisuju se karakteristike korisnika te određena ograničenja u kontekstu softverskih rješenja. Navode se pretpostavke i ovisnosti u izradi softvershih rješenja. 

U poglavlju 3 definiraju se funkcionalni zahtjevi na način da dizajneri i programeri imaju dovoljno informacija i detalja kako bi razradili i implementirali programska rješenja te kako bi testeri mogli uspješno i temeljito testirati gotove prototipe aplikacije.

U poglavlju 4 definiraju se nefunkcionalni zahtjevi koji se trebaju uzeti u obzir prilikom kreiranja aplikacije.

U poglavlju 5 vizualiziraju se oznovni elementi korisničkog sučelja za aplikaciju.

## 2. Općeniti opis
### 2.1. Perspektiva proizvoda

Predložena aplikacija samostalno je softversko rješenje koje je namijenjeno unaprijeđenju mogućnosti studentskog restorana kako bi pratili povratne informacije studenata o kvaliteti obroka koji se poslužuju. Softversko rješenje sadržavati će mobilnu aplikaciju koju će studenti moći preuzeti na svoj mobilni telefon te u sklopu aplikacije moći će recenzirati jela koja su konzumirali u studentskoj menzi i stvarati a la carte narudžbe. Prijava u aplikaciju studentima će biti omogućena pomoću X-ice ili pomoću JMBAG-a i unaprijed zadane lozinke. Aplikcija će koristiti ISSP Srce za praćenje potrošene subvencije i naručenih obroka za svakog studenta. S obzirom da će se studenti prijavljivati u aplikaciju X-icom ili JMBAG-om i lozinkom, aplikacija će biti ovisna o ISSP sustavu za provjeru korisničkih podataka prilikom prijave. Aplikacija nema potrebu izravnog korištelja hardverskih ili komunikcijskih tehnologija.

### 2.2. Funkcije proizvoda

Korisnici aplikacije očekuju sljedeće mogućnosti:

* Prijava studenata u aplikaciju
* Mogućnost praćenja statusa narudžbi koje su stvorene
* Mogućnost ocijenjivanja konzumiranih i naručenih jela 
* Ograničenje dostupnog vremena za ocijenjivanje jela
* Skupljanje poklon bonova prilikom recenziranja jela
* Praćenje i evidencija ocjena za svako jelo 
* Dolazak obavijesti voditelju menze ukoliko jelo ima niske recenzije
* Mogućnost praćenja popularnih jela
* Statistika brzine pripreme svakog jela

### 2.3. Karakteristike korisnika

Popis korisnika koji će koristiti sustav nalazi se u tablici 3.

**Korisnici** |
-|
Studenti |
Zaposlenici | 
Voditelji menze |  

Tablica 3.

Najbrojniji korisnici aplikacije su **studenti**. Studenti pristupaju aplikaciji pomoću mobilnih telefona. Imaju mogućnosti pregledavanja jelovnika, stvaranja narudžbi i ocijenjivanja obroka. Studenti imaju srednju ili visoku razinu računalne pismenosti. **Zaposlenici** menze imaju dozvole mijenjanja i dodavanja menija na katalog obroka. Potrebno im je jednostavno i učinkovito sučelje kako bi efikasno procesirali narudžbe. Zaposlenici imaju nisku ili srednju razinu računalne pismenosti. **Voditelji menze** imaju administrativna prava u sustavu. Imaju statistiku najpopularnijih jela u određenom periodu i brzine pripreme jela i narudžbi. Ukoliko određeno jelo ima nisko prosiječno vrijeme pripreme ili određeno jelo ima niske ocijene u određenom vremenskom roku, voditeljima menze šalje se obavijest. Voditelji menze imaju srednju ili visoku razinu računalne pismenosti.

### 2.4. Ograničenja

Kod softverskog rješenja potrebno je osigurati da svaki student vidi samo svoje informacije o preostaloj subvenciji i ostale podatke sa ISSP Srca. Kod razvoja aplikacije nisu primijećena ostala hardverska ograničenja ili potrebe za prilagodbu određenim vanjskim sustavima s obzirom da je aplikacija zaseban softver. 

### 2.5. Pretpostavke i ovisnosti

U poslovanju studentskog restorana nisu planirane drastične promjename stoga se ne očekuju izvanredne izmjene konkretnih ili softverskih zahtjeva.

### 2.6. Ostalo

Nema potrebe za elaboracijom dodatnih aspekata.

## 3. Funkcionalni zahtjevi

**Identifikator** | **FZ-1**
-|-
**Zahtjev** | Sustav će omogućiti ocijenjivanje naručenih jela.
**Obrazloženje** | Aplikacija studentima mora omogućiti ocijenjivanje naručenih jela na skali od 1 do 5. Postojati će opcija za ocjenu ukusa i količine hrane. Nakon ocijenjivanja biti će moguće ostaviti komentar. 
**Način provjere** | Unos ocjene za određeno jelo i objava komentara treba rezultirati povratnom porukom na grafičkom sučelju kako je ocjena dana ili komentar obijavljen.
**Prioritet [1-5]** | 4
**Izvor** | Korisnički zahtjevi za Sustav za praćenje narudžbi u studentskom restoranu

Skica zaslona ocijenjivanja jela: https://github.com/foivz/pi2024-zadace-lkacarik22/blob/master/Documentation/Skica%20zaslona%20ocijenjivanja%20jela.PNG

**Identifikator** | **FZ-2**
-|-
**Zahtjev** | Sustav će zaposlenicima omogućiti upisivanje menija koji se poslužuju.
**Obrazloženje** | Sustav mora omogućiti zaposlenicima upis tri menija za svaki dan u tjednu. Svaki upisani meni mora sadržavati juhu, glavno jelo, prilog i desert. Zaposlenicima u sustavu mora biti omogućeno upisati sve menije za određeni tjedan odjednom ili zasebno dodati ili izmijeniti meni na određeni dan ukoliko je potrebno.
**Način provjere** | Upisani meniji trebaju biti vidljivi studentima u katalogu dostupnih menija.
**Prioritet [1-5]** | 5
**Izvor** | Korisnički zahtjevi za Sustav za praćenje narudžbi u studentskom restoranu

**Identifikator** | **FZ-3**
-|-
**Zahtjev** | Sustav će omogućiti prijavu studenata u aplikaciju
**Obrazloženje** | Studentima će biti omogućena prijava u aplikaciju pomoću X-ice ili JMBAGA i postavljene lozinke.
**Način provjere** | Upis ispravnih korisničkih podataka treba rezultirati uspješnom autentifikacijom. U slučaju upisa neispravnih korisničkih podataka ulazak u aplikaciju neće biti dopušten.
**Prioritet [1-5]** | 5
**Izvor** | Korisnički zahtjevi za Sustav za praćenje narudžbi u studentskom restoranu

Skica zaslona prijave: https://github.com/foivz/pi2024-zadace-lkacarik22/blob/master/Documentation/Skica%20zaslona%20prijava.PNG

**Identifikator** | **FZ-4**
-|-
**Zahtjev** | Sustav će omogućiti pregled kupljenih jela.
**Obrazloženje** | Studentima će u aplikaciji biti dostupan pregled dostupnih jela koja su kupili. Za svako kupljeno jelo postojati će mogućnost recenzije jela i ostavljanje komentara.
**Način provjere** | U aplikaciji mora biti dostupna lista jela koja su kupljena za određeni dan, tjedan i mjesec.
**Prioritet [1-5]** | 3
**Izvor** | Korisnički zahtjevi za Sustav za praćenje narudžbi u studentskom restoranu

Skica zaslona pregleda kupljenih jela: https://github.com/foivz/pi2024-zadace-lkacarik22/blob/master/Documentation/Skica%20zaslona%20pregled%20kupljenih%20jela.PNG

**Identifikator** | **FZ-5**
-|-
**Zahtjev** | Sustav će omogućiti pregled stvorenih narudžbi.
**Obrazloženje** | Studentima će u aplikaciji biti dostupan pregled naručenih jela. Nakon stvorene narudžbe u aplikaciji će biti moguće vidjeti status narudžbe. U određenom trenutku moguća su 4 statusa: narudžba zadana, u obradi, jelo pripremljeno, posluženo.
**Način provjere** | Nakon što korisnik (student) stvori narudžbu, u aplikaciji ta ista narudžba mora biti evidentirana te joj mora biti pridijeljen jedan od 4 statusa. Status narudžbe se treba mijenjati prilikom izrade i posluživanja jela kako bi korisnik bio obaviješten o statusu njegove narudžbe.
**Prioritet [1-5]** | 4
**Izvor** | Korisnički zahtjevi za Sustav za praćenje narudžbi u studentskom restoranu

Skica zaslona praćenja statusa narudžbe: https://github.com/foivz/pi2024-zadace-lkacarik22/blob/master/Documentation/Skica%20zaslona%20pra%C4%87enja%20statusa%20narud%C5%BEbe.PNG

**Identifikator** | **FZ-6**
-|-
**Zahtjev** | Sustav će zaposlenicima omogućiti praćenje popularnih jela
**Obrazloženje** | Zaposlenici će u sustavu imati mogućnost praćenja najpopularnijih jela za određeni dan, tjedan ili mjesec. Biti će moguće praćenje popularnih jela i popularnih stvorenih narudžbi.
**Način provjere** | U listi popularnih jela za određeni dan, tjedan ili mjesec biti će prikazana jela.
**Prioritet [1-5]** | 2
**Izvor** | Korisnički zahtjevi za Sustav za praćenje narudžbi u studentskom restoranu

**Identifikator** | **FZ-7**
-|-
**Zahtjev** | Sustav će zaposlenicima omogućiti prikaz prosječnog vremena pripreme svakog jela/narudžbe
**Obrazloženje** | Zaposlenicima će u sustavu biti dostupni podatci o vremenu pripreme svih jela i narudžbi. Ukoliko određeno jelo ima iznadprosiječno vrijeme pripreme to je indikator da bi se ono trebalo prilagoditi ili maknuti iz ponude.
**Način provjere** | Svako jelo na katalogu mogućih menija mora imati pridijeljeno prosiječno vrijeme izrade i pripreme.
**Prioritet [1-5]** | 2
**Izvor** | Korisnički zahtjevi za Sustav za praćenje narudžbi u studentskom restoranu

**Identifikator** | **FZ-8**
-|-
**Zahtjev** | Sustav će omogućiti pregled preostale subvencije dohvaćene sa ISSP Srce.
**Obrazloženje** | Studenti će u aplikaciji moći vidjeti preostalu subvenciju u mjesecu. Iznos subvencije dohvaćati će se sa ISSP. Ukoliko student potroši dostupnu mjesečnu subvenciju o tome će biti obaviješten putem aplikacije. 
**Način provjere** | Iznos preostale subvencije mora biti vidljiv studentima u aplikaciji. Prilikom kupnje i naručivanja jela iznos subvencije se smanjuje.
**Prioritet [1-5]** | 3
**Izvor** | Korisnički zahtjevi za Sustav za praćenje narudžbi u studentskom restoranu

### 3.1. Dinamika realizacije zahtjeva

U inicijalnoj verziji softvera biti će realizirani svi zahtjevi.

## 4. Nefunkcionalni zahtjevi
### 4.1. Izgled softvera

**NFZ-1** - Sustav će s korisnikom interakciju provoditi pomoću grafičkog sučelja i push notifikacija.   
**NFZ-2** - Grafičko sučelje aplikacije biti će neformalnog/praktičnog oblika. Koristiti će se minimalistički i ilustrativni stil dizajna.  

### 4.2. Performanse softvera 

**NFZ-3** - Stvaranje narudžbi u aplikaciji biti će dostupno samo unutar vremena narudžbi u studentskom restoranu.  
**NFZ-4** - Sustav mora biti u mogućnosti podržati minimalno 100 korisnika u određenom trenutku.  

### 4.4. Izvođenje softvera i okruženje 

**NFZ-5** - Aplikacija mora biti kompatibilna sa verzijama Android operativnog sustava od 6.0 nadalje.  
**NFZ-6** - Aplikcija mora biti kompatibilna sa verzijama iOS operativnog sustava od iOS 11 nadalje.  

### 4.5. Sigurnost i privatnost

**NFZ-7** - Aplikacija će omogućiti objavljivanje opipsa menija i obroka samo zaposlenicima studentskog restorana.  
**NFZ-8** - Sustav će koristiti podatke o studentima u skladu sa odredbama GDPR-a.  

### 4.6. Upotrebljivost softvera

**NFZ-9** - Sadržaj objavljenih komentara u sklopu recenzija jela i narudžbi biti će provjeren za uvredljiv i vulgaran sadržaj.  
**NFZ-10** - Sustav će omogućiti izmjenu ocjena i komentara u roku od 30 minuta nakon objave.  

### 4.6. Ostalo

Nema identificiranih ostalih nefunkcionalnih zahtjeva.

## 5. Skice zaslona

### 5.1. Skica zaslona Ocjenjivanje jela
![FZ-1](https://github.com/foivz/pi2024-zadace-lkacarik22/assets/163014799/ecd0a687-96d6-4242-8b32-53619a1a4928)

### 5.2. Skica zaslona prijava
![FZ-3](https://github.com/foivz/pi2024-zadace-lkacarik22/assets/163014799/bca82a93-df1f-4c13-a630-2e7257a3eadc)

### 5.3. Skica zaslona pregled kupljenih jela
![FZ-4](https://github.com/foivz/pi2024-zadace-lkacarik22/assets/163014799/9d3c77e8-5875-4e4d-a9b3-e6b4e8df39f8)

### 5.4. Skica zaslona praćenje status narudžbe
![FZ-5](https://github.com/foivz/pi2024-zadace-lkacarik22/assets/163014799/d2c05d9c-ee60-4784-aff8-a6ebad5c3485)

