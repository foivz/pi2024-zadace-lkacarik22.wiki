# Korisnički zahtjevi za Sustav za praćenje narudžbi u studentskom restoranu

## 1. Uvod
### 1.1. Svrha

Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za Sustav za praćenje narudžbi u studentskom restoranu. Specifikacija zahtjeva je izrađena na temelju korisničkih zahtjeva dostavljenih od strane Studentskog centra Varaždin (SCVZ). Ciljana skupina specifikacije zahtjeva su projekt menadžeri koji će upravljati izradom rješenja, dizajneri i programeri koji će osmisliti i implementirati softversko rješenje, te testeri koji će provjeriti da rješenje ispunjava zahtjeve.

### 1.2. Opseg

Studentski restoran trenutno ima informacijski sustav namijenjen isključivo praćenju potrošnje subvencije studenata i evidentiranju kupljenih obroka te slanju navedenih podataka sustavu ISVU. Komunikacija između blagajne i kuhinje prilikom narudžbe studenta odrađuje se direktnom komunikacijom zaposlenika. Studenti nemaju mogućnost recenzije obroka te digitalnom naručivanju jela.

Predlaže se izrada softverske aplikacija nazvane "BudemSmislioKasnije" koje bi omogućilo recenzije jela u studentskom restoranu te naručivanje pomoću aplikacije. U aplikaciji će biti moguće recenzirati svako jelo koje je student konzumirao, naručiti određene menije obijavljene od strane studentskog restorana te će zaposlenicima restorana biti omogućen pregled najpopularnijih obroka i brzina pripreme svakog jela. "BudemSmislioKasnije" obuhvaća isključivo Studentski restoran Varaždin te se dobavljanje hrane i ostalog pribora u studentski restoran odvija van aplikacije.

Aplikacija studentskog restorana će imati mogućnosti praćenja preference studenata te bilježenja povratnih informacija ocijenjivanjem obroka od strane studenata. Dodatno, kako bi se smanjilo vrijeme čekanja narudžbi, u aplikaciji će biti moguće narudžbe u studentskom restoranu. U aplikaciji studentskog restorana studentima će biti moguće ocijenjivanje obroka na ljestvici od 1 do 5. Recenziju će biti moguće objaviti samo za obrok ili narudžbu koju su studenti konzumirali. Obrok ili narudžba ne smije biti starija od 24 sata. Ocjenjivati će se ukus i količina hrane te će studenti moći ostaviti komentar. Nakon objavljivanja narudžbe studentima će biti darovani poklon bonovi koje će moći iskoristiti za plaćanje u menzi. Ukoliko se u određenom periodu za određeno jelo pojavi veliki broj niskih recenzija, voditelj menze će biti obaviješten. U aplikaciji će biti omogućeno naručivanje određenih menija (ali ne i pojedinih stavki). Narudžbe studenata će biti povezane sa njihovim brojem X-ice. Studentima će u aplikaciji biti omogućeno praćenje statusa narudžbe. Prijava u aplikaciju će se izvršavati brojem X-ice i odabrane lozinke. Zaposlenicima studentskog restorana biti će omogućeno praćenje najpopularnijih narudžbi i brzina pripreme svakog obroka. Aplikacija se izrađuje sa svrhom poboljšanja kvalitete rada studentskog restorana te većem zadovoljstvu studenata. 

### 1.3. Definicije, akronimi i skraćenice

* Meni - pojedine stavke koje nudi studentski restoran kombiniraju se u menije koje studenti mogu odabrati. U aplikaciji studenti prilikom naručivanja mogu birati do 3 menije svaki dan. Menije za određeni dan slažu zaposlenici restorana.

### 1.4. Reference

1. Dokument opisa problemske domene

### 1.5. Struktura dokumenta

U poglavlju 2 opisuje se aplikacije i njene funkcije. Opisuju se karakteristike korisnika te određena ograničenja u kontekstu softverskih rješenja. Navode se pretpostavke i ovisnosti u izradi softvershih rješenja. 

U poglavlju 3 definiraju se funkcionalni zahtjevi na način da dizajneri i programeri imaju dovoljno informacija i detalja kako bi razradili i implementirali programska rješenja te kako bi testeri mogli uspješno i temeljito testirati gotove prototipe aplikacije.

U poglavlju 4 definiraju se nefunkcionalni zahtjevi koji se trebaju uzeti u obzir prilikom kreiranja aplikacije.

U poglavlju 5 vizualiziraju se oznovni elementi korisničkog sučelja za aplikaciju.

## 2. Općeniti opis
### 2.1. Perspektiva proizvoda

"BudemSmislioKasnije" samostalno je softversko rješenje koje je namijenjeno unaprijeđenju mogućnosti studentskog restorana kako bi pratili povratne informacije studenata o kvaliteti obroka koji se poslužuju. Softversko rješenje sadržavati će mobilnu aplikaciju koju će studenti moći preuzeti na svoj mobilni telefon te u sklopu aplikacije moći će recenzirati jela koja su konzumirali u studentskoj menzi i stvarati a la carte narudžbe. Prijava u aplikaciju studentima će biti omogućena pomoću X-ice ili pomoću JMBAG-a i unaprijed zadane lozinke. Aplikcija će koristiti ISSP Srce za praćenje potrošene subvencije i naručenih obroka za svakog studenta. S obzirom da će se studenti prijavljivati u aplikaciju X-icom ili JMBAG-om i lozinkom, aplikacija će biti ovisna o ISSP sustavu za provjeru korisničkih podataka prilikom prijave. "BudemSmislioKasnije" nema potrebu izravnog korištelja hardverskih ili komuniakcijskih tehnologija.

### 2.2. Funkcije proizvoda

Korisnici "BudemSmislioKasnije" softverskog rješenja očekuju sljedeće mogućnosti:

* Prijava studenata u aplikaciju
* Mogućnost praćenja statusa narudžbi koje su stvorene
* Mogućnost ocijenjivanja konzumiranih jela 
* Ograničenje dostupnog vremena za ocijenjivanje jela
* Skupljanje poklon bonova prilikom recenziranja jela
* Praćenje ocjena za svako jelo 
* Dolazak obavijesti voditelju menze ukoliko jelo ima niske recenzije
* Mogućnost praćenja popularnih jela
* Statistika brzine pripreme svakog jela

### 2.3. Karakteristike korisnika

Korisnici koji će koristiti "BudemSmislioKasnije" su studenti i zaposlenici studentskog restorana. Postoje dvije korisničke uloge - zaposlenik i student.  Zaposlenici će imati posebno korisničko sučelje za prijavu i razlićite mogućnosti u aplikaciji za razliku od studenata. Svi korisnici aplikacije imaju različite razine računalne pismenosti. 

### 2.4. Ograničenja

Kod softverskog rješenja "BudemSmislioKasnije" potrebno je osigurati da svaki student vidi samo svoje informacije o preostaloj subvenciji i ostale podatke sa ISSP Srca.. Kod razvoja aplikacije nisu primijećena ostala hardverska ograničenja ili potrebe za prilagodbu određenim vanjskim sustavima s obzirom da je aplikacija zaseban softver. 

### 2.5. Pretpostavke i ovisnosti

U poslovanju studentskog restorana nisu planirane drastične promjename stoga se ne očekuju izvanredne izmjene konkretnih ili softverskih zahtjeva.

### 2.6. Ostalo

Nema potrebe za elaboracijom dodatnih aspekata.

## 3. Funkcionalni zahtjevi
### 3.1. Dinamika realizacije zahtjeva

## 4. Nefunkcionalni zahtjevi
### 4.1. Izgled softvera

NFZ-1 - Sustav će s korisnikom interakciju provoditi pomoću grafičkog sučelja i push notifikacija.   
NFZ-2 - Grafičko sučelje aplikacije biti će neformalnog/praktičnog oblika. Koristiti će se minimalistički i ilustrativni stil dizajna.  

### 4.2. Performanse softvera 

NFZ-3 - Stvaranje narudžbi u aplikaciji biti će dostupno samo unutar vremena narudžbi u studentskom restoranu  
NFZ-4 - Sustav mora biti u mogućnosti podržati minimalno 100 korisnika u određenom trenutku  

### 4.4. Izvođenje softvera i okruženje 

NFZ-5 - Aplikacija mora biti kompatibilna sa verzijama Android operativnog sustava od 6.0 nadalje  
NFZ-6 - Aplikcija mora biti kompatibilna sa verzijama iOS operativnog sustava od iOS 11 nadalje  

### 4.5. Sigurnost i privatnost

NFZ-7 - Aplikacija će omogućiti objavljivanje opipsa menija i obroka samo zaposlenicima studentskog restorana  
NFZ-8 - Sustav će koristiti podatke o studentima u skladu sa odredbama GDPR-a.  

### 4.6. Upotrebljivost softvera

NFZ-9 - Sadržaj objavljenih komentara u sklopu recenzija jela i narudžbi biti će provjeren za uvredljiv i vulgaran sadržaj  
NFZ-10 - Sustav će omogućiti izmjenu ocjena i komentara u roku od 30 minuta nakon objave  

### 4.6. Ostalo

Nema identificiranih ostalih nefunkcionalnih zahtjeva.

## 5. Skice zaslona
