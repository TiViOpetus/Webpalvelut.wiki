# PostgreSQL
Web-palvelimen taustapalveluiden tuottamiseen tarvitaan tietokantapalvelin. **PostgreSQL** ja sen **PostGIS**-laajennus ovat useimpien paikkatietoja tarjoavien sovellusten taustalla. PostgreSQL-palvelimen voi asentaa Webmin-hallintasovelluksen avulla. Ainoastaan pääkäyttäjän salasana pitää määritellä erikseen joko komentoriviltä tai Usermin-työkalulla.

Palvelimen asennus käynnistetään avaamalla `Un-used Modules` ja valitsemalla sieltä PostgreSQL Server. Asennuksen jälkeen lisätään vielä mahdolliset puuttuvat `Perl`-moduulit, jos asennus ilmoittaa niiden puuttuvan. Ilmoituskentässä on painike, joka suorittaa niiden asennuksen.

Tämän jälkeen annetaan pääkäyttötunnukselle `postgres` salasanaksi esim. `Q2werty` ja tallennetaan käyttäjätiedot. Ulkopuoliset yhteydet sallitaan `Allowed Hosts`-painikkeella lisäämällä  verkko 192.168.222.0/24 sallittujen koneiden listaan. 

![image](https://github.com/user-attachments/assets/32c28f0d-8460-42dd-ac88-f527e143c6d9)

Kaikkikäyttäjät pääsevät näistä osoitteista kaikkiin tietokantoihin ja salasanat salakirjoitetaan MD5-algoritmilla (Message Digest version 5). Tämä luo rivin `host all all 192.168.222.0/24 md5` tiedostoon `pg_hba.conf`. PostgreSQL v. 15 ei kuitenkaan kuuntele oletuksena muita verkkokortteja kuin `127.0.0.1`-korttia. Jos halutaan, että kone kuuntelee kaikkia verkkokortteja lisätään rivi `listen_addresses = '*'` tiedostoon `postgresql.conf`. Debian-asennuksessa tiedosto löytyy `/etc/postgresql/15/main`-hakemistosta.

Kun `.conf`-tiedostoja on muokattu, palvelin on käynnistettävä uudelleen Webminin stop ja start-painikkeiden avulla tai annettava komentoriviltä komento `systemctl restart postgresql`.