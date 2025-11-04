# Vous n'avez pas l'obligation règlementaire d'implémenter PDIS, mais vous vous demandez ce que votre SOC pourrait en tirer ? Cette page est faite pour vous :)

## Voici mon RETEX concernant [les exigences ANSSI PDIS](https://cyber.gouv.fr/sites/default/files/2022-10/pdis_referentiel_v2.0%5B1%5D.pdf) : je liste ici les éléments pouvant potentiellement être utiles pour la majorité des SOC


### Partie Exigences à respecter par le prestataire :

### IV.1.

d) Le prestataire a, en sa qualité de professionnel, un devoir de conseil vis-à-vis du commanditaire.


g) Le prestataire doit s’assurer du consentement du commanditaire avant toute communication d’informations obtenues ou produites dans le cadre de sa prestation.


k) Le prestataire doit disposer des licences valides des outils (logiciels ou matériels) utilisés pour la réalisation de la prestation.


l) Le prestataire doit demander au commanditaire de lui communiquer les éventuelles exigences légales et réglementaires spécifiques auquel il est soumis et notamment celles liées à son secteur d’activité

m) Le prestataire doit informer le commanditaire lorsque ce dernier est tenu de déclarer un incident de sécurité à une instance gouvernementale et doit l’accompagner dans cette démarche si ce dernier en fait la demande


n) Le prestataire doit établir une convention de service avec le commanditaire

  

### IV.2.1

a) Le prestataire doit établir avec le commanditaire une liste des incidents redoutés et des impacts et conséquences associés basés sur les résultats d’une appréciation des risques élaborée par le commanditaire.

b) Le prestataire doit être capable de prendre en compte au minimum les catégories d’incidents de sécurité redoutés suivants :
- exploitation d’une vulnérabilité ;
- élévation de privilèges ;
- exfiltration de données ;
- propagation virale ;
- utilisation d’un mécanisme de persistance ;
- déni de service ;
- accès non autorisé à une ressource ;
- usurpation d’identité ;
- actions non conformes à la politique de sécurité du commanditaire.


c) Il est recommandé que le prestataire prenne en compte la liste des incidents de sécurité et de leurs causes de l’annexe B de [ISO27035], ainsi que celle de [ETSI_ISG_ISI].


g) Le prestataire doit créer des règles de détection en s’appuyant sur :
- la liste des incidents de sécurité redoutés du commanditaire ;
- des bases de connaissances acquises auprès d’éditeurs et de sociétés spécialisées en sécurité
 des systèmes d’information ;
- des bases de connaissances internes issues de l’expertise du prestataire :

  - veille et qualification de vulnérabilités, en priorité celles relatives à l’exécution de code arbitraire, localement ou à distance ;
  - veille et qualification de protocoles de contrôle commande ;
  - veille sur les modes opératoires d’attaque et les codes malveillants.
- les éléments de contexte spécifiques du commanditaire ;
- les règles provenant directement du commanditaire, évaluées au préalable par le prestataire (bon fonctionnement par rapport au comportement à détecter, impact sur les performances, correction des alertes, exploitabilité des alertes produites, etc.) ;

- les incidents de sécurité détectés auprès des éventuels autres commanditaires.


h) Le prestataire doit élaborer et mettre en œuvre une politique de marquage des règles de détection. Cette politique doit définir pour chaque règle de détection :
- un identifiant unique de la règle de détection, permettant de faire le lien entre les différents outils et bases de connaissances associées ;
- un numéro de version de la règle de détection ;
- le propriétaire de la règle de détection, c’est-à-dire celui qui dispose des droits sur la règle de détection ;
- la source de la règle de détection, c’est-à-dire celui qui est à l’origine des informations permettant de créer la règle de détection et qui n’est pas nécessairement le propriétaire ou l’auteur de la règle
 de détection (par exemple, un partenaire, un fournisseur, le commanditaire, etc.) ;
- la date de création de la règle de détection ;

- la date de dernière modification de la règle de détection ;
- les modalités de diffusion de la règle de détection, par exemple « diffusable sans restriction », « diffusable au sein d’une communauté mais non publique », « diffusable en interne en respectant le besoin d’en connaître », « diffusion nominative sans rediffusion » ou sous la forme de TRAFFIC LIGHT PROTOCOL (TLP) ou autre, en accord avec les conventions définies avec les sources de la règle de détection ;
- les éléments descriptifs du comportement que la règle vise à détecter :

  - la description de la menace ;
  - le cas échéant, les descriptions et les identifiants (CVE par exemple) des vulnérabilités dont les tentatives d’exploitation ou les exploitations sont détectées par la règle ;
  - les phases d’attaque détectées par la règle, par exemple : reconnaissance, infiltration initiale, interaction avec le contrôle commande, élévation de privilèges, déplacements latéraux, exfiltration, etc. ;
  - toute autre information nécessaire à la description du comportement visé par la règle ;
- les éléments descriptifs de l’implémentation de la règle dans les outils techniques d’analyse :

   -la méthode d'analyse des évènements et de déclenchement de la règle de détection ;
  - les limitations éventuelles du fonctionnement liées à des critères techniques ;
- les consignes d’analyse et qualification à appliquer par l’opérateur en cas de déclenchement de la règle de détection.

i) Le prestataire doit élaborer et tenir à jour pour chaque commanditaire la liste de l’ensemble des règles de détection mises en œuvre ou ayant été mises en œuvre dans le cadre de la prestation. Cette liste doit préciser pour chaque règle identifiée par son identifiant et son numéro de version :
- la ou les date(s) auxquelles la règle de détection a été introduite dans les outils techniques d’analyse ;
- la ou les dates auxquelles la règle de détection a été retirée des outils techniques d’analyse


k) Le prestataire doit protéger le bulletin d’état des règles de détection, en particulier en matière de confidentialité, en tenant compte du niveau de sensibilité ou de classification des règles de détection
 

p) Le prestataire doit élaborer et tenir à jour pour chaque commanditaire la liste des ajouts de règles dans les outils techniques d’analyse faisant figurer le résultat de l’implémentation (implémenté / échec) et les raisons de l’échec d’implémentation le cas échéant.


q) Le prestataire doit qualifier les incidents de sécurité détectés en vue d’apprécier leur véracité (vrai/faux positif, incident avéré ou non) et leur niveau de gravité (impacts fonctionnels, informationnels, etc.)

r) Le prestataire doit établir avec le commanditaire une échelle de gravité associée aux incidents redoutés, en prenant en compte l’appréciation des risques et notamment les menaces, les actifs, les impacts potentiels et leur niveau de gravité

v) Le prestataire doit être en mesure d’intégrer les résultats des tests de vulnérabilités et d’intrusion réalisés par le commanditaire sur son système d’information. Cela peut notamment se traduire par :
- la création de règles de détection associées aux vulnérabilités identifiées ;
- la constitution de bases de connaissances sur les vulnérabilités existantes pour améliorer le diagnostic, que ce soit par les outils techniques d’analyse (corrélation) ou les opérateurs (capitalisation et utilisation des connaissances contextuelles du SI supervisé).


w) Le prestataire doit créer un ticket pour chaque incident de sécurité détecté et le mettre à disposition du commanditaire. Ce ticket d’incident de sécurité doit au minimum comprendre les éléments suivants :
- la date de création du ticket et des différentes opérations réalisées sur celui-ci (traçabilité des actions) ;
- la date et l’heure de la détection de l’incident de sécurité ;
- la date effective de l’évènement ou des évènements ayant donné lieu à l’incident de sécurité ;
- la description de l’incident de sécurité ;
- la gravité de l’incident de sécurité ;
- la description de l’impact de l’incident de sécurité pour le commanditaire ;
- les identifiants et numéros de version des règles de détection déclenchées ;
- les équipements ayant généré et collecté les évènements de l’incidents ;
- les identifiants des évènements ayant permis la détection de l’incident ;
- le risque induit par l’incident.


y) Il est recommandé que le prestataire utilise le format des tickets d’incident de sécurité détaillé dans : Standards ETSI ISI Indicators (ISI 001-1 and Guides 001-2), ISI Event Model (ISI-002), ISI Maturity (ISI-003), ISI Event Detection (ISI-004) – 5 standards sur la détection des incidents de sécurité. Disponibles sur http://www.etsi.org/

aa) Le prestataire doit associer à chaque ticket d’incident de sécurité son contexte (évènements associés et rapport(s) d’analyse(s) de qualification) et stocker ces éléments de manière centralisée, que les incidents de sécurité soient en cours de qualification, avérés ou clôturés.

dd) La stratégie d’analyse doit prévoir qu’à chaque règle de détection créée ou modifiée, le prestataire procède à une analyse a posteriori, c’est-à-dire à une analyse sur l’ensemble des évènements stockés depuis une période définie avec le commanditaire dans la stratégie d’analyse


Le prestataire doit être en mesure de rechercher a minima les indicateurs de compromission des types suivants :
- fichiers : empreinte (MD5, SHA1, SHA256), empreinte du nom, chemin d’accès, taille, extension, nombre magique (magic number) ;
- adresses IP publiques ;
- domaines pour les protocoles suivants : HTTP, SMTP et DNS ;
- URL ;
- agent utilisateur (user-agent) ;
- champs d’emails : domaine source, domaine destination, empreinte du sujet, horodate ;
- champs de certificats X509 : empreinte, émetteur, date de validité, sujet, extensions, nom d’hôte, horodate

### IV.2.2

a) Le prestataire doit élaborer avec le commanditaire et mettre en œuvre une stratégie de collecte basée sur la liste des incidents de sécurité redoutés (voir exigence IV.2.1.a). La stratégie de collecte doit être revue avec le commanditaire lors des comités opérationnels
 

b) La stratégie de collecte doit identifier la liste des sources de collecte, des collecteurs, des évènements à collecter, décrire les méthodes de collecte (protocoles, applications, propriétés de sécurité, etc.) et identifier les fréquences de collecte


c) c) Le prestataire doit être au minimum capable de collecter les évènements en provenance des sources de collecte suivantes :
- équipements de sécurité : pare-feux réseau, pare-feux applicatifs, chiffreurs, sondes dont celles qualifiées par l’ANSSI au niveau adéquat, antivirus, concentrateurs VPN, passerelles SSL, mandataires (proxies), mandataires inverses (proxies inverses) ;
- équipements réseau : routeurs, commutateurs, équipements générant des données netflow, serveurs DNS, répartiteurs de charge, serveurs de temps ;
- serveurs d’infrastructure : authentification, annuaires, télédistribution, télégestion, supervision, virtualisation, serveurs de fichiers, sauvegardes, messagerie, impression ;
- serveurs métier : serveurs web, bases de données, serveurs applicatifs, collecteurs ;
- postes de travail : principaux systèmes d’exploitation, applications de sécurité ;
- terminaux mobiles via les serveurs de gestion de flotte mobile.


m) Il est recommandé que le prestataire soit capable d’opérer des sondes dédiées aux systèmes d’information industriels.


r) Le collecteur doit être capable de détecter les cas de saturation ou de perte de communication l’empêchant de transmettre les évènements de sécurité au service de détection et de différer la transmission des  évènements aux outils d’analyse le cas échéant. Le prestataire doit s’engager sur la capacité de conservation du collecteur dans la convention de service.


s) Le prestataire doit disposer d’une vision centralisée de l’ensemble des évènements collectés, notamment en associant à chaque évènement le collecteur dont il est issu.



### IV.2.3

b) Le prestataire doit disposer au minimum de deux moyens de notification : un moyen nominal et un moyen secondaire. Le moyen de communication secondaire doit être testé au minimum tous les six mois et à chaque modification du système d’information du service de détection des incidents de sécurité. Les moyens de notification peuvent être par exemple :
- courriel ;
- message court (SMS) ;
- téléphone.
 

### IV.3.1

f) Il est recommandé que le prestataire soit certifié [ISO27001] sur l’intégralité du périmètre du service de détection des incidents de sécurité.
 


### IV.3.4

e) Le plan de contrôle doit inclure un programme d’audit couvrant notamment :
- des audits de configuration des serveurs et équipements réseau inclus dans le périmètre du service de détection. Ces audits sont réalisés par échantillonnage et doivent inclure tous types d’équipements et de serveurs présents dans le système d’information du service ;
- des tests d’intrusion sur le service (une attention particulière sera portée aux interconnexions) ;

 
### IV.3.7

a) Le prestataire doit mettre en œuvre, pour son propre compte, un service de détection des incidents de sécurité, ci-après dénommé « service de détection du service », portant sur le système d’information du service de détection des incidents de sécurité
 

### IV.3.8

f) Le prestataire doit élaborer et maintenir à jour une description détaillée de l’architecture du système d’information du service de détection des incidents de sécurité. Cette description doit identifier tous les dispositifs du système d’information et les zones de confiance du service de détection

 

### IV.3.9

b) L’administration des dispositifs du service de détection des incidents de sécurité ne doit être réalisable que depuis la zone d’administration via les interfaces réseau des dispositifs dédiées à l’administration.


h) Le prestataire doit appliquer des mesures privant les opérateurs de droits d’administration sur les dispositifs du service de détection, y compris sur leur poste de travail

m) Le prestataire doit assurer la synchronisation de son serveur de temps de référence en utilisant un canal nominal et un canal de secours

 

### IV.3.13

a) Le prestataire doit mettre en place une zone d’échange commanditaire contenant au minimum :
- un portail Web permettant la visualisation et la mise à jour de l’état des incidents de sécurité et des actions engagées ;
- un dispositif de stockage permettant la mise à disposition du commanditaire des contextes des incidents de sécurité détectés sur son périmètre supervisé (évènements associés et rapport(s) d’analyse(s) de qualification), et permettant au commanditaire de déposer s’il le souhaite des informations nécessaires à la qualification d’un incident.

Remarque : les outils d’analyse de contenu malveillant peuvent être mutualisés entre la zone d’échange commanditaire et la zone de collecte.

Le prestataire doit prévoir, pour les outils d’analyse de contenu malveillant, un traitement spécifique pour les fichiers chiffrés ou ne pouvant être analysés.

Le prestataire doit mettre en place la journalisation de l’horodate, du nom et de l’empreinte cryptographique de tous les fichiers transitant par les outils d’analyse de contenu malveillant.
 

### IV.4.1

a) Le prestataire doit procéder à une vérification des formations, qualifications, références professionnelles des candidats pour le service de détection et de la véracité de leur curriculum vitae préalablement à leur embauche



### IV.4.2

d) Le prestataire doit élaborer et mettre en œuvre un plan de formation à destination de l’équipe du service de détection et adapté à ses missions
 

g) Le prestataire doit disposer en interne d’un centre de veille, d’alerte aux attaques d’informatiques ou souscrire à un tel service.


### IV.4.3.1

c) Le comité opérationnel doit traiter au minimum des sujets suivants :
- bilan du service de détection des incidents de sécurité :

  § revue des indicateurs opérationnels selon un cycle de revue de chaque indicateur convenu avec le commanditaire ;

  § revue des incidents de sécurité détectés ;
  § revue des stratégies de collecte, d’analyse et de notification ;

  § revue de la liste des règles de détection ;

- périmètre du service de détection des incidents de sécurité :

  § revue du contexte du commanditaire ;

  § revue des changements concernant le système d’information du commanditaire ;

  § présentation des projets d’évolutions impactant le périmètre du service ;

  § revue de la liste des incidents de sécurité redoutés.
- amélioration du service de détection des incidents de sécurité :
  § revue des indicateurs de qualité

  § analyse des évolutions opérationnelles du service de détection des incidents de sécurité (évolution de l’outillage, modification d’un processus opérationnel, etc.) ;

  § présentation des règles de détection créées, modifiées ou retirées ;


### IV.4.3.2

c) Le comité stratégique doit traiter au minimum des sujets suivants :
- revue des indicateurs stratégiques (voir chapitre IV.5.1) ;
- revue de la convention de service ;
- revue du plan de réversibilité ;
- présentation consolidée de l’efficacité du service de détection ;
- revue et anticipation de la menace.
 

### IV.5.1

e) Le prestataire doit au minimum mettre en place les indicateurs opérationnels d’activité suivants :
- gestion de l’infrastructure support du service de détection
  - le taux de remplissage des systèmes de stockage des incidents,
  - la capacité restante des systèmes de stockage des incidents,
  - le taux de disponibilité des dispositifs techniques du service de détection :
  - portail web de la zone d'échange commanditaire ;
  - système d'envoi des notifications d'incidents ;
  - outils techniques d'analyse
- gestion de la sécurité des interconnexions du SI du service de détection

  - le nombre d’échecs d'authentification et authentifications réussies ainsi que la liste détaillée associée concernant :
  - l’accès depuis des postes nomades d’exploitation ;
  - l’accès depuis des postes nomades d’administration.
- gestion des capacités de détection
  - le nombre d'alertes de sécurité détectées par mois ;
  - le nombre d'incidents avérés suite à une qualification par mois ;
  - le nombre de règles de détection implémentées dans les outils techniques d'analyse ;
  - le nombre de règles de détection créées, modifiées ou retirées par mois en fonction de l'origine de la demande (activité de veille, demande du commanditaire, etc.) ;
  - le classement des 20 règles de détection les plus déclenchées.
- gestion des incidents
  - le nombre de nouveaux tickets d'incidents ouverts par mois ;
  - le nombre de tickets d'incidents de sécurité clos par mois ;
  - le nombre de tickets ouverts cumulé par mois ;
  - la durée minimale, moyenne, maximale entre la création d'un ticket et sa clôture ;
  - le nombre d'incidents créés selon le niveau de gravité de l'incident.
- gestion des évènements
  - le nombre d'évènements non reconnus et donc non pris en compte par les outils techniques d'analyse ;
  - le taux d'évènements non reconnus et donc non pris en compte par les outils techniques d'analyse ;
  - le nombre de sources de collecte par type d'équipement source ;
  - le nombre de collecteurs ;
  - le nombre d'évènements collectés par jour et par mois ;
  - le nombre d'évènements collectés par collecteur par jour et par mois ;
  - le taux de remplissage de chaque système de stockage des évènements ;
  - la capacité restante de chaque système de stockage des évènements ;
  - le nombre de comptes autorisés à accéder au portail web et pouvant accéder aux informations du commanditaire,
  - le nombre de comptes d'accès au portail web créés par mois,
  - le nombre de comptes d'accès au portail web supprimés par mois
 

f) Le prestataire doit au minimum mettre en place les indicateurs opérationnels d’efficacité suivants :
- gestion des capacités de détection
  - le délai moyen de mise à jour des règles de détection suite à une demande du commanditaire ;
  - le temps de recherche moyen d'un indicateur de compromission, lors d’une recherche a posteriori, dans le système de stockage, par type d’indicateur de compromission.
- gestion des incidents
  - la durée moyenne des qualifications d'incident, par typologie d'incident et selon son niveau de gravité.
 

g) Le prestataire doit au minimum mettre en place les indicateurs stratégiques suivants :
- gestion de la sécurité des interconnexions du SI du service de détection
- gestion de l’infrastructure support du service de détection
  - l'évolution par mois du taux de disponibilité des dispositifs techniques du service de détection :
    - système d'envoi des notifications d'incidents ;
    - outils techniques d'analyse ;
    - etc.
- gestion des capacités de détection
  - les écarts identifiés par rapport aux différents SLA définis.
- gestion des incidents
  - l'évolution du temps moyen de traitement des tickets d'incidents, par criticité, par mois ;
  - l'évolution du nombre de tickets d'incidents ouverts cumulé, par criticité, par mois ;
  - le nombre d'incidents avérés par mois pour le périmètre du service de détection du commanditaire.