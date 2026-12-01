# palvelin-kovennus

Kurssin loppuprojekti.

Tekijät: _Vuorinen Mikael_ ja _Manfè Alvar_.

## Aihe
Täman kurssin loppuprojektin aiheena on luoda Ansible-moduuli, joka koventaa tyhjän Debian-palvelimen yhdellä ajolla: palomuuri, SSH -kovennus, fail2ban ja automaattiset tietoturvapäivitykset.

| Rooli | Mitä se tekee |
|---|---|
| `ufw` | Asentaa palomuurin, estää oletuksena sisääntulevan liikenteen ja sallii SSH:n (portti 22) |
| `sshd` | Kovettaa SSH-palvelimen: estää salasanakirjautumisen ja root-kirjautumisen |
| `fail2ban` | Bannaa IP-osoitteet, jotka yrittävät SSH-kirjautumista toistuvasti väärin (Brute Force) |
| `unattended_upgrades` | Asentaa tietoturvapäivitykset automaattisesti |

## Periaatteet

- **Idempotentti:** playbookin voi ajaa useasti. Toisella ajolla `changed=0`.
- **Infra koodina:**
- **Yksi totuus:** repositorio on ainoa paikka, jossa asetukset määritellään.
- **Ansible-moduulit, ei shell-skriptejä:** (`apt`, `file` , `service`).

