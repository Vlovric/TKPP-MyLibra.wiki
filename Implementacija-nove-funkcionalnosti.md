# F13 - Pretraživanje autora i žanra pri dodavanju nove knjige
### Iskustvo sa TED pristupom
Za implementiranje nove funkcionalnosti koristio sam TED tj. _code first_ pristup. S obzirom na vrstu funkcionalnosti i arhitekturu aplikacije ovaj pristup mi je više odgovarao nego TDD pristup. Prvo sam podesio sučelje kako bih mogao implementirati novu funkcionalnost. Zatim sam napravio metode u klasama repozitorija te u metodama servisa. Zatim sam kod napisao u user control-u. Nakon što je sav produkcijski kod bio gotov, napisao sam jedinične testove za nove metode. Nakon što sam validirao da testovi prolaze, napisao sam integracijske testove za novu funkcionalnost. Ovakav pristup mi je prirodniji jer je funkcionalnost koristila već postojeće klase te TDD pristup koji počinje od ničega mi nije imao smisla. Također, funkcionalnost je relativno jednostavna te nema složene programske logike pa bi TDD pristup bio nepotreban.

### Github Copilot
Copilot je odličan alat za sugeriranje implementacija i općenito koda jer ima kontekst datoteke na kojoj radimo i ostalih datoteka u našem projektu. Inline verzija Copilota je od velike pomoći prilikom generiranja nekih osnovnih ili učestalih programskih blokova, i odličan je u prepoznavanju uzoraka primjerice ako prije svakog jedničnog testa stavljam komentar imena i prezimena on to prepozna i sugerira svaki put. Primjer kada je Copilot dao odličnu implementaciju za WPF user control elemente:

[![Copilot dobra implementacija frontenda](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/d6c5ef4defa08b6ec4449e7c5d1cf5f42d4c646f/Documentation/CopilotVL%201.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/d6c5ef4defa08b6ec4449e7c5d1cf5f42d4c646f/Documentation/CopilotVL%201.png)

Nakon više sličnih integracijskih testova, predlaže i skoro gotove integracijske testove, no u ovom primjeru je pogriješio jer bi se sa danim argumentom funkciji koja se testira vratila sva tri žanra, a on je stavio da se očekuju samo dva:

[![Copilot dobra implementacija ali sa greškom](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/d6c5ef4defa08b6ec4449e7c5d1cf5f42d4c646f/Documentation/CopilotVL%202.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/d6c5ef4defa08b6ec4449e7c5d1cf5f42d4c646f/Documentation/CopilotVL%202.png)

Također, brzo "uči" uzorke u kodu jer mi je primjerice prvo predložio ovo rješenje za jedinični test:

[![Copilot krivo](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/d6c5ef4defa08b6ec4449e7c5d1cf5f42d4c646f/Documentation/CopilotVL%203.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/d6c5ef4defa08b6ec4449e7c5d1cf5f42d4c646f/Documentation/CopilotVL%203.png)

Ali nakon što sam ja maknuo `.AsQueryable()` jer se očekuje lista, u sljedećem sličnom jediničnom testu je dao ispravnu implementaciju:

[![Copilot naucio](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/d6c5ef4defa08b6ec4449e7c5d1cf5f42d4c646f/Documentation/CopilotVL%204.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/d6c5ef4defa08b6ec4449e7c5d1cf5f42d4c646f/Documentation/CopilotVL%204.png)

Najveća mana inline Copilota je što često daje naizgled točne implementacije, primjerice SQL upita gdje ne zna točno koji su stupci baze no pretpostavi što rezultira neispravnim SQL upitom. 
Copilot Chat je po meni bolja alternativa od ChatGPT-a za implementacije, no puno lošija za rješavanje problema. Iako mu je jako lagano dati kontekst, vrlo rijetko mi je riješio neki kompleksan problem, dok kada bih ChatGPT-u dao kontekst kroz više promptova, on bi bio bliže rješavanju problema.

### ChatGPT/Drugi AI
Koristio sam kombinaciju ChatGPT 3.5 i ChatGPT 4o modela. Moj zaključak nakon korištenja ChatGPT-a za ovu fazu projekta je da je odličan u pronalaženju kompleksnih grešaka ili barem generiranju dobrih koraka za dijagnostiku problema. Također je bolji od Copilot Chat-a u generiranju ideja, no problem je što mu je teško prenijeti sav potreban kontekst. Ovdje je primjer gdje mi je generirao ideju kako napraviti pretraživanje žanrova i autora kod korištenja ComboBox elementa:

[![ChatGPT ideja](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/65a56d6217799a66011426be87a76ad9def9bd45/Documentation/ChatVL%201.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/65a56d6217799a66011426be87a76ad9def9bd45/Documentation/ChatVL%201.png)

Također je dao implementaciju ideje na bazi koda User Control-a kojega sam mu dao, no implementacija je bila loša jer elementi nisu bili responzivni:

[![ChatGPT losa implementacija](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/65a56d6217799a66011426be87a76ad9def9bd45/Documentation/ChatVL%202.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/65a56d6217799a66011426be87a76ad9def9bd45/Documentation/ChatVL%202.png)

Također sam mu dao moj produkcijski kod i pitao ga može li se nekako refaktorirati, i iako sam dobio mogućnost refaktoriranja odlučio sam da je refaktoriranje nedovoljno čitljivo naspram koliko je korisno te nisam odlučio refaktorirati kod na način na koji je on to predložio:

[![Chat ideja refaktoriranje](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/65a56d6217799a66011426be87a76ad9def9bd45/Documentation/ChatVL%203.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/65a56d6217799a66011426be87a76ad9def9bd45/Documentation/ChatVL%203.png)

[![Chat implementacija refaktoriranje](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/65a56d6217799a66011426be87a76ad9def9bd45/Documentation/ChatVL%204.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/65a56d6217799a66011426be87a76ad9def9bd45/Documentation/ChatVL%204.png)

[![Chat implementacija refaktoriranje](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/65a56d6217799a66011426be87a76ad9def9bd45/Documentation/ChatVL%205.png)](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/blob/65a56d6217799a66011426be87a76ad9def9bd45/Documentation/ChatVL%205.png)

# F14 - Upozoravanje članova o isteku članstva


### Iskustvo s TDD/TED/kombinacijom pristupom

U procesu implementacije nove funkcionalnosti, koristila sam TDD pristup iakao smatram da ga nisam baš najbolje primijenila. Počela sam implementacijom jediničnog testa i produkcijskog koda koji će učiniti da test prođe ([56192680f68004dfa5023c883771910cdebadf25](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/commit/56192680f68004dfa5023c883771910cdebadf25)). 

Nastavila sam s nadogradnjom testne klase s početnom logikom za dohvaćanje nepostojećeg korisnika ([85477b0ed852447cb958d036880d0913fca0627c](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/commit/85477b0ed852447cb958d036880d0913fca0627c)) što je popratila minimalna logika da taj test prođe ([b283806a86db03dd0098e0fe8251033644b7b935](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/commit/b283806a86db03dd0098e0fe8251033644b7b935)). 

Usliejdili su testovi za provjeru ispisa broja dana do isteka članstva ([b8eaf0fa6b6c9beb239a1000816dd709eaf76f06](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/commit/b8eaf0fa6b6c9beb239a1000816dd709eaf76f06)) popratno s kodom koji je omogućio prolazak testa ([1f41dac528c6abe946754ad87fa17d40e0a81370](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/commit/1f41dac528c6abe946754ad87fa17d40e0a81370)). 

U procesu se mijenjao produkcijski kod kao i kod početnih testova. Nakon što su svi jedinični testovi prolazili, napravila sam poziv funkcije na sučelju i potrebnu logiku za otvaranje prozora upozorenja ([eb89622de3871d6a2346554198da3f8ad1ac115b](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/commit/eb89622de3871d6a2346554198da3f8ad1ac115b)). 

Poslije toga sam se pozabavila tek integracijskim testovima ([0796c6fcc1bbaaa59044a4552785df7ea472d729](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/commit/0796c6fcc1bbaaa59044a4552785df7ea472d729)) što sam možda trebala prije povezivanja sučelja, pa ovo možemo nazvati jednim miješanim tipom razvoja.


### Github Copilot

Osobno mi se jako svidjelo korištenje Github Copilota u svrhu razvijanja nove funkcionalnosti. Odličan je za automatsko generiranje koda radi korištenja konteksta iz ostalih naših datoteka. osobno mi je znao dati sugestije cijelih klasa za testove, radi prije implementiranih testova za ovu funkcionalnost. Primjer jedne dobre sugestije:

![primjena copilot sugestija](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/69bfef3b-f176-442c-aabf-29586bb0d5dd)

Bio je dobar učitelj i znala sam ga pitati da mi objasni neke metode koje sam davno napisala i zaboravila logiku:

![objašnjavanje koda](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/91f66588-13fa-476b-b371-322ba0d7bce5)

Puno mi je koristio u generiranju SQL naredbi za postavljanje objekata u bazu iako je imao dosta grešaka radi toga što ne zna kako baza izgleda. Ako sam mu ponudila kontekst baze, bez problema je generirao skripte.
Također, bio je velika pomoć u  ispravljanju grešaka u kodu. Često sam mu znala dati da ispravi sintaktičke greške jer nisam baš razumjela što kompajler želi reći i on mi je sugerirao dobre promjene. Isto tako, vješto je ispravljao logičke greške u kodu.

Primjer ispravljanja grešaka:

![copilot ispravljanje grešaka](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/9868ff84-d788-48bc-a322-236b47fec510)

Za kraj, zamolila sam ga da mi ispravi kod metode na temelju code reviewa:

![popravljanje reviewa](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/3aea71cf-bdda-401d-92bc-d4c2221b0f18)


### ChatGPT/Drugi AI

Od drugih AI alata koristila sam samo ChatGPT i to samo ako mi Copilot nije davao dobre ispravke grešaka. Nisam preferirala koristiti ga jer nije imao kontekst ostalih metoda koje su bile uključene u neku klasu. Trebalo mi je malo vremena i pisanja da mu objasnim što je krivo i da mu dam sav referentni kod.

![ispravljanje koda chat](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/710eadf8-0451-4db1-a4f4-f21af25eea5a)

![ispravljanje koda chat 2](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/73e1b672-f167-49f6-9783-67c9482a0282)

![ispravljanje koda chat 3](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497369/213cde77-edf6-4672-9572-cccc42c191d8)

# F15 - Ime funkcionalnosti
### Iskustvo sa TDD/TED/kombinacijom pristupom
### Github Copilot
### ChatGPT/Drugi AI

# F16 - LibrAI Chatbot
### Iskustvo sa TDD i kombinacijom pristupa

Koristio sam TDD za razvoj klase GPTService. Pristup, po meni, ima neke prednosti i nedostatke. Prednosti su što me od početka tjerao da razmišljam o arhitekturi i kodu te kako ću struktuirati rješenje, također sam imao osjećaj da stvari koje bih jako brzo napisao traju puno duže jer trebam prvo napisati razne testove za sve slučajeve.
Sljedeća slika prikazuje određene commitove za TDD (odozdo prema gore):
![TDD slika](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/a01f1a64-0565-4c37-9e1d-9d53d3cf4315)

Što se tiče TED, napisao sam i integracijska testiranja, no nisam mogao testirati puno, jer nisam koristio lažan API, nego pravi OpenAI API, a on uvijek šalje druge odgovore, pa nisam mogao uspoređivati konkretnu vraćenu vrijednost. Integracijska testiranja su mi dobro došla uz _debugger_ da ih pokrenem i provjeravam vrijednosti određenih varijabli nakon što API vrati odgovor, bez da sam morao raditi grafičko sučelje unaprijed.

### Github Copilot

Koristio sam ga, najviše kod izrade XAML i kod testova, a za konkretnu implementaciju i nisam toliko. Nekada zna pogoditi što želim napisati, ali nekada napiše nešto nasumično, što se ne može iskoristiti, ili nema smisla u vezi sa kontekstom projekta. Neki primjeri kako sam ga koristio:
![1 - Koristenje copilota za pisanje testa](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/9cb4203b-72cd-432d-b77a-40d5851e19c0)
![3 - Koristenje copilota za pitanje u vezi API kljuca](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/888ada2b-06a9-42ff-ac31-5a3d62b8fbac)

Kasnije nije fukcionirao u kodu i javljala mi se sljedeća greška:

![5 - Koristenje copilota za druga pitanja](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/8faf5646-d8c9-406c-b259-d2b2e77bfc0a)

### ChatGPT

Koristio sam ChatGPT i verzija 4o je jako pouzdana i daje dobre rezultate. Najviše sam ga koristio za refaktorizaciju:
![4 - Refaktorizacija putem ChatGPT](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/942f2bf0-7498-4d59-a6e8-4aa8d68bec73)

Također sam ga koristio za pitanja u vezi XAML, ili neka u vezi parsiranja dobivenog JSON stringa od API-ja.
Neke mane su što zna stati na pola koda:
![2 - ChatGPT zna ne dovrsiti kod nekad](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126497251/9f19a0be-5b2d-4654-b34e-8055feddbef9)

Još jedna mana je što GPT 4o ima određene tokene, tj. ne može ga se skroz koristiti, a stariji model, 3.5-turbo, nije baš najbolji.
