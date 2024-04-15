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

### Naslov nefunkcionalnog zahtjeva

<!-- Cijeli ovaj dokument predstavlja JEDAN NFZ - kod nefunkcionalnih je to kao jedan scenarij -->
<table> <!-- Tablica za scenarije -->
    <thead>
        <tr>
            <th colspan="2">SCENARIJ</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>NASLOV</td>
            <td>NF01_S01</td>
        </tr>
        <tr>
            <td>SVRHA</td>
            <td>Testirati radi li ovo kako treba.</td>
        </tr>
        <tr>
            <td>PREDUVJETI/PRETPOSTAVKE</td>
            <td>Npr. da postoji račun u sustavu</td>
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
            <th>NF01_S01_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Opis slučaja</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Preduvjeti za ovaj slučaj</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>Koraci za izvršiti numerirani</td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Očekivan rezultat izvršavanja tih koraka</td>
        </tr>
    </tbody> <!-- Od prethodnog komentara do ovdje, u isti <table> element! -->
    <thead>
        <tr>
            <th>ID</th>
            <th>NF01_S01_C01</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Opis</td>
            <td>Opis slučaja</td>
        </tr>
        <tr>
            <td>Preduvjet</td>
            <td>Preduvjeti za ovaj slučaj</td>
        </tr>
        <tr>
            <td>Koraci</td>
            <td>Koraci za izvršiti numerirani</td>
        </tr>
        <tr>
            <td>Očekivani rezultat</td>
            <td>Očekivan rezultat izvršavanja tih koraka</td>
        </tr>
    </tbody>
</table>

<br>
<br>
<br>

# Izvještaj o provedenom testiranju

## Uvod
## Rezultati testiranja

<!-- Tablica za rezultat testiranja za 1 TESTNI SLUČAJ - ponoviti za svaki NF i svaki S -->
<table>
    <thead>
        <tr>
            <th colspan="4">NF01_S01</th>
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