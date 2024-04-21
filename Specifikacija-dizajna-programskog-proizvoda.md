# Definiranje strukture specifikacije zahtjeva 

# 2.1. Opis slučajeva korištenja

Dijagram slučajeva svih funkcionalnih zahtjeva koji su navedeni u specifikaciji korisničkih zahtjeva nalazi se na slici ispod.  

Lista funkcionalnih zahtjeva uključenih u dijagram slučajeva korištenja:
* Sustav će omogućiti ocijenjivanje naručenih jela  
* Sustav će zaposlenicima omogućiti upisivanje menija koji se poslužuju  
* Sustav će omogućiti prijavu studenata u aplikaciju  
* Sustav će omogućiti pregled kupljenih jela  
* Sustav će omogućiti pregled stvorenih narudžbi  
* Sustav će zaposlenicima omogućiti praćenje popularnih jela  
* Sustav će zaposlenicima omogućiti prikaz prosječnog vremena pripreme svakog jela/narudžbe  
* Sustav će omogućiti pregled preostale subvencije dohvaćene sa ISSP Srce.  

Kako bi se koristile sve funkcionalnosti aplikacije korisnici se prvo moraju prijaviti u sustav (FZ-3). Zaposlenici imaju mogućnost upisivanja menija koji se poslužuju određenog dana (FZ-2). Zaposlenici će tijekom upisa novih menija imati ponuđenu mogućnost pregleda najpopularnijih menija u određenom vremenskom roku (FZ-6). Zaposlenici također imaju opciju prikaza prosječnog vremena pripreme svih jela (FZ-7). Studenti se također moraju prijaviti kako bi koristili aplikaciju. Studenti imaju mogućnosti pregleda kupljenih jela (FZ-4) te pregleda stvorenih narudžbi (FZ-5). U sklopu opcija pregleda stvorenih narudžbi studentima će biti ponuđena opcija ocjenjivanja jela koja su konzumirali (FZ-1). Studenti će isto tako imati opciju pregleda preostale mjesečne subvencije (FZ-8).

![image](https://github.com/foivz/pi2024-zadace-lkacarik22/assets/163014799/70437fd6-6e7b-47aa-93b2-9d6b571c7e89)

# 2.2. Specifikacija slučaja korištenja **Upisivanje menija koji se poslužuju**
## 2.2.1. Detaljna specifikacija **Upisivanje menija koji se poslužuju**

**Naziv** | **Opis**
-|-
Naziv | Upisivanje menija koji se poslužuju (FZ-2)
Kratki opis | Zaposlenik mora imati mogućnost upisa novih menija u sustav
Sudionici | Zaposlenik
Okidači | Zaposlenik pristupa sustavu za upis menija
Preduvijet | Zaposlenik mora biti prijavljen u sustav 
Stanje sustava nakon uspješnog izvršenja | Zaposlenik je uspješno upisao novi meni u sustav. Ažurirala se lista dostupnih menija.
Iznimke | Zaposlenik pri upisu menija nije stavio jednu od obaveznih stavki (juha, glavno jelo, desert)
Stanje sustva nakon pojave iznimke | Sustav upozorava zaposlenika kako nije unio sve potrebne stavke
Standardni proces | 1) Zaposlenik pristupa upisivanju novog menija  <br>2) Zaposlenik odabire datum za koji unosi meni  <br>3) Zaposlenik unosi obavezne stavke menija  <br>4) Zaposlenik unosi novi meni  <br>5) Novouneseni meni se pohranjuje na sustavu  
Alternativni procesi | Nije primjenjivo

## 2.2.2. Skice ekrana uključenih u **Upisivanje menija koji se poslužuju**
## 2.2.3. Dijagram slijeda **Upisivanje menija koji se poslužuju**

![image](https://github.com/foivz/pi2024-zadace-lkacarik22/assets/163014799/d396c07b-cfaf-43e0-bce8-ebc2c83a36f2)

U dijagramu je sudionik prikazan kao zaposlenik, a sustav je prikazan kao Forma za upis menija, Repozitorij menija i Sloj za pristup bazi. Navedenim objektima dodijeljeni su stereotipi. Formi za upis menija dodijeljen je stereotip sustava (eng. system), Repozitoriju menija dodan je stereotip kontrole (eng. control), a Sloju za pristup bazi podataka pridijeljen je stereotip granice (eng. boundary). Samom meniju pridijeljen je stereotip entiteta (eng. entity).  

Zaposlenik ulazi u sustav te prilikom otvaranja forme ze unos menija te sustav komunicira sa bazom podataka i provjerava koji meniji su dostupni na datum kada zaposlenik ulazi u sustav. Zatim zaposlenik unosi stavke određenog menija i bira dostupan datum te pritišće gumb unesi. Stvara se novi objekt meni koji provjerava jesu li unesene sve potrebne stavke i je li datum ispravan te ukoliko je sve ispravno meni se uspješno stvara i unosi u sustav.

## 2.2.4. Dijagram aktivnost **Upisivanje menija koji se poslužuju**

![image](https://github.com/foivz/pi2024-zadace-lkacarik22/assets/163014799/e85d43da-3f9b-4492-8d7c-303291bd4861)

U slučaj korištenja uključeni su sudionici zaposlenik i sama aplikacija. Okidač slučaja korištenja je zaposlenik. Zaposlenik pristupa upisu menija te se dohvaća dostupnost određenog menija za datum na koji zaposlenik želi unijeti meni. Potrebno je unijeti datum menija i obavezne stavke te se zatim provjerava je li unesen korektan datum i jesu li unesene sve potrebne stavke. Ukoliko je zaposlenik sve korektno unio meni se uspješno dodaje u sustav.


## 2.2.5. Dijagram klasa **Upisivanje menija koji se poslužuju**

![image](https://github.com/foivz/pi2024-zadace-lkacarik22/assets/163014799/1240f07c-0848-4ada-94fc-c3dedc7687ed)



# 2.3. Specifikacija slučaja korištenja **Pregled preostale subvencije**
## 2.3.1. Detaljna specifikacija **Pregled preostale subvencije**

**Naziv** | **Opis**
-|-
Naziv | Pregled preostale subvencije sa ISSP Srce (FZ-8)
Kratki opis | Student mora imati mogućnost pregledati preostalu subvenciju
Sudionici | Student
Okidači | Student pristupa ekranu na kojem je prikazana preostala subvencija
Preduvijet | Student mora biti prijavljen u sustav 
Stanje sustava nakon uspješnog izvršenja | Sustav je uspješno prikazao preostalu subvenciju za prijavljenog studenta
Iznimke | Nije primjenjivo
Stanje sustva nakon pojave iznimke | Nije primjenjivo
Standardni proces | 1) Student pristupa ekranu gdje je prikazana preostala subvencija  <br>2) Sustav prikazuje preostalu subvenciju  <br>3) Sustav prikazuje iznos primljene subvencije na početku mjeseca  <br>4) Sustav prikazuje datum isplate subvencije sljedećeg mjeseca   
Alternativni procesi | Nije primjenjivo
 
## 2.3.2. Skice ekrana uključenih u **Pregled preostale subvencije** 
## 2.3.3. Dijagram slijeda **Pregled preostale subvencije**  

![image](https://github.com/foivz/pi2024-zadace-lkacarik22/assets/163014799/ef48eee5-3867-45d2-b88a-6aaddab3c7eb)

U dijagramu je sudionik prikazan kao student, a sustav je prikazan kao Sučelje pregleda subvencije, Repozitorij subvencija i Sloj za pristup bazi. Navedenim objektima dodijeljeni su stereotipi. Sučelju pregleda subvencije dodijeljen je stereotip sustava (eng. system), Repozitoriju subvencija dodan je stereotip kontrole (eng. control), a Sloju za pristup bazi podataka pridijeljen je stereotip granice (eng. boundary).

Student ulazi u sustav te prilikom ulaska na sučelje gdje je prikazan iznos subvencije sustav komunicira sa bazom podataka i provjerava dostupnost subvencije za studenta. Sustav vraća iznos dostupne subvencije za određeni mjesec i salvo uplaćene subvencije na početku mjeseca. Student zatim pregledava svoj iznos preostale subvencije.


## 2.3.4. Dijagram aktivnosti **Pregled preostale subvencije**   

![image](https://github.com/foivz/pi2024-zadace-lkacarik22/assets/163014799/25f0ce07-394b-4043-bef3-f12028db58d3)

U slučaj korištenja uključeni su sudionici student i sama aplikacija. Okidač slučaja korištenja je student. Student ulazi na sučelje gdje je prikazana subvencija te sustav dohvaća podatke o primljenoj subvenciji na početku mjeseca, preostaloj subvenciji i datumu uplate sljedeće subvencije. Podatci se zatim priakzuju studentu koji ih ima mogućnost pregledati.

## 2.3.5. Dijagram klasa **Pregled preostale subvencije**

![image](https://github.com/foivz/pi2024-zadace-lkacarik22/assets/163014799/f9728868-7246-4d87-8084-c82de09e247b)


# 2.4. Kompletan dijagram klasa

![image](https://github.com/foivz/pi2024-zadace-lkacarik22/assets/163014799/278bcd74-8acb-4160-87c9-70eafa80cb18)

U kompletnom dijagramu klasa spojeni su dijagrami obrađenih slučajeva korištenja. Sve klase komuniciraju sa samo jednom bazom podataka koja je direktno spojena sa repozitorijem subvencija i menija.


# 2.5. Kompletan model podataka (ERA dijagram)

![image](https://github.com/foivz/pi2024-zadace-lkacarik22/assets/163014799/9a95b087-f358-47b8-b621-3958148b0de2)

Na ERA modelu nalaze se 5 tablica Zaposlenik, Student, Meni, Subvencija i Kupljeno. Svaki meni koji je unesen na sustav ima pridijeljenog zaposlenika koji ga je unio u sustav te jedan meni može unijeti samo jedan zaposlenik dok svaki zaposlenik može unositi više menija. Svaki meni ima točno određenu jednu subvenciju koja se primjenjuje na svaku stavku. Tablica kupljeno zapisuje ID studenta i ID menija koji je student kupio.
