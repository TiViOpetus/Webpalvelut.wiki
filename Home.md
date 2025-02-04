# Sähköinen asiointipalvelu
Yritys myy ja markkinoi sähköisiä paikkatietopalveluita. Niitä tuotetaan useilla eri tekniikoilla. Yhteistä niille on se, että asiakas käyttää niitä selaimen avulla. Palveluihin päästään yrityksen web-sivustolta. Palveluita tuottavat palvelimet halutaan suojata suoralta käytöltä. Asiakkaat eivät koskaan pääse niihin internetistä käsin. Liikenne sallitaan ainoastaan edustapalvelimena toimivalle **NGINX**-web-palvelimelle.

## NGINX-palvelin
Palvelin luodaan **HyperV**-virtuaalikoneelle, jonka käyttöjärjestelmänä on **Debian 12**.

Virtuaalikoneen asetusten yhteenveto;
```
Name: DebianNginx
Generation: Generation 2
Memory: 4096 MB
Network: NatSwitch
Hard Disk: D:\Hyper-V\DebianNginx.vhdx (VHDX, dynamically expanding)
Operating System: Will be installed from M:\lnx\Debian\debian-12.9.0-amd64-netinst.iso
```
Koneelle määriteltiin kiinteä IP-osoite `192.168.222.70/24`. Muut asetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
Reititin | 192.168.222.1
DNS-palvelin 1 | 10.66.0.2
DNS-palvelin 2 | 10.66.0.3
konenimi (host) | webdeb
verkko (network) | spatial.intra
pääkäyttäjän salasana | Q2werty
ensimmäinen käyttäjä | mikav
ensimmäisen käyttäjän salasana | Q2werty

Koneen palveluihin lisättiin **SSH**-palvelin. Muutoin asennus tehtiin oletusasetuksin.

Koneen asennuksen jälkeen lisättiin ensimmäinen käyttäjä sudoers-ryhmään:

```shell
su -
adduser mikav sudo

```

Lisäyksen voi tehdä Debian 12 versiossa useilla eri tavoilla ks. https://itslinuxguide.com/add-users-sudoers-file-debian/

### NGINX-palvelun asennus

Web-palvelu asennetaan seuraavioa komentoja käyttämällä
```shell
apt update
apt install nginx
systemctl enable nginx
```
Viimeinen komento tekee web-palvelimesta automaattisesti käynnistyvän. `systemctl`-komennoilla käynnistetään ja sammutetaan palveluita:

* `systemctl status nginx` näyttää palvelimen tilan ja sen käyttämät resurssit
* `systemctl  stop nginx` pysäyttää palvelimen
* `systemctl start nginx` käynnistää palvelimen
* `systemctl restart nginx` käynnistää palvelimen uudelleen. Käytetään päivitysten yhteydessä.

### Webmin-hallinta
Sivujen päivittämistä ja tiedostojen siirtoa helpottamaan asennettiin **Webmin**-sovellus:

```shell
apt install curl
curl -o setup-repos.sh https://raw.githubusercontent.com/webmin/webmin/master/setup-repos.sh
sh setup-repos.sh
apt-get install --install-recommends webmin usermin
systemctl enable webmin
```

Webmin-palveluun päästään todellisen koneen selaimella osoitteessa `http://192.168.222.70:10000`. Palveluun voi kirjautua pääkäyttötunnuksella `root`. Työkalun avulla voidaan suorittaa palvelimen pääkäyttöön liittyvät tehtävät graafisesta käyttöliittymästä käsin. Web-sivujen päivitykseen voidaan käyttää ohjelman `Tools`-ryhmästä löytyvää `File Manager`-työkalua. NGINX-palvelimen sivut sijaitsevat hakemistossa `var/www/html`. Alkuperäisen `index.nginx-debian.html`-tiedoston voi nimetä uudelleen esim. `old.index.nginx-debian.html`, jolloin sitä ei enää käsitellä aloitussivuna. Tämän jälkeen kansioon tuodaan uusi aloitussivu `index.html` ja kansio `assets`, jossa on mm. sivuston kuvat. Lataus tehdään `File`-alasvetovalikon toiminnolla `Upload`. Kansioiden latauksessa on rastitettava valintaruutu `Directory Upload`

![image](https://github.com/user-attachments/assets/19ebcb11-6ee9-4f58-bf90-b62522571b93)
