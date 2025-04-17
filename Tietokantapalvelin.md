# PostgreSQL
Web-palvelimen taustapalveluiden tuottamiseen tarvitaan tietokantapalvelin. **PostgreSQL** ja sen **PostGIS**-laajennus ovat useimpien paikkatietoja tarjoavien sovellusten taustalla. PostgreSQL-palvelimen voi asentaa Webmin-hallintasovelluksen avulla. Ainoastaan pääkäyttäjän salasana pitää määritellä erikseen joko komentoriviltä tai Usermin-työkalulla.

Palvelimen asennus käynnistetään avaamalla `Un-used Modules` ja valitsemalla sieltä PostgreSQL Server. Asennuksen jälkeen lisätään vielä mahdolliset puuttuvat `Perl`-moduulit, jos asennus ilmoittaa niiden puuttuvan. Ilmoituskentässä on painike, joka suorittaa niiden asennuksen.

Tämän jälkeen annetaan pääkäyttötunnukselle `postgres` salasanaksi esim. `Q2werty` ja tallennetaan käyttäjätiedot. Ulkopuoliset yhteydet sallitaan `Allowed Hosts`-painikkeella lisäämällä  verkko 192.168.222.0/24 sallittujen koneiden listaan. 

![image](https://github.com/user-attachments/assets/32c28f0d-8460-42dd-ac88-f527e143c6d9)

Kaikkikäyttäjät pääsevät näistä osoitteista kaikkiin tietokantoihin ja salasanat salakirjoitetaan MD5-algoritmilla (Message Digest version 5). Tämä luo rivin `host all all 192.168.222.0/24 md5` tiedostoon `pg_hba.conf`. PostgreSQL v. 15 ei kuitenkaan kuuntele oletuksena muita verkkokortteja kuin `127.0.0.1`-korttia. Jos halutaan, että kone kuuntelee kaikkia verkkokortteja lisätään rivi `listen_addresses = '*'` tiedostoon `postgresql.conf`. Debian-asennuksessa tiedosto löytyy `/etc/postgresql/15/main`-hakemistosta.

Kun `.conf`-tiedostoja on muokattu, palvelin on käynnistettävä uudelleen Webminin stop ja start-painikkeiden avulla tai annettava komentoriviltä komento `systemctl restart postgresql`.

# Hallintatyökalujen asentaminen
Windows-työasemaan asennetaan **PG Admin 4** -ohjelma [Pg Admin org:n sivuilta](https://www.pgadmin.org/download/pgadmin-4-windows/). Jos koneessa on ennestään hallintaohjelma, se kannattaa poistaa kokonaisuudessaan ennen uuden version asentamista. Tietokantojen suunnittelua varten asennetaan **SQL Power Architect** -sovellus [Best of BI:n sivuilta](https://bestofbi.com/products/sql-power-architect-data-modeling/). Koska itse palvelin on asennettu Debian-alustalle, tarvitaan Windows-ajurit. **Java Database Connector (JDBC)** ajurit mahdollistavat SQL Power Architect -sovelluksen ja **DBeaver** -monitietokantasovelluksen käyttämisen. Ajurit ladataan [Postgresql.org:n sivuilta](https://jdbc.postgresql.org/download/).

## PG Admin
PG Admin on ilmainen hallintatyökalu PostgreSQL-tietokantapalvelinten ylläpitoon. Sovelluksessa on runsaasti virheitä ja siitä syystä sitä kannattaa päivittää aina, kun ohjelma ilmoittaa uudesta päivityksestä. Tietokantayhteyden määrittely näyttää seuraavalta:

![image](https://github.com/user-attachments/assets/6893b179-7156-4390-9461-897d79b679b8)

Hallintaohjelma piilottaa hakemistopuun oletuksena. Sitä tarvitaan kuitenkin kyselyissä tietokantaobjektien tuomisessa kyselyikkunaan. Sen saa näkyviin muuttamalla asetuksia: `File - Preferences - Miscellaneous - User Interface - Layout - Classic`.

## SQL Power Architect
Sovellukseen on alussa lisättävä JDBC-ajurit. Ajurit lisätään `.jar`-tiedostoina. Lisäysta tapahtuu valikkoriviltä `Connections - Connection Manager - JDBC Drivers`. Ajureiden lisäyksen jälkeen luodaan yhteys tietokantapalvelimeen Connection Manager -työkalulla:

![image](https://github.com/user-attachments/assets/78aaa4d0-8418-4524-9829-732bee5ed8c5)

Yhteyden luomisen jälkeen on aina syytä testata yhteyden toiminta `Test Connection` -painikkeella. JDBC-ajurit löytyvät [Postgresql.org:n sivuilta](https://jdbc.postgresql.org/download/). Jos tietokantapalvelin asennetaan **Windows-alustalle** ajurit asennetaan palvelimen asennusohjelman ** Stack Builder** avulla. Jos asennusohjelmaa ei käytetä ajurit on asennettava käsin. Ajurien latauslikit ilmenevät seuraavasta taulukosta:

| Ajuri | Latausosoite |
|---|---|
Java Database Connector (JDBC) | https://jdbc.postgresql.org/download/
.net (npgsql) | https://github.com/npgsql/npgsql/releases
Open Database Connector (ODBC) | https://www.postgresql.org/ftp/odbc/releases/

## DBeaver
Yhteys tietokantaan luodaan painikevalikon "töpseli"-painikkeen avulla. Tietokannan tyypiksi valitaan PostgreSQL ja annetaan tietokannan yhteystiedot:

![image](https://github.com/user-attachments/assets/683c8a7a-a115-4818-b9d5-e5504feb205f)

Valitsemalla `Show all databases`-ruudun yhteys näyttää palvelimen kaikki tietokannat. Yhteyden toiminta varmistetaan `Test Connection` -painikkeella.

## Käyttöoikeudet
Tietokantoihin liittyviä käyttöoikeuksia voidaan määritellä sekä komentopohjaisesti että PG Admin ja DBeaver -sovelluksien graafisista käyttöliittymistä. PostgreSQL:n käyttäjähallinta on erittäin pelkistetty. Käyttäjästä ja käyttäjäryhmästä käytetään termiä **rooli** (role). Jos roolin avulla voi kirjautua, kyseessä on käyttäjätunnus (user, login). Jos roolilla ei ole kirjautumisominaisuutta se on ryhmä.

![image](https://github.com/user-attachments/assets/6e6c0e28-8a98-4037-9118-538f01f87b1f)

Kuvan yläosassa olevat oikeudet mahdollistavat pääkäyttöoikeuksien antamisen (Super User). Create Role -oikeuden omaava käyttäjä voi tehdä uusia käyttäjtunnuksia ja ryhmiä. Create Database -oikeuden omaava käyttäjä voi luoda itse omia tietokantoja palvelimelle. Tietokannan luoja on ns. `OWNER`, jolla on tietokantaan täydet oikeudet. Replication-oikeuden omaava käyttäjä voi tehdä tietokannasta kopioita toiselle tietokantapalvelimelle. Yleensä tämä oikeus antaa myös oikeuden tehdä varmuuskopiointa tietokannasta. Bypass RLS -oikeus mahdollistaa rivikohtaisten (Row Level Security) käyttöoikeusasetusten ohittamisen.

Sekä käyttäjälle että ryhmälle voidaan määritellä käyttöoikeuksia eri tietokantaobjekteihin. Oikeudet ilmenevät seuraavasta taulukosta:

| Nimitys | Oikeus |
|---|---|
`SELECT` | Lukea tiedot 
`USAGE` | Proseduurien ja funktioiden suoritus
`INSERT` | Lisätä tietoa
`UPDATE` | Muokata tietoja
`DELETE` | Poistaa tietoja
`TRUNCATE` | Poistaa kaikki tiedot
`CREATE` | Luoda tietokantobjekteja
`GRANT` | Myöntää oikeuksia
`REFERENCES` | Määritellä relaatioviittauksia
`TRIGGER` | Käyttää liipaisimia 

> :bulb: Termi `TRUNCATE` voi virheilmoituksissa myös tarkoittaa sitä, että syötetty tieto ei mahdu sille varattuun tilaan taulussa. Truncate -> katkaista.

Käyttöoikeudet kannattaa ensisijaisesti määritellä käyttäjäryhmille (rooleille, joilla ei ole Can Login -oikeutta) ja liittää sitten yksittäiset käyttäjät näihin ryhmiin. DBeaver ei kuitenkaan tarjoa mahdollisuutta käyttäjien ryhmään lisäämiseen, vaan se on tehtävä PGAdmin-sovelluksessa.

![image](https://github.com/user-attachments/assets/1f9541bb-69e3-4533-8966-a95593070a86)

Jos käyttäjä on jo luotu DBeaver-ohjelmassa, käyttäjätunnus avataan PGAdmin-sovelluksessa ja sitä päästään muokkaamaan valitsemalla ominaisuudet (properies) hiiren 2-painikkeella. Ryhmäjäsenyydet ovat muokattavissa **Membership**-välilehdessä.

### Harjoitus
Laiterekisteriä käyttävät sekä organisaation tietotekniset palvelut, johto ja taloushallinto. Luo ryhmät näitä osastoja varten. Tarvittavat käyttöoikeudet ilmenevät seuraavasta taulukosta:

| Rooli | Kohde | Oikeudet |
|---|---|---|
Tietotekniset palvelut | Kaikki taulut | RWM
Johto | Kaikki taulut| R
Taloushallinto | Laite-taulu, Laitetyyppi-taulu | R
Liisa Lipevä | Kaikki taulut | RD

Oikeuslyhenteet:
* R (Read) lukuoikeus
* W (Write) tallennusoikeus
* M (Modify) muokkausoikeus
* D (Delete) poisto-oikeus

Joissakin yhteyksissä käytetään myös lyhennettä CRUD, jossa C on Create (luonti), R Read (luku), U Update (päivitys/muokkaus), D Delete (poisto).

Luo seuraavat käyttäjät:

| Käyttäjä | Ryhmät joihin kuuluu |
|---|---|
Jakke Jäynä | Tietotekniset palvelut
Calle Keckelberg | Tietotekniset palvelut, Johto
Harri Herkkäusko | Johto
Assi Kalma | Taloushallinto, Johto
Tuittu Kiukkunen | Taloushallinto
Liisa Lipevä | Osastosihteerit, Tietotekniset palvelut



