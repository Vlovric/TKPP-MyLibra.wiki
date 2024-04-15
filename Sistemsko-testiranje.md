# Plan testiranja

## Uvod
### Svrha

Ovaj dokument predstavlja plan testiranja za aplikaciju ELibra i dizajniran je s ciljem osiguravanja visoke kvalitete i pouzdanosti softvera. Dokument obuhvaća pregled testnih scenarija, definiranje testnih slučajeva i strategija testiranja te nam pruža okvir za procjenu uspješnosti testiranja sustava. Kroz definiranje ciljeva i metoda testiranja, dokument je osnova za osiguravanje kvalitete i dobrih performansi aplikacije što je ključno za zadovoljstvo korisnika. 

### Opseg

U ovom dijelu dokumenta će biti razmotren opseg testiranja za aplikaciju ELibra, fokusirajući se na funkcionalnosti i dijelove sustava koji će biti obuhvaćeni testiranjem te će biti definirana neka ograničenja i podaci koji će biti korišteni ili mogu utjecati na proces testiranja. U okviru testiranja aplikacije bit će obuhvaćene sljedeće funkcionalnosti: <br>
<br>
- **Administriranje sustava** - Administratori mogu dodavati knjižnice i zaposlenike knjižnica u sustav te ažurirati zaposlenike u slučaju zapošljenja ili odlaska zaposlenika.
---
- **Prijava i odjava** - Svi korisnici imaju mogućnost prijave u aplikaciju sa svojim podatcima za prijavu kao i mogućnost odjave iz aplikacije.
---
- **Upravljanje katalogom knjiga (zaposlenik)** - Zaposlenici knjižnice imaju mogućnost dodavanja novih knjiga na zalihe, pregledavanja postojećeg kataloga knjiga i micanja knjiga iz kataloga knjižnice što ih arhivira te mogućnost pregleda arhiviranih knjiga.
---
- **Posudba knjiga (zaposlenik)** - Zaposlenik knjižnice vidi rezervaciju člana knjižnice ako ju je član postavio. Kada član dođe podići knjigu, zaposlenik unosi posudbu u aplikaciju. Zaposlenik ima pregled svih posudbi i njihovih informacija. Član ima pregled svoje posudbe i informacija vezanih uz nju.
---
- **Vraćanje knjiga** - Nakon vraćanja knjige od strane člana, zaposlenik evidentira vraćanje i eventualno rješava kašnjenje vraćanja knjige.
---
- **Upravljanje članstvom (zaposlenik)** - Zaposlenik knjižnice može upisati novog člana u knjižnicu te izdaje novom članu člansku iskaznicu. Postojeći članovi mogu produžiti ili prekinuti članstvo. U slučaju upisa novog člana ili produžavanja članstva zaposlenik članu izdaje račun.
---
- **Pisanje i čitanje obavijesti** - Na početnoj stranici će se nalaziti panel s obavijestima (eng. News feed) za članove.
---
- **Pretraživanje i filtriranje knjiga (član)** - Članovi knjižnice mogu pretraživati knjige i filtrirati ih po raznim kriterijima. Zatim će moći pregledati informacije o knjizi i spremiti ju u svoj popis "Želim pročitati".
---
- **Rezervacija knjiga (član)** - Član može rezervirati knjigu ukoliko nije trenutno dostupna te dobiva obavijest kada se pojavi na zalihi ako je prvi na listi rezervacije. 
---
- **Pisanje i pregled recenzija (član, zaposlenik)** - Član knjižnice nakon vraćanja knjige sa posudbe može ostaviti recenziju koja se sastoji od ocjene (1-5) i opcionalnog komentara. Recenzija je vidljiva svim ostalim zaposlenicima i članovima knjižnice. 
---
- **Statistika poslovanja (zaposlenik)** - Zaposlenik knjižnice može pregledati statistike poslovanja po raznim kriterijima i pogledima.
---
- **Čitanje digitaliziranih knjiga** - Knjižnica nudi članovima mogućnost čitanja određenih digitalnih knjiga unutar aplikacije.
---
<br>
Dijelovi sustava koji neće biti pokriveni testovima sastoje se od vanjskih komponenata sustava kao što su QR Code Reader te In-App Web Browser za pregled digitaliziranih knjiga. <br>
Aplikacija će biti testirana u različitim vremenskim periodima gdje će biti izvršene simulacije nekih vremenskih rokova kao što su istek rezervacije knjige te istek članarine korisnika i rok za vraćanje posuđene knjige u knjižnicu. <br>
Prilikom testiranja aplikacije generirat će se različiti testni podaci koji će obuhvatiti različite scenarije korištenja aplikacije, uključujući podatke o knjigama, članovima knjižnice te podatke o posudbama i rezervacijama. Testirat će se različite kategorije knjiga, članovi s različitim profilima te različiti slučajevi kao što su prekoračenje vremenskog roka za vraćanje knjiga ili korisnika kojemu je isteklo članstvo. Podaci će sadržavati primjere stvarnih scenarija koje korisnici mogu iskusiti tijekom korištenja aplikacije, čime ćemo osigurati potpunu pokrivenost funkcionalnosti te se uvjeriti da je aplikacija spremna klijentu na korištenje.


### Dionici

Početni dionici u procesu testiranja aplikacije će biti razvojni tim i testeri aplikacije koji će testirati aplikaciju te se fokusirati na sve nepravilnosti i nedostatke koji budu prisutni unutar sustava. Sljedeći dionici koji će također utjecati na uspješnost aplikacije su krajnji korisnici koji će pomoću povratnih informacija i slanja sugestija osigurati visoku kvalitetu sustava. Oni se također mogu razvrstati na administratore sustava koji će biti odgovorni za administriranje sustava, zaposlenike knjižnice te članove knjižnica.

# Pristup

### Koraci provedbe

1. **Priprema testnog plana:** 
    - Definiranje ciljeva testiranja
    - Priprema priprema testnih scenarija te opisa _test case_-ova za ručno testiranje
2. **Izvršavanje ručni testova** 
3. **Bilježenje uočenih nedostataka ručnog testiranja**
4. **Izvršavanje testova nefunkcionalnih zahtjeva**
5. **Priprema automatiziranih testova u SpecFlow-u**
6. **Provedba automatiziranih testova** 
7. **Bilježenje uočenih nedostataka** 

### Raspored testiranja

 - **Datum početka:** 26.3.2024.
 -  **Datum završetka:** 7.4.2024.
 - **Kontrolne točke:** Redoviti pregledi napretka testiranja na tjednoj bazi, s kontrolnim točkama za evaluaciju rezultata i prilagodbe strategije testiranja prema potrebi. Tjedni sastanci i dogovor oko pisanja dokumentacije.
 - **Rokovi:** Testiranje će biti završeno do 7.4.2024.

### Testno okruženje

- **Hardver:** Stolno računalo
- **Softver:** Windows 10 ili 11 sustav
- **Konfiguracije:** Računalo treba biti povezano a internet radi pristupa podacima sa servera.

### Alati i tehnologije

- Visual studio s instaliranim SpecFlow paketom za automatizaciju testova
- Performance Monitor za testiranje performansi
- Accessibility Insights za testiranje korisničkog sučelja
- OWASP ZAP za testiranje sigurnosti

### Metrike

- Gustoća grešaka: Broj grešaka po liniji koda ili funkcionalnoj jedinici.
- Pokrivenost testovima: Svaka funkcionalnost treba imati minimalno 10 testnih slučajeva.
- Stopa prolaska/pada testova: tolerira se do 40% palih testova.

### Izvještavanje

- **Način izvještavanja:** Redoviti pisani izvještaji o napretku testiranja, uključujući identificirane greške, uspješno izvršene testove i eventualne promjene u strategiji testiranja.
- **Frekvencija izvještavanja:** Tjedni izvještaji tijekom trajanja testiranja, s dodatnim izvještajima prema potrebi.

### Testni tim
 - Domagoj hegedušić
 - Viktor Lovrić (Voditelj tima)
 - Magdalena Markovinović
 - David Matijanić

### Kriteriji uspjeha

- Svi kritični testovi moraju proći bez grešaka.
- Postotak prolaska nekritičnih testova mora biti veći od 60%.
- Broj novootkrivenih grešaka mora se smanjivati tijekom vremena.

## Testovi

<div align="center">

### F01 - Administriranje sustava

<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 1</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F01_S01</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li administrator vidjeti sve knjižnice u sustavu.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Administrator je prijavljen u sustav.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- PAO - nema "loadera" ni informacije -->
        <tr>
            <th>ID</th>
            <th>F01_S01_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Nema knjižnica</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administratoru je na zaslonu "Sve knjižnice". U sustavu ne postoje knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator na lijevom izborniku odabire gumb "Sve knjižnice".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav, dok se odvija čitanje knjižnica iz baze, prikazuje "loader", odnosno informaciju da se knjižnice učitavaju. Aplikacija prikazuje informaciju da ne postoje knjižnice u obliku teksta: "Nema knjižnica!"</td>
        </tr>
    </tbody>
    <thead><!-- PAO - nema "loadera" -->
        <tr>
            <th>ID</th>
            <th>F01_S01_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Knjižnice se prikazuju</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je na zaslonu "Sve knjižnice". U sustavu postoje knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator na lijevom izborniku odabire gumb "Sve knjižnice".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav, dok se odvija čitanje knjižnica iz baze, prikazuje "loader", odnosno informaciju da se knjižnice učitavaju. Nakon toga, sustav prikazuje pomoću DataGrid popis svih knjižnica te su vidljive informacije svih knjižnica, što uključuje naziv, OIB, telefon, e-poštu, adresu i ostale informacije.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F01_S02</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li administrator dodati novu knjižnicu.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Administrator je prijavljen u sustav.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S02_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Prikazivanje forme za dodavanje nove knjižnice</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Nova knjižnica" na lijevom izborniku ili je odabrao opciju "Dodaj novu" na prikazu svih knjižnica.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator odabire opciju "Nova knjižnica" na lijevom izborniku.</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav otvara prikaz za dodavanje nove knjižnice. Na prikazu su vidljiva sljedeća polja: "ID knjižnice", "Naziv knjižnice", "OIB knjižnice", "Telefonski broj", "Elektronička pošta", Cijena kašnjenja vraćanja po danu", "Adresa knjižnice" i "Trajanje članarine". Obavezna polja su označena sa "*".</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO-->
        <tr>
            <th>ID</th>
            <th>F01_S02_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>ID knjižnice nije unesen</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Nova knjižnica" na lijevom izborniku ili je odabrao opciju "Dodaj novu" na prikazu svih knjižnica.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator ne unosi ništa u polje "ID knjižnice".</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku da nije unesen ID knjižnice. Sustav ne dodaje novu knjižnicu.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S02_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Unesen je ID knjižnice koja već postoji</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Nova knjižnica" na lijevom izborniku ili je odabrao opciju "Dodaj novu" na prikazu svih knjižnica.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator u polje "ID knjižnice" unosi ID "123".</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku knjižnica s tim ID-om već postoji. Sustav ne dodaje novu knjižnicu.</td>
        </tr>
    </tbody>
    <thead><!-- PAO -->
        <tr>
            <th>ID</th>
            <th>F01_S02_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>OIB knjižnice nije unesen</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Nova knjižnica" na lijevom izborniku ili je odabrao opciju "Dodaj novu" na prikazu svih knjižnica.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator ne unosi ništa u polje "OIB knjižnice".</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku da nije unesen OIB knjižnice. Sustav ne dodaje novu knjižnicu.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S02_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Unesen je OIB knjižnice koja već postoji</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Nova knjižnica" na lijevom izborniku ili je odabrao opciju "Dodaj novu" na prikazu svih knjižnica.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator u polje "OIB knjižnice" unosi OIB "19283758473".</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku knjižnica s tim OIB-om već postoji. Sustav ne dodaje novu knjižnicu.</td>
        </tr>
    </tbody>
    <thead><!-- PAO -->
        <tr>
            <th>ID</th>
            <th>F01_S02_C06</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Naziv knjižnice nije unesen</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Nova knjižnica" na lijevom izborniku ili je odabrao opciju "Dodaj novu" na prikazu svih knjižnica.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator ne unosi ništa u polje "Naziv knjižnice".</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku da nije unesen naziv knjižnice. Sustav ne dodaje novu knjižnicu.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S02_C07</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uspješan unos nove knjižnice</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Nova knjižnica" na lijevom izborniku ili je odabrao opciju "Dodaj novu" na prikazu svih knjižnica. Ispunjena su polja "ID knjižice", "Naziv knjižnice", "OIB knjižnice" te "Cijena kašnjenja vraćanja po danu" i "Trajanje članarine".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator unosi ID knjižnice koji je broj i knjižnica s takvim ID-om ne postoji.</li><li>Administrator unosi proizvoljan naziv knjižnice.</li><li>Administrator unosi OIB knjižnice koji već ne postoji.</li><li>Administrator unosi cijenu kašnjenja vraćanja po danu (decimalan broj).</li><li>Administrator unosi trajanje članarine (pozitivna cjelobrojna vrijednost).</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav dodaje novu knjižnicu u sustav. Knjižnica je vidljiva na popisu knjižnica.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 3</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F01_S03</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li administrator izmijeniti podatke knjižnice.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Administrator je prijavljen u sustav. Postoji knjižnica.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S03_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Neuspješno otvaranje forme</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator NIJE odabrao knjižnicu na popisu knjižnica. Administrator je pritisao gumb "Izmijeni".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator ne odabire niti jednu knjižnicu na popisu knjižnica.</li><li>Administrator pritišće gumb "Izmijeni".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne otvara formu za izmjenu knjižnice. Sustav ispisuje poruku "Odaberite jednu knjižnicu!".</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S03_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Prikazivanje forme za izmjenu knjižnice</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao knjižnicu na popisu knjižnica. Administrator je zatim pritisao gumb "Izmijeni".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator odabire knjižnicu na popisu knjižnica.</li><li>Administrator pritišće gumb "Izmijeni".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav otvara formu za izmjenu knjižnice. Forma je popunjena sa podacima odabrane knjižnice. Podaci su točni. Polje "ID knjižnice" je onemogućeno za izmjenu.</td>
        </tr>
    </tbody>
    <thead><!-- PAO - ruši se -->
        <tr>
            <th>ID</th>
            <th>F01_S03_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ime knjižnice nije uneseno</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator se nalazi na formi za izmjenu knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator briše naziv knjižnice.</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne mijenja podatke o knjižnici. Sustav ispisuje poruku o neuspješnoj izmjeni jer je ime prazno.</td>
        </tr>
    </tbody>
    <thead><!-- PAO - ruši se -->
        <tr>
            <th>ID</th>
            <th>F01_S03_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>OIB knjižnice nije unesen</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator se nalazi na formi za izmjenu knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator briše OIB knjižnice.</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne mijenja podatke o knjižnici. Sustav ispisuje poruku o neuspješnoj izmjeni jer OIB nije unesen.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S03_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>OIB koji već postoji</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator se nalazi na formi za izmjenu knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator mijenja OIB knjižnice na već postojeći (19283758473).</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne mijenja podatke o knjižnici. Sustav ispisuje poruku o neuspješnoj izmjeni jer druga knjižnica već ima taj OIB.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S03_C06</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Cijena kašnjenja vraćanja po danu nije unesena</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator se nalazi na formi za izmjenu knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator briše cijenu kašnjenja vraćanja po danu.</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne mijenja podatke o knjižnici. Sustav ispisuje poruku o neuspješnoj izmjeni jer nije unesena cijena kašnjenja po danu.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S03_C07</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Trajanje članarine nije uneseno</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator se nalazi na formi za izmjenu knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator briše trajanje članarine.</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne mijenja podatke o knjižnici. Sustav ispisuje poruku o neuspješnoj izmjeni jer nije uneseno trajanje članarine.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S03_C08</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uspješna izmjena (ništa nije mijenjano)</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator se nalazi na formi za izmjenu knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator ne mijenja nikakve podatke.</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav mijenja podatke o prethodno odabranoj knjižnici. Podaci knjižnice se nisu promijenili.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S03_C09</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uspješna izmjena</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator se nalazi na formi za izmjenu knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator mijenja ime knjižnice.</li><li>Administrator mijenja po želji telefonski broj, elektroničku poštu i/ili adresu.</li><li>Administrator mijenja OIB knjižnice tako da taj oib već ne postoji na nekoj od knjižnica.</li><li>Administrator mijenja cijenu kašnjenja vraćanja po danu tako da je pozitivna decimalna vrijednost.</li><li>Administrator mijenja trajanje članarine tako da je pozitivna cjelobrojna vrijednost.</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav mijenja podatke o prethodno odabranoj knjižnici. Novi podaci o knjižnici vidljivi su na popisu svih knjižnica.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 4</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F01_S04</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li administrator ukloniti knjižnicu.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Administrator je prijavljen u sustav. Postoji knjižnica.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S04_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Nije odabrana niti jedna knjižnica</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao popis svih knjižnica.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator ne odabire niti jednu knjižnicu.</li><li>Administrator pritišće gumb "Ukloni".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne uklanja knjižnicu. Sustav ispisuje poruku da treba odabrati jednu knjižnicu.</td>
        </tr>
    </tbody>
    <thead><!-- PAO - ne ispisuje da/ne -->
        <tr>
            <th>ID</th>
            <th>F01_S04_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Odabrana jedna knjižnica</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao popis svih knjižnica.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator odabire samo jednu knjižnicu.</li><li>Administrator pritišće gumb "Ukloni".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku upozorenja te pitanje želi li korisnik izbrisati knjižnicu. Sustav pri potvrdnom odgovoru briše knjižnicu. Knjižnica više nije vidljiva u popisu svih knjižnica.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S04_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Odabrano više knjižnica</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao popis svih knjižnica.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator odabire više knjižnica.</li><li>Administrator pritišće gumb "Ukloni".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne uklanja knjižnicu. Sustav ispisuje poruku da treba odabrati samo jednu knjižnicu.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 5</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F01_S05</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li administrator vidjeti sve zaposlenike neke knjižnice.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Administrator je prijavljen u sustav. Postoji knjižnica.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- PAO - ne ispisuje informaciju da nema zaposlenika -->
        <tr>
            <th>ID</th>
            <th>F01_S05_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Nema zaposlenika</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Svi zaposlenici" na lijevom izborniku.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator odabire opciju "Svi zaposlenici" na lijevom izborniku.</li><li>Administrator odabire knjižnicu koja nema zaposlenike.</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne prikazuje niti jednog zaposlenika za odabranu knjižnicu. Sustav ispisuje informaciju o tome da odabrana knjižnica još nema zaposlenika.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S05_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Prikaz zaposlenika odabrane knjižnice</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Svi zaposlenici" na lijevom izborniku.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator odabire opciju "Svi zaposlenici" na lijevom izborniku.</li><li>Administrator odabire knjižnicu koja ima zaposlenike (kao što je knjižnica s ID 123 - Gradska knjižnica i čitaonica Varaždin).</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav prikazuje zaposlenike odabrane knjižnice.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 6</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F01_S06</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li administrator dodati novog zaposlenika za neku knjižnicu.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Administrator je prijavljen u sustav. Postoji knjižnica.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S06_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Knjižnica nije odabrana</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Novi zaposlenik" na lijevom izborniku ili je odabrao opciju "Dodaj novog" na prikazu svih zaposlenika.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol>Administrator ne odabire knjižnicu.</ol><ol>Administrator pritišće gumb "Spremi".</ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku da knjižnica nije odabrana. Sustav ne dodaje novog zaposlenika.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S06_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>OIB nije unesen</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Novi zaposlenik" na lijevom izborniku ili je odabrao opciju "Dodaj novog" na prikazu svih zaposlenika.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol>Administrator odabire knjižnicu.</ol><ol>Administrator unosi ostale podatke po želji.</ol><ol>Administrator ne unosi OIB zaposlenika.</ol><ol>Administrator pritišće gumb "Spremi".</ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku da OIB nije unesen. Sustav ne dodaje novog zaposlenika.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S06_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Unesen OIB koji već postoji</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Novi zaposlenik" na lijevom izborniku ili je odabrao opciju "Dodaj novog" na prikazu svih zaposlenika.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol>Administrator odabire knjižnicu.</ol><ol>Administrator unosi OIB zaposlenika koji već postoji, npr. "38948392341".</ol><ol>Administrator pritišće gumb "Spremi".</ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku već postoji zaposlenik sa tim OIB-om. Sustav ne dodaje novog zaposlenika.</td>
        </tr>
    </tbody>
    <thead><!-- PAO - program se ruši -->
        <tr>
            <th>ID</th>
            <th>F01_S06_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Korisničko ime nije uneseno</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Novi zaposlenik" na lijevom izborniku ili je odabrao opciju "Dodaj novog" na prikazu svih zaposlenika.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol>Administrator odabire knjižnicu.</ol><ol>Administrator unosi ostale podatke po želji.</ol><ol>Administrator ne unosi korisničko ime.</ol><ol>Administrator pritišće gumb "Spremi".</ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku da korisničko ime nije uneseno. Sustav ne dodaje novog zaposlenika.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S06_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uneseno korisničko ime koje već postoji</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Novi zaposlenik" na lijevom izborniku ili je odabrao opciju "Dodaj novog" na prikazu svih zaposlenika.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol>Administrator odabire knjižnicu "123 - Gradska knjižnica i čitaonica Varaždin".</ol><ol>Administrator unosi korisničko ime zaposlenika koji već postoji, npr. "pcindric89".</ol><ol>Administrator pritišće gumb "Spremi".</ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku već postoji zaposlenik sa tim korisničkim imenom. Sustav ne dodaje novog zaposlenika.</td>
        </tr>
    </tbody>
    <thead><!-- PAO - program se ruši -->
        <tr>
            <th>ID</th>
            <th>F01_S06_C06</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Lozinka nije unesena</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Novi zaposlenik" na lijevom izborniku ili je odabrao opciju "Dodaj novog" na prikazu svih zaposlenika.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol>Administrator odabire knjižnicu.</ol><ol>Administrator unosi ostale podatke po želji.</ol><ol>Administrator ne unosi lozinku.</ol><ol>Administrator pritišće gumb "Spremi".</ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku da lozinka nije unesena. Sustav ne dodaje novog zaposlenika.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S06_C07</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uspješan unos novog zaposlenika</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao opciju "Novi zaposlenik" na lijevom izborniku ili je odabrao opciju "Dodaj novog" na prikazu svih zaposlenika.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol>Administrator odabire knjižnicu.</ol><ol>Administrator unosi ostale podatke po želji.</ol><ol>Uneseno korisničko ime i OIB ne postoje takvi kod ostalih zaposlenika.</ol><ol>Administrator pritišće gumb "Spremi".</ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav dodaje novog zaposlenika u sustav. Novi zaposlenik je vidljiv na popisu svih zaposlenika odabrane knjižnice.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 7</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F01_S07</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li administrator izmijeniti određene podatke zaposlenika.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Administrator je prijavljen u sustav. Postoji knjižnica. Postoji zaposlenik.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S07_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Neuspješno otvaranje forme</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator NIJE odabrao zaposlenika na popisu zaposlenika za odabranu knjižnicu. Administrator je pritisao gumb "Izmijeni".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator ne odabire niti jednog zaposlenika.</li><li>Administrator pritišće gumb "Izmijeni".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne otvara formu za izmjenu zaposlenika. Sustav ispisuje poruku "Odaberite jednog zaposlenika!".</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S07_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Prikazivanje forme za izmjenu zaposlenika</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao zaposlenika na popisu zaposlenika za odabranu knjižnicu. Administrator je pritisao gumb "Izmijeni".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator odabire jednog zaposlenika na popisu svih zaposlenika.</li><li>Administrator pritišće gumb "Izmijeni".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav otvara formu za izmjenu zaposlenika. Forma je popunjena sa podacima odabranog zaposlenika. Podaci su točni. OIB i knjižnicu nije moguće mijenjati.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S07_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ime zaposlenika nije uneseno</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao zaposlenika na popisu zaposlenika za odabranu knjižnicu. Administrator je pritisao gumb "Izmijeni".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator briše ime zaposlenika.</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav pohranjuje promjene jer ime nije obavezno. Na popisu svih zaposlenika, izmijenjen zaposlenik prikazan je bez imena.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S07_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Prezime zaposlenika nije uneseno</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao zaposlenika na popisu zaposlenika za odabranu knjižnicu. Administrator je pritisao gumb "Izmijeni".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator briše prezime zaposlenika.</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav pohranjuje promjene jer prezime nije obavezno. Na popisu svih zaposlenika, izmijenjen zaposlenik prikazan je bez prezimena.</td>
        </tr>
    </tbody>
    <thead><!-- PAO - ruši se program -->
        <tr>
            <th>ID</th>
            <th>F01_S07_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Korisničko ime zaposlenika nije uneseno</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao zaposlenika na popisu zaposlenika za odabranu knjižnicu. Administrator je pritisao gumb "Izmijeni".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator briše korisničko ime zaposlenika.</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne pohranjuje promjene. Sustav ispisuje poruku o tome da je korisničko ime obavezno polje.</td>
        </tr>
    </tbody>
    <thead><!-- PAO - ruši se program -->
        <tr>
            <th>ID</th>
            <th>F01_S07_C06</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Korisničko ime koje već postoji</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao zaposlenika na popisu zaposlenika za odabranu knjižnicu. Administrator je pritisao gumb "Izmijeni".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator mijenja korisničko ime na ono koje već postoji od zaposlenika, npr. "hmihovic".</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne pohranjuje promjene. Sustav ispisuje poruku o tome da korisničko ime već postoji.</td>
        </tr>
    </tbody>
    <thead><!-- PAO - ruši se program -->
        <tr>
            <th>ID</th>
            <th>F01_S07_C07</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Lozinka zaposlenika nije unesena</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao zaposlenika na popisu zaposlenika za odabranu knjižnicu. Administrator je pritisao gumb "Izmijeni".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator briše lozinku zaposlenika.</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne pohranjuje promjene. Sustav ispisuje poruku o tome da je lozinka obavezno polje.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S07_C08</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uspješna izmjena zaposlenika</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Administrator je odabrao zaposlenika na popisu zaposlenika za odabranu knjižnicu. Administrator je pritisao gumb "Izmijeni".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator mijenja ime i prezime po želji.</li><li>Administrator mijenja korisničko ime odabranog zaposlenika na jedno koje ne postoji kod drugih zaposlenika.</li><li>Administrator mijenja lozinku po želji.</li><li>Administrator pritišće gumb "Spremi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav mijenja podatke o odabranom zaposleniku. Novi podaci o zaposleniku vidljivi su na popisu svih zaposlenika te knjižnice.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 8</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F01_S08</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li administrator ukloniti određenog zaposlenika.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Administrator je prijavljen u sustav. Postoji knjižnica. Postoji zaposlenik.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S08_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Nije odabran niti jedan zaposlenik</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je odabrao knjižnicu za prikaz zaposlenika te knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator ne odabire niti jednog zaposlenika.</li><li>Administrator pritišće gumb "Ukloni".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne uklanja zaposlenika. Sustav ispisuje poruku da treba odabrati jednog zaposlenika.</td>
        </tr>
    </tbody>
    <thead><!-- PAO - ne ispisuje da/ne -->
        <tr>
            <th>ID</th>
            <th>F01_S08_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Odabran jedan zaposlenik</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je odabrao knjižnicu za prikaz zaposlenika te knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator odabire samo jednog zaposlenika.</li><li>Administrator pritišće gumb "Ukloni".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku upozorenja te pitanje želi li korisnik izbrisati zaposlenika. Sustav pri potvrdnom odgovoru briše zaposlenika. Zaposlenik više nije vidljiv u popisu svih zaposlenika.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F01_S08_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Odabrano više zaposlenika</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je odabrao knjižnicu za prikaz zaposlenika te knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Administrator odabire više zaposlenika.</li><li>Administrator pritišće gumb "Ukloni".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne uklanja zaposlenika. Sustav ispisuje poruku da treba odabrati samo jednog zaposlenika.</td>
        </tr>
    </tbody>
</table>

<br>
<br>

### F02 - Prijava i odjava

<!-- Cijeli ovaj dokument predstavlja JEDAN SCENARIJ (svaki FZ ima nekoliko scenarija!) -->
<table> <!-- Tablica za scenarije 1-->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 1</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F02_S01</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti ispravno funkcioniranje prijave korisnika tako da prijavljeni korisnik vidi ispravan početni panel ovisno o tome koju ulogu ima.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik ima valjani korisnički račun u sustavu. Korisnik ima pristup internetu.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Novi testni slučaj 1 -->
        <tr>
            <th>ID</th>
            <th>F02_S01_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Neispravno korisničko ime</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je otvorio aplikaciju i nalazi se na formi za prijavu.Korisnik nije prijavljen na sustav.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi "noUsername" u polje za unos korisničkog imena</li>
                    <li>Korisnik unosi "cindricka123" u polje za unos lozinke.</li>
                    <li>Korisnik pritišće gumb "Prijava"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru za prijavu. U međuvremenu se pojavljuje prozor s greškom na kojem piše "Unijeli ste krive korisničke podatke!"</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead> <!--Novi testni slučaj 2-->
        <tr>
            <th>ID</th>
            <th>F02_S01_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Neispravna korisnička lozinka</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je otvorio aplikaciju i nalazi se na formi za prijavu.Korisnik nije prijavljen na sustav.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi "pcindric89" u polje za unos korisničkog imena</li>
                    <li>Korisnik unosi "noPass" u polje za unos lozinke.</li>
                    <li>Korisnik pritišće gumb "Prijava"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru za prijavu. U međuvremenu se pojavljuje prozor s greškom na kojem piše "Unijeli ste krive korisničke podatke!"</td>
        </tr>
    </tbody>
    <thead> <!--Novi testni slučaj 3-->
        <tr>
            <th>ID</th>
            <th>F02_S01_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Neispravni korisnički podaci</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je otvorio aplikaciju i nalazi se na formi za prijavu. Korisnik nije prijavljen na sustav.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi "noUsername" u polje za unos korisničkog imena</li>
                    <li>Korisnik unosi "noPass" u polje za unos lozinke.</li>
                    <li>Korisnik pritišće gumb "Prijava"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru za prijavu. U međuvremenu se pojavljuje prozor s greškom na kojem piše "Unijeli ste krive korisničke podatke!"</td>
        </tr>
    </tbody>
    <thead> <!--Novi testni slučaj 4-->
        <tr>
            <th>ID</th>
            <th>F02_S01_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Prazni korisnički podaci</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je otvorio aplikaciju i nalazi se na formi za prijavu. Korisnik nije prijavljen na sustav.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Prijava"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru za prijavu. U međuvremenu se pojavljuje prozor s greškom na kojem piše "Unijeli ste krive korisničke podatke!"</td>
        </tr>
    </tbody>
    <thead> <!--Novi testni slučaj 5-->
        <tr>
            <th>ID</th>
            <th>F02_S01_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Korisniku je istekla članarina</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je otvorio aplikaciju i nalazi se na formi za prijavu. Korisnik nije prijavljen na sustav.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi "megi" u polje za unos korisničkog imena</li>
                    <li>Korisnik unosi "megi123" u polje za unos lozinke.</li>
                    <li>Korisnik pritišće gumb "Prijava"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru za prijavu. U međuvremenu se prikazuje prozor s greškom na kojem piše "Članarina je istekla! Članarinu možete produljiti u svojoj knjižnici."</td>
        </tr>
    </tbody>
    <thead> <!--Novi testni slučaj 6-->
        <tr>
            <th>ID</th>
            <th>F02_S01_C06</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ispravni korisnički podaci</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je otvorio aplikaciju i nalazi se na formi za prijavu. Korisnik nije prijavljen na sustav.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi "pcindric89" u polje za unos korisničkog imena</li>
                    <li>Korisnik unosi "cindricka123" u polje za unos lozinke.</li>
                    <li>Korisnik pritišće gumb "Prijava"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija otvara pripadajući panel ovisno koji je korisnik prijavljen i svim funkcionalnostima koje taj korisnik ima (npr. ako se prijavi zaposlenik prikazat će se admin panel, a za zaposlenika će se prikazati zaposlenički panel).</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za scenarije -->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F02_S02</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti ispravno funkcioniranje odjave svih vrsta korisnika.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik ima valjani korisnički račun u sustavu. Korisnik je prijavljen u sustav. Korisnik ima pristup internetu.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead> <!--Novi testni slučaj 1-->
        <tr>
            <th>ID</th>
            <th>F02_S02_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td> Odjava korisnika iz aplikacije</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je prijavljen u aplikaciju i nalazi se na panelu svojstven njegovoj ulozi (admin, zaposlenik. član).</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Odjava" u donjem lijevom kutu prozora.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija vraća korisnika na prozor za prijavu.</td>
        </tr>
    </tbody>
</table>

### F03 - Upravljanje katalogom knjiga


<table> <!-- Tablica za scenarije -->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 1</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F03_S01 - Unos nove knjige</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Osigurati da aplikacija ne prestaje s radom i da se ne ponaša neočekivano pri unošenju nove knjige..</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik je prijavljen kao zaposlenik knjižnice.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Prazno polje za ime knjige</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik ostavlja ime knjige prazno.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos nove knjige i pokazuje poruku da se mora unijeti ime knjige.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Krivi format datuma izdavanja.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi sva obavezna polja i odabire prije sljedeće navedenog.</li>
                    <li>Korisnik upisuje datum u formatu koji je različit od dd-MM-yyyy.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos nove knjige i pokazuje poruku da se za datum izdavanja mora koristiti format dd-MM-yyyy.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ne numerički unos za broj stranica.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi sva obavezna polja i odabire prije sljedeće navedenog.</li>
                    <li>Korisnik za broj stranica unosi ne numerički unos ili negativan broj.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos nove knjige i pokazuje poruku da se za broj stranica može unijeti samo validna brojčana vrijednost.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Radio gumb za odabir je li knjiga digitalna nije odabran.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi sva obavezna polja i odabire prije sljedeće navedenog.</li>
                    <li>Korisnik ne odabire nijedan radio gumb.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos nove knjige i pokazuje poruku da mora odabrati jedan od dva radio gumba.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Prazno polje za broj primjeraka.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi sva obavezna polja i odabire prije sljedeće navedenog.</li>
                    <li>Korisnik ostavlja broj primjeraka prazno.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos nove knjige i pokazuje poruku da se mora unijeti broj primjeraka.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C06</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ne numerički unos za broj primjeraka.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi sva obavezna polja i odabire prije sljedeće navedenog.</li>
                    <li>Korisnik unosi ne numerički unos ili negativan broj za broj primjeraka.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos nove knjige i pokazuje poruku da se za broj primjeraka može unijeti samo validna brojčana vrijednost.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C07</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Prazan odabir za žanr.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi sva obavezna polja i odabire prije sljedeće navedenog.</li>
                    <li>Korisnik ostavlja žanr prazan.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos nove knjige i pokazuje poruku da se mora odabrati žanr.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C08</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Prazan odabir za autora.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi sva obavezna polja i odabire prije sljedeće navedenog.</li>
                    <li>Korisnik ostavlja odabir autora prazno.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos nove knjige i pokazuje poruku da se mora odabrati autor.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C09</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Prazno polje za ime žanra.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige pritisnuo <b>"Novi žanr"</b>.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik ostavlja ime žanra prazno.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos novog žanra i pokazuje poruku da se mora upisati ime žanra.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C10</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Prazno polje za ime autora.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige pritisnuo <b>"Novi autor"</b>.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik ostavlja ime autora prazno.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos novog autora i pokazuje poruku da se mora upisati ime autora.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
     <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C11</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Prazno polje za prezime autora.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige pritisnuo <b>"Novi autor"</b>.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi ime autora.</li>
                    <li>Korisnik ostavlja prezime autora prazno.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos novog autora i pokazuje poruku da se mora upisati prezime autora.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C12</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Krivi format datuma rođenja.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige pritisnuo <b>"Novi autor"</b>.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi sva obavezna polja prije sljedeće navedenog.</li>
                    <li>Korisnik upisuje datum u formatu koji je različit od dd-MM-yyyy.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos novog autora i pokazuje poruku da se za datum rođenja mora koristiti format dd-MM-yyyy.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C13</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Korisnik uspješno unosi novu knjigu ostavljajući sva neobavezna polja prazna.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik upisuje pravilne unose u polja i odabire: <b>ime, radio dugme digitalna, broj primjeraka, žanr i autora</b>.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos nove knjige i pokazuje poruku da je unos uspješan.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C14</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Korisnik uspješno unosi novu knjigu popunjavajući i neobavezna polja.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik upisuje pravilne unose u sva polja i pravilno odabire sve odabire.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos nove knjige i pokazuje poruku da je unos uspješan.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C15</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Korisnik uspješno unosi novi žanr.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige pritisnuo <b>"Novi žanr"</b>.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik upisuje ime žanra.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos novog žanra i pokazuje poruku da je unos uspješan te vraća korisnika na ekran za unos nove knjige.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C16</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Korisnik uspješno unosi novog autora ostavljajući datum rođenja prazno.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige pritisnuo <b>"Novi autor"</b>.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik upisuje informacije u obavezna polja.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos novog autora i pokazuje poruku da je unos uspješan te vraća korisnika na ekran za unos nove knjige.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C17</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Korisnik uspješno unosi novog autora popunjavajući sva polja.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige pritisnuo <b>"Novi autor"</b>.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik upisuje validne unose u sva polja.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos novog autora i pokazuje poruku da je unos uspješan te vraća korisnika na ekran za unos nove knjige.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C18</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Gumb "Odustani" od ekrana "Unos nove knjige" vodi na ekran "Odabir radnje".</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb <b>"Odustani"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija korisnika vraća na ekran "Odabir radnje".</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C19</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Gumb "Odustani" od ekrana "Unos novog žanra" vodi na ekran "Unos nove knjige".</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige pritisnuo <b>"Novi žanr"</b>.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb <b>"Odustani"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija korisnika vraća na ekran "Odabir radnje" gdje su pohranjeni dotadašnji unosi i odabiri.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S01_C20</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Gumb "Odustani" od ekrana "Unos novog autora" vodi na ekran "Unos nove knjige".</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos nove knjige pritisnuo <b>"Novi autor"</b>.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb <b>"Odustani"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija korisnika vraća na ekran "Odabir radnje" gdje su pohranjeni dotadašnji unosi i odabiri.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
</table>

<table> <!-- Tablica za scenarije -->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F03_S02 - Dodavanje primjeraka knjige</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Osigurati da aplikacija ne prestaje s radom i da se ne ponaša neočekivano.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik je prijavljen kao zaposlenik knjižnice.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S02_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Prazno polje za broj novih primjeraka.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos novih primjeraka knjige.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik odabire knjigu sa popisa.</li>
                    <li>Korisnik ostavlja broj novih primjeraka prazno.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos novih primjeraka knjige i pokazuje poruku da se mora unijeti broj novih primjeraka.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S02_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ne numerički unos za broj novih primjeraka.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos novih primjeraka knjige.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik odabire knjigu sa popisa.</li>
                    <li>Korisnik unosi ne numerički unos ili negativan broj u polje za broj novih primjeraka knjige.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos novih primjeraka knjige i pokazuje poruku da broj novih primjeraka mora biti validna numerička vrijednost.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S02_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Knjiga nije odabrana.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos novih primjeraka knjige.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik ne odabire knjigu sa popisa.</li>
                    <li>Korisnik unosi broj novih primjeraka knjige.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos novih primjeraka knjige i pokazuje poruku da knjiga mora biti odabrana.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S02_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Korisnik uspješno dodaje nove primjerke knjige.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za unos novih primjeraka knjige.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik odabire knjigu sa popisa.</li>
                    <li>Korisnik unosi validan broj novih primjeraka knjige.</li>
                    <li>Korisnik pritišće gumb <b>"Unesi"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za unos novih primjeraka knjige i pokazuje poruku da su primjerci knjige uspješno dodani i osvježava ekran.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S02_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Gumb "Odustani" od ekrana "Dodajte nove primjerke knjige" vodi na ekran "Odabir radnje".</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za dodavanje novih primjeraka knjige.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb <b>"Odustani"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija korisnika vraća na ekran "Odabir radnje".</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S02_C06</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Pretraživanje knjiga.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za dodavanje novih primjeraka knjige. U bazi se nalaze knjige.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik upisuje postojeća i nepostojeća imena knjiga u tražilicu.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>U listi knjiga se tražena knjiga pokazuje ili nepokazuje ovisno o postojanju u bazi.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
</table>


<table> <!-- Tablica za scenarije -->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 3</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F03_S03 - Arhiviranje knjige</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Osigurati da aplikacija ne prestaje s radom i da se ne ponaša neočekivano.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik je prijavljen kao zaposlenik knjižnice.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S03_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Knjiga nije odabrana.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za arhiviranje knjige.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik ne odabire knjigu sa popisa.</li>
                    <li>Korisnik pritišće gumb <b>"Arhiviraj"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za arhiviranje knjige i pokazuje poruku da se mora odabrati knjiga.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S03_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Pretraživanje knjiga.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za arhiviranje knjige. U bazi se nalaze knjige.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik upisuje postojeća i nepostojeća imena knjiga u tražilicu.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>U listi knjiga se tražena knjiga pokazuje ili nepokazuje ovisno o postojanju u bazi.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S03_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Gumb "Odustani" od ekrana "Arhivirajte knjige" vodi na ekran "Odabir radnje".</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za arhiviranje knjige.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb <b>"Odustani"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija korisnika vraća na ekran "Odabir radnje".</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S03_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Korisnik uspješno arhivira odabranu knjigu.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za arhiviranje knjige. U bazi se nalaze knjige.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik odabire knjigu sa popisa.</li>
                    <li>Korisnik pritišće gumb <b>"Arhiviraj"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na ekranu za arhiviranje knjige i pokazuje poruku da je knjiga arhivirana i osvježava ekran.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
</table>




<table> <!-- Tablica za scenarije -->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 4</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F03_S04 - Pregled arhive</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Osigurati da aplikacija ne prestaje s radom i da se ne ponaša neočekivano.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik je prijavljen kao zaposlenik knjižnice. Postoje arhivirane knjige.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S04_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Arhivirane knjige se prikazuju.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za pregled arhive.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik gleda je li popis arhive ispravan.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ispravno pokazuje popis arhiviranih knjiga.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F03_S04_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Gumb "Natrag" od ekrana "Arhiva" vodi na ekran "Odabir radnje".</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za pregled arhive.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb <b>"Natrag"</b>.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija korisnika vraća na ekran "Odabir radnje".</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
</table>

<br>
<br>

### F04 - Posudba knjiga

<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 1</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F04_S01</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li zaposlenik vidjeti sve posudbe.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Zaposlenik je prijavljen u sustav.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- PAO - nema "loadera" -->
        <tr>
            <th>ID</th>
            <th>F04_S01_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Postoje posudbe</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je odabrao opciju "Posudbe" na lijevom izborniku. Knjižnica prijavljenog zaposlenika ima posudbe.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik odabire opciju "Posudbe" na lijevom izborniku.</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Dok se učitavaju posudbe, ne prikazuje se "loader". Sustav prikazuje sve posudbe za knjižnicu prijavljenog zaposlenika. Za posudbe su ispisane sve potrebne informacije.</td>
        </tr>
    </tbody>
    <thead><!-- PAO - nema poruke o nedostatku posudbi -->
        <tr>
            <th>ID</th>
            <th>F04_S01_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ne postoje posudbe</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je odabrao opciju "Posudbe" na lijevom izborniku. Knjižnica prijavljenog zaposlenika NEMA posudbe.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik odabire opciju "Posudbe" na lijevom izborniku.</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne prikazuje posudbe. Sustav ispisuje poruku o tome da nema posudbi.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F04_S02</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li zaposlenik vidjeti posudbe poredane po statusu.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Zaposlenik je prijavljen u sustav. Postoje posudbe s različitim statusima.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F04_S02_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Posudbe su poredane po statusu</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je odabrao opciju "Posudbe" na lijevom izborniku. Knjižnica prijavljenog zaposlenika ima posudbe.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik odabire opciju "Posudbe" na lijevom izborniku.</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sve su posudbe poredane prema statusu te se mogu pregledati posudbe određenog statusa.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 3</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F04_S03</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li zaposlenik označiti posudbu na čekanju da je posuđena.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Zaposlenik je prijavljen u sustav. Postoju posudba na čekanju.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F04_S03_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Označavanje posudbe kao "Posuđena" odabirom posudbe</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je odabrao opciju "Posudbe" na lijevom izborniku. Knjižnica prijavljenog zaposlenika ima posudbe.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik ide na karticu "Na čekanju".</li><li>Zaposlenik odabire jednu posudbu.</li><li>Zaposlenik odabire gumb "Posudi knjigu".</li><li>Zaposlenik odabire gumb "Posudi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav mijenja status posudbe na "Posuđena". Posudba više nije vidljiva na kartici "Na čekanju". Posudba je vidljiva na kartici "Trenutno posuđene".</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F04_S03_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Označavanje posudbe kao "Posuđena" unosom barkoda - nije unesen barkod knjige</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je odabrao opciju "Posudbe" na lijevom izborniku.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik odabire opciju "Posudi knjigu".</li><li>Zaposlenik unosi ostale ispravne informacije po izboru.</li><li>Zaposlenik NE unosi barkod knjige.</li><li>Zaposlenik pritišće gumb "Posudi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne dodaje novu posudbu sa statusom "Posuđena". Sustav ispisuje poruku greške o tome da treba unijeti barkod knjige.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F04_S03_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Označavanje posudbe kao "Posuđena" unosom barkoda - nije unesen barkod člana</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je odabrao opciju "Posudbe" na lijevom izborniku.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik odabire opciju "Posudi knjigu".</li><li>Zaposlenik unosi ostale ispravne informacije po izboru.</li><li>Zaposlenik NE unosi barkod člana.</li><li>Zaposlenik pritišće gumb "Posudi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne dodaje novu posudbu sa statusom "Posuđena". Sustav ispisuje poruku greške o tome da treba unijeti barkod člana.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F04_S03_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Označavanje posudbe kao "Posuđena" unosom barkoda - nije uneseno trajanje posudbe</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je odabrao opciju "Posudbe" na lijevom izborniku.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik odabire opciju "Posudi knjigu".</li><li>Zaposlenik unosi ostale ispravne informacije po izboru.</li><li>Zaposlenik NE unosi trajanje posudbe.</li><li>Zaposlenik pritišće gumb "Posudi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne dodaje novu posudbu sa statusom "Posuđena". Sustav ispisuje poruku greške o tome da treba unijeti trajanje posudbe.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F04_S03_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Označavanje posudbe kao "Posuđena" unosom barkoda - barkod knjige koji ne postoji</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je odabrao opciju "Posudbe" na lijevom izborniku.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik odabire opciju "Posudi knjigu".</li><li>Zaposlenik unosi ostale ispravne informacije po izboru.</li><li>Zaposlenik unosi barkod knjige koji ne postoji ili ne postoji u toj knjižnici.</li><li>Zaposlenik pritišće gumb "Posudi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne dodaje novu posudbu sa statusom "Posuđena". Sustav ispisuje poruku greške o tome da knjiga s tim barkodom ne postoji.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F04_S03_C06</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Označavanje posudbe kao "Posuđena" unosom barkoda - barkod člana koji ne postoji</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je odabrao opciju "Posudbe" na lijevom izborniku.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik odabire opciju "Posudi knjigu".</li><li>Zaposlenik unosi ostale ispravne informacije po izboru.</li><li>Zaposlenik unosi barkod člana koji ne postoji ili nije učlanjen u tu knjižnicu.</li><li>Zaposlenik pritišće gumb "Posudi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne dodaje novu posudbu sa statusom "Posuđena". Sustav ispisuje poruku greške o tome da član s tim barkodom ne postoji.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F04_S03_C07</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Označavanje posudbe kao "Posuđena" unosom barkoda - postojeća posudba</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je odabrao opciju "Posudbe" na lijevom izborniku.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik odabire opciju "Posudi knjigu".</li><li>Zaposlenik unosi barkod knjige i člana za postojeću posudbu koja ima status "Posuđena" ili "Kasni".</li><li>Zaposlenik pritišće gumb "Posudi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne dodaje novu posudbu sa statusom "Posuđena". Sustav ispisuje poruku greške o tome da već postoji ta posudba.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F04_S03_C08</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Označavanje posudbe kao "Posuđena" unosom barkoda</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je odabrao opciju "Posudbe" na lijevom izborniku.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik odabire opciju "Posudi knjigu".</li><li>Zaposlenik unosi barkod knjige i člana za posudbu koja ne postoji ili ima status "Na čekanju" ili je prethodna, vraćena posudba.</li><li>Zaposlenik pritišće gumb "Posudi".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav dodaje novu posudbu sa statusom "Posuđena". Ako je postojala ista posudba sa statusom "Na čekanju", njoj se mijenja status u "Posuđena" i zapisuje se datum posudbe i trajanje. Posudba je vidljiva na kartici "Trenutno posuđene".</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 4</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F04_S04</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti hoće li posudbe promijeniti status iz "trenutno posuđene" u "kasne" kada prođe rok.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Zaposlenik je prijavljen u sustav. Postoji posudba sa statusom "trenutno posuđena".</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F04_S04_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Posudba mijenja status</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Postoji posudba za knjižnicu zaposlenika. Posudba ima trenutni datum.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li></li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav automatski mijenja status posudbe iz "Trenutno posuđena" u "Kasni".</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F04_S04_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Posudba ne mijenja status</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Postoji posudba za knjižnicu zaposlenika. Posudba ima datum posudbe nakon sadašnjeg (još ne kasni).</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li></li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ne mijenja status posudbe.</td>
        </tr>
    </tbody>
</table>

<br>
<br>

### F05 - Vraćanje knjige

<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 1</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F05_S01</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li zaposlenik vratiti knjigu.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Zaposlenik je prijavljen u sustav. Postoji posudba sa statusom "trenutno posuđena" ili "kasni".</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F05_S01_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Vraćanje posudbe odabirom</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je na kartici "Trenutno posuđene". Postoji posudba sa statusom "Trenutno posuđena".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik odabire posudbu.</li><li>Zaposlenik pritišće gumb "Vrati knjigu".</li><li>Zaposlenik pritišće gumb "Provjeri".</li><li>Zaposlenik pritišće gumb "Vrati knjigu".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav prvo ispisuje informacije o posudbi. Sustav NE ispisuje informacije o kašnjenju, odnosno ispisuje da posudba ne kasni. Sustav mijenja status posudbe iz "Posuđena" u "Vraćena".</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F05_S01_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Vraćanje posudbe koja kasni odabirom</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je na kartici "Kasne". Postoji posudba sa statusom "Kasni".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik odabire posudbu.</li><li>Zaposlenik pritišće gumb "Vrati knjigu".</li><li>Zaposlenik pritišće gumb "Provjeri".</li><li>Zaposlenik pritišće gumb "Vrati knjigu".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav prvo ispisuje informacije o posudbi te informacije o kašnjenju. Sustav mijenja status posudbe iz "Posuđena" u "Vraćena".</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F05_S01_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Vraćanje posudbe unosom barkoda - nije unesen barkod knjige</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je na zaslonu za vraćanje posudbe.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik NE unosi barkod knjige.</li><li>Zaposlenik unosi barkod člana.</li><li>Zaposlenik pritišće gumb "Provjeri".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku greške o tome da barkod knjige mora biti unesen.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F05_S01_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Vraćanje posudbe unosom barkoda - nije unesen barkod člana</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je na zaslonu za vraćanje posudbe.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik NE unosi barkod člana.</li><li>Zaposlenik unosi barkod knjige.</li><li>Zaposlenik pritišće gumb "Provjeri".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku greške o tome da barkod člana mora biti unesen.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F05_S01_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Vraćanje posudbe unosom barkoda - barkod člana koji ne postoji</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je na zaslonu za vraćanje posudbe.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik unosi barkod člana koji ne postoji.</li><li>Zaposlenik unosi barkod knjige.</li><li>Zaposlenik pritišće gumb "Provjeri".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku greške o tome da član s tim barkodom ne postoji.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F05_S01_C06</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Vraćanje posudbe unosom barkoda - barkod knjige koji ne postoji</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je na zaslonu za vraćanje posudbe.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik unosi barkod knjige koji ne postoji.</li><li>Zaposlenik unosi barkod člana.</li><li>Zaposlenik pritišće gumb "Provjeri".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku greške o tome da knjiga s tim barkodom ne postoji.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F05_S01_C07</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Vraćanje posudbe unosom barkoda - posudba ne postoji</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je na zaslonu za vraćanje posudbe. Ne postoji posudba s tim barkodom knjige i člana.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik unosi barkod knjige koji postoji za posudbu koja ne postoji.</li><li>Zaposlenik unosi barkod člana koji postoji za posudbu koja ne postoji.</li><li>Zaposlenik pritišće gumb "Provjeri".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku greške da trenutna posudba ne postoji.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F05_S01_C08</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Vraćanje posudbe unosom barkoda - posudba je na čekanju ili je prethodna</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je na zaslonu za vraćanje posudbe. Postoji posudba s tim barkodom člana i knjige, no ili ima status "Na čekanju", ili "Prethodna".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik unosi barkod knjige.</li><li>Zaposlenik unosi barkod člana.</li><li>Zaposlenik pritišće gumb "Provjeri".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav ispisuje poruku greške da trenutna posudba ne postoji.</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F05_S01_C09</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Vraćanje posudbe unosom barkoda</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je na zaslonu za vraćanje posudbe. Postoji posudba s tim barkodom člana i knjige i ima status "Posuđena".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik odabire posudbu.</li><li>Zaposlenik pritišće gumb "Vrati knjigu".</li><li>Zaposlenik unosi barkod knjige.</li><li>Zaposlenik unosi barkod člana.</li><li>Zaposlenik pritišće gumb "Provjeri".</li><li>Zaposlenik pritišće gumb "Vrati knjigu".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav prvo ispisuje informacije o posudbi. Sustav NE ispisuje informacije o kašnjenju, odnosno ispisuje da posudba ne kasni. Sustav mijenja status posudbe iz "Posuđena" u "Vraćena".</td>
        </tr>
    </tbody>
    <thead><!-- PROŠAO -->
        <tr>
            <th>ID</th>
            <th>F05_S01_C10</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Vraćanje posudbe koja kasni unosom barkoda</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik je na zaslonu za vraćanje posudbe. Postoji posudba s tim barkodom člana i knjige i ima status "Kasni".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td><ol><li>Zaposlenik odabire posudbu.</li><li>Zaposlenik pritišće gumb "Vrati knjigu".</li><li>Zaposlenik unosi barkod knjige.</li><li>Zaposlenik unosi barkod člana.</li><li>Zaposlenik pritišće gumb "Provjeri".</li><li>Zaposlenik pritišće gumb "Vrati knjigu".</li></ol></td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav prvo ispisuje informacije o posudbi te informacije o kašnjenju. Sustav mijenja status posudbe iz "Posuđena" u "Vraćena".</td>
        </tr>
    </tbody>
</table>


### F06 - Upravljanje članstvom

<table> <!-- Tablica za scenarije 1-->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 1</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F06_S01</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti ispravno pretraživanje korisnika po imenu i prezimenu za lakše pronalaženje.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik mora prijavljen u sustav kao zaposlenik.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Novi testni slučaj 1 -->
        <tr>
            <th>ID</th>
            <th>F06_S01_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Filtriranje korisnika po imenu</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu kojoj pristupa pritiskom na gumb `Upravljanje članstvom` na navigaciji. Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik upisuje "Sebastijan" u polje u gornjem desnom kutu ekrana.</li>
                    <li>Korisnik pritišće gumb "Filtriraj"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru te prikazuje tablicu s recima korisnika koji imaju ime "Sebastijan".</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Novi testni slučaj 2 -->
        <tr>
            <th>ID</th>
            <th>F06_S01_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Filtriranje korisnika po prezimenu</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu kojoj pristupa pritiskom na gumb `Upravljanje članstvom` na navigaciji. Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik upisuje "Kralj" u polje u gornjem desnom kutu ekrana.</li>
                    <li>Korisnik pritišće gumb "Filtriraj"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru te prikazuje tablicu s recima korisnika koji imaju prezime "Kralj".</td>
        </tr>
    </tbody>
    <thead><!-- Novi testni slučaj 3 -->
        <tr>
            <th>ID</th>
            <th>F06_S01_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Filtriranje korisnika po imenu i prezimenu</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu kojoj pristupa pritiskom na gumb `Upravljanje članstvom` na navigaciji. Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik upisuje "Sebastija Kralj" u polje u gornjem desnom kutu ekrana.</li>
                    <li>Korisnik pritišće gumb "Filtriraj"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru te prikazuje tablicu s recima korisnika koji imaju ima ime "Sebastijan" i prezime "Kralj".</td>
        </tr>
    </tbody>
    <thead><!-- Novi testni slučaj 4 -->
        <tr>
            <th>ID</th>
            <th>F06_S01_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Filtriranje krorisnik akoji ne postoji</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu kojoj pristupa pritiskom na gumb `Upravljanje članstvom` na navigaciji. Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik upisuje "Petra Perković" u polje u gornjem desnom kutu ekrana.</li>
                    <li>Korisnik pritišće gumb "Filtriraj"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru te prikazuje praznu tablicu.</td>
        </tr>
    </tbody>
    <thead><!-- Novi testni slučaj 5 -->
        <tr>
            <th>ID</th>
            <th>F06_S01_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Čišćenje filtera nakon pretraživanja</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu kojoj pristupa pritiskom na gumb `Upravljanje članstvom` na navigaciji. Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik upisuje "Sebastijan Kralj" u polje u gornjem desnom kutu ekrana.</li>
                    <li>Korisnik pritišće gumb "Filtriraj"</li>
                    <li>Korisnik pritišće gumb "Očisti filter"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru te nakon pritiska gumba "Filtriraj" prikazuje tablicu  s retkom gdje su ime i prezime "Sebastijan Kralj". Nakon pritiska gumba"Očidti filter", tablica bi trebala prikazivati sve članove te knjižnice.</td>
        </tr>
    </tbody>
</table>


<table> <!-- Tablica za scenarije 2-->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F06_S02</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti funkcioniranje registracije članova knjižnice i upis u bazu podataka.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik mora prijavljen u sustav kao zaposlenik.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Novi testni slučaj 1 -->
        <tr>
            <th>ID</th>
            <th>F06_S02_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Upisani znakovi umjesto brojeva u polje za OIB</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Registriraj člana". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik unosi "1111111mmmm" u polje za OIB.</li>
                    <li>Zaposlenik unosi sve preostale podatke koje pored oznake imaju zvijezdicu.</li>
                    <li>Korisnik pritišće gumb "Spremi"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru za registraciju člana. U međuvremenu se pojavljuje prozor s greškom na kojem piše "Obavezni podaci člana nisu uneseni ili su krivo uneseni!"</td>
        </tr>
    </tbody>
    <thead><!-- Novi testni slučaj 2 -->
        <tr>
            <th>ID</th>
            <th>F06_S02_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Upisan OIB koji već postoji</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Registriraj člana". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik unosi "23423455869" u polje za OIB.</li>
                    <li>Zaposlenik unosi sve preostale podatke koje pored oznake imaju zvijezdicu.</li>
                    <li>Korisnik pritišće gumb "Spremi"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru za registraciju člana. U međuvremenu se pojavljuje prozor s greškom na kojem piše "OIB već postoji!"</td>
        </tr>
    </tbody>
    <thead><!-- Novi testni slučaj 3 -->
        <tr>
            <th>ID</th>
            <th>F06_S02_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Upisano korisničko ime koje već postoji</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Registriraj člana". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik unosi "horvatkr" u polje za korisničko ime.</li>
                    <li>Zaposlenik unosi sve preostale podatke koje pored oznake imaju zvijezdicu.</li>
                    <li>Korisnik pritišće gumb "Spremi"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru za registraciju člana. U međuvremenu se pojavljuje prozor s greškom na kojem piše "Korisničko ime već postoji!".</td>
        </tr>
    </tbody>
    <thead><!-- Novi testni slučaj 4 -->
        <tr>
            <th>ID</th>
            <th>F06_S02_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Nisu uneseni podaci u obavezna polja (označena zvjezdicom * )</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Registriraj člana". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik ne unosi podatke u jedno ili sva obavezna polja (označena zvjezdicom * ).</li>
                    <li>Korisnik pritišće gumb "Spremi"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru za registraciju člana. U međuvremenu se pojavljuje prozor s greškom na kojem piše "Obavezni podaci člana nisu uneseni ili su krivo uneseni!".</td>
        </tr>
    </tbody>
    <thead><!-- Novi testni slučaj 5 -->
        <tr>
            <th>ID</th>
            <th>F06_S02_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ispravno upisani svi obavezni podaci</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Registriraj člana". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik unosi "45672345678" u polje za OIB.</li>
                    <li>Zaposlenik unosi "megica08" u polje za korisničko ime.</li>
                    <li>Zaposlenik unosi "lozinka123" u polje za lozinku.</li>
                    <li>Zaposlenik pritišće gumb "Generiraj Barkod"</li>
                    <li>Zaposlenik pritišće gumb "Spremi"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija zatvara prozor "Registriraj člana" te nam prikazuje prozor "Članovi knjižnice". Na tom zaslonu vidljiva je tablica koja uzadnjem retku ima vidljive samo obavezne podatke novoregistriranog člana.</td>
        </tr>
    </tbody>
    <thead><!-- Novi testni slučaj 6 -->
        <tr>
            <th>ID</th>
            <th>F06_S02_C06</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ispravno upisani svi obavezni i neobavezni podaci</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Registriraj člana". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik unosi "Magdalena" u polje za ime.</li>
                    <li>Zaposlenik unosi "Markovinović" u polje za prezime.</li>
                    <li>Zaposlenik unosi "45672345678" u polje za OIB.</li>
                    <li>Zaposlenik unosi "megica08" u polje za korisničko ime.</li>
                    <li>Zaposlenik unosi "lozinka123" u polje za lozinku.</li>
                    <li>Zaposlenik pritišće gumb "Generiraj Barkod"</li>
                    <li>Zaposlenik pritišće gumb "Spremi"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija zatvara prozor "Registriraj člana" te nam prikazuje prozor "Članovi knjižnice". Na tom zaslonu vidljiva je tablica koja uzadnjem retku ima vidljive obavezne i ne obavezne podatke novoregistriranog člana.</td>
        </tr>
    </tbody>
    <thead><!-- Novi testni slučaj 7 -->
        <tr>
            <th>ID</th>
            <th>F06_S02_C07</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Odustajanje od spremanja podataka člana</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Registriraj člana". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik unosi "Magdalena" u polje za ime.</li>
                    <li>Zaposlenik unosi "Markovinović" u polje za prezime.</li>
                    <li>Zaposlenik unosi "45672345678" u polje za OIB.</li>
                    <li>Zaposlenik unosi "megica08" u polje za korisničko ime.</li>
                    <li>Zaposlenik unosi "lozinka123" u polje za lozinku.</li>
                    <li>Zaposlenik pritišće gumb "Generiraj Barkod"</li>
                    <li>Zaposlenik pritišće gumb "Odustani"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija zatvara prozor "Registriraj člana" te nam prikazuje prozor "Članovi knjižnice". Na tom zaslonu vidljiva je tablica koja se nije promjenila tj. nema novih redaka.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za scenarije 3-->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 3</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F06_S03</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti funkcioniranje uređivanja već postojećih članova knjižnice i upis promjena u bazu podataka.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik mora prijavljen u sustav kao zaposlenik.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Novi testni slučaj 1 -->
        <tr>
            <th>ID</th>
            <th>F06_S03_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uređivanje odabranog člana</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Članovi knjižnice". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik označava člana "Kristijan Horvat" pritiskom na njegov red u tablici.</li>
                    <li>Zaposlenik pritišće gumb "Uredi člana".</li>
                    <li>Zaposlenik unosi "Petar" u polje za ime.</li>
                    <li>Zaposlenik unosi "Krešimir" u polje za prezime.</li>
                    <li>Zaposlenik pritišće gumb "Spremi"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija zatvara prozor "Uredi člana" te nam prikazuje prozor "Članovi knjižnice". Na tom zaslonu vidljiva je redak u tablici s promjenjenim imenom i prezimenom i nepromjenjenim ostalim podacima.</td>
        </tr>
    </tbody>
    <thead><!-- Novi testni slučaj 2 -->
        <tr>
            <th>ID</th>
            <th>F06_S03_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uređivanje ne odabranog člana</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Članovi knjižnice". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik pritišće gumb "Uredi člana".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru "Članovi knjižnice". U međuvremenu se pojavljuje prozor s greškom na kojem piše "Odaberite člana!"</td>
        </tr>
    </tbody>
    <thead><!-- Novi testni slučaj 3 -->
        <tr>
            <th>ID</th>
            <th>F06_S03_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Odustajanje od uređivanja odabranog člana</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Članovi knjižnice". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik označava člana "Kristijan Horvat" pritiskom na njegov red u tablici.</li>
                    <li>Zaposlenik pritišće gumb "Uredi člana".</li>
                    <li>Zaposlenik unosi "Petar" u polje za ime.</li>
                    <li>Zaposlenik unosi "Krešimir" u polje za prezime.</li>
                    <li>Zaposlenik pritišće gumb "Odustani"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru "Članovi knjižnice". Na tom zaslonu vidimo tablicu s ne promjenjenim recima.</td>
        </tr>
    </tbody>
</table>
</table>


<table> <!-- Tablica za scenarije 4-->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 4</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F06_S04</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti funkcioniranje brisanja člana iz baze članova.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik mora prijavljen u sustav kao zaposlenik.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Novi testni slučaj 1 -->
        <tr>
            <th>ID</th>
            <th>F06_S04_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Član nije odabran</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Članovi knjižnice". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik pritišće gumb "Izbriši člana".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na istom prozoru i u međuvremenu se prikazuje prozor s greškom na kojem piše "Odaberite člana!" </td>
        </tr>
    </tbody>
    <thead><!-- Novi testni slučaj 2 -->
        <tr>
            <th>ID</th>
            <th>F06_S04_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Brisanje člana koji nije vratio knjige</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Članovi knjižnice". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik odabire člana "Sebastijan Kralj".</li>
                    <li>Zaposlenik pritišće gumb "Izbriši člana".</li>
                    <li>Zaposlenik pritišće gumb "OK" na prozoru upozorenja s porukom "Jeste li sigurni da želite izbrisati člana".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na istom prozoru. U tablici se i dalje prikazuje ime "Sebastijan Kralj" jer član nije vratio sve knjige. </td>
        </tr>
    </tbody>
    <thead><!-- Novi testni slučaj 3 -->
        <tr>
            <th>ID</th>
            <th>F06_S04_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uspješno brisanje člana</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Članovi knjižnice". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik odabire člana "Larisa Kralj".</li>
                    <li>Zaposlenik pritišće gumb "Izbriši člana".</li>
                    <li>Zaposlenik pritišće gumb "OK" na prozoru upozorenja s porukom "Jeste li sigurni da želite izbrisati člana".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na istom prozoru. U tablici se više ne prikazuje član "Larisa Kralj".</td>
        </tr>
    </tbody>
</table>


<table> <!-- Tablica za scenarije 5-->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 5</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F06_S05</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti funkcioniranje produljenja članstva.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik mora prijavljen u sustav kao zaposlenik.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Novi testni slučaj 1 -->
        <tr>
            <th>ID</th>
            <th>F06_S05_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Član nije odabran</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Članovi knjižnice". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik pritišće gumb "Produljnje članstva".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na istom prozoru i u međuvremenu se prikazuje prozor s greškom na kojem piše "Odaberite člana!" </td>
        </tr>
    </tbody>
    <thead><!-- Novi testni slučaj 2 -->
        <tr>
            <th>ID</th>
            <th>F06_S05_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uspješno produljenje članstva</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Članovi knjižnice". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik odabire člana "Marin Cindric".</li>
                    <li>Zaposlenik pritišće gumb "Produljenje članstva".</li>
                    <li>Zaposlenik pritišće gumb "OK" na prozoru obavijesti s porukom "Članstvo produženo!".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na istom prozoru. U tablici see prikazuje član "Marin Cindric" sa proomjenjenim datumom članstva koji bi trebao biti današnji datum. </td>
        </tr>
    </tbody>
<thead><!-- Novi testni slučaj 3 -->
        <tr>
            <th>ID</th>
            <th>F06_S05_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Članu nije isteklo članstvo</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Članovi knjižnice". Korinsnik mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik odabire člana "Sebastijan Kralj".</li>
                    <li>Zaposlenik pritišće gumb "Produljenje članstva".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na istom prozoru i u međuvremenu se prikazuje prozor s greškom na kojem piše "Članstvo još nije isteklo!" </td>
        </tr>
    </tbody>
</table>

<br>
<br>

### F07 - Pisanje i čitanje obavijesti

<table> <!-- Tablica za scenarije 1-->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 1</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F07_S01</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti ispravno funkcioniranje pisanja nove obavijesti na strani zaposlenika.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik mora biti prijavljen kao zaposlenik.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Novi testni slučaj 1 -->
        <tr>
            <th>ID</th>
            <th>F07_S01_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Unos nove obavijesti bez unosa teksta</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Sve obavijesti". Zaposlenk mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenk pritišće gumb "Nova obavijest".</li>
                    <li>Otvara se zaslon "Nova obavijest".</li>
                    <li>Zaposlenk pritišće gumb "Spremi".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na prozoru za sve obavijesti. Na dnu tablice svih obavijesti biti će vidljiva još jedna obavijest bez naslova i opisa.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead> <!--Novi testni slučaj 2-->
        <tr>
            <th>ID</th>
            <th>F07_S01_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ispravno unesena obavijest</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Sve obavijesti". Zaposlenk mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenk pritišće gumb "Nova obavijest".</li>
                    <li>Otvara se zaslon "Nova obavijest".</li>
                    <li>Zaposlenk unosi naslov "Nova obavijest" u polje za naslov obavijesti.</li>
                    <li>Zaposlenk unosi opis "Opis obavijesti" u polje za opis obavijesti.</li>
                    <li>Zaposlenk pritišće gumb "Spremi".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija se vraća na prozor "Sve obavijesti". Vidljiva je tablica sa novim retkom tj. novom obavijesti koju smo sada napisali.</td>
        </tr>
    </tbody>
    <thead> <!--Novi testni slučaj 3-->
        <tr>
            <th>ID</th>
            <th>F07_S01_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Odustajanje od spremanja obavijest</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Sve obavijesti". Zaposlenk mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenk pritišće gumb "Nova obavijest".</li>
                    <li>Otvara se zaslon "Nova obavijest".</li>
                    <li>Zaposlenk unosi naslov "Nova obavijest" u polje za naslov obavijesti.</li>
                    <li>Zaposlenk unosi opis "Opis obavijesti" u polje za opis obavijesti.</li>
                    <li>Zaposlenk pritišće gumb "Odustani".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija se vraća na prozor "Sve obavijesti". Vidljiva je ne promjenjena tablica s obavijestima od prije.</td>
        </tr>
    </tbody>
</table>


<table> <!-- Tablica za scenarije 2-->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F07_S02</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti ispravno funkcioniranje izmjene obavijesti na strani zaposlenika.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik mora biti prijavljen kao zaposlenik.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead> <!--Novi testni slučaj 1-->
        <tr>
            <th>ID</th>
            <th>F07_S02_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Objava nije odabrana</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Sve obavijesti". Zaposlenk mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenk pritišće gumb "Izmjeni".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na istom zaslonu i u prikazuje se prozor s greškom "Odaberite obavijest!".</td>
        </tr>
    </tbody>
    <thead> <!--Novi testni slučaj 2-->
        <tr>
            <th>ID</th>
            <th>F07_S02_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ispravno izmjenjivanje obavijesti</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Sve obavijesti". Zaposlenk mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenk odabire obavijest s naslovom "Novo radno vrijeme knižnice".</li>
                    <li>Zaposlenk pritišće gumb "Izmjeni".</li>
                    <li>Otvara se zaslon "Uredi obavijest".</li>
                    <li>Zaposlenk mjenja naslov u "Izmjena radnog vremena".</li>
                    <li>Zaposlenk pritišće gumb "Spermi".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija nas vraća na zaslon "Sve obavijesti". U tablici vidimo obavijest s novim naslovom i istim opisom.</td>
        </tr>
    </tbody>
    <thead> <!--Novi testni slučaj 3-->
        <tr>
            <th>ID</th>
            <th>F07_S02_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Odustajanje od izmjene objave</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Zaposlenik mora imati otvorenu kontrolu "Sve obavijesti". Zaposlenk mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenk odabire obavijest s naslovom "Novo radno vrijeme knižnice".</li>
                    <li>Zaposlenk pritišće gumb "Izmjeni".</li>
                    <li>Otvara se zaslon "Uredi obavijest".</li>
                    <li>Zaposlenk mjenja naslov u "Izmjena radnog vremena".</li>
                    <li>Zaposlenk pritišće gumb "Odustani".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija nas vraća na zaslon "Sve obavijesti". Na zaslonu je vidljiva tablica sa nepromjenjenim podacima o obavijesti.</td>
        </tr>
    </tbody>
</table>


<table> <!-- Tablica za scenarije 3-->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 3</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F07_S03</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti ispravno funkcioniranje čitanja obavijesti na strani člana knjižnice.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik biti prijavljen kao član knjižnice i imati funkcionalnu članarinu tj. članarina ne smije isteći.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead> <!--Novi testni slučaj 1-->
        <tr>
            <th>ID</th>
            <th>F07_S03_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Pregledavanje svih obavijesti knjižnice</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Član mora biti prijavljen u sustav i imati otvoren panel s navigacijom.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Član pritišće gumb na navigaciji nazvan "Obavijesti".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija otvara prozor "Sve obavijesti". Na prozoru je prikazana tablica sa svim obavijestima knjižnice.</td>
        </tr>
    </tbody>
    <thead> <!--Novi testni slučaj 2-->
        <tr>
            <th>ID</th>
            <th>F07_S03_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Pregledavanje pročitanih obavijesti</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Član mora imati otvorenu kontrolu "Sve obavijesti". Član mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Član pritišće gumb "Pročitane".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Na zaslonu se mjenjaju redovi tablice tako da se samo prikazuju oni koji su pročitani.</td>
        </tr>
    </tbody>
    <thead> <!--Novi testni slučaj 3-->
        <tr>
            <th>ID</th>
            <th>F07_S03_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Pregledavanje nepročitanih obavijesti</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Član mora imati otvorenu kontrolu "Sve obavijesti". Član mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Član pritišće gumb "Nepročitane".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Na zaslonu se mjenjaju redovi tablice tako da se samo prikazuju oni koji su nepročitani.</td>
        </tr>
    </tbody>
    <thead> <!--Novi testni slučaj 4-->
        <tr>
            <th>ID</th>
            <th>F07_S03_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Pregled detalja ne odabrane obavijesti</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Član mora imati otvorenu kontrolu "Sve obavijesti". Član mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Član pritišće gumb "Detalji".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na istom zaslonu i prikazuje nam prozor s greškom "Odaberite obavijest!"</td>
        </tr>
    </tbody>
    <thead> <!--Novi testni slučaj 5-->
        <tr>
            <th>ID</th>
            <th>F07_S03_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Pregled detalja ispravno odabrane obavijesti</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Član mora imati otvorenu kontrolu "Sve obavijesti". Član mora imati pristup internetu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Član odabire obavijest s naslovom "Ljetno Citanje: Upustite se u Knjižnicnu Avanturu!".</li>
                    <li>Član pritišće gumb "Detalji" koji otvara zaslon detalja obavijesti.</li>
                    <li>Član pritišće gumb "Natrag".</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija nakon odabira i pritiska gumba detalji prikazuje točne informavije obavijesti s odabranim naslovom. Nakon pritiska gumba natrag, vraćamo se na zaslon "Sve obavijesti".</td>
        </tr>
    </tbody>
</table>

<br>
<br>

### F08 - Pretraživanje i filtriranje knjiga

<table> <!-- Tablica za scenarije -->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 1</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F08_S01 - Pretraživanje i filtriranje kataloga knjižnice</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Osigurati da aplikacija ne prestaje s radom i da se ne ponaša neočekivano pri pretraživanju i filtriranju kataloga knjižnice.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik je prijavljen kao član knjižnice.</td>
        </tr>
    </tbody>
</table>

<table> <!-- Tablica za testne slučajeve scenarija iznad -->
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F08_S01_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ispravan rad tražilice.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za pretraživanje kataloga knjižnice. Postoje unesene knjige u bazi.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi razne podatke u tražilicu poput imena knjige, godine, imena ili prezimena pisca.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Na listi se prikazuju knjige koje odgovaraju unesenom sadržaju.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F08_S01_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ispravan rad odabira uključenosti digitalnih knjiga.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za pretraživanje kataloga knjižnice. Postoje unesene i digitalne i ne digitalne knjige u bazi.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik unosi podatke u tražilicu.</li>
                    <li>Korisnik odabire uključene digitalne knjige.</li>
                    <li>Korisnik unosi podatke u tražilicu.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Na listi se prikazuju knjige koje odgovaraju unesenom sadržaju ovisno o tome jesu li digitalne ili ne.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F08_S01_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ispravan rad odabira kriterija pretraživanja.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za pretraživanje kataloga knjižnice. Postoje unesene knjige u bazi.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik za svaki odabir kriterija pretaživanja unosi odgovarajuće podatke u tražilicu.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Na listi se prikazuju knjige koje odgovaraju unesenom sadržaju ovisno o odabranom kriteriju pretraživanja.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F08_S01_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Čišćenje filtera.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za pretraživanje kataloga knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik odabire kriterij pretraživanja.</li>
                    <li>Korisnik odabire uključenost digitalne knjige.</li>
                    <li>Korisnik unosi vrijednosti u tražilicu.</li>
                    <li>Korisnik pritišće gumb <b>"Očisti filtere"</b></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Odabir kriterija pretraživanja, uključenost digitalne knjige i tražilica se vraćaju na svoje inicijalne postavke.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F08_S01_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Otvaranje detalja knjige.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za pretraživanje kataloga knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik odabire knjigu sa popisa.</li>
                    <li>Korisnik pritišće gumb <b>"Pogledaj detalje"</b></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija otvara ekran sa detaljima odabrane knjige.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F08_S01_C06</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Otvaranje detalja knjige bez odabira knjige.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za pretraživanje kataloga knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik ne odabire knjigu sa popisa.</li>
                    <li>Korisnik pritišće gumb <b>"Pogledaj detalje"</b></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na istom ekranu i prikazuje poruku da se mora odabrati knjiga.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
</table>

<table> <!-- Tablica za scenarije -->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F08_S02 - Pregled informacija o knjizi</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Osigurati da aplikacija ne prestaje s radom i da se ne ponaša neočekivano pri pregledavanju informacija o knjizi.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik je prijavljen kao ćlan knjižnice. Korisnik je odabrao knjigu i pritisnuo na pregled njenih informacija.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F08_S02_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Otvaranje detalja knjige sa svim informacijama.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za pretraživanje kataloga knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik odabire knjigu koja je pri unosu knjige imala upisane sve njene atribute.</li>
                    <li>Korisnik pritišće gumb <b>"Pogledaj detalje"</b></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija otvara ekran sa informacijama o odabranoj knjizi. Sve informacije o knjizi se pravilno prikazuju.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F08_S02_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Otvaranje detalja knjige sa samo obaveznim informacijama.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za pretraživanje kataloga knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik odabire knjigu koja je pri unosu knjige imala upisane samo obavezne atribute.</li>
                    <li>Korisnik pritišće gumb <b>"Pogledaj detalje"</b></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija otvara ekran sa informacijama o odabranoj knjizi. Sve prazne informacije o knjizi su prazne ili je naznačeno da nije upisana informacija.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F08_S02_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Ispravan rad gumba za natrag.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za pretraživanje kataloga knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik odabire knjigu sa popisa.</li>
                    <li>Korisnik pritišće gumb <b>"Pogledaj detalje"</b></li>
                    <li>Korisnik pritišće gumb <b>"Natrag"</b></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija korisnika vraća na ekran za pretraživanje kataloga knjižnice.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
</table>

<table> <!-- Tablica za scenarije -->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 3</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F08_S03 - Popis "Želim pročitati"</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Osigurati da aplikacija ne prestaje s radom i da se ne ponaša neočekivano pri radu s popisom "Želim pročitati".</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik je prijavljen kao ćlan knjižnice.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F08_S03_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uspješno dodavanje knjige na popis.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu o detaljima odabrane ne digitalne knjige. Korisnik ima 2 ili manje knjiga dodano na popis "Želim pročitati".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb <b>"Spremi u popis "Želim pročitati".</b></li>
                    <li>Korisnik odlazi na ekran "Želim pročitati".</b></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Nakon dodavanja knjige na popis korisnika se obaviještava o dodavanju. Knjiga se nalazi na popisu.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F08_S03_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Dodavanje već dodane knjige na popis.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu o detaljima odabrane ne digitalne knjige. Korisnik odabranu knjigu ima na popisu "Želim pročitati".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb <b>"Spremi u popis "Želim pročitati".</b></li>
                    <li>Korisnik odlazi na ekran "Želim pročitati".</b></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na istom ekranu i korisniku se prikazuje poruka da je knjiga već na popisu. Knjiga nije dva puta dodana na popis.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F08_S03_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Brisanje knjige sa popisa.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu "Želim pročitati" Korisnik ima dodanu knjigu na popis.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik odabire knjigu sa popisa.</li>
                    <li>Korisnik pritišće gumb <b>"Makni knjigu sa popisa".</b></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija osvježava ekran i knjiga se više ne nalazi na popisu.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F08_S03_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Brisanje ne odabrane knjige sa popisa.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu "Želim pročitati".</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik ne odabire knjigu sa popisa.</li>
                    <li>Korisnik pritišće gumb <b>"Makni knjigu sa popisa".</b></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Aplikacija ostaje na istom ekranu i korisnika obaviještava da se mora odabrati knjiga.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
</table>

<br>
<br>

### F09 - Rezervacija knjiga

<table> <!-- Tablica za scenarije -->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 1</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F09_S01 - Rezerviranje knjiga</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Osigurati da aplikacija ne prestaje s radom i da se ne ponaša neočekivano pri rezerviranju knjiga.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik je prijavljen kao član knjižnice.</td>
        </tr>
    </tbody>
</table>


<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F09_S01_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Digitalne knjige.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu za pretraživanje kataloga knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik odabire digitalnu knjigu sa popisa.</li>
                    <li>Korisnik pritišće gumb <b>"Pogledaj detalje"</b></li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Na ekranu sa informacijama o knjizi se ne nalazi gumb za rezerviranje knjige.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F09_S01_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Rezerviranje knjige.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu o detaljima ne digitalne knjige. Korisnik ima 2 ili manje rezervacija.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb <b>"Rezerviraj".</b></li>
                    <li>Korisnik potvrđuje rezervaciju.</li>
                    <li>Korisnik odlazi na popis rezervacija.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Nakon klika na gumb <b>"Rezerviraj"</b></li> se prikazuje okvir koji traži potvrdu. Na ekranu sa informacijama o knjizi se umjesto gumba <b>"Rezerviraj"</b> prikazuje položaj na listi rezervacije za tu knjigu. Knjiga se nalazi na popisu rezervacija.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F09_S01_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Odbijanje rezerviranja knjige.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu o detaljima ne digitalne knjige. Korisnik ima 2 ili manje rezervacija.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb <b>"Rezerviraj".</b></li>
                    <li>Korisnik ne potvrđuje rezervaciju.</li>
                    <li>Korisnik odlazi na popis rezervacija.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Nakon klika na gumb <b>"Rezerviraj"</b></li> se prikazuje okvir koji traži potvrdu. Na ekranu sa informacijama o knjizi ostaje gumb <b>"Rezerviraj"</b>. Knjiga se ne nalazi na popisu rezervacija.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F09_S01_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Doseg granice broja rezervacija.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu o detaljima ne digitalne knjige. Korisnik ima 3 rezervirane knjige.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb <b>"Rezerviraj"</b></li>
                    <li>Korisnik odlazi na popis rezervacija.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Nakon klika na gumb <b>"Rezerviraj"</b></li> se prikazuje upozorenje da je dosegnut maksimalan broj rezervacija. Na ekranu sa informacijama o knjizi ostaje gumb <b>"Rezerviraj"</b>. Knjiga se ne nalazi na popisu rezervacija.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F09_S01_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uklanjanje rezervacije.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je na ekranu sa popisom svojih rezervacija. Korisnik ima rezerviranu knjigu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik odabire rezerviranu knjigu sa popisa.</li>
                    <li>Korisnik pritišće gumb <b>"Makni rezervaciju".</b></li>
                    <li>Korisnik odlazi na informacije o knjizi koju je maknuo iz rezervacije.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Nakon uklanjanja knjige iz rezervacija potvrđuje se uspješnost uklanjanja rezervacije i knjiga više nije u popisu. Na informacijama o knjizi se nalazi gumb <b>"Rezerviraj</b>, a ne pozicija korisnika.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F09_S01_C06</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Dobivanje notifikacije o podizanju rezervacije.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik ima rezerviranu knjigu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik knjižnice unosi novi primjerak knjige na stanje.</li>
                    <li>Korisnik se prijavljuje u aplikaciju.</li>
                    <li>Korisnik odlazi na popis rezervacija.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Korisnik dobiva notifikaciju da može doći po svoju rezerviranu knjigu i kada mu rezervacija istječe. Na popisu rezervacija za tu rezervaciju ima upisan datum isteka rezervacije.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F09_S01_C07</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Dobivanje notifikacije o podizanju više rezervacija.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik ima rezervirano više knjiga.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik knjižnice unosi nove primjerke knjiga na stanje.</li>
                    <li>Korisnik se prijavljuje u aplikaciju.</li>
                    <li>Korisnik odlazi na popis rezervacija.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Korisnik dobiva notifikaciju da može doći po svoje rezervirane knjige i kada mu rezervacije istječu. Na popisu rezervacija za te rezervacije ima upisan datum isteka rezervacije.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F09_S01_C08</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Istek vremena samostalne rezervacije.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik ima rezerviranu knjigu. Nijedan drugi korisnik nema rezerviranu tu knjigu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik knjižnice unosi novi primjerak knjige na stanje.</li>
                    <li>Korisnik se prijavljuje u aplikaciju.</li>
                    <li>Korisnik se ponovno prijavljuje u aplikaciju nakon isteka roka rezervacije.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Korisnik nema rezerviranu knjigu na popisu rezervacije. Na informacijama o toj knjizi je stanje knjige sa 1 veće od onoga što je bilo.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F09_S01_C09</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Istek vremena rezervacije.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik ima rezerviranu knjigu. Drugi korisnik ima rezerviranu tu knjigu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik knjižnice unosi novi primjerak knjige na stanje.</li>
                    <li>Korisnik se prijavljuje u aplikaciju.</li>
                    <li>Korisnik se ponovno prijavljuje u aplikaciju nakon isteka roka rezervacije.</li>
                    <li>Drugi korisnik se prijavljuje u aplikaciju.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Prvi korisnik nema rezerviranu knjigu na popisu rezervacije. Drugi korisnik dobiva notifikaciju da treba podići rezerviranu knjigu. Broj raspoloživih primjeraka knjige je na informacijama o knjizi 0.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F09_S01_C10</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uklanjanje potvrđene samostalne rezervacije.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik jedini ima rezerviranu knjigu. Određen je datum do kojeg mora podići rezervaciju.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik odabire rezervaciju i pritišće gumb <b>"Ukloni rezervaciju"</b>.</li>
                    <li>Korisnik odlazi na informacije o knjizi.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Korisnik više nema rezerviranu knjigu. Raspoloživost knjige je povećana za 1.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F09_S01_C11</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uklanjanje potvrđene rezervacije.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik ima rezerviranu knjigu. Drugi korisnik ima rezerviranu tu knjigu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Zaposlenik knjižnice unosi novi primjerak knjige na stanje.</li>
                    <li>Korisnik se prijavljuje u aplikaciju.</li>
                    <li>Korisnik odabire rezervaciju i pritišće gumb <b>"Ukloni rezervaciju"</b>.</li>
                    <li>Drugi korisnik se prijavljuje u aplikaciju.</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Prvi korisnik nema rezerviranu knjigu na popisu rezervacije. Drugi korisnik dobiva notifikaciju da treba podići rezerviranu knjigu. Broj raspoloživih primjeraka knjige je na informacijama o knjizi 0.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead><!-- Ovaj dio se ponavlja za svaki testni slučaj, odavde do idućeg komentara copy paste -->
        <tr>
            <th>ID</th>
            <th>F09_S01_C12</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Uklanjanje nepotvrđene rezervacije i provjera stanja</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik ima nepotvrđenu rezervaciju knjige. Nijedan drugi korisnik nema rezerviranu tu knjigu.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Korisnik uklanja knjigu iz rezervacija</li>
                    <li>Zaposlenik unosi 2 nove kopije te knjige</li>
                    <li>Korisnik odlazi na ekran o detaljima te knjige</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>U polju o dostupnosti knjige piše da je knjiga dostupna i da su dostupna 2 primjerka.</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
</table>

<br>
<br>

### F10 - Pisanje i pregled recenzija


<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 1</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F10_S01</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjera ispravne objave recenzija od strane članova tako da se napisana recenzija pohrani u bazu podataka i prikaže na popisu svih recenzija</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik ima ulogu člana knjižnice.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F10_S01_C01</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Pregled svih recenzija vezanih uz odabranu knjigu</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>Korisnik je odabrao knjigu te se nalazi na formi za prikaz detalja te knjige.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Recenzije"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Korisniku se otvara forma sa svim napisanim recenzijama za odabranu knjigu.</td>
        </tr>
    </tbody>
</table>


<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F10_S02</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjera ispravne objave recenzija od strane članova tako da se napisana recenzija pohrani u bazu podataka i prikaže na popisu svih recenzija</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik ima ulogu člana knjižnice. Korisnik je odabrao knjigu te se nalazi na formi za pregled svih recenzija.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F10_S02_C01</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Korisnik je prethodno već napisao recenziju za odabranu knjigu</td>
        </tr>
        <tr>
            <td>PREDUVJET</td>
            <td>Korisnik je već napisao recenziju za odabranu knjigu.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik odabire opciju "Dodaj recenziju"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Aplikacija ne dopušta korisniku da ponovno piše recenziju za istu knjigu. Na ekranu se pojavljuje prozor s greškom "Već si napisao recenziju za ovu knjigu!"</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>F10_S02_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>OPIS</td>
            <td>Ispravno odabrana ocjena i popunjeno polje za komentar</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>Korisnik je prethodno podigao knjigu preko sustava. Korisnik prethodno nije napisao recenziju na odabranu knjigu.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik odabire opciju "Dodaj recenziju"</li>
                    <li>Korisnik odabire ocjenu za recenziju</li>
                    <li>Korisnik upisuje dodatni komentar</li>
                    <li>Korisnik pritišće gumb "Dodaj"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Recenzija je pohranjena u bazu podataka. Korisniku se prikazuje ekran sa svim recenzijama uključujući njegovu.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>F10_S02_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>OPIS</td>
            <td>Ispravno odabrana ocjena i prazno polje za komentar</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>Korisnik je prethodno podigao knjigu preko sustava. Korisnik prethodno nije napisao recenziju na odabranu knjigu.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik odabire opciju "Dodaj recenziju"</li>
                    <li>Korisnik odabire ocjenu za recenziju</li>
                    <li>Korisnik bez ispunjavanja polja za komentar pritišće gumb "Dodaj"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Recenzija je pohranjena u bazu podataka. Korisniku se prikazuje ekran sa svim recenzijama uključujući njegovu.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>F10_S02_C04</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>OPIS</td>
            <td>Ispravno odabrana ocjena i ispunjeno polje za komentar te odustajanje od pisanja recenzije</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>Korisnik je prethodno podigao knjigu preko sustava. Korisnik prethodno nije napisao recenziju na odabranu knjigu.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik odabire opciju "Dodaj recenziju"</li>
                    <li>Korisnik odabire ocjenu za recenziju</li>
                    <li>Korisnik upisuje komentar u za to predviđeno polje</li>
                    <li>Korisnik pritišće gumb "Odustani"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Recenzija se ne pohranjuje u bazu podataka. Korisnik je vraćen na prozor gdje su prikazane sve recenzije.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>F10_S02_C05</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>OPIS</td>
            <td>Ispravno odabrana ocjena i prazno polje za komentar te odustajanje od pisanja recenzije</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>Korisnik je prethodno podigao knjigu preko sustava. Korisnik prethodno nije napisao recenziju na odabranu knjigu.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik odabire opciju "Dodaj recenziju"</li>
                    <li>Korisnik odabire ocjenu za recenziju</li>
                    <li>Korisnik pritišće gumb "Odustani"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Recenzija se ne pohranjuje u bazu podataka. Korisnik je vraćen na prozor gdje su prikazane sve recenzije.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>F10_S02_C06</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>OPIS</td>
            <td>Prazna ocjena recenzije</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>Korisnik je prethodno toga posudio knjigu. Korisnik već nije napisao recenziju za odabranu knjigu.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik odabire opciju "Dodaj recenziju"</li>
                    <li>Korisnik bez odabira ocjene pritišće gumb "Dodaj"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Aplikacija ne dodaje recenziju u bazu podataka. Na ekranu se pojavljuje prozor s greškom "Morate odabrati ocjenu prije objavljivanja recenzije!"</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>F10_S02_C07</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>OPIS</td>
            <td>Korisnik nije podigao knjigu prije pisanja recenzije.</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>Korisnik prethodno nikada nije podigao tu knjigu preko sustava.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik odabire opciju "Dodaj recenziju"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>U aplikaciji se ne otvara prozor za upisivanje detalja nove recenzije. Na ekranu se pojavljuje prozor s greškom "Moraš posuditi knjigu prije pisanja recenzije!"</td>
        </tr>
    </tbody>
</table>


<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 3</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F10_S03</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li korisnik uspješno obrisati recenziju te briše li se recenzija pravilno iz baze podataka i popisa svih recenzija.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik ima ulogu člana knjižnice. Korisnik je odabrao knjigu te se nalazi na formi za pregled svih recenzija.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F10_S03_C01</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Brisanje postojeće recenzije</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>Korisnik je prethodno podigao knjigu preko sustava. Korisnik je prethodno napisao recenziju na odabranu knjigu.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Obriši recenziju"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Recenzija se briše iz baze podataka. Korisniku se prikazuje prozor s porukom "Vaša recenzija je uspješno obrisana".</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2"></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F10_S03_C02</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Brisanje nepostojeće recenzije</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>Korisnik je prethodno podigao knjigu preko sustava. Korisnik prethodno nije napisao recenziju na odabranu knjigu.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Obriši recenziju"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Korisniku se prikazuje prozor s greškom "Niste napisali recenziju za ovu knjigu!"</td>
        </tr>
    </tbody>
</table>

<br>
<br>

### F11 - Statistika poslovanja


<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 1</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F11_S01</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li zaposlenik knjižnice pregledati cjelokupnu statistiku poslovanja prema kriteriju "Najposuđenije knjige".</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik ima ulogu zaposlenika knjižnice.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F11_S01_C01</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Pregled najposuđenijih knjiga</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>Postoje zapisi barem jedne posuđene knjige u bazi podataka.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Statistika poslovanja" na panelu</li>
                    <li>Korisnik odabire opciju "Najposuđenije knjige" u listi kriterija</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Zaposleniku se pojavljuju detalji najposuđenijih knjiga sortiranih od najviše posuđenih do najmanje.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2"></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F11_S01_C02</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Nema posuđenih knjiga u sustavu</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>U sustavu nikada nije posuđena niti jedna knjiga.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Statistika poslovanja" na panelu</li>
                    <li>Korisnik odabire opciju "Najposuđenije knjige" u listi kriterija</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Korisniku se ne prikazuju nikakvi detalji niti jedne knjige.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F11_S02</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li zaposlenik knjižnice pregledati cjelokupnu statistiku poslovanja prema kriteriju "Posudbe po žanrovima".</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik ima ulogu zaposlenika knjižnice.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F11_S02_C01</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Pregled posudbi po žanrovima</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>U bazi podataka postoje zapisi barem jedne posuđene knjige koja ima definiran žanr.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Statistika poslovanja" na panelu</li>
                    <li>Korisnik odabire opciju "Posudbe po žanrovima" u listi kriterija</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Korisniku se pojavljuje lista žanrova te broj posuđenih knjiga iz pripadajućeg žanra.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2"></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F11_S02_C02</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Nema posuđenog žanra u sustavu</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>U sustavu nikada nije posuđena knjiga koja ima definiran žanr.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Statistika poslovanja" na panelu</li>
                    <li>Korisnik odabire opciju "Posudbe po žanrovima" u listi kriterija</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Korisniku se ne prikazuje niti jedan žanr na formi.</td>
        </tr>
    </tbody>
</table>


<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 3</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F11_S03</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li zaposlenik knjižnice pregledati cjelokupnu statistiku poslovanja prema kriteriju "Statistika recenzija".</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik ima ulogu zaposlenika knjižnice.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F11_S03_C01</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Pregled statistike recenzija</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>U bazi podataka postoje zapisi barem jedne napisane recenzije od strane člana.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Statistika poslovanja" na panelu</li>
                    <li>Korisnik odabire opciju "Statistika recenzija" u listi kriterija</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Korisniku se pojavljuje lista sa svim ocjenama te koliko je svaka ocjena puta upotrebljena od strane članova.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2"></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F11_S03_C02</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Nema napisane niti jedne recenzije</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>U sustavu nikada nije napisana niti jedna recenzija od strane člana.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Statistika poslovanja" na panelu</li>
                    <li>Korisnik odabire opciju "Statistika recenzija" u listi kriterija</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Korisniku se ne prikazuje niti jedna recenzija na formi.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 4</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F11_S04</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjeriti može li zaposlenik knjižnice pregledati cjelokupnu statistiku poslovanja prema kriteriju "Prihodi".</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik ima ulogu zaposlenika knjižnice.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F11_S04_C01</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Pregled statistike prihoda</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>U bazi podataka postoje zapisi o barem jednom članu knjižnice.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Statistika poslovanja" na panelu</li>
                    <li>Korisnik odabire opciju "Prihodi" u listi kriterija</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Korisniku se pojavljuju 2 detalja: Broj registriranih članova te ukupni prihod od članarine.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2"></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F11_S04_C02</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Ne postoji član u knjižnici</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>U bazi podataka postoje zapisi o barem jednom članu knjižnice.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Statistika poslovanja" na panelu</li>
                    <li>Korisnik odabire opciju "Prihodi" u listi kriterija</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Korisniku se ne prikazuje niti jedan detalj o prihodima.</td>
        </tr>
    </tbody>
</table>

<br>
<br>

### F12 - Čitanje digitaliziranih knjiga


<table>
    <thead>
        <tr>
            <th colspan="2">SCENARIJ 1</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>F12_S01</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Provjera mogućnosti člana knjižnice da može pročitati knjigu u online formatu bez podizanja te knjige u knjižnici.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik ima ulogu člana knjižnice.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F12_S01_C01</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Čitanje postojeće knjige u digitalnoj verziji</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>Korisnik ima pristup internetu. Korisnik je odabrao knjigu te se nalazi na formi za pregled detalja te knjige. U sustavu postoji digitalna verzija odabrane knjige.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Digitalna verzija"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Korisniku se otvara in-app web browser koji prikazuje tekst knjige. Korisnik uspješno može pročitati knjigu u digitalnom obliku.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2"></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F12_S01_C02</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Pokušaj čitanja nedigitalizirane knjige</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>Korisnik ima ulogu člana. Korisnik ima pristup internetu. U sustavu ne postoji digitalna verzija odabrane knjige. Korisnik se nalazi na ekranu sa popisom svih knjiga.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik odabire knjigu</li>
                    <li>Korisnik pritišće gumb "Detalji"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Na formi za detalje knjige ne postoji gumb za digitalnu verziju jer digitalna verzija ne postoji.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2"></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F12_S01_C03</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Pokušaj čitanja digitalizirane knjige bez pristupa internetu</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>Korisnik nema pristup internetu. Korisnik je odabrao knjigu te se nalazi na formi za pregled detalja te knjige. U sustavu postoji digitalna verzija odabrane knjige.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Digitalna verzija"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Otvara se in-app web browser koji prikazuje error poruku s obzirom da se ne može spojiti na internet.</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="2"></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>ID</th>
            <th>F12_S01_C04</th>
        </tr>
        <tr>
            <td>OPIS</td>
            <td>Knjiga ima nevažeću poveznicu</td>
        </tr>
        <tr>
            <td>PREDUVJETI</td>
            <td>Korisnik ima pristup internetu. Korisnik je odabrao knjigu te se nalazi na formi za pregled detalja te knjige. U sustavu postoji digitalna verzija odabrane knjige s nevažećim linkom.</td>
        </tr>
        <tr>
            <td>KORACI</td>
            <td>
                <ol>
                    <li>Korisnik pritišće gumb "Digitalna verzija"</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>OČEKIVANI REZULTAT</td>
            <td>Korisniku se prikazuje greška s porukom "Knjiga ima nevažeću poveznicu".</td>
        </tr>
    </tbody>
</table>

</div>

# Izvještaj o provedenom testiranju

## Uvod

### Period provedbe

Period provedbe sistemskog testiranja je od 26.3.2024. do 7.4.2024. uključujući te datume.

### Uključene osobe

Uključene osobe u sistemsko testiranje su: David Matijanić, Magdalena Markovinović, Domagoj Hegedušić i Viktor Lovrić.

### Referenca na dokument plana testiranja na temelju kojeg se testiranje provodilo

Dokument plana testiranja se nalazi [ovdje](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/wiki/Sistemsko-testiranje#plan-testiranja).

### Opis tijeka testiranja

<ol>
    <li>Priprema za testiranje</li>
        <ul>
            <li>Grupno analiziranje zadatka i pripremanje predložaka tablica kako bi standardizirali dokumentaciju.</li>
            <li>Postavljanje strukture dokumentacije i određivanje vremenskih rokova aktivnosti.</li>
        </ul>
    <li>Pisanje testnih slučajeva</li>
        <ul>
            <li>Individualno pisanje testnih slučajeva i njihovo stavljanje u dokumentaciju plana testiranja.</li>
        </ul>
    <li>Provedba testnih slučajeva i bilježenje rezultata</li>
        <ul>
            <li>Individualno provođenje testnih slučajeva i njihovo stavljanje u dokumentaciju izvještaja o provedenom testiranju.</li>
        </ul>
    <li>Analiza sistemskog testiranja</li>
        <ul>
            <li>Grupna analiza provedenih palih testnih slučajeva.</li>
        </ul>
    <li>Dovršavanje dokumentacije</li>
        <ul>
            <li>Grupni pregled napravljene dokumentacije sistemskog planiranja i popravljanje grešaka u formatiranju.</li>
        </ul>
</ol>

### Obrazloženje eventualnih odstupanja od plana

Nije bilo odstupanja od plana.


## Rezultati testiranja

<div align="center">

### F01 - Administriranje sustava

<table>
    <thead>
        <tr>
            <th colspan="4">F01_S01</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>S01_C01</td>
            <td>Nema knjižnica</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
        <tr>
            <td>S01_C02</td>
            <td>Knjižnice se prikazuju</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F01_S02</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>S02_C01</td>
            <td>Prikazivanje forme za dodavanje nove knjižnice</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S02_C02</td>
            <td>ID knjižnice nije unesen</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S02_C03</td>
            <td>Unesen je ID knjižnice koja već postoji</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S02_C04</td>
            <td>OIB knjižnice nije unesen</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
        <tr>
            <td>S02_C05</td>
            <td>Unesen je OIB knjižnice koja već postoji</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S02_C06</td>
            <td>Naziv knjižnice nije unesen</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
        <tr>
            <td>S02_C07</td>
            <td>Uspješan unos nove knjižnice</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">F01_S02_C01 nije automatski testiran</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F01_S03</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>S03_C01</td>
            <td>Neuspješno otvaranje forme</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S03_C02</td>
            <td>Prikazivanje forme za izmjenu knjižnice</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S03_C03</td>
            <td>Ime knjižnice nije uneseno</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
        <tr>
            <td>S03_C04</td>
            <td>OIB knjižnice nije unesen</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
        <tr>
            <td>S03_C05</td>
            <td>OIB koji već postoji</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S03_C06</td>
            <td>Cijena kašnjenja vraćanja po danu nije unesena</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S03_C07</td>
            <td>Trajanje članarine nije uneseno</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S03_C08</td>
            <td>Uspješna izmjena (ništa nije mijenjano)</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S03_C09</td>
            <td>Uspješna izmjena</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">F01_S03_C01 i F01_S03_C02 nisu automatski testirani</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F01_S04</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>S04_C01</td>
            <td>Nije odabrana niti jedna knjižnica</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S04_C02</td>
            <td>Odabrana jedna knjižnica</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
        <tr>
            <td>S04_C03</td>
            <td>Odabrano više knjižnica</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F01_S05</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>S05_C01</td>
            <td>Nema zaposlenika</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
        <tr>
            <td>S05_C02</td>
            <td>Prikaz zaposlenika odabrane knjižnice</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F01_S06</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>S06_C01</td>
            <td>Knjižnica nije odabrana</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S06_C02</td>
            <td>OIB nije unesen</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S06_C03</td>
            <td>Unesen OIB koji već postoji</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S06_C04</td>
            <td>Korisničko ime nije uneseno</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
        <tr>
            <td>S06_C05</td>
            <td>Uneseno korisničko ime koje već postoji</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S06_C06</td>
            <td>Lozinka nije unesena</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
        <tr>
            <td>S06_C07</td>
            <td>Uspješan unos novog zaposlenika</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F01_S07</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>S07_C01</td>
            <td>Neuspješno otvaranje forme</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S07_C02</td>
            <td>Prikazivanje forme za izmjenu zaposlenika</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S07_C03</td>
            <td>Ime zaposlenika nije uneseno</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S07_C04</td>
            <td>Prezime zaposlenika nije uneseno</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S07_C05</td>
            <td>Korisničko ime zaposlenika nije uneseno</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
        <tr>
            <td>S07_C06</td>
            <td>Korisničko ime koje već postoji</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
        <tr>
            <td>S07_C07</td>
            <td>Lozinka zaposlenika nije unesena</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
        <tr>
            <td>S07_C08</td>
            <td>Uspješna izmjena zaposlenika</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">F01_S07_C01 i F01_S07_C02 nisu automatski testirani</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F01_S08</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>S08_C01</td>
            <td>Nije odabran niti jedan zaposlenik</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S08_C02</td>
            <td>Odabran jedan zaposlenik</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
        <tr>
            <td>S08_C03</td>
            <td>Odabrano više zaposlenika</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

### F02 - Prijava i odjava

<!-- Tablica za rezultat testiranja za 1 TESTNI SLUČAJ - ponoviti za svaki F i svaki S -->
<table>
    <thead>
        <tr>
            <th colspan="4">F02_S01</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S01_C01</td>
            <td>Neispravno korisničko ime</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr> <!-- Od prošlog do ovdje se ponavlja -->
        <tr> <!-- Novi red 2 -->
            <td>S01_C02</td>
            <td>Neispravna korisnička lozinka</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 3 -->
            <td>S01_C03</td>
            <td>Neispravni korisnički podaci</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 4 -->
            <td>S01_C04</td>
            <td>Prazni korisnički podaci</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 5 -->
            <td>S01_C05</td>
            <td>Korisniku je istekla članarina</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 6 -->
            <td>S01_C06</td>
            <td>Ispravni korisnički podaci</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F02_S02</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S02_C01</td>
            <td>Odjava korisnika iz aplikacije</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

### F03 - Upravljanje katalogom knjiga

<table>
    <thead>
        <tr>
            <th colspan="4">F03_S01</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S01_C01</td>
            <td>Prazno polje za ime knjige</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C02</td>
            <td>Krivi format datuma izdavanja.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C03</td>
            <td>Ne numerički unos za broj stranica.</td>
            <td>Viktor Lovrić</td>
            <td>Pao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C04</td>
            <td>Radio gumb za odabir je li knjiga digitalna nije odabran.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C05</td>
            <td>Prazno polje za broj primjeraka.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C06</td>
            <td>Ne numerički unos za broj primjeraka.</td>
            <td>Viktor Lovrić</td>
            <td>Pao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C07</td>
            <td>Prazan odabir za žanr.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C08</td>
            <td>Prazan odabir za autora.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C09</td>
            <td>Prazno polje za ime žanra.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C10</td>
            <td>Prazno polje za ime autora.</td>
            <td>Viktor Lovrić</td>
            <td>Pao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C11</td>
            <td>Prazno polje za prezime autora.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C12</td>
            <td>Krivi format datuma rođenja.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C13</td>
            <td>Korisnik uspješno unosi novu knjigu ostavljajući sva neobavezna polja prazna.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C14</td>
            <td>Korisnik uspješno unosi novu knjigu popunjavajući i neobavezna polja.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C15</td>
            <td>Korisnik uspješno unosi novi žanr.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C16</td>
            <td>Korisnik uspješno unosi novog autora ostavljajući datum rođenja prazno.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C17</td>
            <td>Korisnik uspješno unosi novog autora popunjavajući sva polja.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C18</td>
            <td>Gumb "Odustani" od ekrana "Unos nove knjige" vodi na ekran "Odabir radnje".</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C19</td>
            <td>Gumb "Odustani" od ekrana "Unos novog žanra" vodi na ekran "Unos nove knjige".</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C20</td>
            <td>Gumb "Odustani" od ekrana "Unos novog autora" vodi na ekran "Unos nove knjige".</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F03_S02</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S02_C01</td>
            <td>Prazno polje za broj novih primjeraka.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S02_C02</td>
            <td>Ne numerički unos za broj novih primjeraka.</td>
            <td>Viktor Lovrić</td>
            <td>Pao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S02_C03</td>
            <td>Knjiga nije odabrana.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S02_C04</td>
            <td>Korisnik uspješno dodaje nove primjerke knjige.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S02_C05</td>
            <td>Gumb "Odustani" od ekrana "Dodajte nove primjerke knjige" vodi na ekran "Odabir radnje".</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S02_C06</td>
            <td>Pretraživanje knjiga.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F03_S03</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S03_C01</td>
            <td>Knjiga nije odabrana.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S03_C02</td>
            <td>Pretraživanje knjiga.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S03_C03</td>
            <td>Gumb "Odustani" od ekrana "Arhivirajte knjige" vodi na ekran "Odabir radnje".</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S03_C04</td>
            <td>Korisnik uspješno arhivira odabranu knjigu.</td>
            <td>Viktor Lovrić</td>
            <td>Pao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F03_S04</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S04_C01</td>
            <td>Arhivirane knjige se prikazuju.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S04_C02</td>
            <td>Gumb "Natrag" od ekrana "Arhiva" vodi na ekran "Odabir radnje".</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

### F04 - Posudba knjiga

<table>
    <thead>
        <tr>
            <th colspan="4">F04_S01</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>S01_C01</td>
            <td>Postoje posudbe</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
        <tr>
            <td>S01_C02</td>
            <td>Ne postoje posudbe</td>
            <td>David Matijanić</td>
            <td>Pao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F04_S02</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>S02_C01</td>
            <td>Posudbe su poredane po statusu</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F04_S03</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>S03_C01</td>
            <td>Označavanje posudbe kao "Posuđena" odabirom posudbe</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S03_C02</td>
            <td>Označavanje posudbe kao "Posuđena" unosom barkoda - nije unesen barkod knjige</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S03_C03</td>
            <td>Označavanje posudbe kao "Posuđena" unosom barkoda - nije unesen barkod člana</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S03_C04</td>
            <td>Označavanje posudbe kao "Posuđena" unosom barkoda - nije uneseno trajanje posudbe</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S03_C05</td>
            <td>Označavanje posudbe kao "Posuđena" unosom barkoda - barkod knjige koji ne postoji</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S03_C06</td>
            <td>Označavanje posudbe kao "Posuđena" unosom barkoda - barkod člana koji ne postoji</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S03_C07</td>
            <td>Označavanje posudbe kao "Posuđena" unosom barkoda - postojeća posudba</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S03_C08</td>
            <td>Označavanje posudbe kao "Posuđena" unosom barkoda</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F04_S04</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>S04_C01</td>
            <td>Posudba mijenja status</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S04_C02</td>
            <td>Posudba ne mijenja status</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">Ovaj scenarij nije automatski testiran jer ovisi o datumu izvršavanja</td>
        </tr>
    </tbody>
</table>

### F05 - Vraćanje knjige

<table>
    <thead>
        <tr>
            <th colspan="4">F05_S01</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>S01_C01</td>
            <td>Vraćanje posudbe odabirom</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S01_C02</td>
            <td>Vraćanje posudbe koja kasni odabirom</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S01_C03</td>
            <td>Vraćanje posudbe unosom barkoda - nije unesen barkod knjige</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S01_C04</td>
            <td>Vraćanje posudbe unosom barkoda - nije unesen barkod člana</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S01_C05</td>
            <td>Vraćanje posudbe unosom barkoda - barkod člana koji ne postoji</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S01_C06</td>
            <td>Vraćanje posudbe unosom barkoda - barkod knjige koji ne postoji</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S01_C07</td>
            <td>Vraćanje posudbe unosom barkoda - posudba ne postoji</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S01_C08</td>
            <td>Vraćanje posudbe unosom barkoda - posudba je na čekanju ili je prethodna</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td>S01_C09</td>
            <td>Vraćanje posudbe unosom barkoda</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">Scenarij F05_S01_C02 nije automatski testiran jer ovisi o konkretnoj promjeni datuma</td>
        </tr>
    </tbody>
</table>

### F06 - Upravljanje članstvom

<table>
    <thead>
        <tr>
            <th colspan="4">F06_S01</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S01_C01</td>
            <td>Filtriranje korisnika po imenu</td>
            <td>Magdalena Markovinović</td>
            <td>Pao</td>
        </tr> <!-- Od prošlog do ovdje se ponavlja -->
        <tr> <!-- Novi red 2 -->
            <td>S01_C02</td>
            <td>Filtriranje korisnika po prezimenu</td>
            <td>Magdalena Markovinović</td>
            <td>Pao</td>
        </tr>
        <tr> <!-- Novi red 3 -->
            <td>S01_C03</td>
            <td>Filtriranje korisnika po imenu i prezimenu</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 4 -->
            <td>S01_C04</td>
            <td>Filtriranje osobe koje ne postoji</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 5 -->
            <td>S01_C05</td>
            <td>Čišćenje filtera nakon pretraživanja</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F06_S02</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S02_C01</td>
            <td>Upisani znakovi umjesto brojeva u polje za OIB</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr> <!-- Od prošlog do ovdje se ponavlja -->
        <tr> <!-- Novi red 2 -->
            <td>S02_C02</td>
            <td>Upisan OIB koji već postoji</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 3 -->
            <td>S02_C03</td>
            <td>Upisano korisničko ime koje već postoji</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 4 -->
            <td>S02_C04</td>
            <td>Nisu uneseni podaci u obavezna polja (označena zvjezdicom * )</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 5 -->
            <td>S02_C05</td>
            <td>Ispravno upisani svi obavezni podaci</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 6 -->
            <td>S02_C06</td>
            <td>Ispravno upisani svi obavezni i neobavezni podaci</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 7 -->
            <td>S02_C07</td>
            <td>Odustajanje od spremanja podataka člana</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F06_S03</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S03_C01</td>
            <td>Uređivanje odabranog člana</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr> <!-- Od prošlog do ovdje se ponavlja -->
        <tr> <!-- Novi red 2 -->
            <td>S03_C02</td>
            <td>Uređivanje ne odabranog člana</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 3 -->
            <td>S03_C03</td>
            <td>Odustajanje od uređivanja odabranog člana</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F06_S04</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S04_C01</td>
            <td>Član nije odabran</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr> <!-- Od prošlog do ovdje se ponavlja -->
        <tr> <!-- Novi red 2 -->
            <td>S04_C02</td>
            <td>Brisanje člana koji nije vratio knjige</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 3 -->
            <td>S04_C03</td>
            <td>Uspješno brisanje člana</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F06_S05</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S05_C01</td>
            <td>Član nije odabran</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr> <!-- Od prošlog do ovdje se ponavlja -->
        <tr> <!-- Novi red 2 -->
            <td>S05_C02</td>
            <td>Uspješno produljenje članstva</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

### F07 - Pisanje i čitanje obavijesti

<table>
    <thead>
        <tr>
            <th colspan="4">F07_S01</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S01_C01</td>
            <td>Unos nove obavijesti bez unosa teksta</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr> <!-- Od prošlog do ovdje se ponavlja -->
        <tr> <!-- Novi red 2 -->
            <td>S01_C02</td>
            <td>Ispravno unesena obavijest</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 3 -->
            <td>S01_C03</td>
            <td>Odustajanje od spremanja obavijest</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F07_S02</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S02_C01</td>
            <td>Objava nije odabrana</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr> <!-- Od prošlog do ovdje se ponavlja -->
        <tr> <!-- Novi red 2 -->
            <td>S02_C02</td>
            <td>Ispravno izmjenjivanje obavijesti</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 3 -->
            <td>S02_C03</td>
            <td>Odustajanje od izmjene objave</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F07_S03</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S03_C01</td>
            <td>Pregledavanje svih obavijesti knjižnice</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr> <!-- Od prošlog do ovdje se ponavlja -->
        <tr> <!-- Novi red 2 -->
            <td>S03_C02</td>
            <td>Pregledavanje pročitanih obavijesti</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 3 -->
            <td>S03_C03</td>
            <td>Pregledavanje ne pročitanih obavijesti</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 4 -->
            <td>S03_C04</td>
            <td>Pregled detalja ne odabrane obavijesti</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 5 -->
            <td>S03_C05</td>
            <td>Pregled detalja ispravno odabrane obavijesti</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
</table>

### F08 - Pretraživanje i filtriranje knjiga

<table>
    <thead>
        <tr>
            <th colspan="4">F08_S01</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S01_C01</td>
            <td>Ispravan rad tražilice.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C02</td>
            <td>Ispravan rad odabira uključenosti digitalnih knjiga.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C03</td>
            <td>Ispravan rad odabira kriterija pretraživanja.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C04</td>
            <td>Čišćenje filtera.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C05</td>
            <td>Otvaranje detalja knjige.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C06</td>
            <td>Otvaranje detalja knjige bez odabira knjige.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F08_S02</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S02_C01</td>
            <td>Otvaranje detalja knjige sa svim informacijama.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S02_C02</td>
            <td>Otvaranje detalja knjige sa samo obaveznim informacijama.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S02_C03</td>
            <td>Ispravan rad gumba za natrag.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F08_S03</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S03_C01</td>
            <td>Uspješno dodavanje knjige na popis.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S03_C02</td>
            <td>Dodavanje već dodane knjige na popis.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S03_C03</td>
            <td>Brisanje knjige sa popisa.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S03_C04</td>
            <td>Brisanje ne odabrane knjige sa popisa.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

### F09 - Rezervacija knjiga

<table>
    <thead>
        <tr>
            <th colspan="4">F09_S01</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S01_C01</td>
            <td>Digitalne knjige.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C02</td>
            <td>Rezerviranje knjige.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C03</td>
            <td>Odbijanje rezerviranja knjige.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C04</td>
            <td>Doseg granice broja rezervacija.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C05</td>
            <td>Uklanjanje rezervacije.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C06</td>
            <td>Dobivanje notifikacije o podizanju rezervacije.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C07</td>
            <td>Dobivanje notifikacije o podizanju više rezervacija.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C08</td>
            <td>Istek vremena samostalne rezervacije.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C09</td>
            <td>Istek vremena rezervacije.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C10</td>
            <td>Uklanjanje potvrđene samostalne rezervacije.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C11</td>
            <td>Uklanjanje potvrđene rezervacije.</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C12</td>
            <td>Uklanjanje nepotvrđene rezervacije i provjera stanja.</td>
            <td>Viktor Lovrić</td>
            <td>Pao</td>
        </tr>
    </tbody>
</table>

### F10 - Pisanje i čitanje recenzija

<table>
    <thead>
        <tr>
            <th colspan="4">F10_S01</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S01_C01</td>
            <td>Pregled svih recenzija vezanih uz odabranu knjigu </td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F10_S02</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S02_C01</td>
            <td>Korisnik je prethodno već napisao recenziju za odabranu knjigu</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S02_C02</td>
            <td>Ispravno odabrana ocjena i popunjeno polje za komentar</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S02_C03</td>
            <td>Ispravno odabrana ocjena i prazno polje za komentar</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S02_C04</td>
            <td>Ispravno odabrana ocjena i ispunjeno polje za komentar te odustajanje od pisanja recenzije</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S02_C05</td>
            <td>Ispravno odabrana ocjena i prazno polje za komentar te odustajanje od pisanja recenzije</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S02_C06</td>
            <td>Prazna ocjena recenzije</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S02_C07</td>
            <td>Korisnik nije podigao knjigu prije pisanja recenzije</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F10_S03</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S03_C01</td>
            <td>Brisanje postojeće recenzije</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S03_C02</td>
            <td>Brisanje nepostojeće recenzije</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

### F11 - Statistika poslovanja

<table>
    <thead>
        <tr>
            <th colspan="4">F11_S01</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S01_C01</td>
            <td>Pregled najposuđenijih knjiga</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C02</td>
            <td>Nema posuđenih knjiga u sustavu</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="4">F11_S02</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S02_C01</td>
            <td>Pregled posudbi po žanrovima</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S02_C02</td>
            <td>Nema posuđenog žanra u sustavu</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">F11_S03</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S03_C01</td>
            <td>Pregled statistike recenzija</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S03_C02</td>
            <td>Nema napisane niti jedne recenzije</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan="4">F11_S04</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S04_C01</td>
            <td>Pregled statistike prihoda</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S04_C02</td>
            <td>Ne postoji član u knjižnici</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
    </tbody>
</table>


### F12 - Čitanje digitaliziranih knjiga

<table>
    <thead>
        <tr>
            <th colspan="4">F12_S01</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody>
        <tr> <!-- Novi red 1 -->
            <td>S01_C01</td>
            <td>Čitanje postojeće knjige u digitalnoj verziji</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C02</td>
            <td>Pokušaj čitanja nedigitalizirane knjige</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr> <!-- Novi red 1 -->
            <td>S01_C03</td>
            <td>Pokušaj čitanja digitalizirane knjige bez pristupa internetu</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
<tr> <!-- Novi red 1 -->
            <td>S01_C04</td>
            <td>Knjiga ima nevažeću poveznicu</td>
            <td>Domagoj Hegedušić</td>
            <td>Pao</td>
        </tr>
    </tbody>
</table>

</div>

## Pronađeni nedostaci

<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>ID testnog slučaja</th>
            <th>Opis</th>
            <th>Koraci za reprodukciju</th>
            <th>Pronašao</th>
            <th>Ozbiljnost</th>
            <th>Prioritet</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>#1</td>
            <td>F01_S01_C01</td>
            <td>Sustav bi pri prikazu svih knjižnica, ukoliko nema knjižnica, trebao prikazati poruku da nema knjižnica u sustavu. Također, nema imformacije da se knjižnice učitavaju (nema "loadera").</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao administrator</li>
                <li>Administrator na lijevom izborniku odabire opciju "Sve knjižnice"</li>
                <li>U bazi podataka ne bi trebalo biti knjižnica</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Niska</td>
            <td>Srednji</td>
        </tr>
        <tr>
            <td>#2</td>
            <td>F01_S01_C02</td>
            <td>Sustav pri učitavanju svih knjižnica (dohvaćanje informacija iz baze) treba prikazati informaciju da se knjižnice učitavaju (nekakav "loader"), no ne prikazuje ništa</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao administrator</li>
                <li>Administrator na lijevom izborniku odabire opciju "Sve knjižnice"</li>
                <li>U bazi podataka mora postojati barem jedna knjižnica</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Niska</td>
            <td>Srednji</td>
        </tr>
        <tr>
            <td>#3</td>
            <td>F01_S02_C04</td>
            <td>Sustav bi pri ne unošenju OIB-a kod dodavanja nove knjižnice, ako su ostali potrebni podaci uneseni (ispravan ID, naziv knjižnice, trajanje članarine i cijena kašnjenja po danu) trebao ispisati poruku da nije unesen OIB. Umjesto toga, sustav se ruši.</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao administrator</li>
                <li>Administrator na lijevom izborniku odabire opciju "Nova knjižnica"</li>
                <li>Administrator u polje "ID knjižnice" unosi "111"</li>
                <li>Administrator u polje "Naziv knjižnice" unosi "Test knjižnica"</li>
                <li>Administrator u polje "Cijena kašnjenja vraćanja po danu" unosi "5"</li>
                <li>Administrator u polje "Trajanje članarine" unosi "5"</li>
                <li>Administrator u polje "OIB knjižnice" ne unosi ništa</li>
                <li>Administrator odabire opciju "Spremi"</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Kritična</td>
            <td>Visok</td>
        </tr>
        <tr>
            <td>#4</td>
            <td>F01_S02_C06</td>
            <td>Sustav bi pri ne unošenju naziva kod dodavanja nove knjižnice, ako su ostali potrebni podaci uneseni (ispravan ID, trajanje članarine, cijena kašnjenja po danu i OIB) trebao ispisati poruku da nije unesen naziv knjižnice. Umjesto toga, sustav se ruši.</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao administrator</li>
                <li>Administrator na lijevom izborniku odabire opciju "Nova knjižnica"</li>
                <li>Administrator u polje "ID knjižnice" unosi "111"</li>
                <li>Administrator u polje "OIB knjižnice" unosi "11223322112"</li>
                <li>Administrator u polje "Cijena kašnjenja vraćanja po danu" unosi "5"</li>
                <li>Administrator u polje "Trajanje članarine" unosi "5"</li>
                <li>Administrator u polje "Naziv knjižnice" ne unosi ništa</li>
                <li>Administrator odabire opciju "Spremi"</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Kritična</td>
            <td>Visok</td>
        </tr>
        <tr>
            <td>#5</td>
            <td>F01_S03_C03</td>
            <td>Sustav bi pri brisanju imena kod uređivanja već postojeće knjižnice trebao ispisati poruku da ime nije uneseno i ne dopustiti izmjenjivanje podataka o knjižnici. Umjesto toga, sustav se ruši.</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao administrator</li>
                <li>Administrator na lijevom izborniku odabire opciju "Sve knjižnice"</li>
                <li>Administrator odabire knjižnicu 456 - Gradska knjižnica Slatina</li>
                <li>Administrator odabire opciju "Izmijeni"</li>
                <li>Administrator briše zapis u polju "Naziv knjižnice"</li>
                <li>Administrator odabire opciju "Spremi"</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Kritična</td>
            <td>Visok</td>
        </tr>
        <tr>
            <td>#6</td>
            <td>F01_S03_C04</td>
            <td>Sustav bi pri brisanju OIB-a kod uređivanja već postojeće knjižnice trebao ispisati poruku da OIB nije unesen i ne dopustiti izmjenjivanje podataka o knjižnici. Umjesto toga, sustav se ruši.</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao administrator</li>
                <li>Administrator na lijevom izborniku odabire opciju "Sve knjižnice"</li>
                <li>Administrator odabire knjižnicu 456 - Gradska knjižnica Slatina</li>
                <li>Administrator odabire opciju "Izmijeni"</li>
                <li>Administrator briše zapis u polju "OIB knjižnice"</li>
                <li>Administrator odabire opciju "Spremi"</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Kritična</td>
            <td>Visok</td>
        </tr>
        <tr>
            <td>#7</td>
            <td>F01_S04_C02</td>
            <td>Radi sprječavanja slučajnog brisanja bitnih podataka, sustav bi trebao kod brisanja odabrane knjižnice prvo ispisati poruku upozorenja te pitanje želi li korisnik izbrisati odabranu knjižnicu. Sustav ne ispisuje ništa i odmah briše knjižnicu i vezane podatke.</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao administrator</li>
                <li>Administrator na lijevom izborniku odabire opciju "Sve knjižnice"</li>
                <li>Administrator odabire knjižnicu 456 - Gradska knjižnica Slatina</li>
                <li>Administrator odabire opciju "Ukloni"</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Visoka</td>
            <td>Srednji</td>
        </tr>
        <tr>
            <td>#8</td>
            <td>F01_S05_C01</td>
            <td>Sustav bi kod pregleda svih zaposlenika trebao, ukoliko nema zaposlenika za odabranu knjižnicu, ispisati poruku da nema zaposlenika. Sustav trenutno ne ispisuje ništa.</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao administrator</li>
                <li>Administrator na lijevom izborniku odabire opciju "Svi zaposlenici"</li>
                <li>U bazi podataka ne smije postojati niti jedan zaposlenik</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Niska</td>
            <td>Srednji</td>
        </tr>
        <tr>
            <td>#9</td>
            <td>F01_S06_C04</td>
            <td>Sustav bi pri ne unošenju korisničkog imena kod dodavanja novog zaposlenika (iako su svi ostali potrebni podaci uneseni) trebao ispisati poruku da korisničko ime nije uneseno. Umjesto toga, sustav se ruši.</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao administrator</li>
                <li>Administrator na lijevom izborniku odabire opciju "Novi zaposlenik"</li>
                <li>Administrator odabire knjižnicu kojoj zaposlenik pripada "123 - Gradska knjižnica i čitaonica Varaždin"</li>
                <li>Administrator unosi OIB zaposlenika "19191911999"</li>
                <li>Administrator unosi lozinku zaposlenika "11111"</li>
                <li>Administrator ne unosi korisničko ime</li>
                <li>Administrator odabire opciju "Spremi"</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Kritična</td>
            <td>Visok</td>
        </tr>
        <tr>
            <td>#10</td>
            <td>F01_S06_C06</td>
            <td>Sustav bi pri ne unošenju lozinke kod dodavanja novog zaposlenika (iako su svi ostali potrebni podaci uneseni) trebao ispisati poruku da lozinka nije unesena. Umjesto toga, sustav se ruši.</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao administrator</li>
                <li>Administrator na lijevom izborniku odabire opciju "Novi zaposlenik"</li>
                <li>Administrator odabire knjižnicu kojoj zaposlenik pripada "123 - Gradska knjižnica i čitaonica Varaždin"</li>
                <li>Administrator unosi OIB zaposlenika "19191911999"</li>
                <li>Administrator unosi korisničko ime zaposlenika "nzaposlenik"</li>
                <li>Administrator ne unosi lozinku</li>
                <li>Administrator odabire opciju "Spremi"</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Kritična</td>
            <td>Visok</td>
        </tr>
        <tr>
            <td>#11</td>
            <td>F01_S07_C05</td>
            <td>Sustav bi kod izmjene postojećeg zaposlenika, ukoliko je korisničko ime izbrisano, trebao ispisati poruku da je korisničko ime obavezno polje. Umjesto toga, sustav se ruši.</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao administrator</li>
                <li>Administrator na lijevom izborniku odabire opciju "Svi zaposlenici"</li>
                <li>Administrator odabire knjižnicu 123 - Gradska knjižnica i čitaonica Varaždin</li>
                <li>Administrator odabire zaposlenika s ID-om 16 i korisničkim imenom "nzoric21</li>
                <li>Administrator odabire opciju "Izmijeni"</li>
                <li>Administrator briše korisničko ime</li>
                <li>Administrator odabire opciju "Spremi"</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Kritična</td>
            <td>Visok</td>
        </tr>
        <tr>
            <td>#12</td>
            <td>F01_S07_C06</td>
            <td>Sustav bi kod izmjene postojećeg zaposlenika, ukoliko je uneseno novo korisničko ime koje već postoji kod drugog zaposlenika, trebao ispisati poruku da se to korisničko ime već koristi. Umjesto toga, sustav se ruši.</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao administrator</li>
                <li>Administrator na lijevom izborniku odabire opciju "Svi zaposlenici"</li>
                <li>Administrator odabire knjižnicu 123 - Gradska knjižnica i čitaonica Varaždin</li>
                <li>Administrator odabire zaposlenika s ID-om 16 i korisničkim imenom "nzoric21</li>
                <li>Administrator odabire opciju "Izmijeni"</li>
                <li>Administrator unosi korisničko ime "pcindric89" (već postoji kod jednog zaposlenika)</li>
                <li>Administrator odabire opciju "Spremi"</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Kritična</td>
            <td>Visok</td>
        </tr>
        <tr>
            <td>#13</td>
            <td>F01_S07_C07</td>
            <td>Sustav bi kod izmjene postojećeg zaposlenika, ukoliko je lozinka izbrisana, trebao ispisati poruku da je lozinka obavezno polje. Umjesto toga, sustav se ruši.</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao administrator</li>
                <li>Administrator na lijevom izborniku odabire opciju "Svi zaposlenici"</li>
                <li>Administrator odabire knjižnicu 123 - Gradska knjižnica i čitaonica Varaždin</li>
                <li>Administrator odabire zaposlenika s ID-om 16 i korisničkim imenom "nzoric21</li>
                <li>Administrator odabire opciju "Izmijeni"</li>
                <li>Administrator briše lozinku zaposlenika</li>
                <li>Administrator odabire opciju "Spremi"</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Kritična</td>
            <td>Visok</td>
        </tr>
        <tr>
            <td>#14</td>
            <td>F01_S08_C02</td>
            <td>Radi sprječavanja slučajnog brisanja bitnih podataka, sustav bi trebao kod brisanja odabranog zaposlenika prvo ispisati poruku upozorenja te pitanje želi li korisnik stvarno izbrisati odabranog zaposlenika. Sustav ne ispisuje ništa i odmah briše zaposlenika i vezane podatke.</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao administrator</li>
                <li>Administrator na lijevom izborniku odabire opciju "Svi zaposlenici"</li>
                <li>Administrator odabire knjižnicu 123 - Gradska knjižnica i čitaonica Varaždin</li>
                <li>Administrator odabire zaposlenika s ID-om 16 i korisničkim imenom "nzoric21</li>
                <li>Administrator odabire opciju "Ukloni"</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Visoka</td>
            <td>Srednji</td>
        </tr>
        <tr>
            <td>#15</td>
            <td>F02_S01_C01</td>
            <td>Na skočnom prozoru se ne prijavljuje odgoarajuća poruka. Ispisuje se "Unešeni krivi korisnički podaci" umjesto "Unijeli ste krivo korisničko ime!"</td>
            <td>
                <ol>
                    <li>Uneseno "noUsername" u polje za unos korisničkog imena</li>
                    <li>Uneseno "cindricka123" u polje za unos lozinke.</li>
                    <li>Pritisnut gumb "Prijava"</li>
                </ol>
            </td>
            <td>Magdalena Markovinović</td>
            <td>Niska</td>
            <td>Nizak</td>
        </tr>
        <tr>
            <td>#16</td>
            <td>F04_S01_C01</td>
            <td>Kod pregleda posudbi, sustav bi trebao prikazati "loader", ili poruku o učitavanju, dok se podaci o posudbama čitaju iz baze kako bi korisnik znao što se događa. Trenutno, sustav ne prikazuje ništa.</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao zaposlenik knjižnice 456 - Gradska knjižnica Slatina</li>
                <li>Zaposlenik na lijevom izborniku odabire opciju "Posudbe"</li>
                <li>U bazi mora postojati barem jedna posudba</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Niska</td>
            <td>Srednji</td>
        </tr>
        <tr>
            <td>#17</td>
            <td>F04_S01_C02</td>
            <td>Sustav bi pri nepostojanju posudbi za knjižnicu prijavljenog zaposlenika trebao prikazati informaciju o tome da nema posudbi. U protivnom, korisnik bi mogao misliti da je nešto pošlo po zlu sa učitavanjem posudbi. Umjesto toga, sustav ne ispisuje ništa, nit prikazuje "loader" kod učitavanja posudbi.</td>
            <td><ol>
                <li>Korisnik je prijavljen u sustav kao zaposlenik knjižnice 456 - Gradska knjižnica Slatina</li>
                <li>Zaposlenik na lijevom izborniku odabire opciju "Posudbe"</li>
                <li>U bazi ne smije postojati niti jedna posudba</li>
            </ol></td>
            <td>David Matijanić</td>
            <td>Niska</td>
            <td>Srednji</td>
        </tr>
<tr>
            <td>#18</td>
            <td>F06_S01_C01</td>
            <td>Umjesto da se prikaže ispravan član s tim imenom nakon pritiska gumba filtiriaj ,prikazuje se drugačiji</td>
            <td>
                <ol>
                    <li>upisano ime "Sebastijan" u polje u gornjem desnom kutu ekrana.</li>
                    <li>Pritinut gumb "Filtriraj"</li>
                </ol>
            </td>
            <td>Magdalena Markovinović</td>
            <td>Srednja</td>
            <td>Visoki</td>
        </tr>
        <tbody>
        <tr>
            <td>#19</td>
            <td>F06_S01_C02</td>
            <td>Umjesto da se prikaže ispravan član s tim prezimenom nakon pritiska gumba filtiriaj ,prikazuje se drugačiji</td>
            <td>
                <ol>
                    <li>upisano prezime "Kralj" u polje u gornjem desnom kutu ekrana.</li>
                    <li>Pritinut gumb "Filtriraj"</li>
                </ol>
            </td>
            <td>Magdalena Markovinović</td>
            <td>Srednja</td>
            <td>Visoki</td>
        </tr>
        <tr>
            <td>#20</td>
            <td>F12_S01_C04</td>
            <td>Ukoliko je link online knjige nevažeći, umjesto da se ispiše poruka "Link knjige je nevažeći", aplikacija se ruši.</td>
            <td>
                <ol>
                    <li>Odabrana knjiga koja ima grešku u poveznici na online verziju.</li>
                    <li>Pritisnut gumb "Otvori digitalnu verziju"</li>
                </ol>
            </td>
            <td>Domagoj Hegedušić</td>
            <td>Kritična</td>
            <td>Visoki</td>
        </tr>
        <tr>
            <td>#21</td>
            <td>F03_S01_C03</td>
            <td>Prihvaća se negativan broj kao unos broja stranica a trebalo bi se onemogućiti unos i upozoriti korisnika.</td>
            <td>
                <ol>
                    <li>Zaposlenik se prijavi sa "mmarkic" i "12345"</li>
                    <li>Zaposlenik odlazi na ekran za unos nove knjige</li>
                    <li>Zaposlenik unosi sve informacija, a za broj stranica unosi negativan broj</li>
                    <li>Knjiga se unosi u sustav</li>
                </ol>
            </td>
            <td>Viktor Lovrić</td>
            <td>Niska</td>
            <td>Srednji</td>
        </tr>
        <tr>
            <td>#22</td>
            <td>F03_S01_C06</td>
            <td>Prihvaća se negativan broj kao unos broja stranica a trebalo bi se onemogućiti unos i upozoriti korisnika.</td>
            <td>
                <ol>
                    <li>Zaposlenik se prijavi sa "mmarkic" i "12345"</li>
                    <li>Zaposlenik odlazi na ekran za unos nove knjige</li>
                    <li>Zaposlenik unosi sve informacija, a za broj primjeraka unosi negativan broj</li>
                    <li>Knjiga se unosi u sustav</li>
                </ol>
            </td>
            <td>Viktor Lovrić</td>
            <td>Niska</td>
            <td>Srednji</td>
        </tr>
        <tr>
            <td>#23</td>
            <td>F03_S01_C10</td>
            <td>Na poruci za upozorenje korisnika piše "ime knjige" umjesto "ime autora".</td>
            <td>
                <ol>
                    <li>Zaposlenik se prijavi sa "mmarkic" i "12345"</li>
                    <li>Zaposlenik odlazi na ekran za unos novog autora</li>
                    <li>Zaposlenik ne unosi ime autora i pritišće "Unesi"</li>
                    <li>Ispisuje se poruka koja umjesto riječi "autora" prikazuje "knjige"</li>
                </ol>
            </td>
            <td>Viktor Lovrić</td>
            <td>Niska</td>
            <td>Nizak</td>
        </tr>
        <tr>
            <td>#24</td>
            <td>F03_S02_C02</td>
            <td>Prihvaća se negativan broj kao unos novih primjeraka a trebalo bi se onemogućiti unos i upozoriti korisnika.</td>
            <td>
                <ol>
                    <li>Zaposlenik se prijavi sa "mmarkic" i "12345"</li>
                    <li>Zaposlenik odlazi na ekran za unos novih primjeraka knjige</li>
                    <li>Zaposlenik za broj novih primjeraka unosi negativan broj i pritišće "Unesi"</li>
                    <li>Novi primjerci se unose u sustav</li>
                </ol>
            </td>
            <td>Viktor Lovrić</td>
            <td>Niska</td>
            <td>Srednji</td>
        </tr>
        <tr>
            <td>#25</td>
            <td>F03_S03_C04</td>
            <td>Ako se arhivira knjiga sa istim imenom kao već arhivirana knjiga, aplikacija se ruši.</td>
            <td>
                <ol>
                    <li>Zaposlenik se prijavi sa "mmarkic" i "12345"</li>
                    <li>Zaposlenik odlazi na ekran za arhiviranje knjiga</li>
                    <li>Zaposlenik odabire knjigu "ImeSve 1" i pritišće "Arhiviraj"</li>
                    <li>Aplikacija se ruši</li>
                </ol>
            </td>
            <td>Viktor Lovrić</td>
            <td>Visoka</td>
            <td>Visoki</td>
        </tr>
        <tr>
            <td>#26</td>
            <td>F09_S01_C12</td>
            <td>Uklanjanje nepotvrđene rezervacije ne povećava broj dostupnih knjiga</td>
            <td>
                <ol>
                    <li>Korisnik se prijavljuje sa "anabol" i "123"</li>
                    <li>Korisnik rezervira i miče iz rezervacija knjigu sa 0 dostupnih primjeraka</li>
                    <li>Zaposlenik unosi 2 nove kopije te knjige</li>
                    <li>Broj dostupnih kopija knjige je 1 umjesto 2</li>
                </ol>
            </td>
            <td>Viktor Lovrić</td>
            <td>Visoka</td>
            <td>Visoki</td>
        </tr>
    </tbody>
</table>

## Zaključak

S obzirom na kriterije uspjeha navedene u planu, softver je pao na testiranju. Softver je prošao kriterije da može imati najviše 40% palih testova jer je postotak palih testova 11.2% tj. 20 od 178 testova i prošao je kriterij da svaka funkcionalnost ima minimalno 10 testnih scenarija sa iznimkom F12 funkcionalnosti koja većim dijelom koristi biblioteku treće strane koju mi ne testiramo te s toga ima manji broj testova. Softver nije prošao kriterij da svi kritični testovi moraju proći te s toga nije prošao po našim kriterijima uspjeha. U zaključku, proveli smo ekstenzivno testiranje i prepoznali greške i previde u aplikaciji, no njihovo ispravljanje neće zahtjevati veću promjenu aplikacije ili koda.