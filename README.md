# Palvelin-kovennus

Ansible-moduli, joka koventaa tyhjän Debian-palvelimen yhdellä ajolla: palomuuri, SSH-kovennus, fail2ban ja automaattiset tietoturvapäivitykset.

<img width="1004" height="255" alt="image" src="https://github.com/user-attachments/assets/ed7431ca-7ab9-48fc-bdc6-5d88fa49c329" />


Tekijät: [Mikael Vuorinen](https://github.com/vuorinenn) ja [Alvar Manfé](https://github.com/alvarmanfe). Kurssin Palvelinten hallinta loppuprojekti, 1.–2.12.2026.

## Mitä moduli tekee

| Rooli | Mitä se tekee |
|---|---|
| firewall | Asentaa palomuurin (ufw), estää oletuksena sisääntulevan liikenteen ja sallii SSH:n (portti 22) |
| fail2ban | Bannaa IP-osoitteet, jotka yrittävät SSH-kirjautumista toistuvasti väärin (brute force) |
| updates | Asentaa tietoturvapäivitykset automaattisesti (unattended-upgrades) |
| sshd | Kovettaa SSH-palvelimen: estää salasanakirjautumisen ja root-kirjautumisen |

## Vaatimukset

Projekti käyttää herra–orja-mallia: herra ajaa Ansiblen ja orja on kone, joka koventuu.

**Herra:**
- Debian-kone
- git, ansible ja sudo-oikeudet
- verkkoyhteys orjaan

**Orja:**
- tyhjä Debian 13 -kone
- SSH-palvelin asennettuna (`sudo apt-get install openssh-server`)
- käyttäjä, jolla on sudo-oikeudet
- herran julkinen avain kopioituna orjalle (`ssh-copy-id käyttäjä@ORJAN_IP`)

## Käyttöönotto

```
git clone https://github.com/vuorinenn/palvelin-kovennus.git
cd palvelin-kovennus
```

Vaihda `hosts.ini`-tiedostoon oman orjasi IP-osoite ja käyttäjänimi:

```
[palvelimet]
orja ansible_host=ORJAN_IP ansible_user=KÄYTTÄJÄ
```

Aja playbook. `-K` kysyy orjan sudo-salasanan:

```
ansible-playbook site.yml -K
```

**Huom:** sshd-rooli estää salasanakirjautumisen, joten varmista ennen ajoa, että avainkirjautuminen orjalle toimii.

## Testaus

Toinen ajo ei muuta mitään (`changed=0`):
```
ansible-playbook site.yml -K
```

Salasanakirjautuminen on estetty:
```
ssh -o PubkeyAuthentication=no käyttäjä@ORJAN_IP
# Permission denied (publickey)
```

Palomuuri ja fail2ban orjalla:
```
sudo ufw status
sudo fail2ban-client status sshd
```

Fail2ban-demo: herralta toistuvat kirjautumisyritykset olemattomalla käyttäjällä, jonka jälkeen herran IP bannataan:
```
for i in 1 2 3 4 5 6 7; do ssh -o BatchMode=yes -o ConnectTimeout=3 eiole@ORJAN_IP; done
```

Bannin purku orjan omalla konsolilla:
```
sudo fail2ban-client set sshd unbanip HERRAN_IP
```

## Periaatteet

- **Idempotentti:** playbookin voi ajaa useasti. Toisella ajolla changed=0.
- **Infra koodina:** Kirjoitimme rivit roles/ -kansion tiedostoihin. Ne ovat nyt tässä GitHub repossa. Komento ansible-playbook site.yml -K vei ne orjalle.
- **Yksi totuus:** repositorio on ainoa paikka, jossa asetukset määritellään.
- **Package-file-service:** jokainen rooli asentaa paketin, kopioi asetustiedoston ja käynnistää palvelun. Handler käynnistää palvelun uudelleen vain, kun asetus muuttuu.

## Rakenne

```
.
├── ansible.cfg      # Ansible-projektin asetustiedosto
├── hosts.ini        # inventory
├── site.yml         # playbook, kutsuu roolit
└── roles/
    ├── firewall/
    ├── fail2ban/
    ├── updates/
    └── sshd/
```

## Lisenssi

GNU General Public License v3.0

## Lähteet

- Karvinen, T. 2026. Palvelinten hallinta. https://terokarvinen.com/palvelinten-hallinta/
- Karvinen, T. 2026. Apache installed with Ansible - quick notes. https://terokarvinen.com/apache-ansible/
- Ansible Community Documentation. https://docs.ansible.com/
- jail.conf(5). Fail2ban-manuaalisivu. Luettavissa komennolla `man jail.conf`. Luettu 2.12.2026.
- sshd_config(5). OpenSSH-manuaalisivu. Luettavissa komennolla `man sshd_config`. Luettu 2.12.2026.
- Claude (Anthropic), keskustelut 25.11.–2.12.2026. Kysytty ohjeita projektin rakenteeseen, roolien koodiin ja komentoihin.
