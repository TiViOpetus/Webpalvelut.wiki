# Ylläpitäjän tiedostojen siirto
Ylläpitäjä ei yleensä ole IT-ammattilainen, jolloin Webmin saattaa olla liian monimutkainen sovellus. Sivujen siirtoa varten asennettiin SFTP-palvelin.

Suojattu FTP-siirto (File Transfer Prototocol) SFTP edellyttää SSH-palvelun asentamisen. Se on asennettu koneeseen perusasennuksen yhteydessä. Jos asennus puuttuu, katso https://www.linuxtechi.com/setup-sftp-server-on-debian/. Asennuksen voi varmistaa komennolla `systemctl status sshd`.

## FTP-ryhmä ja käyttäjätunnus

FTP-palvelimen käyttöoikeuksien määrittely helpottuu, kun ne annetaan ryhmälle. Ryhmän voi luoda esim. seuraavasti: `groupadd contentcreators`.

Seuraavaksi luodaan käyttäjätunnus ja liitetään se tähän ryhmään. Tyypillisesti käyttäjä ainoastaan siirtää tiedotoja omalta työasemaltaan palvelimelle, jolloin hänelle luodaan tunnus, jolla ei voi kirjautua suoraan palvelimelle:

`useradd -m -G contentcreators -s /usr/sbin/nologin creator1`. Seuraavaksi määritellään salasana ko. käyttäjälle komellolla `passwd creator1` ja annetaan salasanaksi Q2werty