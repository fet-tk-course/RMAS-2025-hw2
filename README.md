# Zadaća br. 2 — Razvoj mobilnih aplikacija i servisa 2025/26

# Zadaća 2 — Jetpack Compose UI + State

Predmet: Razvoj mobilnih aplikacija i servisa  
Semestar: 2025/2026  
Način predaje: putem GitHub Classroom platforme  
Okruženje: Android Studio + Jetpack Compose

---

## Uvod

Cilj ove zadaće je da studenti primijene osnovne koncepte Jetpack Compose-a, uključujući:

- prikaz UI komponenti: Text, Image, Button
- raspored elemenata u Column, Row i Box
- rad sa state-om (remember, mutableStateOf)
- reakciju na korisničke interakcije (klik, promjena state-a)
- jednostavnu logiku i ažuriranje UI-ja

Zadaća je podijeljena u tri verzije različite težine, pri čemu student bira i radi samo jednu (A, B ili C).

---

## Pregled verzija

| Verzija | Tema | Cilj | Težina |
|--------|------|-------|--------|
| A | Mood Selector / Odabir raspoloženja | Osnovni UI + klikovi + state | ⭐⭐☆☆☆ |
| B | Mini Quiz App | UI + state + liste + logika napredovanja | ⭐⭐⭐⭐☆ |
| C | Reaction Tap Game / Mini igra | State machine + tajmer + slike + logika igre | ⭐⭐⭐⭐⭐ |

Detaljan opis svake verzije dostupan je u dokumentima:

- A.md  
- B.md  
- C.md

---

## Zadaci

1. Otvorite datoteku A.md, B.md ili C.md unutar repozitorija.
2. Pažljivo pročitajte detaljan opis zadatka, funkcionalne zahtjeve i tehničke smjernice.
3. Implementirajte aplikaciju koristeći isključivo Jetpack Compose (bez XML-a).

---

## Način rada i predaje

### 1. Prihvatite GitHub Classroom poziv

Nakon prihvatanja poziva, automatski će vam biti kreiran vlastiti repozitorij, npr:  
`rmas-zadaca2-imeprezime`.

Nemojte koristiti repozitorij koji ste samostalno kreirali na početku semestra.

---

### 2. Implementacija aplikacije

- Napravite Compose aplikaciju u Android Studiju.  
- Implementirajte verziju zadatka (A, B ili C) koju ste odabrali.  
- Kod treba biti uredan i organizovan u logične funkcije (`@Composable`).  
- State treba biti jasan i pravilno korišten (`remember`, `mutableStateOf`).

---

### 3. Dokumentacija (README u vašem repozitoriju)

Vaš lični README treba sadržavati:

- kratko objašnjenje rješenja i korištenog pristupa  
- screenshot aplikacije (preporučeno, ali nije obavezno)  
- objašnjenje gdje je korišten AI (ako jeste)  
- opis logike (state, klikovi, prikaz UI-ja)

---

### 4. Predaja

- napravite commit + push svih datoteka  
- otvorite Pull Request (PR) prema `main` grani  
- naziv PR-a: Zadaća 2 – Ime Prezime  

Asistent će pregledati i bodovati PR.

---

## Provjera zadaće (odbrana)

Kao i za Zadaću 1:

- tokom odbrane student dobija izmijenjenu verziju zadatka  
- student mora implementirati izmjenu bez AI alata  
- student mora razumjeti i moći objasniti svoje rješenje

Zadaća koja ne prođe odbranu neće biti bodovana.

---

## Pravila o korištenju AI alata

Dozvoljeno je:

- pojašnjenje grešaka  
- refaktorisanje  
- objašnjenje Compose koncepata  
- generisanje manjih dijelova UI koda (uz obavezno objašnjenje)

Zabranjeno je:

- generisanje kompletne aplikacije bez objašnjenja  
- copy–paste rješenja bez razumijevanja  
- falsifikovanje porijekla koda

U README-u je obavezno navesti gdje je AI korišten.  
Nepravilna ili prekomjerna upotreba AI-a može rezultirati ocjenom 0.

---

## Kriteriji ocjenjivanja

| Element | Udio |
|--------|------|
| UI ispravna implementacija i struktura | 25% |
| State logika, tačnost i funkcionalnost | 25% |
| Reakcija UI-ja na state i interakcije | 20% |
| Organizacija, čitljivost i komentari | 10% |
| README dokumentacija | 5% |
| Odbrana + izmijenjeni zadatak | 15% |

---

## Rok i napomene

- Rok za predaju: **23.11.2025. u 23:59**  
- Zakašnjele predaje neće biti prihvaćene  
- Kod koji se ne može buildati ili generiše greške neće biti bodovan

