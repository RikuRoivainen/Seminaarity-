# Seminaarityo
Tämä repository sisältää README-tiedoston, joka on raportti tekemistäni LeetCode-haasteista.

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

## Tehtävä 4 - 

### Tehtävänanto
Tehtävänä on löytää kahden valmiiksi lajitellun taulukon yhteinen mediaani ilman niiden yhdistämistä, ja tehdä se tehokkaasti aikavaativuudella O(log(m+n)). Aikavaativuutta ei ole käsitelty aikaisemmin opinnoissani.
