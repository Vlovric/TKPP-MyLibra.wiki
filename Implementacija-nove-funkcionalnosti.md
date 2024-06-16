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

# F15 - Prikaz Top 10 najčitanijih knjiga
### Iskustvo sa TED pristupom
Za implementiranje nove funkcionalnosti koristio sam pristup jer mi je bio više poznat te smatram da je bio više primjenjiv na ovu aplikaciju. Stvorio sam novi ViewModel u koji ću spremiti podatke koji će se prikazivati u DataGridu. Nakon toga sam napravio metodu u repository klasi koja će vraćati ime knjige, autora i broj posudbi te knjige iz knjižnice koja joj je proslijeđena. Metoda uzima samo 10 najposuđenijih knjiga i sprema ih silaznim redom (Od najposuđenije do najmanje posuđene). Nakon toga sam u service klasi pozvao tu metodu te dodao redni broj svakoj knjizi koja će služiti kao ,,Rank" knjige. Sve sam to prikazao u novom UserControl-u nazvanom UcTopBooks. Kada sam napisao sam kod, upalio sam aplikaciju kako se uvjerio da sve radi. S obzirom da se podaci isprva nisu prikazivali, napravio sam neke male promijene u kodu te je sada sve radilo. Onda sam prešao na pisanje Unit i Integracijskih testova koje sam napisao relativno brzo jer smo baš nedavno obradili taj dio projekta. TDD ovdje ne bih primjenio jer je funkcionalnost dosta mala te ni nema baš mnogo stvari za testiranje.

### Github Copilot i drugi AI alati
Nažalost, nemam mogućnost korištenja Copilota iz nekog nepoznatog razloga. Pokušavao sam ga osposobiti kroz više dana, međutim nikako mi nije davao pristup.
Stoga sam kroz cijeli proces implementacije koristio ChatGPT.
Prvo što sam pitao ChatGPT (Napominjem da imam pretplatu na gpt 4o) je da mi generira neke nove ideje za funkcionalnosti za našu aplikaciju. Potrebno je napomenuti da sam mu dao kontekst, napisao mu koje trenutne funkcionalnosti aplikacija ima i da ne tražimo nešto što bi se razvijalo kroz više tjedana. Nakon što sam mu to napisao, generirao mi je neke dosta komplicirane funkcionalnosti koje sigurno nitko od nas ne bi stigao implementirati. Chat je generirao po 10 funkcionalnosti, pa sam mu nekoliko puta morao napisati "Generiraj mi još"... "Generiraj mi još" itd. Nakon cca 30 funkcionalnosti, naišao sam na funkcionalnost "Top 10 najposuđenijih knjiga" koju sam odlučio implementirati jer je dosta korisna i stigao bih ju napraviti u vremenskom okviru koji smo zadali unutar tima. Nakon početnog setupa i stvaranja klasa, poslao sam mu sliku baze (ERA modela) te sam mu poslao ViewModel koji sam kreirao (Gdje postoje atributi ime knjige, autor, broj posudbi i ,,Rank" knjige) i pitao ga može li mi napisati funkciju za moju Repository klasu koja će vraćati potrebne podatke i stavljati ih u taj viewmodel. ChatGPT je više-manje generirao dobru metodu, međutim bile su potrebne male izmijene u imenima atributa i slično. Ovo bih shvatio kao uspješno generiranje metode jer iako su trebale neke izmijene u toj metodi, ChatGPT je puno pomogao jer mi je generirao kostur metode.
Poslije toga sam ga pitao da mi generira običan datagrid u xaml-u i naveo mu koje stupce želim te je to uspješno napravio, jedino što je stavio da su svi stupci iste širine pa sam to morao malo urediti.
Kada sam sam napisao kod u PresentationLayer-u, pronašao sam se u situaciji gdje mi se podaci nisu prikazivali u DataGridu. Nakon par minuta neuspješnog pokušaja pronalaženja buga, odlučio sam pitati ChatGPT koji mi je dao par prijedloga za debuganje kao što su da provjerim dohvaćaju li se podaci uspješno, jesam li dobro ,,Bindao" podatke i slično. Od svih predloženih metoda odabrao sam metodu da pokušam stvoriti testne podatke i staviti ih u ViewModel te da vidim hoće li se oni prikazati. Nakon što su se prikazali, shvatio sam da je problem bio u Data Bindingu, jer kada sam poslao Chatu da mi generira kod za formu sa DataGridom, on je stavio imena atributa koja je poslao u svojoj metodi za Repository, međutim ja sam ta imena bio promijenio. Kada sam sve popravio i kada je sve radilo, odlučio sam malo urediti DataGrid kako bi bio ljepši. Ovo sam radio isključivo pomoću Chata. Nakon što sam ga pitao da mi uredi DataGrid i opisao mu što želim, on je uspješno generirao kod te sam tako u nekoliko navrata provjeravao je li mi se dovoljno sviđa dizajn, i ako mi se ne sviđa dodavao sam mu neke zahtijeve kao što su npr. "Malo povećaj slova", "centriraj mi sav tekst" i slično. 

![1](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126573471/c31b0fc8-af00-42b4-bb21-e0f74bf61738)

![2](https://github.com/foivz/tkipp24-projects-dmatijani-vlovric-dhegedusi-mmarkovin/assets/126573471/4042fd54-130d-45e6-bfae-61ba826db5e7)

ChatGPT je ovdje bio jako uspješan te sam na kraju imao prelijep dizajn za ovu formu koji su i kolege pohvalili. Nakon svega toga, poslao sam Chatu klase koje imaju metode dodane za ovu funkcionalnost te ga pitao mogu li ih nekako refaktorirati. Dao mi je neke male prijedloge kao što su imena varijabli, brisanja nekih praznih redova i slično. Sve sam to primjenio te sam prešao na pisanje testova. ChatGPT mi nije mogao automatski izgenerirati testove, čak ni nakon što sam mu poslao metode koje sam koristio. Međutim, ono u čemu je poslužio je generiranje ideja što bih mogao testirati. S obzirom da je funkcionalnost dosta jednostavna napisao je samo jednu ideju, ali da sam imao neku složeniju funkcionalnost mislim da bi uspješno generirao više ideja.

Nažalost, pošto mi je istekla pretplata na ChatGPT, obrisali su mi se chatovi koji su bili dio pretplate te jedino što imam su slike kada sam dizajnirao DataGrid. 
Iako nisam mogao koristiti Copilot, smatram da je ChatGPT 4o bolji od Copilota u svakom smislu, međutim Copilot je lakši jer već ima sav kontekst koji mu je potreban, dok ChatGPT-u moramo sami pružiti kontekst te uploadati neke datoteke kako bi mogao dobro raditi.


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
