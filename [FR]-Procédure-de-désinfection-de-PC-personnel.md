# Vérification AV

## AV présent 

- Actif ?
   - si pas actif : considérer la machine comme probablement infectée
- A jour ? 

- Forcer une mise à jour 
- Forcer un scan complet


## AV complémentaire

### Machine "sensible"

- Microsoft Safety Scanner


### Machine "standard"

- Microsoft Safety Scanner

- ESET Online Scanner
- WithSecure Online Scanner
- Sophos Scan & clean

- BitDefender (/!\ conflit avec AV déjà présent)


# Scan additionnel

## Scan de marqueurs

- Faire un scan avec Thor Lite : https://www.nextron-systems.com/thor-lite/


# Scan hors ligne

- Windows Defender Offline

- Avira ISO

- Kaspersky Rescue CD



# Contrôle manuel sécurité

- Suite Sysinternals : ProceXP, Autoruns, TCPView, et ProcMon


# Mise à jour 

## Windows

- Forcer mise à jour Windows Updates


## Applications

- Forcer Winget:
  - winget upgrade --all


 
# Nettoyage des indésirables

- ADWCleaner

- MalwareBytes
  - /!\ Ne pas activer les protections temps réel


# Nettoyage système 

- cleanmgr

- Windows 10/11 : "debloat"



