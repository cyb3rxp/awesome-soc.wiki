# Vérification antivirus et nettoyage

/!\ A ne pas utiliser sur un PC entreprise / pro, sans l'accord préalable des équipes DSI/cyber ! 

## Avec l'AV déjà présent

- Actif ?
   - si pas actif : considérer la machine comme probablement infectée
- A jour ? 
   - Forcer une mise à jour 
- Forcer un scan complet


## Avec un AV complémentaire

### Si machine "sensible" (NB : pouvant contenir des fichiers/applis qui ont un caractère confidentiel)

- [Microsoft Safety Scanner](https://learn.microsoft.com/fr-fr/defender-endpoint/safety-scanner-download)


### Si machine "standard"

- [Microsoft Safety Scanner](https://learn.microsoft.com/fr-fr/defender-endpoint/safety-scanner-download)

- [ESET Online Scanner](https://www.eset.com/fr/home/products/online-scanner/)

- [WithSecure Online Scanner](https://www.f-secure.com/fr/online-scanner)

- [Sophos Scan & clean](https://www.sophos.com/fr-fr/free-tools/virus-removal-tool)


# Scan additionnel

## Scan de marqueurs

- Faire un scan avec [Thor Lite](https://www.nextron-systems.com/thor-lite/)


# Scan hors ligne

- [Windows Defender Offline](https://learn.microsoft.com/fr-fr/defender-endpoint/microsoft-defender-offline)

- [Avira Rescue System](https://support.avira.com/hc/fr/articles/360007776058-Cr%C3%A9er-et-utiliser-Avira-Rescue-System)

- [Kaspersky Rescue Disk](https://www.kaspersky.fr/downloads/free-rescue-disk)



# Contrôle manuel sécurité [utilisateurs avancés]

- [Suite Sysinternals](https://learn.microsoft.com/fr-fr/sysinternals/downloads/sysinternals-suite) : ProceXP, Autoruns, TCPView, et ProcMon


# Mise à jour 

## Windows

- Forcer mise à jour Windows Updates


## Applications

- Forcer Winget:
  - ouvrir un CMD en admin local, puis taper :    
`winget upgrade --all`


 
# Nettoyage des indésirables

- [ADWCleaner](https://www.malwarebytes.com/fr/adwcleaner)

- [MalwareBytes](https://www.malwarebytes.com/fr/solutions/virus-scanner)
  - /!\ Ne pas activer les protections temps réel


# Nettoyage système 

- Touche Windows + X, puis lancer un Terminal en administrateur,
 -  et taper : _cleanmgr_ 
 - puis cocher toutes les cases et valider.

- Télécharger et exécuter [Ccleaner](https://www.ccleaner.com/fr-fr/ccleaner/download)

- Windows 10/11 : utiliser un outil de type "Debloat"
  - exemple  [Raphi.re Win11Debloat](https://beebom.com/how-debloat-windows-11-improve-performance/)



