# Seminaarityo
Tämä repository sisältää README-tiedoston, joka on raportti tekemistäni LeetCode-haasteista. Tämä toimii seminaarityönä omalta osaltani, koska koin oman TypeScript-osaamiseni olevan sellaisella tasolla, että ajankäytön kanssa paras ratkaisu on tehdä haasteita, joka oli myös yksi mahdollinen seminaaritehtävä. Toivottavasti tämä riittää arvosanan saantiin kaikkien kurssin palautettavien tehtävien kanssa!

## Tehtävä 1 - Two Sum

### Tehtävänanto
Two Sum -tehtävässä piti löytää taulukosta kaksi lukua, joiden summa on annettu `target`, ja palauttaa niiden indeksit siten, ettei samaa alkiota käytetä kahdesti.
### Opit tehtävästä
Tehtävä opettaa tehokasta algoritmista ajattelua, sillä helposti ymmärrettävä bruteforce-ratkaisu (O(n²)) ja Map-pohjainen tehokas ratkaisun (O(n)) ovat hyvin eritehoisia nopeauden suhteen. Tehtävässä oppi myös muistirakenteiden hyödyntämistä.

## Tehtävä 2 - Add Two Numbers

### Tehtävänanto
Tehtävässä piti laskea yhteen kaksi käänteisessä järjestyksessä esitettyä linkitettyä listaa, jotka kuvaavat kokonaislukuja, ja palauttaa summan samassa muodossa linkitettynä listana.
### Opit tehtävästä
Tehtävä opettaa linkitettyjen listojen käsittelyä, kantoluvun (carry) hallintaa sekä listan rakentamista askel askeleelta. Tässä tehtävässä haastavinta oli päästä liikeelle ja ratkaisun keksimiseen joutui käyttämään tekoälyä.

## Tehtävä 3 - Longest Substring Without Repeating Characters

### Tehtävänanto
Tehtävänä on löytää merkkijonosta pisimmän alimerkkijonon pituus, jossa yksikään merkki ei toistu, ja jossa merkit ovat peräkkäin-
### Opit tehtävästä
Tehtävä opetti käyttämään **liukuvaa ikkunaa (sliding window)**, jossa merkkijonoa käydään läpi tehokkaasti niin, ettei samaa merkkiä sallita kahdesti ikkunan sisällä. Kaikki alimerkkijonot eivät vaadi uudelleenlaskentaa, vaan jo kerättyä tietoa voidaan hyödyntää älykkäästi siirtämällä ikkunoita.

## Tehtävä 4 - Median of Two Sorted Arrays

### Tehtävänanto
Tehtävänä on löytää kahden valmiiksi lajitellun taulukon yhteinen mediaani ilman niiden yhdistämistä, ja tehdä se tehokkaasti aikavaativuudella O(log(m+n)). Aikavaativuutta ei ole käsitelty aikaisemmin opinnoissani.
### Opit tehtävästä
Perinteinen ratkaisu olisi yhdistää taulukot ja laskea mediaani valmiista listasta. Tämä toimii, mutta on hidas (O(m+n)) ja käyttää turhaan muistia. Perinteinen ratkaisu tulee tietenkin ensimmäisenä tehtåävää ratkaistessa itselleni mieleen, mutta algoritmistä ajattelua hyödyntämällä koodista saa erittäin tehokkaan. 

## Tehtävä 5 - Longest Palindromic Substring

### Tehtävänanto
Tehtävässä piti löytää annetusta merkkijonosta pisin alimerkkijono, joka on palindromi (luetaan samoin vasemmalta ja oikealta).
### Opit tehtävästä
Tehtävää voi jälleen ratkaista kahta tapaa käyttäen. Ensimmäinen mieleen tuleva tapa on tarkastaa kaikki mahdolliset alimerkkijonot, mutta se on tietenkin erittäin hidasta ja tehotonta varsinkin pitkien merkkijonojen kanssa. Tehtävässä voi kuitenkin käyttää algoritmiä, jossa jokainen merkki toimii mahdollisena palindromin keskuksena ja palindromia laajennetaan ulospäin vain niin kauan kuin merkit ovat symmetriset, mikä vähentää huomattavasti turhaa tarkastelua ja tekee ratkaisusta huomattavasti tehokkaamman.

## Tehtävä 6 - Zigzag Conversion

### Tehtävänanto
Tehtävänä oli muuntaa merkkijono zigzag-muotoon annetulle rivimäärälle ja lukea se lopuksi rivi kerrallaan. Merkit kirjoitetaan siksak-kuviona alas ja ylös rivejä pitkin, ja lopputulos muodostetaan yhdistämällä rivit. Tehtävänanto oli hyvin erikoinen ja sen sisäistäminen vaati aikaa. 
### Opit tehtävästä
Tehtävä opetti, että visuaalisesti monimutkainen rakenne voidaan ratkaista yksinkertaisesti simuloimalla liikettä (ylös–alas) ilman raskasta 2D-rakennetta. Lisäksi opin hallitsemaan tilaa (nykyinen rivi ja suunta) ja ohjaamaan logiikkaa niiden avulla.

## Tehtävä 7 - Reverse Integer

### Tehtävänanto
Tehtävässä annettu 32-bittinen kokonaisluku piti kääntää nurinpäin (esim. 123 → 321, -456 → -654) ja palauttaa 0, jos tulos ylittää sallitun 32-bittisen kokonaisluvun rajan.
### Opit tehtävästä
Tehtävä opetti, miten lukua voidaan käsitellä merkkijonona turvallisesti ja selkeästi sekä miten etumerkki ja etunollat huomioidaan oikein. Lisäksi opin tarkistamaan 32-bittisen kokonaisluvun rajat ennen tuloksen palauttamista.

## Tehtävä 8 - String to Integer (atoi)
### Tehtävänanto
Merkkijono piti muuntaa 32-bittiseksi kokonaisluvuksi noudattaen tarkkoja sääntöjä: alun välilyönnit ohitetaan, etumerkki tunnistetaan, numeroita luetaan kunnes vastaan tulee ei-numero ja tulos rajataan sallitulle arvoalueelle.
### Opit tehtävästä
Tehtävä opetti systemaattista merkkijonon parsintaa askel askeleelta sekä sen, miten syötteen käsittely ja validointi kannattaa tehdä hallitusti. Opin myös, miten ylivuoto estetään ennakoivasti tarkistamalla raja-arvot ennen uuden numeron lisäämistä tulokseen. Atoi oli itselleni uusi termi. Vaikeinta oli kaikkien sääntöjen muistaminen oikeassa järjestyksessä (välilyönnit -> etumerkki -> numerot -> rajaus) sekä ylivuodon logiikan ymmärtäminen, miksi se täytyy tarkistaa jo laskemisen aikana eikä vasta lopussa.

## Tehtävä 9 - Palindrome Number
### Tehtävänanto
Annetusta kokonaisluvusta piti tarkistaa, onko se palindromi, eli luetaanko se samoin vasemmalta oikealle ja oikealta vasemmalle.
### Opit tehtävästä
Tehtävä opetti palindromin perusidean sekä kaksi lähestymistapaa: helpon merkkijonopohjaisen ratkaisun ja tehokkaamman matemaattisen ratkaisun, jossa lukua käsitellään ilman merkkijonoja. Samalla opin vertailemaan suoraviivaisen ja algoritmisesti optimoidun ratkaisun eroja. Luonnollisesti ensin ajatukseni oli ratkaista tehtävä helpomman kautta, mutta vinkkejä tekoälyltä kysyttäessä tehokkaammasta tavasta löytyi myös nopeampi tyyli.

## Tehtävä 10 - Regular Expression Matching
### Tehtävänanto
Tehtävänä oli toteuttaa oma säännöllisten lausekkeiden vastaavuusfunktio, joka tukee merkkejä `.` (mikä tahansa merkki) ja `*` (nolla tai useampi edeltävä merkki) siten, että koko merkkijonon täytyy täsmätä patterniin.
### Opit tehtävästä
Tehtävä opetti ymmärtämään, miten regex-toiminta perustuu vaihtoehtoisiin polkuihin ja tiloihin. Opin kaksi lähestymistapaa: brute force -rekursion, joka testaa kaikki mahdollisuudet, sekä dynaamisen ohjelmoinnin (DP), joka tallentaa välitulokset ja estää turhan toistolaskennan. Tämä havainnollisti selvästi, miten oikea algoritmi voi muuttaa erittäin hitaan ratkaisun tehokkaaksi.
