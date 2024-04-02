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


### F01

### F02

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
            <td>F01_S01</td>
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
            <th>F01_S01_C01</th>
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
            <td>Aplikacija ostaje na prozoru za prijavu. U međuvremenu se pojavljuje prozor s greškom na kojem piše "Unijeli ste krivo korisničko ime!"</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead> <!--Novi testni slučaj 2-->
        <tr>
            <th>ID</th>
            <th>F01_S01_C02</th>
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
            <td>Aplikacija ostaje na prozoru za prijavu. U međuvremenu se pojavljuje prozor s greškom na kojem piše "Unijeli ste krivu lozinku!"</td>
        </tr>
    </tbody>
    <thead> <!--Novi testni slučaj 3-->
        <tr>
            <th>ID</th>
            <th>F01_S01_C03</th>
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
            <th>F01_S01_C04</th>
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
            <td>Aplikacija ostaje na prozoru za prijavu. U međuvremenu se pojavljuje prozor s greškom na kojem piše "Niste Unijeli sve korisničke podatke!"</td>
        </tr>
    </tbody>
    <thead> <!--Novi testni slučaj 5-->
        <tr>
            <th>ID</th>
            <th>F01_S01_C05</th>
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

<br>
<br>
<br>

<table> <!-- Tablica za scenarije -->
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
            <th>F01_S02_C01</th>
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

<br>
<br>
<br>


### F06

### F07

# Izvještaj o provedenom testiranju

## Uvod
## Rezultati testiranja

<!-- Tablica za rezultat testiranja za 1 TESTNI SLUČAJ - ponoviti za svaki F i svaki S -->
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
        <tr> <!-- Ovaj dio se copy pastea odavde do idućeg komentara -->
            <td>S01_C01</td>
            <td>Opis ovog</td>
            <td>Ime i prezime</td>
            <td>Status (Prošao/pao)</td>
        </tr> <!-- Od prošlog do ovdje se ponavlja -->
        <tr>
            <td>S01_C02</td>
            <td>Opis ovog drugog</td>
            <td>Ime i prezime</td>
            <td>Status (Prošao/pao)</td>
        </tr>
        <!-- UMJESTO OVOG zalijepiti ostale... -->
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
            <td>npr. F03_S02_C04</td>
            <td>Opis što ne radi</td>
            <td>Numerirani koraci</td>
            <td>Ime i prezime</td>
            <td>Visoka/srednja/niska</td>
            <td>Visok/srednji/nizak</td>
        </tr> <!-- Od prošlog do odavde se copy pastea -->
        <tr>
            <td>#2</td>
            <td>F03_S02_C05</td>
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