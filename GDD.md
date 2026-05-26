# Varaždin Edukativni MMO - GDD

## 1. Naslovna stranica

**Naslov igre:** Varaždin Edukativni MMO  
**Datum: 28.3**  
**Inačica: 0.1**  
**Članovi tima:**  
- David Čuturić
- Luka Šuto
- Mario Tomljanović
- Jan Buruš
- Hrvoje Mišanec
- Filip Knapić
- Martin Trtanj

## 2. Sadržaj

- [1. Naslovna stranica](#1-naslovna-stranica)
- [2. Sadržaj](#2-sadržaj)
- [3. Sažetak](#3-sažetak)
- [4. Igranje](#4-igranje)
- [5. Priča i okružje](#5-priča-i-okružje)
- [6. Vizuali](#6-vizuali)
- [7. Zvuk i glazba](#7-zvuk-i-glazba)
- [8. Tehnički opis](#8-tehnički-opis)
- [9. Plan razvoja](#9-plan-razvoja)
- [10. Marketing i monetizacija](#10-marketing-i-monetizacija)
- [11. Dodaci](#11-dodaci)

## 3. Sažetak

### Koncept igre

Varaždin Edukativni MMO je edukativna Roblox MMO igra na temu povijesti grada Varaždina. Igra kombinira istraživanje, multiplayer interakciju i učenje kroz zadatke.

### Jedinstvenost

Igra se ističe povezivanjem edukativnog sadržaja o povijesti Varaždina s otvorenim MMO prostorom, AI 3D prikazima stvarnih lokacija, interaktivnim POI točkama, NPC vodičima i sustavom napretka.

### Ciljna publika

Igra je namijenjena učenicima osnovne škole.

## 4. Igranje

### Osnovne mehanike igre

- otvoreni MMO prostor s više igrača
- interaktivne točke interesa (POI)
- edukativne misije ili kvizovi
- sustav napretka s tipičnim Roblox mehanikama
- implementacija NPC likova koji vode igrače kroz igru
- interakcija igrača primjerena za osnovnu školu

### Progresija igre

Napredovanje se temelji na istraživanju lokacija, izvršavanju edukativnih zadataka i kvizova te sustavu napretka kroz bedževe, razine, kolekcije i slične Roblox mehanike.

### Izazovi i nagrade

**Izazovi**
- istraživanje stvarnih lokacija Varaždina
- interakcija s NPC likovima i POI točkama
- rješavanje edukativnih zadataka i kvizova

**Nagrade**
- bedževi
- razine
- kolekcije
- ostali elementi sustava napretka

### Sučelje i korisničko iskustvo (UI/UX)

Sučelje i interakcije trebaju biti prilagođeni učenicima osnovne škole. Predviđena je dorada korisničkog sučelja tijekom razvoja i internog testiranja.

###Mini igre i collectiblesi

Kako bi prikupljanje collectibla bilo zanimljivije i edukativno poticajno, određeni collectiblesi nisu slobodno dostupni na mapi, već se otključavaju završetkom mini igara. Svaka mini igra smještena je u blizini stvarne varaždinske lokacije i tematski je vezana uz njezinu povijest.
Parkur — Stari grad
Igrač mora završiti parkur (platformer prepreke) postavljen oko Staroga grada kako bi zaslužio collectible vezan uz tu lokaciju. Staze su postavljene po jarku i zidinama tvrđave, što igraču pruža vizualni uvid u fortifikacijsku arhitekturu.

<img width="1062" height="577" alt="parkur_stari_grad" src="https://github.com/user-attachments/assets/035593d3-d829-434f-ace7-7605eaa3783b" />

(Slika 1: Parkur oko Staroga grada u Roblox Studiju)

Labirint — Crkva sv. Nikole
U blizini Crkve sv. Nikole smješten je labirint koji igrač mora proći kako bi prikupio collectible vezan uz crkvu. Labirint simbolizira složenost gradske jezgre i njezine urbanističke naslage kroz povijest. Na ulazu i izlazu labirinta nalaze se 3D modeli crkve kao orijentacijske točke.

<img width="942" height="622" alt="labirint_crkva" src="https://github.com/user-attachments/assets/1871624e-c518-449a-98d2-58528d6c6e2d" />

(Slika 2: Labirint s modelom Crkve sv. Nikole u Roblox Studiju)


## 5. Priča i okružje

### Narativ

Igrač kroz interaktivno istraživanje upoznaje povijest grada Varaždina.

### Postavke svijeta

Svijet igre temelji se na povijesti grada Varaždina kroz otvoreni Roblox MMO prostor. Okruženje igre predstavlja prostorni prikaz jednog dijela grada Varaždina u kojem igrači istražuju lokacije i prikupljaju edukativne artefakte. Projekt uključuje najmanje 8 stvarnih lokacija, 3D prikaz spomenika, kipova i drugih objekata te interaktivne točke interesa.

### Likovi

NPC likovi vode igrače kroz igru i edukativni sadržaj.

## 6. Vizuali

### Vizualni stil

Vizualni stil igre je AI 3D.

### Dizajn likova

### Dizajni okružja

Statue Grgura Ninskog u 3D-u. 3D model korišten u ovom projektu izradio je Pattarrian i dostupan je na Sketchfab (https://sketchfab.com/3d-models/grgur-ninski-gregoire-de-nin-2c324440c37941789f65e0738b306670). Korišten prema uvjetima Creative Commons Attribution (CC BY) licence.

<img width="348" height="625" alt="image" src="https://github.com/user-attachments/assets/aef777b5-7481-403d-92ae-4d782a51b373" />

Crkva sv. Nikole. 3D model korišten u ovom projektu izradio je Rjakopec i dostupan je na Sketchfab (https://sketchfab.com/3d-models/church-a9898c45ab4e46dc8a0b6df21a839120). Korišten prema uvjetima Creative Commons Attribution (CC BY) licence.

<img width="372" height="562" alt="image" src="https://github.com/user-attachments/assets/900ebd0e-c180-465d-9c97-2685dfeea4a4" />


Kao dio sustava kolekcija, izrađeno je 9 jedinstvenih collectible objekata. Svaki od njih predstavlja zaseban povijesni artefakt ili simbol karakterističan za grad Varaždin, a zajedno čine cjelovitu kolekciju koju igrači postupno otkrivaju istraživanjem svijeta igre. Svi modeli izrađeni su u AI 3D stilu te optimizirani za Roblox Studio.

### Dizajn UI-a

UI za razgovor sa NPC-evima.
<img width="704" height="137" alt="image" src="https://github.com/user-attachments/assets/8d9cc313-720c-4807-a0bd-8418931ed6c3" />

Okružja igre temelje se na stvarnim lokacijama grada Varaždina i uključuju AI 3D prikaze spomenika, kipova i drugih objekata.

## 7. Zvuk i glazba

### Zvučni efekti

Predviđena je implementacija zvučnih efekata kao dio razvoja i dorade atmosfere igre.

### Glazba

Predviđena je implementacija glazbe kao dio završne dorade projekta.

## 8. Tehnički opis

### Stroj igre

Roblox Studio

### Platforme

Roblox Studio / Roblox

### Sustavski zahtjevi (ako je primjenjivo)

## 9. Plan razvoja

### Ključne točke

| Tjedan (od početka nastave) | Aktivnost | Opis |
|---|---|---|
| 2 (09.03.-15.03.) | Planiranje i istraživanje | Definiranje koncepta igre, raspodjela uloga, analiza zahtjeva i odabir alata. |
| 3 (16.03.-24.05.) | GDD i projektni plan | Izrada GDD-a, definiranje edukativnih ciljeva, funkcionalnosti i prezentacija projektnog plana. |
| 4 (23.03.-04.05.) | Lokacije i izvori | Odabir najmanje 8 stvarnih lokacija Varaždina, prikupljanje izvora i referenci. |
| 5 (23.03.-06.05.) | AI 3D modeli i asseti | Izrada, čišćenje i optimizacija AI 3D modela spomenika, kipova i ostalih objekata. |
| 6 (30.03.-08.05.) | Mapa i POI sustav | Postavljanje svijeta igre, navigacije i interaktivnih točaka interesa. |
| 7 (06.04.-10.05.) | Multiplayer i NPC-evi | Implementacija više igrača, osnovnih interakcija i NPC vodiča kroz sadržaj. |
| 8 (13.04.-13.05.) | Misije, kvizovi i napredak | Edukativni zadaci, kvizovi, bedževi, kolekcije i praćenje napretka. |
| 9 (20.04.-18.05.) | Zvuk, UI i interno testiranje | Dorada korisničkog sučelja, zvuka i prvo sustavno testiranje igre. |
| 10 (27.04.-20.05.) | Ispravci i optimizacija | Uklanjanje bugova, optimizacija performansi i prilagodba sadržaja ciljnoj skupini. |
| 11 (04.04.-21.05.) | Dokumentacija i završna priprema | README, GitHub repozitorij, stranica projekta i priprema završne prezentacije. |
| 12 (11.04.-24.05.) | Završno testiranje i prezentacija | Finalna provjera funkcionalnosti, demonstracija i predstavljanje konačnog rješenja. |

### Pregled proračuna

### Analiza rizika

| Rizik | Vjerojatnost | Utjecaj | Mjere ublažavanja |
|---|---|---|---|
| Kašnjenje u razvoju | Srednja | Visok | Redoviti sastanci, praćenje gantograma i jasno postavljeni prioriteti po tjednima. |
| Tehnički problemi u Robloxu | Visoka | Visok | Rani prototip ključnih mehanika, testiranje po modulima i priprema alternativnih rješenja. |
| Problemi s AI 3D modelima | Srednja | Visok | Čišćenje i optimizacija modela, ograničenje kompleksnosti i zamjenski asseti ako je potrebno. |
| Nedostatak kvalitetnih izvora | Srednja | Srednji | Rano prikupljanje izvora, provjera vjerodostojnosti i priprema zamjenskih lokacija. |
| Neprimjeren sadržaj za ciljnu skupinu | Niska | Visok | Jednostavne i sigurne interakcije, prilagodba jezika i provjera težine zadataka. |
| Kašnjenje dokumentacije | Srednja | Srednji | Dokumentaciju voditi kontinuirano tijekom razvoja i unaprijed raspodijeliti odgovornosti za README, GDD i repo. |

## 10. Marketing i monetizacija

### Marketinška strategija

### Strategija monetizacije

## 11. Dodaci

### Reference

### Izvori i licence

### Rječnik

- GDD - Game Design Document
- MMO - Massively Multiplayer Online
- POI - Point of Interest
- NPC - Non-Player Character
- AI 3D - korištenje umjetne inteligencije za izradu ili obradu 3D prikaza i modela

### Dnevnik promjena

- 0.1 - inicijalno popunjena verzija GDD-a na temelju projektnog plana