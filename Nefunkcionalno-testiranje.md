# Plan testiranja

## Uvod
### Svrha
### Opseg
### Dionici

## Pristup
### Koraci provedbe
### Raspored testiranja
### Testno okruženje
### Alati i tehnologije
### Metrike
### Izvještavanje
### Testni tim
### Kriteriji uspjeha

## Testovi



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

<br>
<br>
<br>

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
            <td>Rad na Windows 10 sustavu sa 16 GB RAM.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Softver je instaliran na računalu koje ima 16 GB RAM i Windows 10.</td>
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
    <thead>
        <tr>
            <th>ID</th>
            <th>NF04_C02</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Rad na Windows 7 sustavu sa 2 GB RAM.</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Softver je instaliran na računalu koje ima 2 GB RAM i Windows 7.</td>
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
            <td>Sustav se neće rušiti niti imati nepredviđene radnje, odnosno, trebao bi raditi kako i zamišljen. Sitne grafičke pogreške su dopustive.</td>
        </tr>
    </tbody>
</table>

<br>
<br>
<br>



# Izvještaj o provedenom testiranju

## Uvod
## Rezultati testiranja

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
    <tbody>
        <tr>
            <td>C01</td>
            <td>Opis ovog</td>
            <td>Ime i prezime</td>
            <td>Status (Prošao/pao)</td>
        </tr>
        <tr>
            <td>C02</td>
            <td>Opis ovog drugog</td>
            <td>Ime i prezime</td>
            <td>Status (Prošao/pao)</td>
        </tr>
        <tr>
            <td>C03</td>
            <td>Opis ovog drugog</td>
            <td>Ime i prezime</td>
            <td>Status (Prošao/pao)</td>
        </tr>
    </tbody>
</table>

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
        <tr> <!-- Ovavde do idućeg komentara je jedan red koji se copy pastea odavde do idućeg komentara -->
            <td>#1</td>
            <td>npr. NF03_S02_C04</td>
            <td>Opis što ne radi</td>
            <td>Numerirani koraci</td>
            <td>Ime i prezime</td>
            <td>Visoka/srednja/niska</td>
            <td>Visok/srednji/nizak</td>
        </tr> <!-- Od prošlog do odavde se copy pastea -->
        <tr>
            <td>#2</td>
            <td>NF03_S02_C05</td>
            <td>Opis što ne radi</td>
            <td>Numerirani koraci</td>
            <td>Ime i prezime</td>
            <td>Srednja</td>
            <td>Visok</td>
        </tr>
        <!-- OVDJE copy pasteati nove -->
    </tbody>
</table>

## Zaključak