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

# F14 - Ime funkcionalnosti
### Iskustvo sa TDD/TED/kombinacijom pristupom
### Github Copilot
### ChatGPT/Drugi AI

# F15 - Ime funkcionalnosti
### Iskustvo sa TDD/TED/kombinacijom pristupom
### Github Copilot
### ChatGPT/Drugi AI

# F16 - Ime funkcionalnosti
### Iskustvo sa TDD/TED/kombinacijom pristupom
### Github Copilot
### ChatGPT/Drugi AI