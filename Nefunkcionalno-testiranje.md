# Plan testiranja

## Uvod

### Svrha

Ovaj dokument predstavlja plan testiranja nefunkcionalnih zahtjeva za aplikaciju ELibra i dizajniran je s ciljem osiguravanja visoke kvalitete i pouzdanosti softvera. Dokument obuhvaća pregled testnih scenarija, definiranje testnih slučajeva i strategija testiranja te nam pruža okvir za procjenu uspješnosti testiranja sustava. Kroz definiranje ciljeva i metoda testiranja, dokument je osnova za osiguravanje kvalitete i dobrih performansi aplikacije što je ključno za zadovoljstvo korisnika.
<br>
### Opseg

U ovom dijelu dokumenta će biti razmotren opseg testiranja za aplikaciju ELibra, fokusirajući se na nefunkcionalne zahtjeve i dijelove sustava koji će biti obuhvaćeni testiranjem te će biti definirana neka ograničenja i podaci koji će biti korišteni ili mogu utjecati na proces testiranja ukoliko ta ograničenja i podaci postoje. U okviru testiranja aplikacije bit će obuhvaćeni sljedeći nefunkcionalni zahtjevi:

- **Grafički izgled sučelja**
- **Upotrebljivost softvera**
- **Performanse softvera**
- **Kompatibilnost softvera**
- **Sigurnost i privatnost**

Svaki nefunkcionalni zahtjev će biti testiran i dokumentiran čime ćemo osigurati potpunu pokrivenost funkcionalnosti te se uvjeriti da je aplikacija spremna klijentu na korištenje.
<br>

### Dionici

Početni dionici u procesu testiranja aplikacije će biti razvojni tim i testeri aplikacije koji će testirati aplikaciju te se fokusirati na sve nepravilnosti i nedostatke koji budu prisutni unutar sustava. Sljedeći dionici koji će također utjecati na uspješnost aplikacije su krajnji korisnici koji će pomoću povratnih informacija i slanja sugestija osigurati visoku kvalitetu sustava. Oni se također mogu razvrstati na administratore sustava koji će biti odgovorni za administriranje sustava, zaposlenike knjižnice te članove knjižnica.
<br>

# Pristup

### Koraci provedbe

1. **Priprema testnog plana:** 
    - Definiranje ciljeva testiranja
    - Priprema priprema testnih scenarija ručno testiranje
2. **Izvršavanje testova nefunkcionalnih zahtjeva**
3. **Bilježenje uočenih nedostataka ručnog testiranja**

### Raspored testiranja

 - **Datum početka:** 10.4.2024.
 -  **Datum završetka:** 7.4.2023.
 - **Kontrolne točke:** Redoviti pregledi napretka testiranja na tjednoj bazi, s kontrolnim točkama za evaluaciju rezultata i prilagodbe strategije testiranja prema potrebi. Tjedni sastanci i dogovor oko pisanja dokumentacije.
 - **Rokovi:** Testiranje će biti završeno do 7.4.2023.

### Testno okruženje

- **Hardver:** Stolno računalo
- **Softver:** Windows 10 ili 11 sustav
- **Konfiguracije:** Računalo treba biti povezano a internet radi pristupa podacima sa servera.

### Alati i tehnologije

- Performance Monitor za testiranje performansi
- Accessibility Insights za testiranje korisničkog sučelja
- OWASP ZAP za testiranje sigurnosti

### Metrike

- Gustoća grešaka: Broj palih testova.
- Pokrivenost testovima: Svaka funkcionalnosz treba imati minimalno 1 testna+i slučajj.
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

### NF01 - Grafički izgled sučelja

<table>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>NF01 - Grafički izgled sučelja</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Svrha ovog testiranja je utvrditi korisničko iskustvo sa softverom s obzirom na razumljivost, lakoću snalaženja po aplikaciji, kontinuitet boja i prilagodljivost razlićitim vrstama korisnika.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td><ul>
                <li>Sustav ispunjava sve preduvjete za izvođenje softvera.</li>
                <li>Softver je instaliran na računalo.</li>
            </ul>
            </td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead><!--Novi slučaj 1-->
        <tr>
            <th>ID</th>
            <th>NF01_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Sustav će interakciju s korisnicima provoditi preko grafičkog sučelja.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>
                Aplikacija je upaljena. Korisnik je prijavljen kao administrator, zaposlenik ili član knjižnice.
            </td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>
                         Kada se prijavite pokušajte obaviti sve zadatke pomoću grafičkog sučelja.
                    </li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Svi zadaci bi se trebali odragiti preko grafičkog sućelja aplikacije</td>
        </tr>
    </tbody>
    <thead><!--Novi slučaj 2-->
        <tr>
            <th>ID</th>
            <th>NF01_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td> Sustav će imati profesionalan izgled na strani zaposlenika i admina, a na strani člana knjižnice neće biti natrpan viškom informacija.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>
                Aplikacija je upaljena. Korisnik j eprijavljen kao administrator, zaposlenik ili član knjižnice.
            </td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>
                         Kada se prijavite sa svojom ulogom otvorite neku opciju na navigacijskoj traci.
                    </li>
                    <li>
                         Provherite sve prozore koji se mogu otvoriti te ih ocijeite kao privlačne ili ne privlačne.
                    </li>
                    <li>
                         Ponovite prva dva koraka za sve uloge i sve opcije navigacije.
                    </li>
                    <li>
                         Izračunajte mjeru estetske privlačnosti za aplikaciju.
                    </li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Vrijednost mjere estetske privlačnosti aplikacije ne bi trebala biti ispod 0.6 tj. trebala bi iznositi 60% za pojedinog korisnika. </td>
        </tr>
    </tbody>
</table>

### NF02 - Upotrebljivost softvera

<table>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>NF02 - Upotrebljivost softvera</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Svrha ovog testa je utvrditi lakoću i učinkovitost korištenja softvera.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td><ul><li>Sustav ispunjava sve preduvjete za izvođenje softvera.</li><li>Softver je instaliran na računalo.</li></ul></td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead>
        <tr>
            <th>ID</th>
            <th>NF02_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Jednostavnost korištenja</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>
                Svaka uloga ima stvoren račun.
            </td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Otvoriti aplikaciju</li>
                    <li>Obaviti funkcionalnosti svih uloga</li>
                    <li>Procjeniti lakoću korištenja</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sve funkcionalnosti sustava su lake i intuitivne za korištenje i ne zahtjevaju veliku količinu čitanja dokumentacije.</td>
        </tr>
    </tbody>
    <thead>
        <tr>
            <th>ID</th>
            <th>NF02_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Funkcionalnosti raspoređene po ulogama</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>
                Svaka uloga ima stvoren račun.
            </td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>Otvoriti aplikaciju</li>
                    <li>Proučiti sve funkcionalnosti svake uloge</li>
                    <li>Analizirati jesu li sve funkcionalnosti u skladu sa ulogom</li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav dijeli sve funkcionalnosti po ulogama i nijedna uloga nema funkcionalnosti neke druge uloge.</td>
        </tr>
    </tbody>
</table>

### NF03 - Performanse softvera

<table>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>NF03 - Performanse softvera</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Svrha ovog testa je utvrditi ponaša li se softver u skladu sa očekivanjima i zahtjevima u pogledu performansi, točnije praćena je brzina izvođenja određenih aktivnosti i zauzimanje memorije.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td><ul><li>Sustav ispunjava sve preduvjete za izvođenje softvera.</li><li>Softver je instaliran na računalo.</li></ul></td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead>
        <tr>
            <th>ID</th>
            <th>NF03_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Vrijeme pokretanja aplikacije</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>
                Na sustavu nisu upaljene druge aplikacije.
            </td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>
                        Započeti otvaranje aplikacije duplim klikom.
                    </li>
                    <li>
                        Pokrenuti štopericu čim proces započne.
                    </li>
                    <li>
                        Čekati da se aplikacija upali.
                    </li>
                    <li>
                        Čim se otvori prvi zaslon (prijava), zaustaviti štopericu i uzeti vrijeme.
                    </li>
                    <li>
                        Zatvoriti aplikaciju.
                    </li>
                    <li>
                        Ponoviti postupak 1. - 5. pet puta.
                    </li>
                    <li>
                        Izračunati prosječno vrijeme.
                    </li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Paljenje aplikacije neće trajati duže od 1 sekunde.</td>
        </tr>
    </tbody>
    <thead>
        <tr>
            <th>ID</th>
            <th>NF03_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Vrijeme učitavanja svih knjižnica</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Na sustavu nisu upaljene druge aplikacije. U sustavu postoje administratori i knjižnice.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>
                        Otvoriti aplikaciju.
                    </li>
                    <li>
                        Prijaviti se u sustav kao administrator.
                    </li>
                    <li>
                        Odabrati gumb "Sve knjižnice."
                    </li>
                    <li>
                        Pokrenuti štopericu čim se gumb pritisne.
                    </li>
                    <li>
                        Čim se pojave knjižnice, zaustaviti štopericu i uzeti vrijeme.
                    </li>
                    <li>
                        Ugasiti aplikaciju.
                    </li>
                    <li>
                        Ponoviti postupak 1. - 6. tri puta s drugim administratorima.
                    </li>
                    <li>
                        Izračunati prosječno vrijeme.
                    </li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Učitavanje knjižnica neće trajati duže od 2 sekunde.</td>
        </tr>
    </tbody>
    <thead>
        <tr>
            <th>ID</th>
            <th>NF03_C03</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Zauzimanje radne memorije</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>U sustavu postoje računi za sve 3 uloge. Postoje knjižnice, zaposlenici, knjige i posudbe. Otvoren je Task Manager.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>
                        Otvoriti aplikaciju.
                    </li>
                    <li>
                        Prijaviti se u sustav kao jedna uloga (administrator/zaposlenik/član).
                    </li>
                    <li>
                        Odabrati nasumični gumb na lijevom izborniku (sve posudbe, zaposlenici, knjige...).
                    </li>
                    <li>
                        Uzeti zauzetu memoriju iz Task Managera.
                    </li>
                    <li>
                        Odjaviti se.
                    </li>
                    <li>
                        Ponoviti postupak 1. - 6. 3 do 6 puta, prijavljujući se sa različitim ulogama i odabirući druge opcije na lijevom izborniku.
                    </li>
                    <li>
                        Izračunati prosječnu zauzetu memoriju.
                    </li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav neće zauzimati više radne memorije od 100 MB.</td>
        </tr>
    </tbody>
</table>

### NF04 - Kompatibilnost softvera

<table>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>NF04 - Kompatibilnost softvera</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Svrha testiranja kompatibilnosti je testirati u kojoj mjeri aplikacija radi na različitim sustavima, odnosno različitim inačicama Windowsa (pošto je to Windows aplikacija), no i koliko radi sa ograničenom memorijom.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Na računalu je instaliran Windows sustav.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead>
        <tr>
            <th>ID</th>
            <th>NF04_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Rad na Windows 10 sustavu</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Softver je instaliran na računalu koje ima instaliran Windows 10.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>
                        Instalirati softver na računalo.
                    </li>
                    <li>
                        Prijaviti se u sustav kao uloga.
                    </li>
                    <li>
                        Koristiti softver odabirući opcije na lijevom izborniku te opcije na tim zaslonima.
                    </li>
                    <li>
                        Ponoviti postupak za svaku ulogu.
                    </li>
                    <li>
                        Zabilježiti neočekivano ponašanje.
                    </li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Sustav se neće rušiti niti imati nepredviđene radnje, odnosno, trebao bi raditi kako i zamišljen. Neće imati grafičkih grešaka.</td>
        </tr>
    </tbody>
</table>

### NF05 - Sigurnost i privatnost softvera

<table>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>NF05 - Sigurnost i privatnost softvera</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Svrha testiranja sigurnosti i privatnosti softvera je provjeriti mogu li korisnici u sustavu pregledavati i koristiti samo one funkcije koje su pripisane njihovoj ulozi. Također se treba testirati odvojenost knjižnica u sustavu.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Korisnik ima račun u sustavu.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="2">Testni slučajevi</th>
        </tr>
    </thead>
    <thead>
        <tr>
            <th>ID</th>
            <th>NF05_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Niti jedna uloga ne može vidjeti ono što toj ulozi nije namijenjeno.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik nije prijavljen u sustav.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>
                        Korisnik upisuje svoje točne korisničke podatke
                    </li>
                    <li>
                        Korisnik pritišće gumb "Prijava"
                    </li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Korisnik vidi Member/Employee Panel ovisno o tome koja uloga mu je pripisana u knjižnici te ne može pristupiti drugim funkcionalnostima koje nisu definirane za tu ulogu u sustavu.</td>
        </tr>
    </tbody>
    <thead>
        <tr>
            <th>ID</th>
            <th>NF05_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Samo admini imaju uvid u sve knjižnice u sustavu.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik je prijavljen u sustav te ima ulogu administratora sustava.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>
                        Korisnik odabire opciju "Sve knjižnice"
                    </li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Korisniku se prikazuje lista s detaljima od svih knjižnica.</td>
        </tr>
    </tbody>
    <thead>
        <tr>
            <th>ID</th>
            <th>NF05_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Svi korisnici koji pripadaju određenoj knjižnici mogu pregledavati i uređivati samo one podatke vezane uz tu knjižnicu.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Korisnik nije prijavljen u sustav.</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>
                <ol>
                    <li>
                        Korisnik upisuje svoje točne korisničke podatke.
                    </li>
                    <li>
                        Korisnik pritišće gumb "Prijava".
                    </li>
                    <li>
                        Korisnik odabire bilo koju opciju s Member/Employee Panela.
                    </li>
                </ol>
            </td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Korisnik vidi knjige, recenzije, posudbe i ostale atribute samo od one knjižnice kojoj je pripisan te ne može vidjeti knjige ili recenzije iz ostalih knjižnica.</td>
        </tr>
    </tbody>
</table>

<br>
<br>
</div>


# Izvještaj o provedenom testiranju

## Uvod

### Period provedbe

Period provedbe nefunkcionalnog testiranja je od 15.4.2024. do 17.4.2024. uključujući te datume.

### Uključene osobe

Uključene osobe u nefunkcionalnog testiranje su: David Matijanić, Magdalena Markovinović, Domagoj Hegedušić i Viktor Lovrić.

### Referenca na dokument plana testiranja na temelju kojeg se testiranje provodilo

Dokument plana testiranja se nalazi [ovdje](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/wiki/Nefunkcionalno-testiranje#plan-testiranja).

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
    <li>Analiza nefunkcionalnog testiranja</li>
        <ul>
            <li>Grupna analiza provedenih palih testnih slučajeva.</li>
        </ul>
    <li>Dovršavanje dokumentacije</li>
        <ul>
            <li>Grupni pregled napravljene dokumentacije nefunkcionalnog planiranja i popravljanje grešaka u formatiranju.</li>
        </ul>
</ol>

### Obrazloženje eventualnih odstupanja od plana

Nije bilo odstupanja od plana.


## Rezultati testiranja

<div align="center">

<table>
    <thead>
        <tr>
            <th colspan="4">NF01</th>
        </tr>
        <tr>
            <th>ID</th>
            <th>Opis</th>
            <th>Testirao</th>
            <th>Status</th>
        </tr>
    </thead>
    <tbody> <!--Novi slučaj 1-->
        <tr>
            <td>C01</td>
            <td>Sustav će interakciju s korisnicima provoditi preko grafičkog sučelja.</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">Za svaku vrstu korisnika,nakon prijave, prikazuju se oggovarajući zasloni. Isto tako, sve radnje je moguće obaviti preko grafičkog sučelja.</td>
        </tr>
    </tbody>
    <tbody> <!--Novi slučaj 2-->
        <tr>
            <td>C02</td>
            <td>Sustav će imati profesionalan izgled na strani zaposlenika i admina, a na strani člana knjižnice neće biti natrpan viškom informacija.</td>
            <td>Magdalena Markovinović</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">Podjelivši aplikciju na 3 dijela, pošto imamo tri različite vrste korisnika, izračuni mjera za estetiku sučelja su sljedeća:
            <ol>
            </ol>
            <li>Administrator -> 4/4 prozora = 100%</li>
            <li>Zaoslenik -> 12/18 prozora = 66,67%</li>
            <li>Član knjižnice -> 7/9 prozora = 77,78%</li>
            Sveukupna mjera za sve zadatke je: 21/31 prozora = 67,74%.
            </td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">NF02</th>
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
            <td>C01</td>
            <td>Jednostavnost korištenja</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">Sve funkcionalnosti sustava su lake i intuitivne za korištenje i zahtjevaju samo inicijalno čitanje dokumentacije.</td>
        </tr>
        <tr>
            <td>C02</td>
            <td>Funkcionalnosti raspoređene po ulogama</td>
            <td>Viktor Lovrić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">Funkcionalnosti sustava su podijeljene po ulogama i nijedna uloga nema funkcionalnosti neke druge uloge.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">NF03</th>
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
            <td>C01</td>
            <td>Vrijeme pokretanja aplikacije</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">Paljenje aplikacije na mom računalu traje u prosjeku 0.652 sekunde, što je ispod 1 sekunde, znači test prolazi. Vremena su redom: 0.75, 0.60, 0.67, 0.66, 0.58.</td>
        </tr>
        <tr>
            <td>C02</td>
            <td>Vrijeme učitavanja svih knjižnica</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">Učitavanje knjižnica na mom računalu traje u prosjeku 0.29 sekundi, što je značajno ispod 1 sekunde, znači test prolazi. Vremena su redom: 0.27, 0.34, 0.28, 0.27.</td>
        </tr>
        <tr>
            <td>C03</td>
            <td>Zauzimanje radne memorije</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">Prosječna zauzeta memorija je 53.2 MB, što je ispod ograničenja od 100 MB, znači test prolazi. Zauzeta memorija izračunata redom (jedna za po svaku ulogu): 47.1 MB, 52.7 MB, 59.8 MB.</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan="4">NF04</th>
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
            <td>C01</td>
            <td>Rad na Windows 10 sustavu</td>
            <td>David Matijanić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">Sustav je izrađivan na sustavu Windows 10. Radi bez grešaka i nema nikakvih vizualnih grešaka, ni grešaka u vezi performansi.</td>
        </tr>
    </tbody>
</table>


<table>
    <thead>
        <tr>
            <th colspan="4">NF05</th>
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
            <td>C01</td>
            <td>Niti jedna uloga ne može vidjeti ono što toj ulozi nije namijenjeno</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">Prilikom prijave u aplikaciju korisnik će vidjeti samo onaj panel koji je definiran za njegovu ulogu (Member/Employee Panel) te će moći koristiti samo one funkcionalnosti pripisane njegovoj ulozi.</td>
        </tr>
        <tr>
            <td>C02</td>
            <td>Samo admini imaju uvid u sve knjižnice u sustavu</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">Ukoliko se korisnik prijavi kao administrator, imat će panel s različitim opcijama od kojih je jedna opcija "Sve knjižnice" gdje admin može vidjeti listu i detalje svih knjižnica u sustavu.</td>
        </tr>
        <tr>
            <td>C03</td>
            <td>Svi korisnici koji pripadaju određenoj knjižnici mogu pregledavati i uređivati samo one podatke vezane uz tu knjižnicu</td>
            <td>Domagoj Hegedušić</td>
            <td>Prošao</td>
        </tr>
        <tr>
            <td colspan="4">Korisnik vidi knjige, recenzije, posudbe i ostale atribute samo od one knjižnice kojoj je pripisan te ne može vidjeti knjige ili recenzije iz ostalih knjižnica.</td>
        </tr>
    </tbody>
</table>

</div>

<br>
<br>

## Pronađeni nedostaci

<div align="center">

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
            <td>NF01_C05</td>
            <td>Sučelje nije prilagodljivo korisnikovim potrebama</td>
            <td>Nema koraka</td>
            <td>Magdalena Markovinović</td>
            <td>Visoka</td>
            <td>Visok</td>
        </tr>
        <tr>
            <td>#2</td>
            <td>NF01_C06</td>
            <td>Potrebno dodati automatsko učitavanje ID knjižnie radi kolizije u bazi</td>
            <td>
            <ol>
            <li>Prijaviti se kao administrator</li>
            <li>Kliknuti gumb "Nova knjižnica"</li>
            </ol>
            </td>
            <td>Magdalena Markovinović</td>
            <td>Visoka</td>
            <td>Visok</td>
        </tr>
    </tbody>
</table>

</div>

## Zaključak