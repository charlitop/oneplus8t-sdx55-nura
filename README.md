# Modem SDX55 et appels vocaux sur OnePlus 8T (kebab) sous Linux mainline

**Qualcomm SDX55** (« Fusion », relié en PCIe/MHI)
**OnePlus 8T (KB2003, kebab, SM8250)**
(Nura, ex-postmarketOS) 
Noyau **7.3** proche du mainline.
SIM Free Mobile.


## Où en est-on (30/12/2026)

| Fonction | État |
|---|---|
| Modem détecté, firmware démarré | ✅ |
| SIM, enregistrement réseau 2G/3G | ✅ (automatique au démarrage) |
| SMS envoi / réception | ✅ |
| Appels entrants / sortants (signalisation) | ✅ |
| Données mobiles 3G | ✅ (script manuel) |
| 4G/5G (LTE) | ⚠️ s'enregistre puis décroche (non résolu) |
| Veille du téléphone | ⚠️ bloquée exprès (la veille tue le modem) |
| Haut-parleurs / micro (multimédia) | ✅ |
| **Son pendant les appels** | ❌ en cours : cause identifiée (chapitre 10) |

## Chapitres

1. [Carte SIM non détectée : le point de départ](docs/01-carte-sim-non-detectee.md)
2. [Démarrage du firmware du modem (Sahara, EFS, TFTP, MCFG)](docs/02-demarrage-firmware-modem.md)
3. [Mise en service du modem : le blocage « 10 services »](docs/03-mise-en-service-modem.md)
4. [Réseau, appels, SMS et données mobiles](docs/04-reseau-appels-sms-donnees.md)
5. [Démarrage automatique et courses au boot](docs/05-demarrage-automatique.md)
6. [Veille du modem](docs/06-veille-modem.md)
7. [Son multimédia : haut-parleurs et micro](docs/07-son-multimedia.md)
8. [Son des appels, partie 1 : q6voice et la mailbox voix](docs/08-son-appel-q6voice.md)
9. [Son des appels, partie 2 : le relais MHI satellite](docs/09-mhi-satellite.md)
10. [Comparaison avec un 8T sous Android](docs/10-comparaison-android.md)
11. [Outils de diagnostic (DIAG / F3)](docs/11-outils-diag.md)
12. [État actuel, problèmes ouverts et suite](docs/12-etat-et-suite.md)

## Contenu du dépôt

```
docs/               les chapitres
scripts/            modem-up.sh, modem-cycle.sh, data-up.sh, voix/ (aide au démarrage de la voix)
systeme/            services systemd, règles udev, modprobe.d, q6voiced.conf
patches/noyau/      patchs sur le noyau sm8250-7.3.0 (modem, voix, satellite, correctifs)
patches/userspace/  mhi_efs_sync, tqftpserv-sdx55 modifié, diag_reader
outils/diag/        lecture DIAG du modem et décodage des messages F3
outils/android/     script de collecte sur un 8T Android rooté
```
