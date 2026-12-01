# Palvelin-kovennus

Kurssin loppuprojekti.

**Aihe:** Ansible-moduli, joka koventaa tyhjän Debian-palvelimen yhdellä ajolla.

**Tekijät:** _[Mikael Vuorinen](https://github.com/vuorinenn)_ ja _[Alvar Manfe](https://github.com/alvarmanfe)_.

**Työskentelyaika:** 1.12.2026 - 2.12.2026

**Vaatimukset testaukseen:**

Projekti käyttää herra–orja-mallia: **herra** ajaa Ansiblen ja **orja** on kone, joka koventuu.

- Debian -kone (HUOM! Tämä testaus kannattaa tehdä testikoneella, koska playbookin ajaminen muuttaa palomuuria ja SSH-asetuksia).
- git, ansible ja sudo -oikeudet.
- Toimiva SSH-avainkirjautuminen ennen ajoa.

## Projekti
Täman kurssin loppuprojektin aiheena on luoda Ansible-moduuli, joka koventaa tyhjän Debian-palvelimen yhdellä ajolla: palomuuri, SSH -kovennus, fail2ban ja automaattiset tietoturvapäivitykset.
Demomme aikana esitetään kuinka fail2ban bannaa IP ositteen livenä.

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
- **Ansible-moduulit:** (`package`, `file` , `service`).

## Rakenne

```
.
├── ansible.cfg      # Ansible-projektin asetustiedosto
├── hosts.ini        # inventory
├── site.yml         # playbook, kutsuu roolit
└── roles/           # roolit
    ├── fail2ban/
    ├── firewall/tasks/
    ├── sshd/
    └── updates/
```
