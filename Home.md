# 1. O projektu
Unutar aplikacije Event Buddy postoje dvije uloge: Admin i Moderator. Admin ima sve ovlasti i može dodavati i brisati korisnike, dodjeljivati i oduzimati uloge te upravljati svim dijelovima aplikacije. Moderator manipulira zahtjevima organizatora, sakriva neprimjerene objave i upozorava korisnike o neprimjerenom ponašanju, te dijeli upozorenja ovisno da li je organizator prekršio pravila. 

_Autor: Karlo Mikec_

# 2. Projektni tim

Ime i prezime | E-mail adresa (FOI) | JMBAG | Github korisničko ime | Zaduženja
------------  | ------------------- | ----- | --------------------- | ---------------------
Dominik Josipović | djosipovi21@foi.hr | 0016152387 | djosipovi21 | F02 - Pregledavanje događaja <br> F03 - Upravljanje događajem <br> F05 - Izmjena podataka događaja
Sebastijan Vinko | svinko21@foi.hr | 0016154724 | svinko21 | F04 - Nadziranje zajednice <br> F06 - Upravljanje korisnicima i zahtjevima <br> F07 - Generiranje izvještaja
Karlo Mikec | kmikec20@foi.hr | 0016151582 | kmikec20 | F01 - Upravljanje korisničkim računom  <br> F08 - Mogućnost izmjena tema aplikacije (tamna/svijetla) i jezika (hrvatski/engleski) <br> F09 - Upravljanje kategorijama 

_Autor: Sebastijan Vinko_

# 3. Plan projekta
## 3.1. Metodološki pristup
Za odabranu metodiku razvoja faznog pristupa u razvoju ove desktop aplikacije odabran je vodopadni model. U savladavanju projekta mora se napraviti cijela dokumentacija kako bi se moglo prijeći na implementaciju programskog rješenja te iz tog razloga najbolje je da se svaka faza odvija jedna za drugom u čemu će najkorisniji biti upravo vodopadni model u kojem će svaki član tima doprinijeti dijelu razvoja svake faze.

_Autor: Dominik Josipović_

## 3.2. Terminski plan projekta
Terminski plan projekta napravljen je u Github Projects na ovom repozitoriju. Istječak plana projekta:
![image](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/assets/126573734/cec38ea8-6879-45a2-9147-7b767e48fc0e)
_Autor: Dominik Josipović_

## 3.3. Zaduženja članova tima
Ime i prezime | E-mail adresa (FOI) | JMBAG | Github korisničko ime | Zaduženja
------------  | ------------------- | ----- | --------------------- | ---------------------
Dominik Josipović | djosipovi21@foi.hr | 0016152387 | djosipovi21 | F02 - Pregledavanje događaja <br> F03 - Upravljanje događajem <br> F05 - Izmjena podataka događaja
Sebastijan Vinko | svinko21@foi.hr | 0016154724 | svinko21 | F04 - Nadziranje zajednice <br> F06 - Upravljanje korisnicima i zahtjevima <br> F07 - Generiranje izvještaja
Karlo Mikec | kmikec20@foi.hr | 0016151582 | kmikec20 | F01 - Upravljanje korisničkim računom  <br> F08 - Mogućnost izmjena tema aplikacije (tamna/svijetla) i jezika (hrvatski/engleski) <br> F09 - Upravljanje kategorijama 

_Autor: [Svi članovi]_

## 3.4. Izračun troškova
Troškovi razvoja Event Buddy aplikacije obuhvaćaju nekoliko različitih kategorija razvoja:

1. Poslovna logika - Za provođenje analize poslovne logike predviđeno je ukupno 25 sati.
2. Dizajn softverske - Za planiranje i oblikovanje softverske arhitekture predviđeno je ukupno 30 sata.
3. Dizajn korisničkog sučelja .  Za izradu samog korisničkog sučelja i korisničkog iskustva predviđeno je 20 sati.
4. Implementacija programskog rješenja - Za implementaciju softverskog rješenja predviđeno je 200 sati.
5. Testiranje proizvoda -  Za testiranje gotovog proizvoda predviđeno je 15 sati. 

Ukupno vrijeme koje iziskuju spomenute faze razvoja predviđeno je na 290 sati, uz fiksnu cijenu satnice od 16€/h, cjelokupni trošak izrade aplikacije iznosi 4640€ bez uračunatog PDV-a.
Cijena s PDV-om iznosi 5800€.

_Autor: [Svi članovi]_

## 3.5. Ponuda naručitelju
Naručitelj Event Buddy softvera je tvrtka FiestaEvents koja je jedna od vodećih regionalnih tvrtki za oglašavanje informacija o “live entertainment” događanjima. 

Naručitelju je potrebna aplikacija putem koje na jednom mjestu može upravljat svim ulogama i na jednostavan i brz način omogućiti objavljivanje novih događaja i širenje informacija među korisnicima.
FiestaEvents posluje u više država Europe, te će joj ovaj softver znatno olakšati daljnje poslovanje.
Cijena edukacije korištenja softvera nije uračunata u cijenu.

Ponuda naručitelju: [Ponuda naručitelju PDF](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/e6f357cc0e60fcdc3ddcb52f71593d445e1cf42f/Documentation/ponuda_narucitelju.pdf)

_Autor: [Karlo Mikec]_

# 4. Izvješća o provedbi
# 5. Speficikacija korisničkih/softverskih zahtjeva
![Struktura](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/eventbuddy%20skice/eventbuddy_arch.png)

_Autor: Dominik Josipović_

## 5.1 Uvod
### 5.1.1 Svrha
Ovaj dokument sadrži  potpunu specifikaciju zahtjeva Event Buddy aplikacije. Dokument je prvenstveno namijenjen korisnicima aplikacije, prvenstveno korisnicima koji će obnašati ulogu administratora i moderatora, dok uvelike je i glavna okosnica programerima i arhitektima softvera koji prema svim kreiranim zahtjevima moraju osmisliti kako uspješno implementirati ovaj softver. Testerima će biti od velike pomoći kod testiranja softvera, da li ispunjava sve korisničke zahtjeve i da li postoje značajna odstupanja od propisanih normi.

_Autor: [Karlo Mikec]_

### 5.1.2 Opseg
Mobilna aplikacija Event Buddy dostupna je široj publici i omogućuje oglašavanje i kreiranje događaja od strane organizatora. Ovdje organizatori su otvorene ruke i mogu kreirati događaje kako god oni to požele. Kako bi se smanjio rizik od neprimjerenih objava, širenja govora mržnje i sličnih neetičkih radnji, pojavila se potreba za softverom 
gdje će se moći pratiti tko je što objavio, te kakav sadržaj je objavio.

Ideja rješenja ovog problema nastala je uvođenjem dvije uloge: Admin i Moderator. Oni će imati uvid u cjelokupan popis korisnika aplikacije, prema kreiranom zahtjevu moći će dodjeljivati / oduzimati uloge korisnicima. Prije nego određeni događaj bude kreiran i javno objavljen, Moderator će ga moći pregledati, provjeriti jesu li sve informacije valjanje i odobriti zahtjev za kreiranjem događaja. Uz sve navedeno Admin ima ovlasti trajnog brisanja događaja i uklanjanja korisnika iz aplikacije, ako dođe do potrebe za time. Na ovaj način nastoji se povećati kvaliteta sadržaja koji se kreira i objavljuje u aplikaciji.

_Autor: [Karlo Mikec]_

## 5.2 Općeniti opis
### 5.2.1 Perspektiva proizvoda
Event Buddy je programsko rješenje koje dolazi u obliku mobilne i desktop aplikacije. Mobilna aplikacija obrađena je u sklopu kolegija Razvoj aplikacija za mobilne i pametne uređaje, dok se ova dokumentacija fokusira na razvoju desktop aplikacije. Sustav koristi jednu zajedničku bazu podataka s kojom komuniciraju mobilna i desktop aplikacija. Softversko rješenje omogućuje svim korisnicima da pregledavaju objave. Moderator ima nešto veće ovlasti i njegova uloga je da pregleda objavu, može ju izmijeniti i učiniti nedostupnom za korisnike ukoliko objava krši neko od pravila. Admin ima apsolutne ovlasti, vidi popis svih korisnika aplikacije, može brisati i mijenajti objave te može uklanjati korisnike iz aplikacije.
Dodatna hardverska oprema nije predviđena za korištenje ovog softverskog rješenja. 

_Autor: [Karlo Mikec]_

### 5.2.2 Funkcije proizvoda
Programsko rješenje EventBuddy imati će sljedeće funkcije:
 - Pregledavanje događaja _(Autor: Dominik Josipović)_
 - Izbacivanje sudionika s događaja te obustavljanje događaja _(Autor: Dominik Josipović)_
 - Izmjena podataka događaja _(Autor: Dominik Josipović)_
### 5.2.3 Karakteristike korisnika
U ovom programskom rješenju postoje dvije vrste korisnika: Administrator i moderator. Administrator ima ovlasti za dodjelu i promjenu uloga drugim korisnicima. Također, može brisati objave koje smatra neprikladnima, neovisno o tome tko ih je objavio. Ako je potrebno može ukloniti korisnike iz sustava.
Moderator ima pristup pregledu svih objava u sustavu. To uključuje praćenje svih novih objava i pregledavanje postojećih. Moderator može uređivati objave, što uključuje dodavanje informacija, ispravak grešaka ili brisanje neprimjerenih informacija. Ako moderator primijeti da je neka informacija neprikladna, može ju sakriti kako bi ju učinio nedostupnom drugim korisnicima. Obje uloge mogu pregledavati listu korisnika kako bi pratili aktivnosti u zajednici.

_Autor: [Karlo Mikec]_

### 5.2.4 Ograničenja
Kako bi se ova aplikacija mogla koristiti potrebno je računalo s Windows operacijskim sustavom. Hardverske specifikacije današnjih računala sasvim su dovoljne za izvedbu Event Buddy aplikacije te nisu potrebne dodatne hardverske modifikacije računala. Važno je skrenuti pažnju na GDPR, jer aplikacija prikuplja i obrađuje podatke korisnika, stoga treba poštivati GDPR odredbu o zaštiti privatnosti i sigurnosti podataka. Nije potrebno uvoditi dodatna ograničenja za rad s aplikacijom.

_Autor: [Karlo Mikec]_

### 5.2.5 Pretpostavke i ovisnosti
**Hoće li se programsko rješenje nadograđivati ovisno o budućim zahtjevima korisnika?**

_Programsko rješenje izrađeno je prema zahtjevima u sklopu zadaće kolegija Razvoj programskih proizvoda Fakulteta organizacije i Informatike te nije planirano nadograđivati ovo programsko rješenje u budućnosti._

**Hoće li programsko rješenje biti otvoreno za promjene ili izmjene?**

_Programsko rješenje napravljeno je principima OOP te na višeslojnoj arhitekturi koja je otvorena za promjene._

**Hoće li programsko rješenje raditi ako se promijeni baza podataka sustava?**

_Ukoliko baza podataka bude istog modela kao i sadašnja, programsko rješenje će funkcionirati, no ukoliko se dizajn nove baze razlikuje od sadašnjeg, programsko rješenje neće moći ispravno raditi._

**Hoće li se programsko rješenje prilagođavati najnovijim verzijama softverskog alata?**

_Programsko rješenje izrađeno je krajem 2023. godine u sklopu zadaće na kolegiju i nije planirano da će programsko rješenje najnovije verzije softverskog alata u kojem je napravljeno._

**Hoće li programsko rješenje pratiti nove standarde i tehnološke inovacije?**

_Nije planirano da programsko rješenje prati najnovije tehnološke standarde i inovacije._

**Hoće li programsko rješenje imati sigurnosne zakrpe u ranjivosti podataka ukoliko se pojave?**

_Ukoliko se naknadno pojave ranjivosti podataka sustava nije planirano raditi sigurnosne zakrpe u budućnosti._

**Hoće li programsko rješenje pratiti zakonske promjene u zaštiti podataka?**

_Nije planirano da programsko rješenje prati zakonske promjene koje su u domenu zaštite podataka._

_Autor: Dominik Josipović_
### 5.2.6 Ostalo
## 5.3 Funkcionalni zahtjevi

Identifikator|F1
:--------    |:--------
**Zahtjev** | Upravljanje korisničkim računom
**Obrazloženje** | Kako bi mogao pristupiti aplikaciji korisnik se mora prvo logirati na način da unese korisničko ime lozinku. Ako su podaci za prijavu točni, korisniku se prikazuje početni zaslon. Na početnom zaslonu nalazi se gumb profil na koji kad se pritisne vodi nas na novi zaslon gdje prijavljeni korisnik vidi svoje podatke i može ih promijeniti. Korisniku je omogućeno da promijeni svoju lozinku i da obriše svoj korisnički račun, nakon čega se brišu svi njegovi podaci i nema više pristup funkcionalnostima aplikacije.
**Način provjere** | Kod prijave u aplikaciju korisnik unosi svoje korisničko ime i lozinku, ako su uneseni podaci ispravni korisniku se prikazuje početni zaslon, u protivnom korisnik ne može pristupiti aplikaciji. U dijelu Profil, korisnik može promijeniti svoju staru lozinu. Promjena se vrši na način da se upiše stara lozinka, te da se upiše nova lozinka i zatim se još jednom upiše nova lozinka. Pritiskom na gumb Spremi, spremaju se novi podaci o korisniku. Korisnik također može izbrisati svoj račun pritiskom na gumb obriši račun nakon čega se brišu svi podaci o korisniku i korisnika se preusmjerava na zaslon za prijavu u aplikaciju.
**Prioritet [1-5]** | 2
**Izvor** | Članovi tima

_Autor: Karlo Mikec_

Identifikator|F02
:--------    |:--------
**Zahtjev** | Pregledavanje događaja
**Obrazloženje** | Sve događaje koji su u bazi podataka korisnik će moći pregledavati. Kako bi se olakšalo pregledavanje događaja, korisniku će biti omogućeno pretraživanje događaja prema nazivu što će biti omogućeno na način da korisnik može unijeti naziv događaja u tekstualno polje nakon čega mora pritisnuti gumb "Pretraži" prilikom čega će mu biti prikazani samo oni događaji koji u svojem nazivu sadrže unos koji je korisnik napravio. Događaji će moći biti i filtrirani prema datumu odvijanja, vremenu početka te mjestu odvijanja. Prilikom odabira datuma i vremena odvijanja korisnik će imati ponuđeni odabir na koji može kliknuti prilikom čega će mu se prikazati odabir datuma i vremena koji zatim unosi ili odabire preko grafičkog sučelja. Za filtriranje događaja prema mjestu odvijanja korisnik ima polje gdje će moći odabrati mjesto iz padajućeg izbornika u kojem će se nalaziti samo ona mjesta za koja postoje neki događaji te će se odabirom nekog od izbora prikazati korisniku samo oni događaji koji za mjesto odvijanja imaju odabrano mjesto.
**Način provjere** | Korisnik se prijavljuje u sustav i vidi popis svih događaja u sustavu kao i opcije za filtriranje i pretraživanje. Unosom teksta za pretražiti i klikom na gumb "Pretraži" pokazuju mu se samo oni događaji koji sadrže tekst u svojem nazivu. Odabirom datuma i vremena početka pokazuju se događaji koji datum i vrijeme početka imaju nakon odabranog unosa. Odabirom mjesta održavanja prikazuju se događaji koji imaju mjesto održavanja ono koje je odabrano od strane korisnika.
**Prioritet [1-5]** | 5
**Izvor** | Članovi tima

_Autor: Dominik Josipović_

Identifikator|F03
:--------    |:--------
**Zahtjev** | Upravljanje događajem
**Obrazloženje** | Prilikom pregledavanja događaja korisnik može odabrati željeni događaj na način da klikne na njega u listi događaja. U opcijama koje će korisniku biti vidljive na ekranu u obliku gumba moći će imati opciju "Sudionici" gdje će mu se prikazati lista sudionika događaja (onih korisnika koji su se pretplatili na odabrani događaj) u novom prozoru. Sudionici događaja biti će, kao i događaji, prikazani u obliku liste za koju će također biti ponuđene opcije u obliku gumba. Prilikom pregledavanja sudionika, korisnik može odabrati sudionika na način da klikne na željenog sudionika te će moći izvršavati radnje koje su mu ponuđene. Korisnik može sudionika izbaciti iz događaja na način da odabere željenog sudionika s liste i klikne na gumb "Izbaci". Sudionicima će se također moći zabraniti pristup događaju na način da će korisnik pritisnuti gumb "Zabrani pristup" prilikom čega se taj sudionik više neće moći pretplatiti na taj događaj ako će kasnije htjeti. Korisnik će također moći obustaviti odabran događaj odabirom opcije "Obustavi" ukoliko vidi da se događaj iz nekog razloga neće moći održati, ova opcija se nalazi među opcijama gdje se nalazi opcija "Sudionici".
**Način provjere** | Korisnik pregledava događaje u sustavu i odabire željeni događaj. Korisnik odabire opciju "Sudionici" gdje mu se otvara prikaz sudionika na odabranom događaju. Korisnik odabire željenog sudionika događaja i odabire opciju "Izbaci" ili "Zabrani pristup". Na prikazanoj listi korisnika izbačeni sudionik se ne nalazi u prikazu. Korisnik pregledava događaje i nad odabranim događajem izvršava opciju "Obustavi". Događaj u prikazu ima status "Obustavljen"
**Prioritet [1-5]** | 3
**Izvor** | Članovi tima

_Autor: Dominik Josipović_

Identifikator|F04
:--------    |:--------
**Zahtjev** | Nadziranje zajednice
**Obrazloženje** | Prilikom pregledavanja detalja događaja specifičnog događaja odabranog iz liste događaja, ako korisnik utvrdi da je gledani događaj neprikladan ili ako krši pravila zajednice. Korisnik može odabrati opciju "Sakrij događaj" što otvara dialog gdje se pojavljuju gumbi "Sakrij događaj sa slanjem upozorenja", "Makni ulogu organizatora" te "Odustani od sakrivanja". Odabirom "Sakrij događaj sa slanjem upozorenja" korisnik sakriva događaj od korisnika mobilne aplikacije (običnog korisnika te organizatora). Kod sakrivanja događaja korisnik izdaje upozorenje organizatoru. Kod prvog upozorenja organizator dobiva poruku o kršenju pravila, a kod drugog upozorenja organizatoru će se oduzeti uloga organizatora. Ukoliko se utvrdi da organizator ne zaslužuje svoju ulogu ili ako je prekršaj bio na većoj razini korisnik ima pravo odmah mu oduzeti ulogu organizatora pritiskom na gumb "Makni ulogu organizatora" što također sakriva sve događaje organizatora od korisnika mobilne aplikacije. 
**Način provjere** | Korisnik pregledava događaje odabire željenog te odabire gumb "Sakrij događaj" koji otvara dialog sa 3 gumba. Pritiskom na gumb "Sakrij događaj sa slanjem upozorenja" događaj se sakriva od korisnika aplikacije i organizator dobiva poruku upozorenja. Korisnik zatim pregledava drugi događaj od prijašnjeg organizatora i odabire opciju "Sakrij događaj" i opet odabire gumb "Sakrij događaj sa slanjem upozorenja" koji sakriva događaj i šalje posljednje upozorenje administratoru te mu se makiva uloga organizatora. Korisnik zatim odabire događaj koji nije od prijašnjeg organizatora i odabire gumb "Sakrij događaj", ali sada će odabrati gumb "Makni ulogu organizatora" koji će sakriti sve događaje odabranog organizatora i maknuti mu ulogu. Korisnik zatim odabire događaj i odabire opciju "Sakrij događaj" gdje odabire gumb "Odustani od sakrivanja" gdje se makiva dialog.
**Prioritet [1-5]** | 3
**Izvor** | Članovi tima

_Autor: Sebastijan Vinko_

Identifikator|F05
:--------    |:--------
**Zahtjev** | Izmjena podataka događaja
**Obrazloženje** | Administrator prilikom pregledavanja događaja može izmijeniti podatke o bilo kojem događaju u sustavu. U prikazanim događajima administrator odabire opciju "Izmjeni podatke" nad odabranim događajem. Odabire događaj tako da klikne na događaj nad kojim želi napraviti izmjene. Odabirom opcije "Izmjeni podatke" otvara mu se novi prozor u kojem vidi podatke o događaju - naziv, opis, mjesto, datum i vrijeme održavanja te kategoriju događaja. Navedene podatke administrator može promijeniti na način da naziv, opis i mjesto upisuje u tekstualnom obliku, a datum i vrijeme odabire preko grafičkog sučelja ili ručno upisuje u polje predviđeno za tu namjenu. Po završetku izmjene podataka o događaju administrator sprema promjene klikom na gumb "Spremi" prilikom čega se ažuriraju podaci događaja ili odustaje od promjena klikom na gumb "Odustani" pri čemu se izmijenjeni podaci ne spremaju. Administrator kao najviša razina razina u hijerarhiji korisnika ima mogućnost brisanja događaja iz sustava na način da se događaj obriše iz baze podataka. Prilikom pregledavanja događaja administrator ima opciju "Obriši događaj". Opcija "Obriši događaj" nalazi se uz opcije gdje se smjestila opcija "Izmjeni podatke" te odabirom opcije za brisanje briše kompletan događaj iz sustava.
**Način provjere** | Administrator pregledava događaje u sustavu i odabire željeni događaj na kojem želi promijeniti podatke. Odabirom opcije "Izmjeni podatke" otvara mu se novi prozor u kojem vidi podatke o odabranom događaju koje može mijenjati. Dovršetkom izmjene podataka ako želi spremiti promjene odabire opciju "Spremi" te u listi događaja vidi događaj i podatke koje su izmijenjeni. Ako administrator ne želi pohraniti promjene, odabire opciju "Odustani" koja zatvara prozor izmjena podataka te događaj ostaje nepromijenjen. Odabirom opcije "Obriši događaj" administrator briše trenutno odabrani događaj nakon čega više nije vidljiv u sustavu.
**Prioritet [1-5]** | 4
**Izvor** | Članovi tima

_Autor: Dominik Josipović_

Identifikator|F06
:--------    |:--------
**Zahtjev** | Upravljanje korisnicima i zahtjevima
**Obrazloženje** | Administrator može pregledavati sve korisnike mobilne aplikacije i desktop aplikacije koji su u bazi podataka. Korisnici su prikazani administratoru kao lista odabirom jednog korisnika iz liste administrator može dodjeljivati/oduzimati uloge (organizatora i moderatora) odabranog korisnika. Također kod liste korisnika nalazi se i lista zahtjeva poslanih od običnih korisnika da postanu organizatori. Administrator može odabrati zahtjev te ga odobriti ili odbiti. Moderator također vidi listu korisnika i korisnikove zahtjeve i može manipulirati sa njima jedino što ne može je dodijeliti/oduzeti ulogu moderatora. Također korisnik može u isto vrijeme biti i moderator i organizator.
**Način provjere** | Administrator se prijavljuje u sustav i odlazi do prikaza liste korisnika gdje odabire jednog korisnika iz elementa DataGridViewa te odabire opciju "Uredi korisnika" gdje se prikazuje forma sa svim podacima korisnika na kojim se nalaze opcije "Makni ulogu moderatora"/"Dodijeli ulogu moderatora" ili "Makni ulogu organizatora"/"Dodijeli ulogu organizatora" ovisno o statusu korisnikove uloge. Kod odabira opcije "Dodijeli ulogu moderatora" korisnik postaje moderator i omogućena mu je prijava u sustav. Kod odabira opcije "Makni ulogu moderatora" korisnik prestaje biti moderator te mu je onemogućena prijava u sustav. Kod odabira opcije "Dodijeli ulogu organizatora" korisnik postaje organizator i na mobilnoj aplikaciji sada ima opciju dodavanja događaja, a kod opcije "Makni ulogu organizatora" korisnik prestaje biti organizator te su svi njegovi događaji sakriveni. Administrator pregledava listu zahtjeva za organizatore od strane korisnika te odabire jedan zahtjev kojeg može odobriti pritiskom na gumb "Odobri" ili odbiti pritiskom na gumb "Odbij". Prilikom odobravanja korisniku se automatski doda uloga organizatora. Kod moderatora je sve isto jedino što se ne smije pojaviti opcija "Makni ulogu moderatora"/"Dodijeli ulogu moderatora".
**Prioritet [1-5]** | 2
**Izvor** | Članovi tima

_Autor: Sebastijan Vinko_

Identifikator|F07
:--------    |:--------
**Zahtjev** | Generiranje izvještaja	
**Obrazloženje** | Korisnik prilikom pregledavanja različitih lista podataka kao što su liste korisnika, moderatora, organizatora, zahtjeva, svih događaja, filtriranih događaja, korisnika na događaju te lista događaja od odabranog organizatora može odabrati opciju "Spremi kao PDF". Odabirom opcije "Spremi kao PDF" trenutna lista sa njezinim podacima se sprema u formatu PDF-a. 
**Način provjere** | Korisnik odlazi na listu željenih podataka i odabire opciju "Spremi kao PDF". Zatim se prikazuje dialog sa 2 gumba "Spremi" i "Odustani". Pritiskom na gumb "Spremi" podaci se spreme i pojave na računalu u PDF formatu kojeg korisnik može otvoriti. Pritiskom na gumb "Odustani" zatvara se dialog i ne spremaju se podaci.
**Prioritet [1-5]** | 1
**Izvor** | Članovi tima

_Autor: Sebastijan Vinko_

Identifikator|F8
:--------    |:--------
**Zahtjev** | Mogućnost izmjena tema aplikacije (tamna/svjetla) i jezika (hrvatski/engleski)
**Obrazloženje** | Korisniku je omogućen izbor između tamne i svijetle teme što pruža dodatnu personalizaciju sučelja. Tamna tema često smanjuje odbljesak i naprezanje očiju, posebno u uvjetima slabog osvjetljenja. S druge strane, svjetla tema može biti prikladna u dobro osvijetljenim okruženjima. Važno je osigurati da odabrana tema bude estetski ugodna i funkcionalna, čime se poboljšava ukupno korisničko iskustvo. Mogućnost promjene jezika unutar aplikacije pridonosi pristupačnosti za korisnike koji govore različite jezike. Poboljšava korisničko iskustvo te može privući širu međunarodnu populaciju.
**Način provjere** | Unutar dijela Profil nalazi se padajući izbornik s popisom jezika gdje korisnik može odabrati koji jezik mu odgovara. Kad odabere jezik dijelovi aplikacije prevedu se na označeni jezik. Također na istom zaslonu nalaze se gumbovi Dark i Light. Kad se pritisne gumb Dark cijela aplikacija promijeni se u tamniji način, kad se pritisne Light aplikacija se promijeni u svijetli način prikaza.
**Prioritet [1-5]** | 3
**Izvor** | Članovi tima

_Autor: Karlo Mikec_

Identifikator|F9
:--------    |:--------
**Zahtjev** | Upravljanje kategorijama
**Obrazloženje** | Organizatori imaju ovlasti za dodavanje novih kategorija događaja u sustav. Proces dodavanja uključuje unos naziva i opisa nove kategorije. Administratori primaju obavijesti o novim zahtjevima za dodavanje kategorija. Mogu pregledati detalje o novoj kategoriji, te na temelju toga odlučuju hoće li odobriti ili odbiti zahtjev za novom kategorijom. Ako je zahtjev odobren, nova kategorija dodaje se u popis postojećih kategorija događaja. Ako je zahtjev odbijen, organizator će dobiti obavijest o odbijanju s pojašnjenjem. Čak i nakon što je zahtjev odobren, administrator ima mogućnost urediti naziv ili opis kategorije ako smatra da je potrebno.
**Način provjere** | Pritiskom na gumb Kategorije otvara se zaslon gdje su prikazane sve kreirane kategorije. Pritiskom na bilo koju od njih administrator ima mogućnost uređivanja te obavijesti. Na zaslonu gdje su prikazane sve postojeće kategorije nalazi se gumb Zahtjevi, na koji kad se pritisne otvara nam se zaslon sa zahtjevima za novim kategorijama koje je potrebno prihvatiti od strane administratora. Također moguće je detaljno pregledati zahtjev i urediti ga ako je potrebno.
**Prioritet [1-5]** | 3
**Izvor** | Članovi tima

_Autor: Karlo Mikec_

## 5.4 Nefunkcionalni zahtjevi
### 5.4.1 Izgled softvera
 - NF01 - Sustav će interakciju s korisnikom provoditi preko grafičkog sučelja (Metrika: pokretanje i korištenje aplikacije)
 - NF02 - Sustav će pratiti formalan stil grafičkog sučelja. (Metrika: analiza grafičkog sučelja aplikacije)
 - NF03 - Sustav će ponuditi mehanizme koji će smanjiti mogućnost grešaka prilikom odabira (Metrika: korištenje padajućih izbornika)

_Autor: Dominik Josipović_
### 5.4.2 Upotrebljivost softvera
Funkcionalnost F08 predstavlja ključnu značajku programa Event Buddy koja omogućuje podršku za dva jezika, "Hrvatski" i "Engleski", čime se proširuje dostupnost aplikacije na različite korisničke skupine. Višejezičnost pojačava pristupačnost i korisničko iskustvo, omogućavajući korisnicima da biraju jezik koji im najbolje odgovara.

Osim toga, ova funkcionalnost također omogućuje promjenu teme sučelja između "Svijetle" i "Tamne" opcije. Ova prilagodljivost izgleda pridonosi udobnosti korisnika, posebno s obzirom na smanjenje naprezanja očiju. Korisnici mogu odabrati temu prema vlastitim preferencijama ili uvjetima okoline u kojima koriste aplikaciju.

_Autor: Sebastijan Vinko_

## 5.5 Skice zaslona

### 5.5.1 Prijava

![Skica](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/eventbuddy%20skice/Login.png)

_Autor: Karlo Mikec_

### 5.5.2 Dodatni dijalozi

![Skica](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/eventbuddy%20skice/dodatni_dijalozi.png)

_Autor: Sebastijan Vinko_

### 5.5.3 Uređivanje korisnika od strane admina

![Skica](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/eventbuddy%20skice/edit_korisnik_admin.png)


_Autor: Sebastijan Vinko_

### 5.5.4 Uređivanje korisnika od strane moderatora

![Skica](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/eventbuddy%20skice/edit_korisnik_moderator.png)

_Autor: Sebastijan Vinko_

### 5.5.5 Izmjena događaja

![Skica](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/eventbuddy%20skice/izmjena_dogadaj.png)

_Autor: Dominik Josipović_

### 5.5.6 Prikaz korisnika i zahtjeva za organizatore

![Skica](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/eventbuddy%20skice/korisnici_zahtjevi_org.png)

_Autor: Sebastijan Vinko_

### 5.5.7 Početna administrator

![Skica](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/eventbuddy%20skice/pocetna_admin.png)

_Autor: Dominik Josipović_

### 5.5.8 Početna moderator

![Skica](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/eventbuddy%20skice/pocetna_moderator.png)

_Autor: Dominik Josipović_

### 5.5.9 Profil

![Skica](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/eventbuddy%20skice/profil.png)

_Autor: Karlo Mikec_

### 5.5.10 Sudionici događaja

![Skica](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/eventbuddy%20skice/sudionici_dogadaj.png)

_Autor: Dominik Josipović_

### 5.5.11 Prikaz kategorija

![Skica](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/eventbuddy%20skice/prikaz_kategorije.png)

_Autor: Karlo Mikec_

### 5.5.12 Zahtjevi za nove kategorije

![Skica](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/eventbuddy%20skice/zahtjevi_kategorije.png)

_Autor: Karlo Mikec_

# 6. Dizajn softverskog sustava
![Dijagram slučaja korištenja](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Sebastijan%20Vinko%20-%20dijagrami/Dijagram%20slučaja%20korištenja.png)

_Autor: Sebastijan Vinko_
![Dijagram klasa](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Sebastijan%20Vinko%20-%20dijagrami/Dijagram%20klasa.png)

_Autor: Sebastijan Vinko_

![Era model](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/eventbuddy%20skice/ERA%20model.jpg)

_Autor: Dominik Josipović_

## 6.1 Funckionalnost 01 - Upravljanje korisničkim računom

### 6.1.1 Dijagram slučaja korištenja
![FO1 - diagram slučaja korištenja](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/0b0506e6e5ecaf4ba54b2e0508cc303824f5d5f1/Documentation/Karlo%20Mikec%20-%20dijagrami/Use%20Case/F01%20I%20F08%20UseCase.drawio.png)

_Autor: Karlo Mikec_
### 6.1.2 Dijagram aktivnosti
![FO1 - diagram aktivnosti](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/0b0506e6e5ecaf4ba54b2e0508cc303824f5d5f1/Documentation/Karlo%20Mikec%20-%20dijagrami/Dijagram%20aktivnosti/F01%20-%20dijagram%20aktivnosti.png)

_Autor: Karlo Mikec_

### 6.1.3 Dijagram klasa
![FO1 - diagram klasa](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/98099204797b7e50874e6fe638453fd0c209be85/Documentation/Karlo%20Mikec%20-%20dijagrami/Dijagram%20klasa/F01%20-%20Upravljanje%20korisni%C4%8Dkim%20ra%C4%8Dunom.jpg)

_Author: Karlo Mikec_

### 6.1.4 ERA model
![FO1 - ERA model](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/0b0506e6e5ecaf4ba54b2e0508cc303824f5d5f1/Documentation/Karlo%20Mikec%20-%20dijagrami/Era%20model/FO1%20i%20F08%20ERA.png)

_Author: Karlo Mikec_

## 6.2 Funckionalnost 02 - Pregledavanje događaja

### 6.2.1 Dijagram slučaja korištenja Pregledavanje događaja
![F02 - dijagram slučaja korištenja](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Dominik%20Josipovic%20-%20dijagrami/F02/F02_use_case.drawio.png)

_Autor: Dominik Josipović_
### 6.2.2 Dijagram aktivnosti Pregledavanje događaja
![F02 - dijagram aktivnosti](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Dominik%20Josipovic%20-%20dijagrami/F02/Dijagram_aktivnosti.jpg)

_Autor: Dominik Josipović_
### 6.2.3 Dijagram klasa Pregledavanje događaja
![F02 - dijagram klasa](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Dominik%20Josipovic%20-%20dijagrami/F02/Dijagram_klasa.jpg)

_Autor: Dominik Josipović_
### 6.2.4 Era model
![F02 - era model](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Dominik%20Josipovic%20-%20dijagrami/F02/ERA.jpg)

_Autor: Dominik Josipović_

## 6.3 Funckionalnost 03 - Upravljanje događajem

### 6.3.1 Dijagram slučaja korištenja Upravljanje događajem
![F03 - dijagram slučaja korištenja](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Dominik%20Josipovic%20-%20dijagrami/F03/F03_use_case.drawio.png)

_Autor: Dominik Josipović_
### 6.3.2 Dijagram slijeda Upravljanje događajem
![F03 - dijagram aktivnosti](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Dominik%20Josipovic%20-%20dijagrami/F03/Dijagram_slijeda.jpg)

_Autor: Dominik Josipović_
### 6.3.3 Dijagram klasa Upravljanje događajem
![F03 - dijagram klasa](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Dominik%20Josipovic%20-%20dijagrami/F03/Dijagram_klasa.jpg)

_Autor: Dominik Josipović_
### 6.3.4 Era model
![F02 - era model](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Dominik%20Josipovic%20-%20dijagrami/F03/ERA.jpg)

_Autor: Dominik Josipović_

## 6.4 Funckionalnost 04 - Nadziranje zajednice

### 6.4.1 Dijagram slučaja korištenja
![F04 - dijagram slučaja korištenja](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Sebastijan%20Vinko%20-%20dijagrami/F04/F04%20-%20usecase%20dijagram.png)

_Autor: Sebastijan Vinko_
### 6.4.2 Dijagram aktivnosti
![F04 - dijagram aktivnosti](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Sebastijan%20Vinko%20-%20dijagrami/F04/F04%20-%20dijagram%20aktivnosti.png)

_Autor: Sebastijan Vinko_
### 6.4.3 Dijagram klasa
![F04 - dijagram klasa](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Sebastijan%20Vinko%20-%20dijagrami/F04/FO4%20-%20dijagram%20klasa.png)

_Autor: Sebastijan Vinko_
### 6.4.4 Era model
![F04 - dijagram klasa](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Sebastijan%20Vinko%20-%20dijagrami/F04/F04-%20era%20model.png)

_Autor: Sebastijan Vinko_

## 6.5 Funckionalnost 05 - Izmjena podataka događaja

### 6.5.1 Dijagram slučaja korištenja Izmjena podataka događaja
![F02 - dijagram slučaja korištenja](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Dominik%20Josipovic%20-%20dijagrami/F05/F05_use_case.drawio.png)

_Autor: Dominik Josipović_
### 6.5.2 Dijagram aktivnosti Izmjena podataka događaja
![F02 - dijagram aktivnosti](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Dominik%20Josipovic%20-%20dijagrami/F05/Dijagram_aktivnosti.jpg)

_Autor: Dominik Josipović_
### 6.5.3 Dijagram klasa Izmjena podataka događaja
![F02 - dijagram klasa](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Dominik%20Josipovic%20-%20dijagrami/F05/Dijagram_klasa.jpg)

_Autor: Dominik Josipović_
### 6.5.4 Era model
![F02 - era model](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Dominik%20Josipovic%20-%20dijagrami/F05/ERA.jpg)

_Autor: Dominik Josipović_


## 6.6 Funckionalnost 06 - Upravljanje korisnicima i zahtjevima

### 6.6.1 Dijagram slučaja korištenja
![F06 - dijagram slučaja korištenja](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Sebastijan%20Vinko%20-%20dijagrami/F06/F06%20-%20usecase%20dijagram.png)

_Autor: Sebastijan Vinko_
### 6.6.2 Dijagram slijeda
![F06 - dijagram slijeda](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Sebastijan%20Vinko%20-%20dijagrami/F06/F06%20-%20dijagram%20slijeda.png)

_Autor: Sebastijan Vinko_
### 6.6.3 Dijagram klasa
![F06 - dijagram klasa](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Sebastijan%20Vinko%20-%20dijagrami/F06/FO6%20-%20dijagram%20klasa.png)

_Autor: Sebastijan Vinko_
### 6.6.4 Era model
![F06 - dijagram klasa](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Sebastijan%20Vinko%20-%20dijagrami/F06/F06-%20era%20model.png)

_Autor: Sebastijan Vinko_

## 6.7 Funckionalnost 07 - Generiranje izvještaja

### 6.7.1 Dijagram slučaja korištenja
![F07 - dijagram slučaja korištenja](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Sebastijan%20Vinko%20-%20dijagrami/F07/F07-%20usecase%20dijagram.png)

_Autor: Sebastijan Vinko_
### 6.7.2 Dijagram aktivnosti
![F07 - dijagram aktivnosti](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Sebastijan%20Vinko%20-%20dijagrami/F07/F07%20-%20dijagram%20aktivnosti.png)

_Autor: Sebastijan Vinko_
### 6.7.3 Dijagram klasa
![F07 - dijagram klasa](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/be47d695cd957c10e2fa9687bd05b04c193943b7/Documentation/Sebastijan%20Vinko%20-%20dijagrami/F07/FO7%20-%20dijagram%20klasa.png)

_Autor: Sebastijan Vinko_
### 6.7.4 Era model
![F07 - era model](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/master-docs/Documentation/Sebastijan%20Vinko%20-%20dijagrami/F07/F07%20-%20era%20model.png)

_Autor: Sebastijan Vinko_

## 6.8 Funckionalnost 08 - Mogućnost izmjena tema aplikacije (tamna/svijetla) i jezika (hrvatski/engleski)
### 6.8.1 Dijagram slučaja korištenja
![F08 - Dijagram slučaja korištenja](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/0b0506e6e5ecaf4ba54b2e0508cc303824f5d5f1/Documentation/Karlo%20Mikec%20-%20dijagrami/Use%20Case/F01%20I%20F08%20UseCase.drawio.png)

_Autor: Karlo Mikec_

### 6.8.2 Dijagram aktivnosti
![F08 - Dijagram aktivnosti](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/0b0506e6e5ecaf4ba54b2e0508cc303824f5d5f1/Documentation/Karlo%20Mikec%20-%20dijagrami/Dijagram%20aktivnosti/F08%20-%20dijagram%20aktivnosti.png)

_Autor: Karlo Mikec_

### 6.8.3 Dijagram klasa
![F08 - Dijagram klasa](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/c93e7fa7bb2f8b83f2bbac55126a8efe5a1432fc/Documentation/Karlo%20Mikec%20-%20dijagrami/Dijagram%20klasa/F08%20-%20Mogu%C4%87nost%20izmjena%20tema%20aplikacije%20i%20jezika.jpg)

_Autor: Karlo Mikec_

### 6.8.4 ERA model
![F08 - Era model](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/e708867fa71b7c47300543b8d79d496ceee0030d/Documentation/Karlo%20Mikec%20-%20dijagrami/Era%20model/FO1%20i%20F08%20ERA.png)

_Autor: Karlo Mikec_

## 6.9 Funckionalnost 09 - Upravljanje kategorijama
### 6.9.1 Dijagram slučaja korištenja
![F09 - Dijagram slučaja korištenja](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/e708867fa71b7c47300543b8d79d496ceee0030d/Documentation/Karlo%20Mikec%20-%20dijagrami/Use%20Case/F09%20UseCase.drawio.png)

_Autor: Karlo Mikec_

### 6.9.2 Dijagram aktivnosti
![F09 - Dijagram aktivnosti](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/e708867fa71b7c47300543b8d79d496ceee0030d/Documentation/Karlo%20Mikec%20-%20dijagrami/Dijagram%20aktivnosti/F09%20-%20dijagram%20aktivnosti.png)

_Autor: Karlo Mikec_

### 6.9.3 Dijagram klasa
![F09 - Dijagram klasa](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/c93e7fa7bb2f8b83f2bbac55126a8efe5a1432fc/Documentation/Karlo%20Mikec%20-%20dijagrami/Dijagram%20klasa/F09%20-%20Upravljanje%20kategorijama.jpg)

_Autor: Karlo Mikec_

### 6.9.4 ERA model
![F09 - Era model](https://github.com/foivz/rpp23-project-djosipovi21-svinko21-kmikec20/blob/e708867fa71b7c47300543b8d79d496ceee0030d/Documentation/Karlo%20Mikec%20-%20dijagrami/Era%20model/FO9%20ERA.png)

_Autor: Karlo Mikec_