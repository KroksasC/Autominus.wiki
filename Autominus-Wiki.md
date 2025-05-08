# Sveiki atvykę į mūsų projektą „Autominus“!
Tai internetinė svetainė, kurioje galite patogiai pirkti arba parduoti automobilius.

Vos tik atidarę puslapį, iškart matysite visus pateiktus automobilių skelbimus. Kiekvienas skelbimas rodo pagrindinę informaciją apie automobilį. Jei paspausite ant pasirinkto skelbimo, pamatysite daugiau detalių – tiek apie patį automobilį, tiek apie jo pardavėją.

Jeigu norite patys įkelti skelbimą, jį redaguoti ar ištrinti – pirmiausia reikės prisijungti prie paskyros arba susikurti naują.

Svetainėje taip pat galite:

* Ieškoti automobilių pagal pavadinimą ar kitus kriterijus,

* Filtruoti skelbimus pagal kainą, metus, kuro tipą ir pan.,

* Rūšiuoti rezultatus pagal norimus parametrus – pavyzdžiui, nuo naujausių arba nuo pigiausių.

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

Taip pat galite atsijungti nuo paskyros bei visam laikui panaikinti paskyrą.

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

Taip pat rodomos automobilio nuotraukos, žemėlapis su pažymėtu miestu, kuriame parduodamas autmobilis, ir kiti pardavėjo skelbimai, į kuriuos galima nueiti.

# Skelbimo įdėjimas, redagavimas ir validacija
# Skelbimo ištrynimas
# Filtravimas
# Rūšiavimas
# Paieška