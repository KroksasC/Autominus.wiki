# Sveiki atvykę į mūsų projektą „Autominus“!
Tai internetinė svetainė, kurioje galite patogiai pirkti arba parduoti automobilius.

Vos tik atidarę puslapį, iškart matysite visus pateiktus automobilių skelbimus. Kiekvienas skelbimas rodo pagrindinę informaciją apie automobilį. Jei paspausite ant pasirinkto skelbimo, pamatysite daugiau detalių – tiek apie patį automobilį, tiek apie jo pardavėją.

Jeigu norite patys įkelti skelbimą, jį redaguoti ar ištrinti – pirmiausia reikės prisijungti prie paskyros arba susikurti naują.

Svetainėje taip pat galite:

* Ieškoti automobilių pagal pavadinimą ar kitus kriterijus,

* Filtruoti skelbimus pagal kainą, metus, kuro tipą ir pan.,

* Rūšiuoti rezultatus pagal norimus parametrus – pavyzdžiui, nuo naujausių arba nuo pigiausių.

* Rodyti tik tuos skelbimus, kurie dar nėra peržiūrėti.

# Projekto kūrėjai

* Gustas Čemerka
* Pijus Bataitis
* Benas Subačius
* Faustas Ringaitis
* Ignas Onaitis

# Svetainės paleidimas

Norint paleisti projektą, reikia nusiklonuoti jį:
`git clone git@github.com:KroksasC/Autominus.git`
Tuomet nustatykite Autominus.Server kaip Startup Project ir kompiliuokite. Jeigu išmeta klaidas, instaliuokite šiuos paketus:

* React and React DOM: `npm install react@19.0.0 react-dom@19.0.0`
* React Router DOM: `npm install react-router-dom@6.0.0`
* Supabase JS: `npm install @supabase/supabase-js@^2.0.0`
* Leaflet: `npm install leaflet@^1.9.4`
* React-Leaflet: `npm install react-leaflet@^5.0.0`
* SweetAlert2: `npm install sweetalert2@^11.0.0`

Galiausiai nueikite į https://localhost:55103/ ir svetainė turėtų veikti.

# Registracija ir prisijungimas
Norint prisijungti, spauskite viršutiniame dešiniajame kampe esantį mygtuką. Norint prisijungti, tiesiog įveskite savo paskyros duomenis. Norėdami prisiregistruoti, spauskite „Registruotis". Įveskitę tinkamą el. paštą (formatas - xxx@test.com) ir slaptažodį (formatas - Lab/xx , kur x - skaitmenys) 2 kartus. Paspaudus „Registruotis" turėtumėt matyti langą, kad prisiregistravote teisingai. Taip pat tiek prisijungimo, tiek registracijos languose galima paslėpti ir atslėpti slaptažodžius vedant. Prisijungimo lange galite paspausti „Prisiminti mane" ir įsiminti savo prisijungimo duomenis.

# Paskyros nustatymai
Paspaudę ant viršutiniame dešiniajame kampe esančio mygtuko, matyysite savo duomenis. Slaptažodžio ir el. pašto keisti negalite, tačiau galite keisti arba pridėti kitus duomenis:
* Vardą
* Pavardę
* Telefoną
* Miestą
* Gatvę
* Namo numerį

Taip pat galite atsijungti nuo paskyros bei visam laikui panaikinti paskyrą. Be to yra peržiūrų istorija, kurioje galima rasti tuos skelbimus, kuriuos
galbūt vartotojas pamiršo įsiminti.

# Skelbimo peržiūra

Paspaudus ant skelbimo kortelės galite matyti visą informaciją apie automobilį bei pardavėją. Skelbime matysite tik tuos duomenis, kuriuos nusprendė pateikti pardavėjas. Gali būti rodomi šie duomenys:

* Markė, modelis ir metai
* Kaina
* Pavarų dėžė
* Kuro tipas
* Variklis (galia ir tūris)
* Autobmobilio būklė
* Ar daužtas
* Ar derinama kaina
* Skelbimo įdėjimo data
* Pardavėjo el. paštas
* Rida
* Varantieji ratai
* Durų skaičius
* Sėdimų vietų skaičius
* Kėbulo tipas
* Spalva
* Registracijos numeris
* Būklė
* Tech. apžiūros galiojimo laikas
* Aprašymas
* VIN numeris

Taip pat rodomos automobilio nuotraukos, žemėlapis su pažymėtu miestu, kuriame parduodamas autmobilis, ir kiti pardavėjo skelbimai, į kuriuos galima nueiti. Galima atidaryti galeriją ir peržiūrėti nuotraukas tokiu formatu.

# Skelbimo įdėjimas, redagavimas ir validacija

Tiek pridedant, tiek redaguojant skelbimą, yra atidaroma ta pati forma. Norint pridėti skelbimą, reikia būti prisijungus prie savo paskyros ir paspausti viršuje esantį + mygtuką. Norint redaguoti, reikia eiti į savo skelbimą ir paspausti šalia automobilio pavadinimo esančtį mėlyną mygtuką. Atidarus formą yra privalomi šie duomenys:

* Markė
* Modelis
* Metai
* Kuro tipas
* Pavarų dėžė
* Variklio galia
* Kėbulo tipas
* Būklė
* Daužtumas
* Kaina
* Ar kaina derinama
* Miestas
* Nuotraukos

Jeigu nori, pardavėjas gali pridėti daugiau duomenų. Tačiau daugumai yra pridėta validacija:

* Bent viena nuotrauka
* Rida yra tarp 0 ir 1500000 km
* Variklio tūris tarp 0,5 ir 10 l
* Variklio galia tarp 15 ir 1500 kw
* Durų skaičius tarp 2 ir 6
* Sėdimų vietų skaičius tarp 1 ir 9
* Kaina tarp 100 ir 1000000e
* VIN numeris - 17 simbolių
* Registracijos numeris - tarp 4 ir 10 simbolių.
* Tech apžiūra - 5 metai atgal ir 5 metai į priekį

Taip pat svarbu paminėti, kad metus galima pasirinkti tokius, kuomet vyko autmobilio markės gamyba. Daugumoj laukelių yra padaryti Dropdown listai, todėl pardavėjui pačiam vesti nieko nereikia. Užpildžius duomenis, galima spausti "Įkelti".

# Skelbimo ištrynimas

Norint ištrinti skelbimą, reikia prisijungti į savo paskyrą ir pasirinkti ištrinamą skelbimą. Skelbime prie automobilio pavadinimo yra raudonas mygtukas. Jį paspaudus, yra išmetama patvirtinimo lentelė, kurioje dar galite nutraukti ištrynimą. Tačiau paspaudus "Ištrinti", jūsų skelbimas bus ištrintas.

# Filtravimas

Norint išfiltruoti skelbimus, spauskite viršutiniame kairiajame kampe esantį mygtuką, Atsidarius langui galite nurodyti savo norimus duomenis:

* Markę
* Modelį
* Metų diapazoną
* Kuro tipą
* Pavarų dėžę
* Variklio galios diapazoną
* Durų skaičiaus diapazoną
* Sėdimų vietų skaičiaus diapazoną
* Kėbulo tipą
* Spalvą
* Būklę
* Daužtumą
* Kainos diapazoną

Paspaudus „Taikyti filtrus", lentelė užsidaro ir matomi tik filtrus atitinkantys skelbimai. Norint išvalyti filtrus, vėl atidarykit šia lentelę ir paspauskite „Išvalyti filtrus".

# Rūšiavimas

Norint rūšiuoti skelbimus, spauskite viršutiniame kairiajame kampe esantį mygtuką, Atsidarius langui galite pasirinkti norimą rūšiavimą:

* Pagal kainą
* Pagal sukūrimo datą
* Pagal markę
* Pagal metus

Paspaudus „Taikyti", lentelė užsidaro ir matomi pagal norimą rūšiavimą būdą surikiuoti duomenys. Kiekvieną rūšiavimą galiam vykdyti tiek žemėjančią, tiek didėjančia tvarka. Norint pašalinti rūšiavimą, vėl atidarykit šia lentelę ir paspauskite „Išvalyti rūšiavimą".

# Paieška

Paieška veikia paprastai - yra tikrinama ar skelbimo duomenys sutampa su paieškos duomenimis. Tikrinami duomenys:

* Markė
* Modelis
* Aprašymas
* Spalva
* VIN numeris
* Kuro tipas
* Kėbulo tipas
* Būklė
* Varantieji ratai
* Registracijos numeris
* Metai

# Įsiminimas

Kiekvieną skelbimą vartotojui galima įsiminti. Norint tą padaryti, reikia paspausti juodą širdelę. Ji randas Home puslapyje and pačio skelbimo nuotraukos arba skelbimo peržiūros puslapyje prie automobilio pavadinimo.

Įsimintus skelbimus galima rasti navigacijoje paspaudus juodą širdelę.