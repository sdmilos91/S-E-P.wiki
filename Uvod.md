## _WEB_ Aplikacija za _online_ kupovinu putnog osiguranja
Aplikacija simulira kupovinu osiguranja _online_, omogućava kupcu da kupi putno osiguranje, a pored putnog može odabrati osiguranje automobila i osiguranje stana. Proces se odvija tako što kupac odabira željene stavke osiguranja na sajtu prodavca osiguranja, nakon potvrde kupovine osiguranja kupac se redirektuje na sajt banke gde popunjava potrebne podatke o kreditnoj kartici kojom planira da kupi osiguranje, u zavisnost od ispravnosti unetih podataka kupac dobija obaveštenje o uspešnoj/neuspešnoj kupovini.

Sama aplikacija se sastoji od dve klijentske i tri serverske aplikacije koje se nalaze na ovom repozitorijumu. 
###### Klijentske aplikacije
Klijentske aplikacije su rađene u **AngularJS**-u, za dizajn je korišćena Bootsrap _framework_.
* Sajt prodavca osiguranja (MerchantWebApp)
* Sajt banke kod koje prodavac osiguranja ima račun (AcquirerWebApp)

###### Serverske aplikacije
* Prodavac (MerchantWs) - _Web_ servisi koje nudi prodavac
* Banka (AcquirerWS) - _Web_ servisi koje banka
* Centar za platne kartice (PccWS) - _Web _servisi koje nudi Centar za platne kartice

Aplikacija Prodavac je implementirana pomoću **Java Spring** _framework_-a, dok su aplikacije Banka i Centar za platne kartice implementirani korišćenjem **ASP.NET Web Api** _framework_-a. Za bazu je korišćena **MS Sql** baza za sve serverske aplikacije. 

 