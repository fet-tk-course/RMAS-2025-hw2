# Zadaća 2A — Mood Selector

## Cilj

Cilj zadatka je provjeriti razumijevanje osnovnih UI komponenti u Jetpack Compose-u, upravljanje jednostavnim stanjem aplikacije i prikaz sadržaja koji se mijenja na osnovu korisničke interakcije.

---

## Kontekst

Potrebno je kreirati ekran mobilne aplikacije koji omogućava korisniku da vizuelno odabere jedno ili više raspoloženja.  
Aplikacija treba reagovati na korisničke akcije tako što mijenja prikaz na ekranu u skladu sa odabranim raspoloženjem.

---

## Obavezne komponente

### 1) Prikaz raspoloženja

Na ekranu treba prikazati najmanje četiri različita raspoloženja.  
Svako raspoloženje treba imati:

- vizuelni prikaz (slika ili emoji),
- naziv raspoloženja,
- mogućnost odabira klikom.

Raspored raspoloženja treba biti organizovan u preglednu strukturu.

---

### 2) Odabir raspoloženja

Potrebno je omogućiti:

- odabir tačno jednog raspoloženja, **ili**
- odabir više raspoloženja istovremeno (student bira pristup).

U oba slučaja aplikacija mora:

- evidentirati šta je korisnik odabrao,
- ažurirati stanje aplikacije pri svakoj promjeni odabira.

---

### 3) Prikaz trenutnog odabira

Ispod raspoloženja mora postojati posebno označena sekcija koja prikazuje rezultat korisničkog odabira.

Ta sekcija treba:

- biti stalno vidljiva,
- prikazivati trenutno izabrano raspoloženje  
  **ili**  
  listu raspoloženja ako ih je odabrano više,
- imati jasno formulisanu poruku koja opisuje stanje korisnika prema odabranom raspoloženju.

---

### 4) Naslov i osnovna struktura ekrana

Ekran treba da sadrži:

- naslov aplikacije,
- dio sa raspoloženjima,
- dio sa prikazom odabranog raspoloženja.

Elementi trebaju biti prikazani u logičnom i vizuelno jasnom rasporedu.

---

### 5) Vizuelna razlika izabranog raspoloženja

Svako odabrano raspoloženje mora biti vizuelno razlikovano od neodabranih.  
Način razlikovanja nije definisan i student ga određuje samostalno, ali mora biti jasan i konzistentan.

---

## Prikaz rezultata

Konačni ekran aplikacije mora:

- reagovati na korisničke interakcije,
- tačno prikazivati odabrano raspoloženje,
- ostati funkcionalan pri promjeni jednog ili više raspoloženja,
- imati jasan i čitljiv vizuelni raspored.

---

## Pravila

- Koristiti Jetpack Compose za sve UI komponente.
- State aplikacije mora biti ispravno definisan i povezan sa prikazom.
- Raspored i prikaz elemenata moraju biti stabilni i dosljedni.
- Kod treba biti organizovan, razumljiv i funkcionalan.

---

## README (obavezno)

README datoteka u studentovom repozitoriju treba sadržavati:

1. Kratak opis zadatka (verzija A – Mood Selector).  
2. Opis strukture rješenja i organizacije ekrana.  
3. Objašnjenje kako aplikacija reaguje na korisnički odabir.  
4. Screenshot ekrana (preporučeno).  
5. Informaciju o eventualnoj upotrebi AI alata.

---

## Pravila o AI i provjeri znanja

- Dozvoljena je upotreba AI alata za objašnjenje grešaka ili koncepata, uz navođenje u README-u.
- Nije dozvoljeno koristiti AI za kompletno rješenje bez razumijevanja.
- Tokom provjere nije dozvoljena upotreba AI alata.
- Student mora samostalno objasniti svoj kod i implementirati izmjenu zadatka koju dobije na licu mjesta.
- Zadaća ne nosi bodove bez uspješne odbrane.
