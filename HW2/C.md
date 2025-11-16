# Zadaća 2C — Mini Igra

## Cilj

Cilj zadatka je provjeriti sposobnost studenata da upravljaju kompleksnijim stanjem u Jetpack Compose-u, reaguju na brze korisničke interakcije, koriste promjene u UI-ju tokom vremena i kreiraju jednostavnu interaktivnu mini-igru.

---

## Kontekst

Potrebno je kreirati igru u kojoj se korisniku prikazuje tekstualna uputa i jedna slika, a zadatak korisnika je da klikne tačan vizuelni cilj prema postavljenom pravilu igre.

Slika i uputa povremeno se mijenjaju (pozicija, sadržaj ili oboje), a korisnik dobija bodove samo kada klikne ispravnu sliku u skladu s prikazanom uputom.  
Igra mora imati jasno definisan početak, tok i završetak, uz osnovni sistem bodovanja.

### Objašnjenje toka igre (primjer)

Aplikacija prikazuje tekstualnu uputu tipa:

- „Klikni na bananu“
- „Klikni na jabuku“
- „Klikni na krušku“

Na ekranu se zatim pojavljuje slika jednog objekta (npr. banana, jabuka, kruška ili drugi objekti iste tematske grupe).

Ako prikazana slika **odgovara** tekstualnoj uputi, korisnik treba kliknuti sliku kako bi osvojio bod.  
Ako prikazana slika **ne odgovara** uputi, korisnik ne treba reagovati ili reakcija može biti tretirana kao pogrešan pokušaj — u skladu s pravilima koja student definiše.

Nakon toga cilj se ponovo mijenja i proces se nastavlja sve do završetka igre.

---

## Obavezne komponente

### 1) Ciljni objekti (slike)

Aplikacija mora koristiti najmanje tri različite slike iz lokalnih resursa (`drawable`) koje predstavljaju tri jasno prepoznatljiva objekta iste tematske cjeline (npr. tri vrste voća, tri geometrijska oblika, tri životinje i sl.).

Za svaki objekat mora postojati:

- odgovarajuća slika,
- odgovarajući tekstualni naziv,
- jasna veza između tekstualne upute i slike.

Primjeri objekata radi pojašnjenja konteksta (student sam bira temu):

- banana → „Klikni na bananu“
- jabuka → „Klikni na jabuku“
- kruška → „Klikni na krušku“

Korisnik treba dobiti bod samo ako klikne sliku koja odgovara trenutno prikazanoj uputi.

---

### 2) Prikaz cilja i promjene na ekranu

U svakom trenutku mora biti prikazano:

- tekstualna uputa („Klikni na ____“),
- jedna slika na ekranu.

Tokom igre, **prikazana slika i/ili tekstualna uputa moraju se povremeno mijenjati**.  
Promjene mogu biti:

- nasumične, ili  
- prema unaprijed definisanom obrascu,

ali moraju biti vidljive i direktno povezane sa pravilima igre.

Promjene mogu uključivati:

- zamjenu slike drugim objektom iz skupa ciljeva,  
- promjenu tekstualne upute,  
- promjenu pozicije prikazane slike,  
- kombinaciju više navedenih promjena.

---

### 3) Pravila igre i bodovanje

Igra mora imati definisan sistem bodovanja koji uključuje:

- dodavanje bodova kada korisnik ispravno klikne cilj,
- definisanje ponašanja za pogrešne klikove (ignoriranje ili negativan bod, po izboru),
- prikaz trenutnog broja bodova tokom igre.

Logika bodovanja mora biti konzistentna i jasno vidljiva korisniku tokom igre.

---

### 4) Trajanje igre i završetak

Igra mora imati jasan kraj, a metod završetka bira student.

Dozvoljena su dva pristupa:

#### A) Završetak pomoću tajmera (opcionalno)

- Igra traje unaprijed definisani broj sekundi.
- Po isteku vremena igra se automatski završava.

#### B) Završetak bez tajmera (alternativni pristup)

Igra se završava nakon unaprijed definisanog kriterija, kao što su:

- određen broj prikaza cilja,
- određen broj promjena pozicije,
- određen broj pokušaja (klikova),
- drugi jasno definisan uslov.

U oba slučaja obavezno je:

- prepoznati kraj igre,
- prikazati konačan rezultat,
- omogućiti ponovno pokretanje igre.

---

### 5) Ekrani igre

Igra mora imati tri jasno prepoznatljive faze:

#### a) Start ekran

- prikazuje naziv igre,
- prikazuje kratko objašnjenje pravila,
- sadrži dugme za početak igre.

#### b) Tok igre

- prikazuje tekstualnu uputu,
- prikazuje trenutnu sliku cilja,
- prikazuje trenutni broj bodova,
- reaguje na klikove prema pravilima igre,
- sadrži dinamičke promjene (slika/pozicija/intervali).

#### c) Završni ekran

- prikazuje konačan rezultat,
- prikazuje kratku završnu poruku,
- omogućava ponovni početak igre.

Sve faze mogu biti prikazane kroz jedan ekran koristeći različita stanja aplikacije.

---

## Prikaz rezultata

Aplikacija treba:

- pravilno pratiti stanje igre (start, tok, kraj),
- tačno evidentirati i prikazivati bodove,
- mijenjati prikaz ekrana u skladu s fazama igre,
- omogućiti ponovno pokretanje igre bez grešaka.

---

## Pravila

- Koristiti Jetpack Compose za sve UI i logičke prikaze.
- Sve slike moraju biti lokalne (u resursima).
- Sve faze mogu biti prikazane kroz promjenu stanja na jednom ekranu.
- Kod mora biti čitljiv, stabilan i organizovan.

---

## README (obavezno)

README datoteka u studentovom repozitoriju treba sadržavati:

1. Kratak opis zadatka (verzija C – Reaction Game).  
2. Opis tokova igre (start → igra → kraj).  
3. Objašnjenje sistema bodovanja i kriterija završetka (sa ili bez tajmera).  
4. Screenshot igre tokom izvođenja (preporučeno).  
5. Informaciju o eventualnoj upotrebi AI alata.

---

## Pravila o AI i provjeri znanja

- Dozvoljena je upotreba AI alata za objašnjenje koncepata ili grešaka, uz obavezno navođenje u README-u.
- Nije dozvoljeno koristiti AI za generisanje kompletnog rješenja bez razumijevanja.
- Tokom provjere nije dozvoljena upotreba AI alata.
- Student mora biti u stanju samostalno objasniti implementaciju i izvršiti izmjenu zadatka na licu mjesta.  
- Zadaća ne nosi bodove bez uspješne odbrane.
