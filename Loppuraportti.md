# Ohjelmistotuotantoprojektin loppuraportti

## Ryhmän jäsenet

- Emil Karlsson
- Jonni Tukkimies
- Matti Averio
- Jasse Merivirta
- Emil Visuri

## Projektinhallinta

Projekti toteutettiin ketterän kehityksen periaatteilla neljän sprintin aikana.
Projektinhallintaan käytettiin GitHub Projectsia, joka osoittautui varsin toimivaksi ratkaisuksi. Projektissa oli backlog-, task-list- ja board-näkymät, joiden avulla sprinttien etenemistä oli helppo seurata. Analytiikkasivu näytti jäljellä olevan arvioidun työajan. Tämä visualisointi auttoi pysymään ajan tasalla viikon hommien tilasta.

## Keskeiset havainnot ja opit

### Aikataulu ja suunnittelu

Tehtävien aikavaatimusten estimointi osoittautui vaikeaksi, ja toteutuksiin kului yleensä ennakoitua enemmän aikaa.
Huolellisen suunnittelun merkitys korostui projektin edetessä - liian nopeasti toteutetut ja kovakoodatut ratkaisut aiheuttivat myöhemmin ongelmia.
User Story -tehtävien siirtäminen suosiolla seuraavalle viikolle ajoissa osoittautui hyväksi käytännöksi projektin hallinnassa.

### Tiimityöskentely ja kommunikaatio

Live-työskentelysessiot osoittautuivat erittäin tehokkaiksi sekä suunnittelussa että ongelmanratkaisussa verrattuna etätyöskentelyyn.
Työaikakirjanpito sen sijaan tuntui turhalta, joten jätimme se pois viimeisellä viikolla. Luottamus on parempi strategia kuin raportointi.

Projektin alussa ilmeni hieman päällekkäistä työtä, kun kaksi tiimiläistä työsti samaa tehtävää. Sorruimme myös jonkin verran deadline-vetoisuuteen. Asiakastapaamisen jälkeen hengähdettiin ja asiat etenivät usein vasta muutama päivä ennen deadlinea, mikä saattoi laskea koodin laatua.
Kommunikaatiokäytäntöjä kehitettiin kuitenkin aktiivisesti projektin aikana. Siiloutumista vastaan kannattaa ja voi taistella.

### Versionhallinta

Teimme joitain versionhallintaan liittyviä havaintoja.
Main-haaran suojaaminen ja pull requestien käyttö ovat koodin laadunvalvonnan kannalta hyviä tekniikoita.
Pitkään elävät feature-branchit aiheuttivat muutaman isomman merge-konfliktin, minkä vuoksi branchien pitäminen lyhytikäisinä todettiin järkeväksi.
Huomasimme myös, että Force push -komennon käyttöä tulee välttää, vaikka tietäisikin mitä on tekemässä. Yksi hieman mysteeriksi jäänyt Githubin force push -ongelma saatiin nimittäin aikaiseksi, demoa edeltävänä iltana tietenkin. Jostain syystä yhteen branchiin hallitusti tehty force push puski samaan aikaan (yhdellä komennolla) toisen branchin ajassa taaksepäin. Tästä onneksi selvittiin pienellä Googlailulla. Tuntui myös, että ryhmä hioitui kasaan pienestä vastoinkäymisestä.

### Muita kohdattuja ongelmia:

Robot-testit alkoivat CI:ssä toimia epäluotettavasti. Ratkaisimme ongelman lisäämällä pienen viiveen myös CI:n testeille.

Github organisaation ilmaisversiossa ei saa kaavioihin analytiikkaa ajan funktiona. Siksi sprint burndown-diagnostiikan sai näkymään vain sen hetkisen tilanteen mukaan, ei siis historiaa tai ennustusta. Parempaa näkymää varten sprint burndown olisi pitänyt rakentaa Excelissä, tai vastaavassa, mikä olisi tarkoittanut kaikkien taskien jatkuvaa manuaalista kopioimista. Ratkaisimme ongelman päättämällä jättää hienostuneen burndown-kaavion tekemättä ja hyväksyä pistesakon. Toteutimme diagnostikkan taskeissa jäljellä olevasta ajasta Projectsin Diagnostics näkymässä niin hyvin kuin sen pystyi, eli diagnostics-sivu näytti sen hetkisen jäljellä olevan arvioidun työajan nykyiselle sprintille.

Pylinttiin säätämämme fail-raja 9.0 oli ehkä vähän alhainen, linttaus meinasi välillä kiireessä unohtua.

Tietokannan testaus jäi myös mysteeriksi. Ratkaisimme asian Mock-testaamalla hieman pinnallisesti Backendin ReferenceRepositorya.

## Mikä sujui hyvin?

Meillä oli alusta asti projekti kasassa, olimme valmistautuneet hyvin nollasprintissä: organisaatio ja Github project oli heti ensimmäisen viikon alussa jo käytössä. Osasimme aika hyvin priorisoida tekemistä: heti kun alkoi näyttää siltä, ettei kaikkea saada tehtyä, siirsimme suosiolla jonkin storyn seuraavalle viikolle. Pidimme huolta, että saamme joka sprintiin storyja DoDin mukaisesti tehtyä.
Kaikki osallistuivat tekemiseen, eikä meillä ollut mitään konflikteja.

## Mitä opimme?

Tärkeimmät opit:

- Projektinhallintaan kannattaakin panostaa
- Kommunikaatio on avain
- Ryhmällä tekeminen on hidasta, mutta koodin laadun kannalta on kyllä erittäin edullista, että toinen tuore silmäpari tarkistaa ratkaisuja.

Projekti tarjosi arvokkaita oppeja sekä teknisestä toteutuksesta että tiimityöskentelystä.