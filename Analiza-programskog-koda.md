# Izračun metrika programskog koda

<div align="center">

## F03, F08, F09

</div>

### Slike rezultata za funkcionalnosti

<div align="center">

[![BusinessLogicLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/ba0363fd0526ac2e8e136b7d065f04ad13323022/Documentation/ViktorBLLMetrics.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/ba0363fd0526ac2e8e136b7d065f04ad13323022/Documentation/ViktorBLLMetrics.png)

[![DataAccessLayer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/ba0363fd0526ac2e8e136b7d065f04ad13323022/Documentation/ViktorDALMetrics.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/ba0363fd0526ac2e8e136b7d065f04ad13323022/Documentation/ViktorDALMetrics.png)

</div>

### Indeks održavljivosti
Nijedan dio koda ne izlazi iz opsega referentnih vrijednosti za dobru održavljiovost programskog koda, no metode sa najnižim indeksom održavljivosti su BookRepository metode Add sa 55 i Update sa 50.

### Ciklomatska složenost
Nijedan dio koda ne iskače iz referentnih vrijednosti.

### Dubina nasljeđivanja
Nijedan dio koda ne iskače iz referentnih vrijednosti.

### Povezanost klasa
DataAccessLayer BookRepository metode GetArchive, GetBooksByGenre, GetBooksByAuthor, GetBooksByYear i GetMostPopularBooks imaju vrijednost 13, a GetWishlistBooksForMember ima 17 kao vrijednost povezanosti klasa čime te metode iskaču iz referentnih vrijednosti i imaju visoku razinu povezanosti.

### Broj linija izvornog koda i broj linija izvršnog koda
Metode koje svojim brojem linija izvornog koda iskaču iz referentnih vrijednosti su DataAccessLayer BookRepository metode InsertNewCopies sa 30 linija, Update sa 32 linije, GetBooksByGenre 27 linija, GetBooksByAuthor 29 linija i GetWishlistBooksForMember sa 26 linija.

### Zaključak
Vidljivo je kako metode u BookRepository klasi zahtjevaju refaktoriranje jer imaju mali indeks održavljivosti, veliku povezanost klasa i velik broj linija. To je iz razloga jer su u tim klasama odvija poslovna logika koja bi se trebala odvijati u Service klasama BusinessLogicLayer-a. Nakon refaktoriranja ovih metoda i prebacivanja logike u BusinessLogicLayer Service klase, kod bi trebao postati lakše održiv i čišći.

<div align="center">

## F01, F04, F05

</div>

### Slike rezultata za funkcionalnosti

<div align="center">

Rezultati za BussinesLogicLayer

![AdminService](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/3b10c80c-81c9-4872-affb-131ef18fa3e5)

![EmployeeService](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/055a8655-26f8-4d86-a149-667af56f3cf7)

![MemberServise](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/037b5312-1a45-4569-9ad0-65aa3c52482d)

![NotificationServise](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/2ee07b18-3932-4a14-b2f8-cac152755915)

Rezultati za DataAccesLayer

![admin data acees metrics](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/428f4a4c-b99b-43a7-860d-1fbcd38b19b9)

![employee data metrics](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/06a7c3a9-42b0-483e-9e32-c2d40e2d1151)

![memeber and notif data metrics](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/02e80dc5-d07a-4b82-9034-d76e376c1e27)

Rezultati za PresentationLayer

![presentation metrics](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/c490b000-2688-4502-b505-9bf547030be6)


</div>

### Indeks održavljivosti

### Ciklomatska složenost

### Dubina nasljeđivanja

### Povezanost klasa

### Broj linija izvornog koda i broj linija izvršnog koda

### Zaključak

<div align="center">

## F02, F06, F07



</div>

### Slike rezultata za funkcionalnosti

<div align="center">

</div>

### Indeks održavljivosti

### Ciklomatska složenost

### Dubina nasljeđivanja

### Povezanost klasa

### Broj linija izvornog koda i broj linija izvršnog koda

### Zaključak

<div align="center">

## F10, F11, F12

</div>

### Slike rezultata za funkcionalnosti

<div align="center">

</div>

### Indeks održavljivosti

### Ciklomatska složenost

### Dubina nasljeđivanja

### Povezanost klasa

### Broj linija izvornog koda i broj linija izvršnog koda

### Zaključak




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

</div>

### Zaključak

<div align="center">

## F02, F06, F07

</div>

### Slike rezultata za funkcionalnosti

<div align="center">

</div>

### Zaključak

<div align="center">

## F10, F11, F12

</div>

### Slike rezultata za funkcionalnosti

<div align="center">

</div>

### Zaključak