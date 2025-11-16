# Zadaća 2B — Mini Kviz

## Cilj

Cilj zadatka je provjeriti razumijevanje rada sa višestrukim UI elementima u Jetpack Compose-u, upravljanje stanjem aplikacije kroz tok više koraka i prikaz rezultata na osnovu korisničkih odgovora.  
Poseban naglasak je na radu sa slikama i integraciji vizuelnih elemenata u tok kviza.

---

## Kontekst

Potrebno je kreirati aplikaciju tipa **kviza** u kojoj korisnik odgovara na unaprijed definisan skup pitanja.  
Svako pitanje mora imati jasno definisan vizuelni i tekstualni sadržaj, i korisnik treba biti vođen kroz kviz sve dok ne odgovori na sva pitanja.

---

## Obavezne komponente

### 1) Pitanja i odgovori

Aplikacija treba da sadrži:

- najmanje tri pitanja,
- svako pitanje mora imati:
  - tekst pitanja,
  - jednu sliku povezanu s pitanjem (iz lokalnih resursa),
  - najmanje tri ponuđena odgovora (jedan tačan, dva pogrešna).

Slika treba imati jasnu tematsku vezu sa pitanjem.

---

### 2) Prikaz aktivnog pitanja

U svakom trenutku aplikacija mora prikazati:

- naslov ili numeraciju pitanja,
- tekst pitanja,
- sliku povezanu sa pitanjem,
- dio sa ponuđenim odgovorima.

Svi elementi trebaju biti postavljeni u jasnu i vizuelno razumljivu strukturu.

---

### 3) Ponuđeni odgovori

Svako pitanje mora imati najmanje tri opcije odgovora.

Odgovori mogu biti:

- tekstualni,
- slikovni,
- ili kombinacija tekst + slika.

Sve opcije moraju biti prikazane kao klikabilni elementi.

Korisnik u svakom pitanju može odabrati **tačno jedan** odgovor.

---

### 4) Obrada odgovora i prelazak na sljedeće pitanje

Kada korisnik odabere odgovor:

- evidentirati da li je odgovor bio tačan ili netačan,
- onemogućiti promjenu odgovora nakon odabira,
- omogućiti prelazak na sljedeće pitanje,
- spriječiti prelazak na pitanje koje nije sljedeće u nizu.

Tok pitanja mora biti linearan i ne smije biti preskakanja.

---

### 5) Završetak kviza

Po završetku posljednjeg pitanja potrebno je prikazati posebnu završnu sekciju koja sadrži:

- ukupan broj tačnih odgovora,
- ukupan broj postavljenih pitanja,
- odgovarajuću završnu poruku,
- mogućnost ponovnog pokretanja kviza.

Završni prikaz mora biti vizuelno odvojen od prikaza pitanja.

---

### 6) Struktura ekrana

Aplikacija mora sadržavati barem tri jasno definisane cjeline:

1. dio koji prikazuje trenutno pitanje i sliku,
2. dio koji prikazuje ponuđene odgovore,
3. dio koji prikazuje rezultat nakon završetka kviza.

Sve cjeline trebaju biti vizuelno i funkcionalno odvojene.

---

## Prikaz rezultata

Aplikacija mora:

- pravilno pratiti tok pitanja,
- čuvati rezultat tokom cijelog kviza,
- tačno prikazati broj tačnih odgovora na kraju,
- reagovati na svaku korisničku interakciju.

Korisniku mora biti jasno šta je aktivno pitanje, šta je završni rezultat i šta može dalje uraditi.

---

## Pravila

- Koristiti Jetpack Compose za sve UI elemente i raspored.
- Sve slike moraju biti iz lokalnih resursa (`drawable` ili `painterResource`).
- Stanje pitanja, odgovora i rezultata mora biti konzistentno tokom cijelog toka kviza.
- Kod treba biti organizovan i funkcionalan.

---

## README (obavezno)

README datoteka u studentovom repozitoriju treba sadržavati:

1. Kratak opis zadatka (verzija B – Mini Quiz App).  
2. Objašnjenje strukture i prikaza pitanja sa slikama.  
3. Opis toka kviza i načina evidencije rezultata.  
4. Screenshot jednog pitanja iz aplikacije (preporučeno).  
5. Informaciju o eventualnoj upotrebi AI alata.

---

## Pravila o AI i provjeri znanja

- Dozvoljena je upotreba AI alata za objašnjavanje koncepata i grešaka, uz obavezno navođenje u README-u.
- Nije dozvoljeno koristiti AI za generisanje cjelokupnog rješenja bez razumijevanja.
- Tokom provjere nije dozvoljena upotreba AI alata.
- Student mora samostalno objasniti rješenje i implementirati izmijenjeni zadatak koji dobije na licu mjesta (npr. dodati novo pitanje ili sliku).  
- Zadaća ne nosi bodove bez uspješne odbrane.
