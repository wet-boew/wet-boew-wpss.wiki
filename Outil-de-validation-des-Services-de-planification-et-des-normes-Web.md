### TABLE DES MATIÈRES

**OUTIL DE VALIDATION DES SPNW**

- Limites de l’outil

- Risques associés à l’outil

**LISTE DE DOCUMENTS WEB**

- Robot d’indexation et de recherche d’informations sur le Web

  - Applications protégées par mot de passe

  - Protection par mot de passe gérée par serveur Web

**VALIDATION DES BALISES**

- Fichiers HTML ou XHTML

- Feuilles de style en cascade

- Scripts en JavaScript

- Fichiers robots.txt

**VÉRIFICATION DES LIENS**

- Liens périmés

- Liens interlangues non valides

- Liens redirigés

- Liens de délimitation du réseau erronés

- Ancres rompues

- Liens protégés par un coupe-feu

- Liens de IPV4

**CONTRÔLE DES MÉTADONNÉES**

- Profils de contrôle des métadonnées

- Métabalises obligatoires

- Contenu de métadonnées obligatoire

- Contenu et format des métadonnées

  - Date Valeur

  - Code de langue

  - Sujet Valeur

  - Adresse électronique

  - Schéma

- Propriétés de fichier PDF

**VÉRIFICATION DE L’ACCESSIBILITÉ**

- Profils de vérification de l’accessibilité

  - WCAG 2.0

  - WCAG 2.0 Techniques signalées sous Autres techniques

**VÉRIFICATION DE LA MISE EN FORME ET DE LA PRÉSENTATION**

- Profils de vérification de la mise en forme et de la présentation

- PWGSC SWU – Jeux d’essais sur la mise en forme et la présentation pour l’utilisabilité du Web

  - SWU_TEMPLATE

**INTÉROPERABILITÉ WEB**

- Profils d’interopérabilité Web

  - Jeux d’essais de la norme sur l’interopérabilité Web

**VÉRIFICATION DU CONTENU**

- Profils de vérification du contenu

  - TOUS – Tous les jeux de vérification du contenu

**CARACTÉRISTIQUES DES DOCUMENTS HTML**

- Profil de caractéristiques HMTL

  - TOUTES – Toutes les caractéristiques HTML

**RAPPORTS SUR LE CONTENU**

  - Exemple de rapport

- Rapport sur les en-têtes

  - Exemple de rapport

***

## Outil de validation des SPNW

L’outil de validation des Services de planification et des normes Web (SPNW) de Travaux publics et Services gouvernementaux Canada (TPSGC) comprend plusieurs fonctions d’analyse et de validation. Il permet aux développeurs Web et aux contrôleurs de l’assurance de la qualité d’effectuer simultanément un certain nombre de tâches d’analyse et de validation de sites Web et de pages Web. Voici quelques-unes des fonctions de l’outil :

- Validation des balises
- Vérification des liens
- Contrôle des métadonnées
- Vérification de l’accessibilité
- Vérification du contenu
- Détection des particularités des documents HTML (p. ex., formulaires ou tables)

Chacune de ces fonctions d’analyse ou de validation est décrite dans une section du présent document.

### Limites de l’outil

L’outil comporte les limites suivantes, qui peuvent avoir une incidence sur les résultats d’analyse ou de validation :

- Il ne prend pas en charge JavaScript. Il se peut donc que les sites qui **dépendent** de ce langage ne soient pas explorés ni analysés correctement.
- Il n’utilise pas de nom d’agent d’utilisateur (navigateur Web) standard. Il se peut donc que les sites qui dépendent d’un nom d’agent d’utilisateur ne soient pas explorés ni analysés correctement.
- Il respecte les directives destinées aux robots d’indexation et de recherche d’informations sur le Web. Par conséquent, si un site comporte un fichier robots.txt qui bloque les robots, l’outil n’analyse pas les documents du site.
- Les résultats de certaines fonctions de validation de l’outil sont présentés uniquement en anglais, car l’outil utilise des composants logiciels tiers dont la source n’est offerte que dans la langue dans laquelle elle a été rédigée.
- La validation des balises ne peut être effectuée dans des documents en HTML 5.

### Risques associés à l’outil

L’outil est doté d’un robot qui suit les liens des sites pour en extraire les documents Web. Il faut donc prendre les précautions suivantes lorsqu’on l’utilise :
 
- S’assurer que l’adresse URL de la page d’accueil de chaque site est exacte pour éviter que le robot aille plus loin que le site à analyser.
- Veiller à ce que l’extraction de documents du site à analyser et le suivi des liens vers d’autres sites n’imposent pas de charge excessive aux serveurs Web et au réseau.

## Liste de documents Web

Les documents Web ou les adresses URL à faire analyser par l’outil proviennent soit d’une liste, soit des résultats du balayage d’un site.

### Robot d’indexation et de recherche d’informations sur le Web

L’outil comprend un robot qui permet d’obtenir, à la suite d’un balayage, la liste des documents d’un site Web à analyser. Le robot fait le balayage en s’appuyant sur l’adresse URL du répertoire du site, ainsi que sur l’adresse des pages d’accueil française et anglaise. L’adresse du répertoire correspond à celle du répertoire ou du dossier racine contenant les documents du site; l’adresse de la page d’accueil, quant à elle, est composée du nom du fichier, ainsi que des arguments liés à l’adresse URL. Le robot extrait d’abord tous les renvois à des adresses URL qu’il trouve dans la page d’accueil. On parle notamment de balises de liens, d’images et autres balises qui contiennent une adresse URL. Si les renvois mènent à d’autres documents du site, les adresses URL correspondantes sont ajoutées à l’ensemble d’adresses à analyser. À leur tour, ces documents sont analysés et les renvois qu’ils contiennent sont extraits. Cette suite d’analyses et d’extractions prend fin dès que la portée de balayage préétablie est atteinte, ou encore dès qu’il n’y a plus d’adresses URL à analyser. Chacun des documents analysés par le robot est ensuite transmis aux autres modules d’analyse de l’outil.

Si une adresse URL suit le modèle de l’adresse du répertoire du site, on considère que le document correspondant fait partie du site à balayer. Dans le cas contraire, on juge le document externe au site. Ce principe vaut pour tous les renvois à des adresses URL, hormis ceux associés aux fichiers JavaScript et aux feuilles de style en cascade (fichiers CSS). Dans ces cas, on considérera les renvois comme internes s’ils figurent dans une balise `<script>` ou `<link>`. Ce choix s’explique par la nature des changements d’affichage et de performance du site que ces fichiers entraînent. 

### Applications protégées par mot de passe

En règle générale, les applications Web comportent une page d’authentification ou d’ouverture de session. C’est pourquoi nombre d’outils automatisés de mise à l’essai n’ont accès qu’aux pages non protégées. L’outil de validation des SPNW est capable de traiter les pages d’ouverture de session de manière à lire les pages Web auxquelles elles donnent accès. C’est le cas pour les sites ou les applications où l’on trouve une page d’ouverture de session unique comportant un formulaire de saisie des justificatifs d’identité. Si l’on inscrit l’adresse URL de la page d’ouverture de session, l’outil :

- récupère cette page;
- trouve le formulaire d’authentification et ses zones;
- invite l’utilisateur à saisir ses justificatifs d’identité;
- soumet le formulaire de manière à ouvrir la session.

L’outil est alors en mesure de balayer les documents Web protégés et ainsi d’approfondir l’analyse du site ou de l’application.

### Protection par mot de passe gérée par serveur Web

Il est possible de configurer un serveur Web de manière à protéger par mot de passe certaines parties du site. Dans un tel cas, toute tentative d’accès à l’une de ces parties entraîne le renvoi du code d’erreur HTTP 401 (accès non autorisé). Pour que le document Web soit récupéré, les navigateurs invitent l’utilisateur à saisir ses justificatifs d’identité. L’outil de validation des SPNW est aussi en mesure de le faire. 

## Validation des balises

Le module de validation de l’outil vérifie si les balises ou la syntaxe de fichiers de divers types sont conformes à la norme pertinente (HTML par exemple). Voici les types de contenus validés :
 
- Fichiers HTML ou XHTML
- Feuilles de style en cascade (CSS)
- Scripts en JavaScript
- Fichiers robots.txt

### Fichiers HTML ou XHTML

Le contenu de type MIME « ext/html » (contenu HTML ou XHTML) est validé au moyen du programme de validation du Web Design Group (WDG). Ce programme à code source ouvert est fondé sur celui du Consortium W3C. La validation des balises est fonction de la définition de type de document (DTD) précisée.
 
**Remarque :** Cet outil ne valide PAS les balises HTML5.

### Feuilles de style en cascade

Les balises des feuilles de style sont validées au moyen du programme de validation à code source ouvert du W3C. Les sources suivantes font l’objet de la validation :

- Contenu de type MIME « text/css » 

- Fichiers qui figurent dans les balises `<link>` et dont le contenu HTML est de type « text/css », par exemple : `<link href="/comm/css/internet.css" rel="stylesheet" type="text/css" />`

- Contenu des balises <style> dont le type est text/css, par exemple :

    `
    <style type="text/css" >
      body {
      color: purple;
      background-color: #d8da3d }
    </style>
    `

### Scripts en JavaScript

La validation des balises des scripts en JavaScript se fait au moyen de JavaScript Lint, un programme à code source ouvert. Les sources suivantes font l’objet de la validation :

- Contenu de type MIME **application/x-javascript**.

- Adresses URL portant le suffixe **.js**.

- Fichiers qui figurent dans les balises `<script>` et dont le contenu HTML est de type **text/javascript**, par exemple : `<script src="/source/scripts/pe-ap.js" type="text/javascript"></script>`

Les scripts en JavaScript incorporés dans du contenu HMTL (au moyen de la balise `<script>`) ne sont pas validés. Il est en effet possible que ces scripts ne respectent pas la bonne syntaxe en raison de la façon dont les navigateurs lisent les scripts incorporés et les interrompent.

### Fichiers robots.txt

Tous les fichiers robots.txt à la racine du domaine d’un serveur Web (c.-à-d. http://<nom de domaine> /robots.txt) sont contrôlés au moyen du programme de validation de TPSGC prévu à cette fin. Un fichier robots.txt se trouvant ailleurs n’est pas validé, parce que seule la racine est considérée comme un emplacement valable.

## Vérification des liens

Dans l’outil, le module de vérification des liens exécute une série de contrôles pour vérifier l’existence de liens erronés, en plus du contrôle habituel des liens périmés. Voici ces liens erronés :

- Liens périmés

- Liens interlangues non valides

- Liens redirigés

- Liens de délimitation du réseau erronés

- Ancres rompues

- Liens protégés par un coupe-feu

- Liens de IPV4

La vérification des liens porte sur tous les renvois à des adresses URL qu’on trouve dans les balises. Voici une liste non exhaustive de ces balises :

- Balises d’ancre (`<a>`)

- Balises d’image (`<img>`)

- Balises de lien (`<link>`)

- Balises de script (`<script>`)

Chacune des erreurs de lien est expliquée dans les sections qui suivent.

### Liens périmés

Par _liens périmés_, on entend des liens ou des renvois vers des adresses URL inexistantes. Si le serveur Web tente de récupérer un document inexistant, il renvoie le code 404 (ressource non trouvée). 

### Liens interlangues non valides

On parle de _lien interlangues non valide_ si un document dans une langue donnée renvoie à un document dans une autre langue, par exemple si une page Web en anglais comprend un lien vers une page en français.

On détermine la langue d’un document à partir de l’un des paramètres suivants :

- Le suffixe du nom de fichier, c’est-à-dire les caractères précédant l’extension de type de fichier.

   Anglais : index**-eng**.html, report**_eng**.pdf, sign**_e**.gif, sign**-e**.gif

   Français : index**-fra**.html, rapport**_fra**.pdf, sign**_f**.gif, sign**-f**.gif

- La variable de langue (lang) dans la chaîne de caractère de l’adresse URL, si elle existe.

   Anglais : index.cfm?**lang=eng**

   Français : index.cfm?**lang=fra**

- Le contenu lui-même (dans le cas des fichiers au format HTML, PDF ou texte).

Si le contenu n’est offert que dans une langue (par exemple, en anglais seulement), tout lien vers des documents en français sera reconnu comme un lien interlangues. Pour éviter que l’outil détecte des erreurs, on peut inclure un attribut de langue dans la balise HTML.

En voici un exemple tiré d’une page Web en français :

```
<html xmlns="http://www.w3.org/1999/xhtml" lang="fr" xml:lang="fr">
<a href="http://www.tpsgc-pwgsc.gc.ca/comm/index-eng.html" lang="en" xml:lang="en">English</a>
```

Aux attributs _lang_ et _xml:lang_, on peut constater que le lien renvoie à un document en anglais, une langue distincte de celle du document principal (dans l’exemple, le français).

S’il est impossible de déterminer la langue du document source ou celle du document cible, l’outil ne signalera pas la présence de liens interlangues non valides.

### Liens redirigés

Un _lien redirigé_ désigne un lien menant vers une adresse URL autre que celle où se trouve ultimement le document. L’écart porte sur le nom de domaine ou le nom de fichier. Les liens de redirection servent notamment à traduire des noms de domaine individualisés en noms officiels et à diriger les utilisateurs vers les nouveaux noms de fichier liés aux documents. Or, il existe un risque que ces liens soient retirés du site de destination et, en conséquence, que les liens initiaux soient rendus périmés.

Redirection de domaine : http://www.pwgsc.gc.ca/  **>** http://www.tpsgc-pwgsc.gc.ca/

Redirection de fichier : http://www.canada.gc.ca/main_e.html **>** http://www.canada.gc.ca/home.html

Seuls les liens redirigés permanents sont signalés, non les liens temporaires.

### Liens de délimitation du réseau erronés

Une délimitation du réseau désigne l’un de ses niveaux : l’intranet de TPSGC, l’intranet du gouvernement du Canada ou Internet. On parle de _lien de délimitation du réseau erroné_ si un document d’un niveau donné renvoie à un document d’un niveau inférieur. Par exemple, un document sur Internet comporte un lien vers un document dans l’intranet du gouvernement du Canada. Dans un tel exemple, certains utilisateurs (le grand public) recevront un message de ressource non trouvée – le lien étant rompu, alors que d’autres (ceux se trouvant dans le réseau du gouvernement) accéderont au document.

### Ancres rompues

Une _ancre notée_ désigne un point d’ancrage dans une page HMTL. Si une ancre renvoie à une adresse URL, le navigateur amène l’utilisateur au point d’ancrage dans le document. Il est ainsi possible d’insérer un lien vers une section précise d’un grand document Web. Or, si l’ancre notée n’existe pas dans le document cible, le navigateur amène l’utilisateur au début du document.

### Liens protégés par un coupe-feu

Par _lien protégé par un coupe-feu_, on entend un lien vers un site ou un document défendu par le coupe-feu ministériel. Comme l’utilisateur est interdit d’accès, il s’agit essentiellement d’un lien périmé.

### Liens de IPV4

Un lien IPV4 est un lien qui utilise une adresse IP plutôt qu’un nom de domaine. (p. ex. http://10.11.12.13/index.html).

## Contrôle des métadonnées

La fonction de contrôle des métadonnées analyse les métadonnées des documents HTML, XHTML et PDF. Dans les documents HTML et XHTML, elle vérifie les éléments suivants : 

- Présence de métabalises obligatoires.

- Présence de contenu obligatoire (blancs exceptés).

- Valeur du contenu, si le jeu de valeurs est connu (p. ex., valeurs de langue).

- Format du contenu, si celui-ci est fixe (p. ex., valeurs de date).

Dans les documents PDF, elle vérifie la présence des propriétés de fichier obligatoires.
Vous trouverez de l’information détaillée sur les métabalises et le contenu de métadonnées de TPSGC pour documents HTML et XHTML à l’adresse suivante : 
http://source.tpsgc-pwgsc.gc.ca/comm/web/w2/inter-meta-fra.html

### Profils de contrôle des métadonnées

L’outil se sert d’un profil pour dresser la liste des métabalises ou des propriétés de fichier PDF à vérifier. Ce profil contient le nom des métabalises ou des propriétés, précise si un contenu est exigé et, le cas échéant, indique le type de contenu. Voici la liste des profils de contrôle des métadonnées :

- TPSGC NFE –  Liste de métabalises propres à la Norme sur la facilité d'emploi des sites Web
- SCT  NFE –  Liste de métabalises propres à la Norme sur la facilité d'emploi des sites Web du Conseil du Trésor
- TPSGC – Balises de la NSI 2.0 et autres balises de TPSGC
- NSI 2.0 du SCT – Liste de métabalises propres à la NSI 2.0 du Conseil du Trésor
- Aucun – Aucune métabalise n’est obligatoire

Voici la liste des profils de contrôle des propriétés de fichier PDF :

- TPSGC – Propriétés de TPSGC (Title)
- Aucun – Aucune propriété n’est obligatoire

### Métabalises obligatoires

Le profil TPSGC NFE contient les métabalises suivantes :

| | | | | |
|----------------|---------------|---------------|---------------|---------------|
|dcterms.subject |dcterms.creator |dcterms.modified |description |title|
| dcterms.language  | dcterms.issued |dcterms.description | keywords|||

 
Le profil TPSGC contient les métabalises suivantes :

| | | | | |
|----------------|---------------|---------------|---------------|---------------|
|dc.title |dc.language |dc.publisher |dcterms.modified|keywords|
|dc.subject   | dc.creator |dcterms.issued |description	 |pwgsc.contact.email||

Le profil SCT  NFE contient les métabalises suivantes :

| | | | |
|----------------|---------------|---------------|---------------|
|dcterms.title    |dcterms.language |	dcterms.issued|	description|
|dcterms.subject	|dcterms.creator	|dcterms.modified	|title	|

Le profil NSI 2.0 du SCT contient les métabalises suivantes :

| | | | | |
|----------------|---------------|---------------|---------------|---------------|
|dc.title |dc.language |dc.publisher |dcterms.modified|keywords|
|dc.subject   | dc.creator |dcterms.issued |description	 |||

Le profil TPSGC contient la propriété de fichier PDF suivante :

- Title

### Contenu de métadonnées obligatoire

Bon nombre de métabalises et de propriétés de fichier PDF doivent contenir du texte compréhensible. L’outil peut vérifier l’absence de texte ou la présence de blancs uniquement (espaces, tabulations, etc.). Les métabalises qui nécessitent du contenu sont précisées dans un profil fourni par l’outil. 

Les métabalises du profil TPSGC qui doivent être associées à du contenu sont les suivantes :

| | | | | |
|----------------|---------------|---------------|---------------|---------------|
|dcterms.title |dc.language |dc.publisher |dcterms.modified|keywords|
|dc.subject  |dc.creator|dcterms.issued|description|pwgsc.contact.email||

Les métabalises du profil TPSGC NFE qui doivent être associées à du contenu sont les suivantes :

| | | | | |
|----------------|---------------|---------------|---------------|---------------|
|dcterms.title |dcterms.subject |dcterms.creator |description	|title|
|dcterms.language   |dcterms.issued  |dcterms.modified |dcterms.description|keywords||

 
Les métabalises du profil NSI 2.0 du SCT qui doivent être associées à du contenu sont les suivantes :

| | | | | |
|----------------|---------------|---------------|---------------|---------------|
|dcterms.title |dc.language |dc.publisher |dcterms.modified|keywords|
|dc.subject  |dc.creator|dcterms.issued|description|||	

### Contenu et format des métadonnées

Certaines métabalises doivent contenir des valeurs précises ou des valeurs dans un format précis. L’outil peut vérifier si un format de contenu particulier est présent (p. ex., valeurs de date) ou si le contenu est tiré d’un vocabulaire contrôlé. Par contre, il ne peut pas vérifier si une valeur est correcte. Les formats et les valeurs de contenu sont décrits en détail ci-dessous.

### Date Valeur

Le contenu des métabalises **dcterms.issued** et **dcterms.modified** est une date devant être exprimée selon le format AAAA-MM-JJ. L’outil vérifie si le contenu respecte ce format, si le mois est une valeur située entre 01 et 12 et si la date est une valeur située entre 01 et 31.

`<meta name="dcterms.issued" scheme="W3CDTF" content="2005-11-21" />`

Vérifie si les dates sont uniformes :

La date **dcterms.modified** doit être antérieure à la date **dcterms.issued**.

### Code de langue

Le contenu de la métabalise **dc.language** est un code de langue de trois caractères.

`<meta name="dc.language" scheme="ISO639 " content="fra" />`

### Sujet Valeur

Le contenu de la métabalise **dc.subject**, qui figure sur les pages Web de TPSGC, est une liste de termes décrivant le sujet de la page. Ces termes sont sélectionnés parmi un vocabulaire contrôlé, soit le [Thésaurus des sujets de base du gouvernement du Canada](http://www.thesaurus.gc.ca/default.asp?lang=Fr&n=E5807AB0-1). Ils doivent être séparés par des points-virgules et choisis dans la liste des descripteurs (et non celle des non-descripteurs). L’outil vérifie si les termes de la métabalise **dc.subject** sont tirés du thésaurus qui correspond à la langue de la page. 

`<meta name="dc.subject" scheme="gccore" content="Bulletin, Information, sources information" />`

### Adresse électronique

Le contenu de la métabalise **pwgsc.contact.email** est une adresse électronique. L’outil vérifie si le contenu est une adresse électronique bien formée. Il ne vérifie toutefois pas si l’adresse est valide.

`<meta name="pwgsc.contact.email" content="questions@pwgsc-tpsgc.gc.ca"/>`

### Schéma
Le schéma de certaines métabalises doit contenir des valeurs précises. Le profil NSI 2.0 du SCT requiert l’utilisation des valeurs de schéma suivantes pour les métabalises indiquées :

| Métabalise| Schéma|
| ------------- |:-------------:|
|dcterms.issued |	W3CDTF|
|dcterms.modified|	W3CDTF|
|dc.language	|ISO639-2/T|
|dc.subject	|gccore|

Le profil TPSGC NFE requiert l’utilisation des valeurs de schéma suivantes pour les métabalises indiquées :

	 
| Métabalise| Schéma|
| ------------- |:-------------:|
|dcterms.issued 	|W3CDTF|
|dcterms.modified	|W3CDTF|
|dcterms.language	|ISO639-2|
|dcterms.subject	|gccore|


L’outil signale une erreur de type Contenu invalide si une métabalise n’est pas accompagnée du schéma correspondant.

### Propriétés de fichier PDF

L’ensemble de propriétés de fichier PDF obligatoires est précisé dans un profil fourni par l’outil. Le profil TPSGC contient la propriété de fichier PDF suivante :
- Title

## Vérification de l’accessibilité

La fonction de vérification de l’accessibilité (aussi appelée Contrôle de qualité technique) soumet les documents Web à un certain nombre d’essais relatifs à l’accessibilité. Un profil de jeux d’essais sert à déterminer les vérifications à effectuer et à consigner dans le rapport.

### Profils de vérification de l’accessibilité

L’outil se sert d’un profil pour dresser la liste des jeux d’essais à effectuer et à consigner dans le rapport. Voici la liste des profils de vérification de l’accessibilité :

- WCAG 2.0 – Jeux d’essais du WCAG 2.0

Vous trouverez ci-dessous la liste des jeux d’essais par profil. Les éléments vérifiés et, s’il y a lieu, les éléments non vérifiés sont indiqués pour chaque jeu d’essais.

La vérification de l’accessibilité se résume à vérifier si les balises appropriées ont été utilisées et si du texte a été inséré aux endroits nécessaires. La valeur du contenu n’est jamais contrôlée; un jeu d’essais peut vérifier si des équivalents textuels sont présents, mais il ne peut pas s’assurer que ces équivalents sont adéquats (p. ex., description valide d’une image). 

### WCAG 2.0

Ce profil contient les jeux d’essais du WCAG 2.0.

### WCAG_2.0-C28 – 1.4.4 C28
| | |
|----------------|---------------|
| **Description**  | Spécifier la taille des conteneurs de texte en utilisant des unités em.|
| **Vérifie**       | Vérifie que les propriétés de hauteur et de largeur sont précisées en em pour toutes les classes dont le nom est « input.* ».|
| **Ne vérifie pas**   | Les styles utilisés pour les conteneurs de texte dont le nom n’est pas « input.* ».|

### WCAG_2.0-F3 – 1.1.1 F3
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 1.1.1 consistant à utiliser les CSS pour inclure une image qui véhicule une information importante.|
||Les images sont considérées non décoratives si elles sont spécifiées par la configuration de l’outil (liste d’images non décoratives) ou si la première occurrence d’une image dans un site comprend le texte alt.|
| **Vérifie**       | Vérifie si des images non décoratives sont chargées par des feuilles de style en cascade.|
| **Ne vérifie pas**   | Si l’information est fournie à des technologies assistives et est également disponible lorsque l’image de la feuille de style en cascade n’est pas affichée.|

### WCAG_2.0-F4 – 2.2.2 F4
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 2.2.2 consistant à utiliser text-decoration:blink sans mécanisme pour l'arrêter en moins de 5 secondes.|
| **Vérifie**       | Recherche parmi tous les styles une propriété _text-decoration_ dont la valeur est _blink_.|
| **Ne vérifie pas**   | Si les styles sont effectivement utilisés dans le document.|


### WCAG_2.0-F16
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 2.2.2 consistant à inclure un contenu défilant lorsque le mouvement n'est pas essentiel à l'activité sans inclure aussi un mécanisme pour mettre ce contenu en pause et pour le redémarrer.|
| **Vérifie**       | Vérifie la présence d’une balise `<marquee>`.|
| **Ne vérifie pas**   | Tout autre mécanisme (p. ex., de script) qui génère du contenu en mouvement.|


### WCAG_2.0-F17 – 1.3.1, 4.1.1 F17 
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 1.3.1 et 4.1.1 lié à l'insuffisance d'information dans le DOM pour déterminer des relations univoques en HTML, par exemple, entre les étiquettes ayant un même id.|
| **Vérifie**       | Vérifie que les valeurs des attributs _accesskey_ et _for_ sont uniques.|
||Vérifie que les valeurs d’attribut liées à une valeur _idref_ ont une valeur _id_ correspondante.|
||Vérifie que les valeurs de l’attribut _accesskey_ se composent d’un seul caractère.|
||**Remarque :** Les valeurs _id_ en double sont signalées à l’aide du code d’erreur F77.|
| **Ne vérifie pas**   | Que toutes les valeurs énumérées après l’attribut _axis_ ont une valeur id correspondante dans une cellule d’en-tête du même tableau (tableaux qui utilisent l’attribut axis).|
||Que la valeur de l’attribut _usemap_ a une valeur _id_ correspondante si cet attribut n’est pas un URI (images cliquables côté client).|


### WCAG_2.2-F25 – 2.4.2 F25
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 2.4.2 survenant quand le titre de la page Web n'identifie pas son contenu.|
| **Vérifie**       | Vérifie si le titre est absent.|
||Vérifie si le titre est le même que le nom de fichier dans l’URL du document.|
||Vérifie si le titre contient des valeurs invalides, comme un document sans titre.|


### WCAG_2.0-F30 – 1.1.1, 1.2.1 F30
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 1.1.1 et 1.2.1 consistant à utiliser un équivalent textuel qui n'est pas équivalent (par exemple nom de fichier ou texte par défaut).|
| **Vérifie**       | Vérifie que l’attribut alt des balises `<img>` correspond à l’attribut _src_.|
||Vérifie si tous les attributs _alt_ correspondent à des valeurs invalides, comme une photo, une image ou un graphique.|
| **Ne vérifie pas**   | Les autres équivalents qui ne sont pas de véritables équivalents textuels.|


### WCAG_2.0-F32 – 1.3.2 F32
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 1.3.2 consistant à utiliser des caractères blancs pour contrôler l'espacement à l'intérieur d'un mot. |
| **Vérifie**       | Vérifie s’il y a des espaces dans les mots. |


### WCAG_2.0-F38 - 1.1.1 F38
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 1.1.1 consistant à omettre l'attribut alt pour un contenu non textuel utilisé de façon décorative, seulement en HTML.|
||Les images ou les applets sont considérées décoratives si elles sont spécifiées par la configuration de l’outil (liste d’images décoratives) ou si la première occurrence d’une image ou d’un applet dans un site ne comprend pas de texte alt.|
| **Vérifie**       | Vérifie s’il manque des images décoratives ou des applets à l’attribut _alt_.|


### WCAG_2.0-F39 - 1.1.1 F39
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 1.1.1 consistant à fournir un équivalent textuel non vide (par exemple alt="espaceur" ou alt="image") pour des images qui doivent être ignorées par les technologies d'assistance.|
||Les images sont considérées décoratives si elles sont spécifiées par la configuration de l’outil (liste d’images décoratives) ou si la première occurrence d’une image dans un site ne comprend pas de texte alt.|
| **Vérifie**       | Vérifie si l’attribut _alt_ est une chaîne vide pour les images décoratives.|


### WCAG_2.0-F40 – 2.2.1, 2.2.4 F40
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 2.2.1 et 2.2.4 consistant à utiliser une redirection meta avec un délai.|
| **Vérifie**       | Recherche le paramètre `<meta http-equiv=”refresh”>` avec délai et adresse URL.|


### CAG_2.0-F41 – 2.2.1, 2.2.4, 3.2.5 F41
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 2.2.1, 2.2.4 et 3.2.5 consistant à utiliser meta refresh avec un délai.|
| **Vérifie**       | Recherche le paramètre `<meta http-equiv=”refresh”>` avec délai, mais sans adresse URL.|


### WCAG_2.0-F42 – 1.3.1, 2.1.1 F42
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 1.3.1 et 2.1.1 consistant à utiliser des événements de scripts pour émuler des liens d'une manière qui n'est pas déterminable par un programme informatique.|
| **Vérifie**       | Recherche les attributs _onclick_ ou _onkeypress_ dans des balises autres que `<a>`, `<area>`, `<input>` ou `<select>`.|


### WCAG_2.2-F43 – 1.3.1 F43 
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 1.3.1 consistant à utiliser un balisage structurel d'une façon qui ne représente pas les relations à l'intérieur du contenu.|
| **Vérifie**       | Vérifie la balise `<fieldset>` utilisée à l’extérieur de `<form>`.|
||Vérifie la balise `<hr>` utilisée à des fins décoratives (c.-à-d. `<hr>` suivi d’un autre `<hr>`, ou un en-tête suiv de `<hr>`).|
| **Ne vérifie pas**   | La signification sémantique d’autres balises.|


### WCAG_2.0-F47 – 2.2.2 F47
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 2.2.2 consistant à utiliser l'élément blink.|
| **Vérifie**       | Recherche la balise `<blink>`.|


### WCAG_2.0-F54 - 2.2.1 F54
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 2.1.1 consistant à utiliser seulement des événements au pointeur (y compris par geste) pour une fonction.|
| **Vérifie**       | Vérifie s’il y a uniquement des gestionnaires d’événements liés au pointeur de la souris.|


### WCAG_2.0-F55 - 2.1.1, 2.4.7, 3.2.1 F55
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 2.1.1, 2.4.7 et 3.2.1 consistant à utiliser un script pour enlever le focus lorsque le focus est reçu.|
| **Vérifie**       | Vérifie la fonction javascript _this.blur_.|


### WCAG_2.0-F58 – 2.2.1 F58
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 2.2.2 consistant à utiliser une technique côté serveur pour automatiquement rediriger la page après un arrêt.|
| **Vérifie**       | Vérifie la présence d’une zone « Refresh » avec un délai supérieur à 0 dans l’en-tête HTTP.|


### WCAG_2.0-F65 – 1.1.1 F65
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 1.1.1 consistant à omettre l'attribut alt sur les éléments _img_, _area_ et input de type « image ».|
| **Vérifie**       | Recherche l’attribut alt dans les balises `<img>`, `<area>` et `<input type=”image”>`.|


### WCAG_2.0-F66 – 3.2.3 F66
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 3.2.3 consistant à présenter les liens de navigation dans un ordre relatif différent sur différentes pages.|
| **Vérifie**       | Vérifie l’ordre relatif des liens de navigation de toutes les pages.  L’ordre des liens de navigation d’un écran de connexion au site est utilisé implicitement comme ordre relatif. |
| **Ne vérifie pas**   | S’il existe des liens de navigation de site multiples qui incluent le même texte d’appel; ces liens ne sont pas vérifiés.|


### WCAG_2.0-F68 – 1.3.1, 4.1.2 F68
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 1.3.1 et 4.1.2 lié au fait que l'association entre l'étiquette et le composant d'interface utilisateur n'est pas déterminable par programmation.|
| **Vérifie**       | Vérifie la présence d’une association implicite entre les étiquettes et les balises input ou select.|
||Vérifie la présence de texte servant d’étiquette pour les balises input ou select.|


### WCAG_2.0-F70 – 4.1.1 F70
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 4.1.1 lié à l'ouverture et à la fermeture incorrecte des balises et des attributs.|
| **Vérifie**       | S’il manque des balises fermées dans les balises qui ne peuvent être imbriquées (p. ex., `<a>` et `<h1>`).|
| **Ne vérifie pas**   | S’il manque des crochets d’ouverture (<) ou de fermeture (>) aux balises;|
||S’il manque une / initiale aux balises de fermeture pour indiquer qu’il s’agit d’une balise de fermeture;|
||S’il y a des valeurs d’attribut avec un guillemet d’ouverture mais non de fermeture. Les valeurs d’attribut doivent être entre guillemets, sauf dans certains langages de balises;|
||S’il manque de l’espace entre les attributs;|
||S’il y a de l’espace dans les valeurs d’attributs sans guillemets;|
||S’il manque un élément de balise de clôture aux éléments qui n’acceptent pas la syntaxe d’éléments vides;|


### WCAG_2.0-F77 – 4.1.1 F77
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 4.1.1 lié à la duplication des valeurs de type ID.|
| **Vérifie**       | Vérifie qu’il n’y a pas de valeurs _id_ en double.|


### WCAG_2.0-F87 – 1.3.1 F87
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 1.3.1 consistant à utiliser les pseudo-éléments _:before_ et _:after_ et la propriété content en CSS.|
| **Vérifie**       | Vérifie si la propriété « content » des styles qui utilisent le pseudo-élément _:before_ ou _:after_ contient une chaîne entre guillemets.|
| **Ne vérifie pas**   | Si le contenu est décoratif.|


### WCAG_2.0-F89 – 2.4.4, 2.4.9, 4.1.2 F89
| | |
|----------------|---------------|
| **Description**  | Échec du critère de succès 2.4.4, 2.4.9 et 4.1.2 consistant à utiliser un attribut alt vide pour une image qui est le seul contenu d'un lien.|
| **Vérifie**       | Vérifie si l’attribut alt d’une image est vide si l’image est le seul contenu d’un lien.|


### WCAG_2.0-G18 – 1.4.3 G18
| | |
|----------------|---------------|
| **Description**  | S'assurer qu'un rapport de contraste d'au moins 4,5 pour 1 existe entre le texte (et le texte sous forme d'image) et l'arrière-plan du texte.|
| **Vérifie**       | Vérifie, dans les fichiers CSS, les styles qui précisent une couleur d’avant-plan et une couleur d’arrière-plan. Vérifie si le rapport de contraste des couleurs est acceptable.|
| **Ne vérifie pas**   | Les images.|
||La taille des polices.|
||L’effet des styles multiples.|


### WCAG_2.0-G19 – 2.3.1 G19
| | |
|----------------|---------------|
| **Description**  | S'assurer qu'aucun composant du contenu ne flashe plus de trois fois dans une même période d'une seconde.|
| **Vérifie**       | Vérifie toutes les images de type _image/gif_ pour voir si plus de trois trames sont affichées par seconde.|
||**Remarque :** Les trames ne provoquent pas toujours le clignotement du contenu.|
| **Ne vérifie pas**   | Tout autre type de contenu animé (p. ex., clignotement).|


### CAG_2.0-G115 – 1.3.1 G115
| | |
|----------------|---------------|
| **Description**  | Utiliser les éléments sémantiques pour baliser la structure.|
| **Vérifie**       | Vérifie que les documents PDF contenant des balises.|
| **Ne vérifie pas**   | S’il manque d’autres balisages.|


### WCAG_2.0_G125 – 2.4.5 G125
| | |
|----------------|---------------|
| **Description**  | Fournir des liens de navigation vers les pages Web reliées.|
| **Vérifie**       | Vérifie qu’il y a au moins 1 lien dans les documents HTML.|
| **Ne vérifie pas**   | Si les liens pointent vers de l’information reliée.|


### CAG_2.0_G130 – 2.4.6 G130
| | |
|----------------|---------------|
| **Description**  | Fournir des en-têtes de section descriptifs.|
| **Vérifie**       | Vérifie qu’il y a au moins 1 lien dans les documents HTML.|
| **Ne vérifie pas**   | Vérifie s’il y a des en-têtes (h1, h2, h3, …) dans la zone de contenu des pages HTML.|
||Vérifie s’il y a du texte dans les balises de début et de fin des en-têtes (p. ex., `<h1></h1>`).|


### WCAG_2.0-G134 – 4.1.1 G134
| | |
|----------------|---------------|
| **Description**  | Valider les pages Web.|
| **Vérifie**       | Indique l’état de l’outil de validation du type de contenu (p. ex., HTML, CSS, JavaScript). L’information détaillée sur les problèmes de validation est signalée par les fonctions de validation.|


### WCAG_2.0-G142 – 1.4.4 G142
| | |
|----------------|---------------|
| **Description**  | Utiliser une technologie qui permet l'utilisation du zoom dans des agents utilisateur communément disponibles.|
| **Vérifie**       | Vérifie si les attributs sur la taille de la police dans les feuilles de style en cascade sont spécifiés à l’aide de polices nommées, d’unités em ou de pourcentages.|
| **Ne vérifie pas**   | Vérifie que l’ensemble du contenu et des fonctions sont disponibles.|


### CAG_2.0-G145 – 1.4.3 G145
| | |
|----------------|---------------|
| **Description**  | S'assurer qu'un rapport de contraste d'au moins 3 pour 1 existe entre le texte (et le texte sous forme d'image) et l'arrière-plan du texte.|
| **Vérifie**       | Vérifie, dans les fichiers CSS, les styles qui précisent une couleur d’avant-plan et une couleur d’arrière-plan. Vérifie si le rapport de contraste des couleurs est acceptable.|
| **Ne vérifie pas**   | Les images.|
||La taille des polices.|
||L’effet des styles multiples.|


### CAG_2.0-G152 – 2.2.2 G152
| | |
|----------------|---------------|
| **Description**  | Configurer les gifs animés pour qu'ils s'arrêtent de clignoter après n cycles (pendant cinq secondes).|
| **Vérifie**       | Vérifie que le clignotement des images GIF est inférieur à cinq secondes.|


### WCAG_2.0-G197 – 3.2.4 G197
| | |
|----------------|---------------|
| **Description**  | Utiliser les étiquettes, les noms et les équivalents textuels de façon cohérente pour des contenus ayant la même fonctionnalité.|
||Les liens dans la zone de contenu d’une page sont vérifiés uniquement par rapport aux autres liens dans la même page. Les liens situés dans la zone de navigation d’une page sont vérifiés par rapport aux autres liens de navigation dans toutes les pages.|
| **Vérifie**       | Vérifie si les liens, y compris ceux d’images, vers la même adresse ont le même texte d’ancrage.|
||Vérifie si les liens, y compris ceux d’images, vers la même adresse ont le même texte _alt_.
||Vérifie si les liens, y compris ceux d’images, vers la même adresse ont le même texte title.|
| **Ne vérifie pas**   | Cette vérification porte sur du texte identique, et non du texte semblable, afin que les fausses erreurs puissent être soulignées.|


### WCAG_2.0-H2 – 1.1.1 H2
| | |
|----------------|---------------|
| **Description**  | Combiner en un même lien une image et un intitulé de lien pour la même ressource.|
| **Vérifie**       | Vérifie si le texte d’appel d’un lien est identique au texte « alt » d’une image contenue dans le lien.|
| **Ne vérifie pas**   | S’il y a un élément dans une cellule de tableau adjacente qui possède le même attribut _href_ et la même description.|


### WCAG_2.0-H24 – 1.1.1, 2.4.4 H24
| | |
|----------------|---------------|
| **Description**  | Fournir un équivalent textuel pour l'élément area d'une image à zones cliquables.|
| **Vérifie**       | Vérifie que la balise `<area>` a un attribut _alt_.|
| **Ne vérifie pas**   | Si l’équivalent textuel précisé par l’attribut _alt_ a la même utilité que la partie d’une image cliquable à laquelle renvoie l’élément _area_.|


### WCAG_2.0-H25 – 2.4.2 H25
| | |
|----------------|---------------|
| **Description**  | Donner un titre à l'aide de l'élément title.|
| **Vérifie**       | Vérifie que la balise `<title>` du document n’est pas vide.|
| **Ne vérifie pas**   | Si le titre décrit le document.|


### WCAG_2.0-H27 – 1.1.1 H27
| | |
|----------------|---------------|
| **Description**  | Fournir un équivalent textuel et non textuel pour un objet.|
| **Vérifie**       | Vérifie qu’il y a du texte entre les balises `<object></object>`.|


### WCAG_2.0-H30 – 1.1.1, 2.4.4 H30
| | |
|----------------|---------------|
| **Description**  | Fournir un intitulé de lien qui décrit la fonction du lien pour un élément anchor.|
| **Vérifie**       | Vérifie s’il y a plusieurs liens ayant le même texte d’appel, mais des valeurs href différentes.|
||Recherche des liens « click here ».|
||Vérifie si le texte d’appel est identique à la valeur _href_ (c.-à-d. si le texte d’appel est une adresse URL).|
||Vérifie si le texte d’appel d’un lien est absent.|
| **Ne vérifie pas**   | Vérifie que le texte du lien décrit l’objet du lien.|


### WCAG_2.0-H32 – 3.2.2 H32
| | |
|----------------|---------------|
| **Description**  | Fournir un bouton submit.|
| **Vérifie**       | Vérifie que tous les formulaires ont un bouton de soumission (`<input type="submit">`, `<input type="image">` ou `<button type="submit">`).|


### WCAG_2.0-H33 – 2.4.4 H33
| | |
|----------------|---------------|
| **Description**  | Compléter l'intitulé du lien à l'aide de l'attribut title.|
| **Vérifie**       | Vérifie si l’attribut _title_ de la balise d’ancrage n’est pas le même que celui de _href_.|
| **Ne vérifie pas**   | Ne vérifie pas si le titre et le texte du lien décrivent l’objet du lien.|


### WCAG_2.0-H35 – 1.1.1 H35
| | |
|----------------|---------------|
| **Description**  | Fournir un équivalent textuel pour l'élément applet.|
| **Vérifie**       | Vérifie que les balises `<applet>` comportent un attribut alt avec du contenu.|
||Vérifie qu’il y a du texte entre les balises `<applet>` et `</applet>`.|


### CAG_2.0-H36 – 1.1.1 H36
| | |
|----------------|---------------|
| **Description**  | Utiliser un attribut alt sur une image utilisée comme bouton soumettre.|
| **Vérifie**       | Vérifie que toutes les balises `<input type="image">` comportent un attribut _alt_ avec du contenu.|
| **Ne vérifie pas**   | Vérifie si l’attribut alt indique la fonction du bouton.|


### WCAG_2.0-H39 – 1.3.1 H39
| | |
|----------------|---------------|
| **Description**  | Utiliser l'élément caption pour associer un titre de tableau avec les données du tableau.|
| **Vérifie**       | Si un tableau comporte à la fois un attribut `<summary>` et un élément `<caption>`, vérifie que les deux ne sont pas identiques.|
| **Ne vérifie pas**   | S’il s’agit d’un tableau de disposition ou d’un tableau de données.|
||Que les tableaux de disposition ne renferment pas d’élément `<caption>`.|
||Vérifie si le libellé spécifie la table.|


### WCAG_2.0-H42 – 1.3.1 H42
| | |
|----------------|---------------|
| **Description**  | Utiliser h1-h6 pour identifier les en-têtes de section.|
| **Vérifie**       | Vérifie qu’il y a du contenu entre les balises `<h#>` et `</h#>`.|
| **Ne vérifie pas**   | Que des balises d’en-tête de section sont utilisées lorsque le contenu est un en-tête de section.|
||Que des balises d’en-tête de section ne sont pas utilisées lorsque le contenu n’est pas un en-tête de section.|


### WCAG_2.0-H43 – 1.3.1 H43
| | |
|----------------|---------------|
| **Description**  | Utiliser les attributs id et headers pour associer les cellules de données avec les cellules d'en-têtes dans les tableaux de données.|
| **Vérifie**       | Vérifie qu’il y a des en-têtes dans le tableau.|
| **Ne vérifie pas**   | S’il s’agit d’un tableau de disposition ou d’un tableau de données.|


### WCAG_2.0-H44 – 1.1.1, 1.3.1, 3.3.2, 4.1.2 H44
| | |
|----------------|---------------|
| **Description**  | Utiliser l'élément label pour associer les étiquettes avec les champs de formulaire.|
| **Vérifie**       | Vérifie qu’il existe une balise `<label>` avec un attribut _for_ correspondant à la valeur de l’attribut _id_ pour la balise `<input>` dont la valeur n’est pas _hidden_ ni _readonly_.|
||Vérifie qu’il existe une balise `<label>` avec un attribut _for_ correspondant à la valeur de l’attribut _id_ pour la balise `<textarea>`.|
||Vérifie que la balise `<label>` se trouve avant la balise `<input>` dans la chaîne HTML si la balise `<input>` prend la valeur « text », « file » ou « password ».|
||Vérifie que la balise `<label>` se trouve avant la balise `<textarea>` dans la chaîne HTML.|
||Vérifie que la balise `<label>` se trouve après la balise `<input>` dans la chaîne HTML si la balise `<input>` prend la valeur « checkbox » ou « radio ».|
| **Ne vérifie pas**   | Si l’étiquette est visible.|
||Vérifie si la vignette spécifie l’objet du contrôle du formulaire.|


### WCAG_2.0-H45 – 1.1.1 H45
| | |
|----------------|---------------|
| **Description**  | Utiliser longdesc.|
| **Vérifie**       | Vérifie que tout attribut _longdesc_ d’une balise `<img>` a un contenu.|
||Vérifie que la valeur de l’attribut _longdesc_ est un URI valide.|
| **Ne vérifie pas**   | Que l’URI cible contient une description du contenu non textuel.|


### WCAG_2.0-H46 – 1.1.1 H46
| | |
|----------------|---------------|
| **Description**  | Utiliser noembed avec embed.|
| **Vérifie**       | Vérifie que le nombre de balises `<embed>` est identique à celui des balises `<noembed>`.|
| **Ne vérifie pas**   | Qu’un élément `<embed>` comporte un élément enfant `<noembed>`.|
||Qu’un élément enfant `<noembed>` suit immédiatement un élément `<embed>`.|