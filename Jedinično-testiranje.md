Pošto se poslovna logika nalazi u _BusinessLogicLayer_, klase tog sloja su testirane jediničnim testovima, koristeći lažne repozitorije. Repozitoriji nisu testirani jer su samo poveznica s bazom podataka.

Prije pisanja samih testova, bilo je potrebno sljedeće:
- Koristeći _dependency injection_, napraviti da se servisnim klasama može proslijediti (lažan) repozitorij, kako bi se mogla testirati: pogledati #22
- Pošto se više ne koristi _using_ za repozitorije u servisnim klasama, potrebno je DbContext disposati iz sučelja, tako da se disposaju servisi te oni disposaju korištene repozitorije: pogledati #30

**Rezultat pokrivenosti _BusinessLogicLayer_ sloja:**
[![BusinessLogicLayer pokrivenost](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/9355ea033c1b64026a46c020310da02aa01fdecb/Documentation/BLLCoverage.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/9355ea033c1b64026a46c020310da02aa01fdecb/Documentation/BLLCoverage.png)

**Rezultati jediničnih testova su sljedeći:**

<div align="center">

## F01, F04 i F05

</div>

### Fine Code Coverage
![AdministratorService_CodeCoverage_David](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/af52e62c-f7ae-4e03-9b9d-f7be760f2a77)
![AdministratorService_BorrowService_EmployeeService_CodeCoverage_David](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/c2b3801b-dfda-42c0-8650-d337f559e7d6)
![LibraryService_MemberService_CodeCoverage_David](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/352e7f88-d57d-46bb-bde6-f9c07e5413ae)

### Test Explorer

![AdministratorService_unitTest_David](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/bffbff53-3a9c-43d8-8ac7-ffeed5425de7)

![BookService_unitTest_David](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/7682721b-a09b-438c-a1e6-6e6fd668ec3a)

![BorrowService_unitTest_David](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/e0dd74a5-3fa9-4c6c-adba-d10b38f8a48f)

![EmployeeService_unitTest_David](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/ed3d01b1-10bc-4d6c-b91e-e350d4549e8f)

![LibraryService_unitTest_David](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/d17d69c1-d5af-457a-9cc8-e64f482e0d9d)

![MemberService_unitTest_David](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/10579032-5146-4496-b172-cb0686beaa51)



<div align="center">

## F03, F08, F09

</div>

### Fine Code Coverage
[![Fine Code Coverage slika zaslona](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/CodeCoverageViktor.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/CodeCoverageViktor.png)
[![Fine Code Coverage slika zaslona](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/CodeCoverage1Viktor.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/CodeCoverage1Viktor.png)
[![Fine Code Coverage slika zaslona](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/CodeCoverag2Viktor.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/CodeCoverag2Viktor.png)

### Test Explorer

[![Test explorer slika zaslona](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/BookExplorer.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/BookExplorer.png)

[![Test explorer slika zaslona](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/AuthorExplorer.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/AuthorExplorer.png)

[![Test explorer slika zaslona](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/ArchiveExplorer.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/ArchiveExplorer.png)

[![Test explorer slika zaslona](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/GenreExplorer.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/GenreExplorer.png)

[![Test explorer slika zaslona](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/ReservationExplorer.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/f896328d5983aa3472d6cbb98a9e0c31d34c9c04/Documentation/ReservationExplorer.png)




<div align="center">

## F02, F06, F07

</div>

### Fine Code Coverage
![EmployeeService code coverage](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/ef8997d1-b6fa-4fb2-b5e4-afccf3e7b93a)

![MemberService code coverage](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/085a8d3e-6d15-4167-bddd-250eed1d059e)

![NotificationService code coverage](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/94416f48-eaf3-4da6-b9db-ad9f30cf8de9)

### Test Explorer

![employeeService test explorer 1](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/e3c3ae40-5049-4709-9339-7b84d402abbe)

![memberService test explorer 1](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/0180b271-af9c-4343-b815-bdabd4cc6cd9)


![memberService test explorer 2](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/6cd8fb59-5dd6-4958-ae1f-46a868f39338)

![memberService test explorer 3](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/7b5f5dfd-ca9d-41f8-a897-eac25faefbb5)

![notificationService test explorer](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/aa886a8d-ccf3-468d-8e8e-f9d15d64c8b4)

<div align="center">

## F10, F11, F12

</div>

### Fine Code Coverage Screenshot

[![FineCodeCoverage_Domagoj](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/58ce83851c83283353beafb0232c51dba321d6d7/Documentation/FineCodeCoverage_Domagoj.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/58ce83851c83283353beafb0232c51dba321d6d7/Documentation/FineCodeCoverage_Domagoj.png)

### Test Explorer Screenshot

[![TestExplorer_Domagoj](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/a9b8d868e413ab798a068ed6f7bf42bd589dc95d/Documentation/TestExplorer_Domagoj.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/a9b8d868e413ab798a068ed6f7bf42bd589dc95d/Documentation/TestExplorer_Domagoj.png)
