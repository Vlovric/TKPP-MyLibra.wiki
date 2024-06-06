# Izračun metrika programskog koda

<div align="center">

## F03, F08, F09

</div>

### Slike rezultata za funkcionalnosti

<div align="center">

Rezultati za BussinesLogicLayer

[![BusinessLogicLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/ba0363fd0526ac2e8e136b7d065f04ad13323022/Documentation/ViktorBLLMetrics.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/ba0363fd0526ac2e8e136b7d065f04ad13323022/Documentation/ViktorBLLMetrics.png)

Rezultati za DataAccessLayer 

[![DataAccessLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/ba0363fd0526ac2e8e136b7d065f04ad13323022/Documentation/ViktorDALMetrics.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/ba0363fd0526ac2e8e136b7d065f04ad13323022/Documentation/ViktorDALMetrics.png)

Rezultati za PresentationLayer

[![PresentationLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/557bdf2f0d26b75532a62e6627d60d9a9d9a88ad/Documentation/ViktorPLMetrics.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/557bdf2f0d26b75532a62e6627d60d9a9d9a88ad/Documentation/ViktorPLMetrics.png)

</div>

### Indeks održavljivosti
Nijedan dio koda ne izlazi iz opsega referentnih vrijednosti za dobru održavljiovost programskog koda, no metode sa najnižim indeksom održavljivosti su `BookRepository` metode `Add` sa 55 i `Update` sa 50. U PresentationLayer projektu `UcAddBook` metoda `btnSave_Click` ima indeks 47.

### Ciklomatska složenost
Nijedan dio koda ne iskače iz referentnih vrijednosti.

### Dubina nasljeđivanja
Nijedan dio koda ne iskače iz referentnih vrijednosti.

### Povezanost klasa
DataAccessLayer `BookRepository` metode `GetArchive`, `GetBooksByGenre`, `GetBooksByAuthor`, `GetBooksByYear` i `GetMostPopularBooks` imaju vrijednost 13, a `GetWishlistBooksForMember` ima 17 kao vrijednost povezanosti klasa čime te metode iskaču iz referentnih vrijednosti i imaju visoku razinu povezanosti. PresentationLayer `UcAddNewBook` metoda `btnSave_Click`ima vrijednost 18 što upućuje da ju treba refaktorirati.

### Broj linija izvornog koda i broj linija izvršnog koda
Metode koje svojim brojem linija izvornog koda iskaču iz referentnih vrijednosti su DataAccessLayer `BookRepository` metode `InsertNewCopies` sa 30 linija, `Update` sa 32 linije, `GetBooksByGenre` 27 linija, `GetBooksByAuthor` 29 linija i `GetWishlistBooksForMember` sa 26 linija. PresentationLayer `UcAddBook` metoda `btnSave_Click` ima 75 linija koda čime daleko premašuje referentnu vrijednost. 

### Zaključak
Vidljivo je kako metode u `BookRepository` klasi zahtjevaju refaktoriranje jer imaju mali indeks održavljivosti, veliku povezanost klasa i velik broj linija. To je iz razloga jer su u tim klasama odvija poslovna logika koja bi se trebala odvijati u Service klasama BusinessLogicLayer-a. Nakon refaktoriranja ovih metoda i prebacivanja logike u BusinessLogicLayer `Service` klase, kod bi trebao postati lakše održiv i čišći. Jedina PresentationLayer metoda koja zahtijeva refaktoriranje je `UcAddNewBook` metoda `btnSave_Click` zbog svog velikog broja linija koda i povezanosti klasa.

<div align="center">

## F01, F04, F05

### Slike rezultata za funkcionalnosti

Rezultati za BusinessLogicLayer

![BusinessLogicLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/ba562995-932b-402d-bd52-3d2f4f492c15)

Rezultati za DataAccessLayer

![DataAccessLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/a454e706-2ddb-4ad0-839c-93d2688db57f)

Rezultati za PresentationLayer

![PresentationLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/9a83f391-5c10-4887-905c-5bf2bffc193c)

</div>

### Indeks održavljivosti

Indeks održavljivosti za svaku metodu unutar je referentnih vrijednosti (dobra održavljivost od 20 do 100). Najmanji indeks održavljivosti, 50, imaju metode `Add` i `Update` klase `BorrowRepository`

### Ciklomatska složenost

Ciklomatska složenost ne iskače iz referentnih vrijednosti (<10), što znači da je kod jednostavan i lako razumljiv. Najveću ciklomatsku složenost imaju metode `UpdateBorrowStatus` i `UpdateBorrowStatusAsync` klase `BorrowRepository`, sa ciklomatskom složenosti od 8.

### Dubina nasljeđivanja

Dubina nasljeđivanja uvijek je u referentnim vrijednostima (od 0 do 3), što znači da je optimalna.

### Povezanost klasa

Povezanost klasa većinom je ispod 10, što znači da je niska ili umjerena, no imaju neke metode koje prelaze tu granicu:
- Metoda `AddNewBorrow` klase `BorrowService` sa povezanosti 10
- Metoda `DeleteLibrary` klase `LibraryService` sa povezanosti 15
- Metoda `CheckMembershipDateLogin` klase `MemberService` sa povezanosti 11
- Metoda `GetAllBorrowsForLibraryAsync(Library)` klase `BorrowRepository` sa povezanosti 13
- Metoda `GetAllBorrowsForLibraryAsync(int)` klase `BorrowRepository` sa povezanosti 12
- Metoda `GetBorrowsForLibraryByStatusAsync(Library, BorrowStatus)` klase `BorrowRepository` sa povezanosti 14
- Metoda `GetBorrowsForLibraryByStatusAsync(int, BorrowStatus)` klase `BorrowRepository` sa povezanosti 13
- Metoda `UpdateBorrowStatusAsync` klase `BorrowRepository` sa povezanosti 13
- Metoda `UpdateBorrowStatus` klase `BorrowRepository` sa povezanosti 12
- Metoda `Add` klase `BorrowRepository` sa povezanosti 12
- Metoda `Update` klase `BorrowRepository` sa povezanosti 12

Ove metode svakako će trebati refaktorirati i popraviti.

### Broj linija izvornog koda i broj linija izvršnog koda

Većina metoda su unutar referentne vrijednost od <=15 linija koda. Neke od kritičnih koji ispadaju izvan vrijednosti od <=25 linija koda:
- Metoda `AddNewBorrow` klase `BorrowService` s 26 linija koda
- Metoda `UpdateBorrowStatusAsync` klase `BorrowRepository` sa 35 linija koda
- Metoda `UpdateBorrowStatus` klase `BorrowRepository` sa 33 linije koda
- Metoda `Add` klase `BorrowRepository` sa povezanosti 32 linije koda

Te metode će se svakako refaktorirati, a metode između 15 i 25 samo ako je potrebno. Zadnje 3 metode također su spomenute kod povezanosti klasa, tako da bi se oba problema mogla riješiti u isto vrijeme.

Neke klase imaju više od 200 linija koda, no to se neće refaktorirati jer bi zahtjevalo puno veću i jaču koordinaciju više članova tima, a ovo je samo okvirno pravilo.

### Zaključak

Iz rezultata analize koda vidljivo je kako je većinom dobro strukturiran, no postoje metode koje će se trebati refaktorirati. Većinom su to metode klase `BorrowRepository` te pojedine iz drugih klasa, što i ima smisla jer je logika oko posudbi kompleksna. Najjednostavnije rješenje za neke od ovih problema je izdvojiti neku internu logiku metoda u zasebne "pomoćne" metode. To će smanjiti broj linija koda po metodi i povezanost klasa za svaku od gore navedenih metoda.

<div align="center">

## F02, F06, F07

</div>

### Slike rezultata za funkcionalnosti

<div align="center">

### Rezultati za BussinesLogicLayer

![AdminService](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/3b10c80c-81c9-4872-affb-131ef18fa3e5)

![EmployeeService](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/055a8655-26f8-4d86-a149-667af56f3cf7)

![MemberServise](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/037b5312-1a45-4569-9ad0-65aa3c52482d)

![NotificationServise](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/2ee07b18-3932-4a14-b2f8-cac152755915)

### Rezultati za DataAccesLayer

![admin data acees metrics](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/428f4a4c-b99b-43a7-860d-1fbcd38b19b9)

![employee data metrics](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/06a7c3a9-42b0-483e-9e32-c2d40e2d1151)

![memeber and notif data metrics](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/02e80dc5-d07a-4b82-9034-d76e376c1e27)

### Rezultati za PresentationLayer

![presentation metrics](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/c490b000-2688-4502-b505-9bf547030be6)


</div>

### Indeks održljivosti

Ne postoji klasa koja ima indeks ispod 60 što znači da su dobro održive.

### Ciklomatska složenost

**BussinesLogicLayer**

Najnižu ciklomatsku složenost ima AdministratorService s rekordnih 2 boda razine složenosti, tako spada u jednostavan i lako razumljiv kôd. Isto takvu složenost dijeli NotificationService sa 7 bodova.
Iza njega nalazi se EmployeeServise s ukupno 16 bodova što je indikacija za umjereno složeni kod. Najveći broj bodova nosu MemberService koji vidno ima najviše metoda (46), ali još uvjek ne izlazi iz granica prihvatljivosti, time spada u složeni kod s potencijalom za veliku količinu grešaka. Najveća složenost koje metode imaju je 4.

**PresentationLayer**

Ovdje postoje neke metode ugrađene metode koje su složenije, ali se na njih ne može utjecati.

### Dubina nasljeđivanja

Ne postoji niti jedna klasa koja ima dubinu povezivanja veću od 1 tako je i sama dubina nasljeđivanja optimalna.

### Povezanost klasa

**BussinesLogicLayer**

U EmployeeService servisu niti jedna metoda ne izlazi iz referentnih vrijednosti. postoje neke s umjerenom razinom povezanosti, ali niti jedna ne prelazi preko 9. Pošto je takvih metoda dosta, trebalo bi se razmotriti refaktoriranje nekih od njih.
MemberService ima dosta metoda s umjerenom razinom povezanosti te jednu koja prelazi u visokoj razini. Metoda CheckMembershipDateLogin ima 11 povezanosti u klasama, izlazi iz referentnog razreda i bilo bi dobro refaktorirati ju.
Kod NotificationService ne sadrži metodu koja ima više og 6 povezanosti među klasama i to samo kod jedne metode. Tu se čak ne bi trebalo puno razmišljati o refaktoriranju, jedino ako nam je cilj imati ne više od 5 povezanosti po metodi.
AdministratorService se u ovom kontekstu ne treba ni spominjati jer je najmanja.

U ostalim razinama (layer-ima) nema vidno većih povezanosti.

### Broj linija izvornog koda i broj linija izvršnog koda

**BussinesLogicLayer**

Klasa `MemberService` ima 241 liniju koda. od toga je rubna klasa:
RestoreMembership - 21 linija

**DataAccesLayer**

Posjeduje nekoliko rubnih slučajeva:

EmployeeRepository -> Add 20 redova

MemberRepository -> DeleteMember 18 redova

**PresentationLayer**

U ovom dijelu sustava ima par metoda koje imaju mrvicu više linija koda:

Klasa `UcMemberMenagment` ima 266 linija koda, a `UcRegisterMember` 356. Razlog tome su i neke ugrađene klase koje se ne mogu refaktorirati. Od kritičnih metoda imamo:

CheckUniqueConstraints -  23 (blizu granice)

btnSave_Click - 29 redova, **Prelazi referentnu vrijednost** (potrebno refaktorirati)

btn_DeleteMembeer_Click 20 redova

Ima dosta metoda koje prelaze 15 linija koda pa bi se kod njih moglo razmotriti refaktoriranje.

### Zaključak

Prema prethodnim podacima vidljivo je da je kod relativno dobro strukturiran, razumljiv i lagan za održavati. Svakako bi se trebalo pobrinuti za one metode koje prelaze referentne razrede, ali je dobro što ih za sada nema puno. Klase i metode na rubnim slučajevima bi trebalo malo bolje razmotrti. Najveći teret koda je na prezentacijskom sloju i sloju logike.

<div align="center">

## F10, F11, F12

</div>

### Slike rezultata za funkcionalnosti

Rezultati za BussinesLogicLayer

[![BusinessLogicLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/8dab053198b63c925b1fe7c4d343d8b2e0dd9c90/Documentation/MA_BussinessLayer.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/8dab053198b63c925b1fe7c4d343d8b2e0dd9c90/Documentation/MA_BussinessLayer.png)

Rezultati za DataAccessLayer 

[![DataAccessLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/8dab053198b63c925b1fe7c4d343d8b2e0dd9c90/Documentation/MA_DataAccessLayer.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/8dab053198b63c925b1fe7c4d343d8b2e0dd9c90/Documentation/MA_DataAccessLayer.png)

Rezultati za PresentationLayer

[![PresentationLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/8dab053198b63c925b1fe7c4d343d8b2e0dd9c90/Documentation/MA_PresentationLayer.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/8dab053198b63c925b1fe7c4d343d8b2e0dd9c90/Documentation/MA_PresentationLayer.png)


</div>

### Indeks održavljivosti

Skoro sve klase imaju indeks održavljivosti oko 80, osim `ucStatistics` koja ima najmanji indeks, a to je 53, međutim to je još uvijek u rangu indeksa dobre održivosti.

### Ciklomatska složenost

`ReviewRepository` klasa ima ciklomatsku složenost 15 što nam govori da je klasa umjereno složena. Pod umjerenu složenost još spadaju i `ucNewReview` te `ucReviewsList`. Nijedna druga klasa ne prelazi umjerenu složenost osim `ucStatistics` koja ima vrijednost 41, ali to je zato što se većina elemenata na toj formi generira programatski, a ne u dizajneru. Ovo je indikacija za složeni kod s potencijalno velikim brojem grešaka, međutim s obzirom da je to samo programatsko generiranje elemenata na formi te nije povezano s nikakvim drugim dijelovima koda, smatram da ne bi trebalo biti problema.

### Dubina nasljeđivanja

Dubina nasljeđivanja je optimalna za sve klase.

### Povezanost klasa

Postoje neke metode koje imaju umjerenu razinu povezanosti, a to su `GetMostPopularGenres` (6), `GetReviewsForMemberAndBook` (6), `GetReviewsForBook` (9) za koje bi trebalo razmisliti o refaktoriranju. Jedna metoda koja odstupa je `GetReviewCount` koja ima vrijednost 12 i za koju bi svakako trebalo smanjiti povezanost.

### Broj linija izvornog koda i broj linija izvršnog koda

Jedina klasa koja odstupa od referentne vrijednosti je `ucStatistics` sa 363 linije koda, ali opet napominjem da je to zato što se elementi na formi generiraju programatski te nisu povezani ni s jednim drugim dijelovima sustava pa smatram da refaktoriranje nije potrebno.

### Zaključak

Iz analize je vidljivo da je kod relativno dobro strukturiran, iako neke klase i metode zahtijevaju refaktoriranje. Jedina klasa koja ispada iz većine referentnih vrijednosti je `ucStatistics` klasa zbog ugrađenih metoda koje mogu biti složenije, međutim logika koda nije teška za shvatiti. Unatoč tomu, svejedno treba razmisliti o refaktoriranju te klase i metoda unutar nje.



# Automatizirana recenzija programskog koda

<div align="center">

## F03, F08, F09

</div>

### Slike rezultata za funkcionalnosti

<div align="center">

Rezultati za DataAccessLayer

[![DataAccessLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/66a7a46f5407eb4102b4a438fe10fe7e714847b3/Documentation/ViktorBookRepositoryAnalysis.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/66a7a46f5407eb4102b4a438fe10fe7e714847b3/Documentation/ViktorBookRepositoryAnalysis.png)

Rezultati za PresentationLayer

[![PresentationLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/66a7a46f5407eb4102b4a438fe10fe7e714847b3/Documentation/ViktorPresentationLayerAnalysis1.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/66a7a46f5407eb4102b4a438fe10fe7e714847b3/Documentation/ViktorPresentationLayerAnalysis1.png)

[![PresentationLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/66a7a46f5407eb4102b4a438fe10fe7e714847b3/Documentation/ViktorPresentationLayerAnalysis2.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/66a7a46f5407eb4102b4a438fe10fe7e714847b3/Documentation/ViktorPresentationLayerAnalysis2.png)

[![PresentationLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/66a7a46f5407eb4102b4a438fe10fe7e714847b3/Documentation/ViktorPresentationLayerAnalysis3.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/66a7a46f5407eb4102b4a438fe10fe7e714847b3/Documentation/ViktorPresentationLayerAnalysis3.png)

[![PresentationLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/66a7a46f5407eb4102b4a438fe10fe7e714847b3/Documentation/ViktorPresentationLayerAnalysis4.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/66a7a46f5407eb4102b4a438fe10fe7e714847b3/Documentation/ViktorPresentationLayerAnalysis4.png)

[![PresentationLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/66a7a46f5407eb4102b4a438fe10fe7e714847b3/Documentation/ViktorPresentationLayerAnalysis5.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/66a7a46f5407eb4102b4a438fe10fe7e714847b3/Documentation/ViktorPresentationLayerAnalysis5.png)

</div>

### Zaključak
Sve "is null on at least one execution path" poruke upozorenja se događaju zbog korištenja metode FirstOrDefault u situacijama gdje je sigurno da će se pronaći željeni povratni podatak. Informacijske poruke su gotovo sve "naming rule violation" zbog konvencije imenovanja grafičkih elemenata koji počinju sa malim slovom poput "btn".


<div align="center">

## F01, F04, F05

</div>

### Slike rezultata za funkcionalnosti

<div align="center">

Rezultati za DataAccessLayer

![Rezultati SonarLint za DataAccessLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/9506e628-7d51-43b2-b138-0bc888572a19)

Rezultati za BusinessLogicLayer

![Rezultati SonarLint za BusinessLogicLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/129e23ba-1e00-43e5-a7a4-0163b0e0822e)

Rezultati za PresentationLayer

![Rezultati SonarLint za PresentationLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/47b29468-84cd-4ccd-add0-6623e83a120b)

</div>

### Zaključak

Postoji dosta grešaka oblika "_nešto_ is null on at least one execution path", što znači da metode nekad vraćaju null vrijednost. Dosta tih vraćanje je namjerno napravljeno, odnosno kod samog poziva te metode se provjerava je li null. To bi se potencijalno moglo zamijeniti da te metode bacaju iznimku, no za sada će fokus biti na popravljanju ostalih javljenih grešaka dobivenih SonarLint analzom.

<div align="center">

## F02, F06, F07

</div>

### Slike rezultata za funkcionalnosti

Rezultati za DataAccessLayer

![DataAcces layer errors](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/e17ac0c3-45fe-4214-ae96-d8b72bc63721)

Rezultati za BussinesLogicLayer

![Bussines loggic errors](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/81fac02a-140c-4927-bf56-4e5778c94daa)

Rezultati za PresentationLayer

![Pesentation layer warnings 1](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/dd41847f-785a-4070-859b-6ab34b690318)

![presentation layer warningss 2](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/423b2176-f2fe-4ce4-8766-17bb9046ebb5)

<div align="center">

</div>

### Zaključak

Ova upozorenja možemo svrstati u tri kategorije:

Visoka kritičnost:
Upozorenja o mogućim nultim referencama (S2259) u DataAccessLayer i BussinessLogicLayer kritična su i moraju se popraviti kako bi se spriječile pogreške tijekom izvođenja i osigurala stabilnost programa. 

Umjerena kritičnost:
Upozorenja u vezi s upotrebom metode Find (S6602), svojstva Count (S2971), određivanja DateTimeKind (S6562) i izbjegavanja beskorisnih ToList poziva (S2971) važna su za optimiziranje performansi i sprječavanje potencijalnih grešaka, pa ih treba odmah riješiti.

Niska kritičnost:
Upozorenja o beskorisnim samododjelama (S1656), nekorištenim privatnim metodama (S1144) i postavljanju polja samo za čitanje (S2933) manje su kritična, ali bi ih ipak trebalo popraviti kako bi se poboljšala čitljivost koda, lakoća održavanja i pouzdanost.

Pregledom koda i povezanih metoda, došla sam do zaključka da se `null reference` upozorenja riješavaju provjerom null objekta na BussinesLogicLayeru tako da nije potrebno dodatno ispravljane koda.

<div align="center">

## F10, F11, F12

</div>

### Slike rezultata za funkcionalnosti
![image](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126573471/47afd7cc-7749-4009-bfaa-290f12f3374e)

<div align="center">

</div>

### Zaključak
Jedini problem koji se javlja je _Fix this implementation of 'IDisposable' to conform to the dispose pattern_. Ovo bi se trebalo riješiti kako bi aplikacija ispravno rukovala resursima i kako ne bi izazvali probleme u vezi efikasnosti izvođenja aplikacije u budućnosti.