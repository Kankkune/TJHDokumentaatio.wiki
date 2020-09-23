# Käyttöjärjestelmä
Käyttöjärjestelmäksi asennettiin CentOS 8 64bit (CentOS-8.1.1911-x86_64-dvd1.iso)

## Hallintasovellukset

Palveluiden ja konfiguraatioiden hallintaa varten asennettiin `Webmin`-sovellus.

Webmin-repositorion määrittely komennolla `nano /etc/yum.repos.d/webmin.repo`. Tiedostoon lisättiin seuraavat rivit : 

```
[Webmin]
name=Webmin Distribution Neutral
mirrorlist=https://download.webmin.com/download/yum/mirrorlist
enabled=1
```
Tiedoston tallentamisen jälkeen ladattiin salausavain komennolla : 
```
wget http://www.webmin.com/jcameron-key.asc
 rpm --import jcameron-key.asc
```
Tämän jälkeen asennus aloitettiin komennolla : 
```
dnf install webmin
```
