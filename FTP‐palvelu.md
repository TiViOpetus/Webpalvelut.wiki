# Ylläpitäjän tiedostojen siirto
Ylläpitäjä ei yleensä ole IT-ammattilainen, jolloin Webmin saattaa olla liian monimutkainen sovellus. Sivujen siirtoa varten asennettiin SFTP-palvelin.

Suojattu FTP-siirto (File Transfer Prototocol) SFTP edellyttää SSH-palvelun asentamisen. Se on asennettu koneeseen perusasennuksen yhteydessä. Jos asennus puuttuu, katso https://www.linuxtechi.com/setup-sftp-server-on-debian/. Asennuksen voi varmistaa komennolla `systemctl status sshd`.

## FTP-ryhmä ja käyttäjätunnus

FTP-palvelimen käyttöoikeuksien määrittely helpottuu, kun ne annetaan ryhmälle. Ryhmän voi luoda esim. seuraavasti: `groupadd contentcreators`.

Seuraavaksi luodaan käyttäjätunnus ja liitetään se tähän ryhmään. Tyypillisesti käyttäjä ainoastaan siirtää tiedotoja omalta työasemaltaan palvelimelle, jolloin hänelle luodaan tunnus, jolla ei voi kirjautua suoraan palvelimelle:

`useradd -m -G contentcreators -s /usr/sbin/nologin creator1`. Seuraavaksi määritellään salasana ko. käyttäjälle komellolla `passwd creator1` ja annetaan salasanaksi Q2werty.

Seuraavaksi muokataan asetustiedosto komennolla `nano /etc/ssh/sshd_config`. Tiedostoon tehdään seuraavat lisäykset:

```shell
# Add group contentcreators to settings
Match Group contentcreators

# Restrict commands to SFTP  only
ForceCommand internal-sftp
# Allow client to pass locale environment variables
AcceptEnv LANG LC_*

# override default of no subsystems
#Subsystem      sftp    /usr/lib/openssh/sftp-server
Subsystem sftp internal-sftp
# Example of overriding settings on a per-user basis
#Match User anoncvs
#       X11Forwarding no
#       AllowTcpForwarding no
#       PermitTTY no
#       ForceCommand cvs server

# Add group contentcreators to settings
Match Group contentcreators

# Restrict commands to SFTP  only
ForceCommand internal-sftp

```
WinSCP:ssä on bugi, joka saattaa estää tilin käyttämisen. Silloin muutetaan käyttäjän asetuksia seuraavasti:

![image](https://github.com/user-attachments/assets/09b1524d-38ae-4ae2-b362-f2f3fd0eed68)


