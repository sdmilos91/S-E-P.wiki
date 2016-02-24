### Zahtevi za pokretanje aplikacije
Potrebno je imati instalirano:
* _Node.js_
* _Microsoft Visual Studio_ 2012 ili noviji
* Eclipse
* Microsoft SQL server i Microsoft SQL Managment studio

### Pokretanje aplikacija
Sve aplikacije u okviru repozitorijuma potrebno je pokrenuti na različitim portovima. Potrebno je podignuti dve instance projekta Banka na dva raziličita porta, jedna instanca će predstavljati banku prodavca (Acquirer), a druga banku kupca (Issuer).

#####Podešavanje baze
U Microsft Managment studio programu potrebno je kreirati baze za aplikacije Prodavac, Banka prodavca, Banka kupca i Centar za platne kartice. Tabele i relacije u bazi za projekat Prodavac kreiraće se nakon pokretanja projekta, a tabele i relacije za projekte Banka prodavca, Banka kupca i Centar za platne kartice kreiraće se izvršavanjem sql skripti do kojih se može doći u daljem opisu pokretanja ovih projekata.
Nakon kreiranja tabela i relacija ovih baza potrebno je ubaciti inicijalne podatke da bi aplikacija funckionisala.
#####Pokretanje serverskih aplikacija
Za pokretanje aplikacije Prodavac koja je implementirana u Java Spring framework-u potrebno je importovati projekat koji se nalazi u direktorijumu MerchantWS pomoću Eclipse radnog okruženja. Nakon uspešnog importovanja projekta potrebno je uočiti xml dokument _business-config_ u kome je potrebno promeniti odgovarajuće podatke za bazu koja je namenjena ovom projektu. Kada se iskonfigurišu podaci za bazu potrebno je desnim klikom miša na projekat pronaći opciju _run configurations_ i postaviti odgovarajuća podešavanja za pokretanje projekta. 

Za pokretanje aplikacije Banka koji je implementiran u ASP.NET Web Api framework-u potrebno je otvoriti projekat koji se nalazi u direktorijumu AcquirerWS pomoću Microsoft Visual studio okruženja. Nakon importovanja projekta potrebno je uočiti dva projekta Bank.DataAcess i Bank.WebApi. U okviru Bank.DataAcess projetka potrebno je uociti i otvoriti dokument sa edmx ekstenzijom koji predstavlja model podataka. Kada se dokument sa modelom otvori potrebno je nakon desnog klika mišem na model izabrati opciju _Generate database from model_, ova opcija će izvršiti kreiranje sql skripte, potrebno je izvršiti tu skriptu u bazi koja je predviđena za ovaj projekat. Ako je sql skripta uspešno izvršena u bazi potrebno je nakon toga u projektu Bank.WebApi pronaći dokument web.config u kome je potrebno promeniti Connection string i postaviti svoja podešavanja za bazu. Nakon uspešnog podešavanja baze podešava se port na kome se pokreće aplikacija, nakon podešavanja porta aplikacija je sprema za pokretanje. Projekat banka je potrebno podignuti dva puta, na dva različita porta, aplikacija podignuta na jednom portu predstavlja aplikaciju banke prodavca osiguranja, a aplikacija na drugom portu predstavlja aplikaciju banke kupca osiguranja.

Za pokretanje aplikacije Centar za platne kartice koji je implementiran u ASP.NET Web Api framework-u potrebno je otvoriti projekat koji se nalazi u direktorijumu PccWS pomoću Microsoft Visual studio okruženja. Nakon importovanja projekta potrebno je uočiti dva projekta Pcc.DataAcess i Pcc.WebApi. U okviru Pcc.DataAcess projetka potrebno je uociti i otvoriti dokument sa edmx ekstenzijom koji predstavlja model podataka. Kada se dokument sa modelom otvori potrebno je nakon desnog klika mišem na model izabrati opciju _Generate database from model_, ova opcija će izvršiti kreiranje sql skripte, potrebno je izvršiti skriptu u bazi koja je predviđena za ovaj projekat. Ako je sql skripta uspešno izvršena u bazi potrebno je nakon toga u projektu Pcc.WebApi pronaći dokument web.config u kome je potrebno promeniti Connection string i postaviti svoja podešavanja za bazu. Nakon uspešnog podešavanja baze aplikacija je sprema za pokretanje.

#####Pokretanje klijentskih aplikacija
Za pokretanje sajta prodavca, koji je implementriran u AngularJS-u, potrebno je pozicionirati se pomoću komandne linije u direktorijum MerchantWebApp. Nakon uspešnog pozicioniranja potrebno je izvršiti komandu _Bower install_ za preuzimanje potrebnih biblioteka za pokretanje projekta. Nakon preuzimanja svih zavisnosti potrebno je u komandnoj liniji ukucati komandu za pokretanje _http-server_-a: "http-server -p 7272" i sajt je podignut na _http://localhost:7272_. Za pokretanje sajta banke, koji je takođe implementiran pomoću AngularJS-a, potrebno je pozicionirati se pomoću komandne linije u direktorijum AcquirerWebApp. Nakon uspešnog pozicioniranja potrebno je izvršiti komandu _Bower install_ za preuzimanje potrebnih biblioteka za pokretanje projekta. Nakon preuzimanja svih zavisnosti potrebno je u komandnoj liniji ukucati komandu za pokretanje _http-server_-a: "http-server -p 9292" i sajt je podignut na _http://localhost:9292_.


