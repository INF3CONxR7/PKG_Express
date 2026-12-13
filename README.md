<p align="center">
  <img src="https://zupimages.net/up/26/50/gkv5.png" alt="Logo de PKG Express" width="128">
</p>

<h1 align="center">PKG Express</h1>

<p align="center">
  Transforme un dossier de jeu PS3 en fichier <b>.pkg</b> installable, vérifié de bout en bout,<br>
  pour une PS3 avec CFW ou HEN, ou pour l’émulateur RPCS3.
</p>

<p align="center">
  <a href="https://github.com/INF3CONxR7/PKG_Express/releases/latest"><img src="https://img.shields.io/github/v/release/INF3CONxR7/PKG_Express?label=t%C3%A9l%C3%A9charger&color=FF5B23" alt="Télécharger"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6" alt="Windows 10 et 11">
  <a href="https://discord.gg/TbFYvqsh5z"><img src="https://img.shields.io/badge/Discord-rejoindre-5865F2?logo=discord&logoColor=white" alt="Serveur Discord"></a>
</p>

---

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Aperçu](#aperçu)
- [Installation](#installation)
- [Créer un PKG](#créer-un-pkg)
- [Installer le PKG sur la PS3 ou dans RPCS3](#installer-le-pkg-sur-la-ps3-ou-dans-rpcs3)
- [Envoyer le PKG par FTP](#envoyer-le-pkg-par-ftp)
- [Finaliser un PKG debug](#finaliser-un-pkg-debug)
- [Historique et paramètres](#historique-et-paramètres)
- [Raccourcis clavier](#raccourcis-clavier)
- [Mises à jour](#mises-à-jour)
- [Activité Discord](#activité-discord)
- [En cas de problème](#en-cas-de-problème)
- [Désinstaller](#désinstaller)
- [Crédits et licences](#crédits-et-licences)
- [Support](#support)
- [English](#english)

## Fonctionnalités

- **Trois étapes** : un dossier, une étiquette, une console. PKG Express s’occupe du reste.

- **Étiquette remplie toute seule** : titre, TITLE_ID et version sont lus dans `PARAM.SFO`. Le Content ID est repris de
  `PARAM.SFO`, ou construit avec le début réglé dans les paramètres (`EP0001` par défaut), le TITLE_ID et le titre ; son
  format (36 caractères) est contrôlé pendant la saisie.

- **Icônes de la PS3 dans les titres** : les « emojis » d’un titre lu dans `PARAM.SFO` (bouton PS, flamme, trophées…),
  des icônes que la console dessine elle-même, s’affichent comme sur la PS3 (une icône animée reste fixe).

- **Inspection du dossier** avant l’emballage : `PARAM.SFO`, `ICON0.PNG`, `PIC1.PNG`, `EBOOT.BIN`, `USRDIR` et
  `SND0.AT3`. Les miniatures d’`ICON0.PNG` et de `PIC1.PNG` s’ouvrent en grand, et un bouton lecture / pause fait
  écouter la musique du menu (`SND0.AT3`, en ATRAC3 comme en ATRAC3plus).

- **Deux formats** : PKG **retail** (finalisé) pour une PS3 avec CFW ou HEN, ou PKG **debug** pour RPCS3 et les consoles
  de développement.

- **Vérifié de bout en bout** (vérification activée par défaut) : structure du paquet, sommes de contrôle et chaque
  fichier relu dans le PKG puis comparé au dossier du jeu.

- **Ton dossier n’est jamais modifié** : le PKG est créé à côté (par défaut) ou dans le dossier de ton choix, jamais
  dedans.

- **Pause, reprise et annulation**, avec l’avancement, le temps restant et un journal.

- **Envoi sur la PS3 par FTP** (webMAN MOD ou multiMAN), à la demande ou tout seul après la création.

- **Finalisation d’un PKG debug** en PKG retail.

- **Historique** des PKG créés, avec recherche et export CSV.

- **Interface en trois langues** : français, anglais et espagnol ; thème **Clair**, **Sombre** ou **Système** (qui suit
  Windows).

- **Mises à jour signées**, recherchées au démarrage et installées quand tu le demandes.

- **Activité Discord** : ton profil Discord peut montrer l’écran ouvert et le nombre de PKG créés, jamais le nom d’un
  jeu ni un chemin.

- **Au clavier aussi** : Entrée lance l’action principale de l’écran, Échap revient en arrière, Tab passe d’un contrôle
  à l’autre, entouré d’un contour bleu. Les lecteurs d’écran, comme le Narrateur de Windows, reçoivent le nom des
  boutons et des champs, et les annonces importantes.

## Aperçu

<p align="center">
  <img src="Aper%C3%A7u/apercu-accueil.png" alt="Accueil : glisse ton dossier de jeu" width="49%">
  <img src="Aper%C3%A7u/apercu-etiquette.png" alt="Étiquette remplie depuis PARAM.SFO, et inspection du dossier avec les miniatures d’ICON0.PNG et de PIC1.PNG" width="49%">
  <img src="Aper%C3%A7u/apercu-emballage.png" alt="Emballage terminé, avec le journal" width="49%">
  <img src="Aper%C3%A7u/apercu-termine.png" alt="PKG prêt à installer, avec ses trois vérifications" width="49%">
</p>

<p align="center"><i>Captures faites avec un jeu d’exemple.</i></p>

## Installation

1. Ouvre la [dernière version](https://github.com/INF3CONxR7/PKG_Express/releases/latest) et télécharge
   **`PKGExpress-win-x64.zip`**. L’autre fichier de la version, `PKGExpress-win-x64.zip.sig`, sert au programme de
   mise à jour : inutile de le télécharger. Les archives **Source code**, que GitHub ajoute à chaque version, ne
   contiennent que cette page.

2. Extrais l’archive à l’endroit de ton choix, par exemple dans Documents ou sur le Bureau : tu obtiens le dossier
   **`PKGExpress-win-x64`**. Garde-le tel quel, avec ses sous-dossiers `Audio` et `Update`, sans renommer ses
   fichiers : le dossier `Audio` sert à écouter la musique du menu des jeux, et le dossier `Update` contient le
   programme de mise à jour, `PKG Express Update.exe`, qui installe les nouvelles versions.

   ```
   PKGExpress-win-x64\
   ├─ PKG Express.exe                          l’application
   ├─ LICENSE                                  licence de PKG Express
   ├─ Audio\
   │  ├─ PKG Express Audio.exe                 décodeur ATRAC3 (écoute de SND0.AT3)
   │  ├─ atrac3.acm                            codec ATRAC3 de Sony
   │  └─ PKG_Express.Atrac3Plus.dll            décodeur ATRAC3plus
   └─ Update\
      └─ PKG Express Update.exe                programme de mise à jour
   ```

3. Lance **`PKG Express.exe`** depuis ce dossier. L’application s’ouvre en français : pour changer de langue, clique
   sur la roue dentée en haut à droite (**Paramètres**), puis sur **Général** ; choisis ta langue dans la liste
   **Langue** et clique sur **Enregistrer**.

Il faut un PC sous **Windows 10 ou 11 (64 bits)**. Rien d’autre à installer : le runtime .NET est inclus dans les
exécutables, et le décodeur ATRAC3 du dossier `Audio` se sert du .NET Framework déjà présent dans Windows. Aucun droit
d’administrateur n’est nécessaire, sauf pour installer une mise à jour si l’application est rangée dans un dossier
protégé comme `C:\Program Files`.

> **Windows SmartScreen** : les exécutables ne sont pas signés Authenticode, Windows peut donc afficher « Windows a
> protégé votre ordinateur ». Clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.

## Créer un PKG

1. **Dossier** : glisse le dossier du jeu sur la fenêtre, ou clique sur **Choisir un dossier** (ou Ctrl + O). C’est le
   dossier qui contient `PARAM.SFO`, par exemple `PS3_GAME`, ou `NPEB01899` pour un jeu rangé sous son TITLE_ID. Le
   dossier qui contient `PS3_GAME` est accepté aussi : c’est alors `PS3_GAME` qui est emballé, sans conversion.

2. **Étiquette** : vérifie ce qui a été lu. Le Content ID doit faire 36 caractères au format
   `XX0000-TITLEID00_00-NOMDUPAQUET00000` : la pastille **VALIDE** le confirme. Le dossier d’installation, le type de
   contenu et le DRM (Gratuit par défaut) se changent aussi. À droite, l’**inspection du dossier** signale ce qui manque
   ou peut poser problème (icône, EBOOT, musique du menu…). Sans `PARAM.SFO`, le dossier est accepté, mais tu dois
   compléter l’étiquette toi-même. Clique ensuite sur **Continuer**.

   Dans l’inspection du dossier, clique sur la miniature d’`ICON0.PNG` ou de `PIC1.PNG` pour voir l’image en grand
   (**Fermer**, Échap ou un clic à côté de l’image la referme). Le bouton rond à droite de `SND0.AT3` joue la musique du
   menu ; un nouveau clic la met en pause, puis la reprend. Elle est jouée une fois, sans boucle, et s’arrête quand tu
   quittes l’étiquette ou que tu changes de dossier.

3. **Destination** : choisis la console.

   | Choix | PKG créé | Pour |
   |---|---|---|
   | **PS3 avec CFW ou HEN** (recommandé) | retail, finalisé | une PS3 avec CFW ou HEN : le PKG n’a pas de signature Sony |
   | **RPCS3 ou console de debug** | debug, non finalisé | l’émulateur RPCS3 et les consoles de développement |

   Par défaut, le PKG est enregistré **à côté du dossier du jeu** (jamais dedans), sous le nom `{TITRE}_{TITLE_ID}.pkg`
   (par exemple `Mon_monde_Survie_NPEB01899.pkg`). **Parcourir…** change le dossier, et tu peux modifier le nom dans le
   champ **Nom du fichier**. La taille du PKG et une durée estimée s’affichent avant l’emballage. L’interrupteur
   **Vérifier le PKG une fois créé** est allumé par défaut : s’il est éteint, le PKG n’est pas relu, et son tampon
   indique **NON VÉRIFIÉ**. Clique ensuite sur **Créer le PKG**.

4. **Emballage** : suis l’avancement et le journal. Tu peux cliquer sur **Mettre en pause**, puis sur **Reprendre**, ou
   sur **Annuler** : le PKG en cours n’est alors pas gardé. À 100 %, clique sur **Voir le PKG**.

L’écran **Ton PKG est prêt** montre les trois vérifications : **Structure du paquet**, **Sommes de contrôle** et
**Contenu relu**. Le tampon **PRÊT À INSTALLER** n’apparaît que si elles ont toutes réussi ; un PKG qui échoue à la
vérification n’est pas gardé. **Ouvrir le dossier** affiche le PKG dans l’Explorateur.

## Installer le PKG sur la PS3 ou dans RPCS3

**PS3 avec CFW ou HEN** (PKG retail ; un PKG debug se [finalise](#finaliser-un-pkg-debug) d’abord) :

1. Copie le PKG à la racine d’une clé USB formatée en FAT32.

2. Branche la clé sur la PS3, puis ouvre le gestionnaire de paquets.

3. Installe le PKG : un jeu apparaît ensuite dans la colonne **Jeu** du menu ; un thème se choisit dans
   **Paramètres › Paramètres des thèmes** ; des données complètent le jeu déjà installé.

Une clé en FAT32 ne peut pas contenir un fichier de plus de 4 Go : dans ce cas, envoie le PKG par FTP sur le disque dur
de la console.

**RPCS3** (PKG debug) : ouvre RPCS3, puis le menu **File › Install Packages/Raps/Edats** (RPCS3 est en anglais), et
choisis le PKG. Un jeu apparaît ensuite dans la liste des jeux de RPCS3.

## Envoyer le PKG par FTP

Il faut, sur la PS3, un serveur FTP lancé : **webMAN MOD** ou **multiMAN**. La PS3 et le PC doivent être sur le même
réseau.

1. **Paramètres › Envoi FTP** : tape l’**adresse IP de la PS3** (elle est visible dans les paramètres réseau de la
   console), clique sur **Tester**, puis sur **Enregistrer**. Le port (21) et le dossier sur la console
   (`/dev_hdd0/packages`) conviennent le plus souvent.

2. Sur l’écran **Ton PKG est prêt**, clique sur **Envoyer sur la PS3 par FTP…** : l’avancement s’affiche, et l’envoi
   peut être annulé. À la fin, PKG Express contrôle la taille de la copie si la console sait la donner.

3. Installe ensuite le PKG depuis le gestionnaire de paquets de la console.

- **Envoyer après création** (même section, désactivé par défaut) : quand ce réglage est activé, chaque nouveau PKG
  retail part tout seul dès qu’il est vérifié ; un PKG non vérifié ne part pas.

- Seul le PKG retail que tu viens de créer ou de finaliser s’envoie, à la main depuis l’écran **Ton PKG est prêt**, ou
  tout seul juste après l’emballage : ni un PKG debug, ni un PKG plus ancien (la page Historique n’envoie rien).

- La connexion est anonyme : PKG Express ne demande et ne garde aucun mot de passe.

## Finaliser un PKG debug

Le bouton **Finaliser un PKG debug**, en haut à droite de l’accueil, transforme un PKG debug PS3 en PKG retail pour une
PS3 avec CFW ou HEN :

1. choisis le PKG debug ;

2. choisis où enregistrer le PKG finalisé : par défaut à côté du PKG debug, avec `_retail` à la fin du nom ;

3. PKG Express le finalise, puis vérifie le PKG finalisé : ses données doivent être identiques à celles du PKG debug,
   sinon il n’est pas gardé.

Le PKG debug n’est jamais modifié.

## Historique et paramètres

- La carte **Derniers colis**, sur l’accueil, montre les derniers PKG créés, et la page **Historique** (l’horloge, en
  haut à droite) les liste, avec leur console, leur taille et leur date. La page Historique a une recherche (titre,
  TITLE_ID, Content ID ou nom du fichier) et ouvre le dossier d’un PKG.

- La page **Paramètres** (la roue dentée) compte six sections : Général, Emballage, Contrôles, Envoi FTP, Historique
  et Mises à jour. Un changement s’applique dès que tu cliques sur **Enregistrer**, sans redémarrer. Tu y règles par
  exemple :

  - la langue et le thème (**Clair**, **Sombre** ou **Système**, qui suit Windows) ;

  - la console par défaut, le dossier de sortie (**À côté du dossier source** ou **Toujours le même dossier**) et le
    modèle du nom du fichier (`{TITRE}`, `{TITLE_ID}`, `{VERSION}`, `{CONSOLE}`) : ajoute `{CONSOLE}` pour qu’un PKG
    retail et un PKG debug du même jeu ne portent pas le même nom ;

  - le début du Content ID (`EP0001` par défaut) et ce que l’inspection du dossier contrôle ;

  - l’historique : export CSV, **Tout effacer** (vide la liste sans supprimer aucun PKG), nettoyage automatique (après
    90 jours par défaut, après 30 jours ou jamais) et la **Copie de l’étiquette**, désactivée par défaut (un fichier
    `.json` à côté de chaque PKG créé depuis un dossier) ;

  - l’**activité Discord** (Général), activée par défaut : voir [Activité Discord](#activité-discord).

- La carte **À propos** (section Mises à jour, ou la version en bas du panneau de gauche des paramètres) montre la
  version, l’auteur et ce que fait PKG Express, avec un bouton vers la page GitHub de l’auteur et un autre vers le
  serveur Discord.

## Raccourcis clavier

| Touche | Action |
|---|---|
| `Ctrl+O` | Choisir un dossier de jeu, depuis n’importe quel écran (sauf pendant un emballage ou quand une carte est ouverte). |
| `Entrée` | Action principale de l’écran : **Choisir un dossier**, **Continuer**, **Créer le PKG**, **Voir le PKG**, **Ouvrir le dossier** ou **Enregistrer**. Sur un bouton, appuie sur ce bouton. |
| `Échap` | Revient à l’écran d’avant (depuis l’étiquette, la destination, l’historique ou les paramètres) ; jamais pendant un emballage. Dans une carte (question, aperçu d’une image, mise à jour…), la ferme sans rien faire ; pendant un envoi FTP, annule l’envoi. |
| `Tab` / `Maj+Tab` | Passe au contrôle suivant / précédent, entouré d’un contour bleu. |
| Flèches | Passent d’un choix à l’autre : consoles, options, sections des paramètres, liste de l’historique. |
| `Espace` | Appuie sur le bouton (une miniature, le bouton de la musique du menu…), allume ou éteint l’interrupteur, ouvre une liste. |
| `Ctrl+F` | Historique : va dans la recherche. |
| `Ctrl+C` | Journal d’emballage : copie tout le journal. |

Sur les boutons, les interrupteurs et les choix, le contour bleu n’apparaît qu’une fois que tu utilises le clavier : avec
la souris seule, il reste caché, comme ailleurs dans Windows. Un champ de texte, lui, s’entoure de bleu dès qu’il a le
focus, même après un clic, et une liste déroulante tant qu’elle est ouverte. Après **Historique** ou **Paramètres**, tu
retrouves le focus là où tu l’avais laissé. Les lecteurs d’écran reçoivent aussi l’avancement de l’emballage et le
détail de chaque élément (chemin d’un PKG, résultat d’une vérification, explication d’un réglage).

## Mises à jour

- Au démarrage (réglage **Rechercher au démarrage**, activé par défaut) ou avec **Rechercher**, dans Paramètres › Mises
  à jour, PKG Express regarde sur GitHub si une nouvelle version est publiée. Le canal **Stable** (par défaut) ne
  propose que les versions finales ; le canal **Bêta** propose aussi les préversions.

- Si une nouvelle version est trouvée, **« Mise à jour X.Y.Z disponible »** apparaît en haut à droite. Un clic, puis
  **Installer maintenant** : PKG Express se ferme, le programme de mise à jour (`Update\PKG Express Update.exe`)
  télécharge la version, l’installe en gardant une sauvegarde pour revenir en arrière en cas d’erreur, puis relance
  l’application.

- Chaque version est **signée** : une version dont la signature est absente ou invalide est refusée.

- Aucun droit d’administrateur n’est demandé, sauf si l’application est installée dans un dossier protégé comme
  `C:\Program Files`.

## Activité Discord

Quand l’application Discord est ouverte sur le PC, PKG Express peut montrer sur ton profil Discord ce que tu fais :
l’écran ouvert (« Sur l’accueil », « Emballe un PKG »…) et le nombre de PKG créés, avec le logo de PKG Express, un
chronomètre et un bouton **Rejoindre le serveur Discord**, visible par les autres. Le nom d’un jeu, un Content ID, un
nom de fichier ou un chemin n’y apparaissent **jamais**. L’activité se voit selon tes réglages de confidentialité de
Discord.

Pour la cacher : **Paramètres › Général › Afficher mon activité sur Discord**, puis **Enregistrer**. Sans Discord, PKG
Express fonctionne normalement.

## En cas de problème

| Problème | Solution |
|---|---|
| « Ce dossier est vide », « Ce dossier est introuvable » ou « ne contient que des fichiers système » | Choisis le dossier qui contient `PARAM.SFO` (par exemple `PS3_GAME`), ou celui qui contient `PS3_GAME`. |
| Rien ne se passe quand tu glisses quelque chose sur la fenêtre | Glisse un seul dossier : ni un fichier, ni une archive `.zip`, ni plusieurs éléments à la fois. Si **Déposer n’importe où** est désactivé (Paramètres › Général), dépose-le sur la zone de l’accueil. Pendant un emballage, ou quand une carte est ouverte (question, aperçu d’une image…), aucun dossier n’est accepté. |
| « Ce dossier contient un lien symbolique, une jonction ou un fichier en ligne (OneDrive…) » | PkgLens refuse d’emballer ces éléments : copie le jeu dans un dossier ordinaire du PC, hors de OneDrive. |
| **Continuer** reste grisé sur l’étiquette | Le message sous le Content ID dit ce qui ne va pas : il faut 36 caractères au format `XX0000-TITLEID00_00-NOMDUPAQUET00000`. Le dossier d’installation est obligatoire : 32 caractères au plus, seulement des lettres sans accent, des chiffres, `_` et `-`. Avec le DRM **Autre valeur…**, saisis un nombre (3, ou 0x3). Une ligne bloquante de l’inspection empêche aussi de continuer. |
| L’inspection signale « ELF non signé » ou « licence (RAP) nécessaire » pour `EBOOT.BIN` | PKG Express emballe l’EBOOT tel quel, sans le re-signer. Pour « ELF non signé », l’EBOOT doit être fake-signé avant l’emballage ; pour « licence (RAP) nécessaire », le fichier RAP du jeu doit être sur la console. |
| « … est introuvable dans le dossier « Audio » de PKG Express : réinstalle l’application. » quand tu écoutes `SND0.AT3` | Le dossier `Audio` doit rester à côté de `PKG Express.exe`, avec ses trois fichiers. Retélécharge la dernière version, extrais tout le dossier `PKGExpress-win-x64` et lance l’application depuis ce dossier. |
| Le bouton de `SND0.AT3` devient rouge, avec un message rouge dans sa ligne | Le message dit pourquoi la musique ne peut pas être jouée (aucune sortie audio, fichier abîmé, format que PKG Express ne sait pas lire…). Un nouveau clic sur le bouton réessaie. |
| « Le PKG ne peut pas être créé dans le dossier du jeu » | Choisis un autre dossier avec **Parcourir…** : le dossier du jeu n’est jamais modifié. |
| « Pas assez de place sur le disque de destination » ou « Ce disque est en FAT32 » | Libère de la place, ou choisis un autre emplacement : un disque en FAT32 ne peut pas contenir un fichier de plus de 4 Go. |
| « Le PKG n’a pas passé la vérification : il n’a pas été gardé. » | Le journal nomme le contrôle en cause (« Contrôle échoué · … »). Le nouveau PKG n’est pas gardé (un fichier du même nom déjà présent reste intact), et ton dossier de jeu n’est pas modifié. |
| « La PS3 ne répond pas » ou « La PS3 refuse la connexion » | Vérifie que la PS3 est allumée, sur le même réseau que le PC, avec webMAN MOD ou multiMAN lancé. Vérifie aussi l’adresse IP et le port (souvent 21) dans Paramètres › Envoi FTP : **Tester** essaie l’adresse tapée, mais l’envoi utilise celle qui est enregistrée. |
| « refuse la connexion anonyme » | Un mot de passe FTP est peut-être réglé dans webMAN MOD ou multiMAN. PKG Express se connecte toujours en anonyme : la console doit l’accepter. |
| Message sur le mode passif ou le mode actif pendant l’envoi | Suis le message : il dit s’il faut activer ou désactiver le **Mode passif** dans Paramètres › Envoi FTP. |
| « Le programme de mise à jour (« PKG Express Update.exe ») est introuvable dans le dossier « Update » de l’application » | Remets le dossier `Update`, avec `PKG Express Update.exe`, à côté de `PKG Express.exe`, sans renommer les fichiers, ou retélécharge la dernière version et extrais tout le dossier `PKGExpress-win-x64`. |
| Après une mise à jour, `PKG Express Update.exe`, `THIRD-PARTY-NOTICES.md` et un dossier `licenses` restent à côté de `PKG Express.exe` | Ils viennent d’une version précédente : le programme de mise à jour est maintenant dans le dossier `Update`. `THIRD-PARTY-NOTICES.md` et `licenses` ne servent plus : tu peux les supprimer. Supprime ce `PKG Express Update.exe` seulement si le dossier `Update` contient lui aussi `PKG Express Update.exe` ; sinon (mise à jour interrompue), garde-le : c’est lui qui répare l’application à la mise à jour suivante. |
| « Une mise à jour de PKG Express est en cours d’installation » au lancement | Attends la fin : l’application se relance toute seule. Si la fenêtre de mise à jour affiche une erreur, ferme-la, puis relance l’application. |
| Ton activité n’apparaît pas sur Discord | L’application Discord doit être ouverte sur le même PC et autoriser le partage de ton activité (dans ses paramètres de confidentialité). Vérifie aussi que **Afficher mon activité sur Discord** est activé (Paramètres › Général). |

Une question ? Rejoins le [serveur Discord](https://discord.gg/TbFYvqsh5z).

## Désinstaller

Supprime le dossier de l’application. Elle garde aussi, pour ton compte Windows :

| Emplacement | Contenu |
|---|---|
| `HKEY_CURRENT_USER\Software\PKGExpress` | Réglages, dernier dossier ouvert et nombre de PKG créés. |
| `%LocalAppData%\PKG Express` | Historique des PKG créés (`history.json`) et journal des mises à jour (`Logs`). |
| `%TEMP%\PKGExpress` | Fichiers de travail des mises à jour. |

Tu peux supprimer cette clé du Registre Windows et ces dossiers. PKG Express ne crée ni raccourci ni association de
fichiers. Tes PKG, leurs copies d’étiquette `.json` et tes exports CSV restent là où tu les as enregistrés.

## Crédits et licences

- **PKG Express** : © 2026 INF3C7ONxR7. Tous droits réservés.

- **Moteur [PkgLens](https://github.com/primetime43/PkgLens)** (PkgLens.Core 1.1.0, par primetime43, sous licence
  GPL-3.0) : lecture du dossier de jeu, création, vérification et finalisation des PKG. Il est utilisé avec
  l’autorisation écrite de son auteur.

- **[BouncyCastle](https://www.bouncycastle.org)** 2.6.2 (licence de type MIT) et
  **[SharpCompress](https://github.com/adamhathcock/sharpcompress)** 0.50.0 (MIT), utilisés par PkgLens.Core.

- **Polices** [Space Grotesk](https://github.com/floriankarsten/space-grotesk) et
  [IBM Plex Mono](https://github.com/IBM/plex) (SIL Open Font License 1.1) ; **icônes**
  [Lucide](https://github.com/lucide-icons/lucide) (ISC, et MIT pour celles issues de Feather).

- **Décodeur ATRAC3plus** (`Audio\PKG_Express.Atrac3Plus.dll`) : adaptation en C# du décodeur ATRAC3+ de
  [FFmpeg](https://ffmpeg.org/) 4.4, écrit par Maxim Poliakovski, avec des parties communes de FFmpeg écrites par
  Maxim Poliakovski, Benjamin Larsson, Michael Niedermayer, Alexandra Hájková et Fabrice Bellard, sous licence GNU LGPL
  2.1 ou ultérieure. Cette bibliothèque est un fichier à part : tu peux la remplacer par une version modifiée.

- **Codec ATRAC3** (`atrac3.acm`) : codec de Sony.

- **Icônes du menu de la PS3** (`imagefont.bin`, fichier du firmware de la PS3, qui sert à afficher les « emojis » des
  titres) : propriété de Sony Interactive Entertainment.

- **Logos de GitHub et de Discord** (boutons de la carte « À propos ») : marques de GitHub, Inc. et de Discord Inc.
  PKG Express n’est ni affilié à GitHub ni à Discord, ni soutenu par eux.

Projet non officiel, sans lien avec Sony Interactive Entertainment. PlayStation et PS3 sont des marques de Sony
Interactive Entertainment ; ATRAC est une marque de Sony. RPCS3, webMAN MOD et multiMAN sont des projets indépendants
de PKG Express.

## Support

- Discord : [discord.gg/TbFYvqsh5z](https://discord.gg/TbFYvqsh5z)
- Soutenir le projet : [ko-fi.com/INF3C7ONxR7](https://ko-fi.com/INF3C7ONxR7)

Développé par **INF3C7ONxR7**.

---

## English

**PKG Express** turns a PS3 game folder into an installable **.pkg** file, verified end to end: retail for a PS3 with
CFW or HEN, or debug for the RPCS3 emulator. The interface is available in French, English, and Spanish. It opens in
French: click the gear icon at the top right (**Paramètres**), then **Général**, pick **English** in the **Langue**
list, and click **Enregistrer**. The interface switches to English right away, without restarting.

**Requirements**: Windows 10 or 11 (64-bit) PC, nothing else to install (the .NET runtime is included, and the ATRAC3
decoder in the `Audio` folder uses the .NET Framework that comes with Windows). No administrator rights are needed,
except to install an update when the app is in a protected folder such as `C:\Program Files`.

**Features**: three steps (a folder, a label, a console) · label filled in from `PARAM.SFO` (title, TITLE_ID, version;
Content ID taken from `PARAM.SFO` or built from the prefix set in the settings (`EP0001` by default), the TITLE_ID, and
the title, its 36-character format checked as you type) · PS3 icons in game titles: the “emojis” of a title read from
`PARAM.SFO` (PS button, flame, trophies…), drawn by the console itself, are shown as on the PS3 (an animated icon stays
still) · folder inspection (`PARAM.SFO`, `ICON0.PNG`, `PIC1.PNG`, `EBOOT.BIN`, `USRDIR`, `SND0.AT3`), with `ICON0.PNG`
and `PIC1.PNG` thumbnails that open in a larger view and a play/pause button for the menu music (`SND0.AT3`, ATRAC3 or
ATRAC3plus) · retail (finalized) PKG for CFW or HEN, or debug PKG for RPCS3 and development consoles · end-to-end
verification, on by default: package structure, checksums, and every file read back from the PKG and compared with the
game folder · your game folder is never modified · pause, resume, and cancel · FTP upload to the PS3 (webMAN MOD or
multiMAN) · debug PKG finalization · history with search and CSV export · light, dark, or system theme · signed updates,
checked at startup and installed when you ask · Discord activity · keyboard shortcuts with a blue focus outline, and
names and announcements for screen readers such as Windows Narrator.

**Keyboard**: **Ctrl+O** chooses a game folder from any screen (except while packing or when a card is open). **Enter**
runs the screen’s main action (**Choose a folder**, **Continue**, **Create the PKG**, **View the PKG**, **Open folder**,
or **Save**), or presses the focused button. **Esc** goes back to the previous screen (never while packing) and closes
a card without doing anything; during an FTP upload, it cancels the upload, like **Cancel upload**. **Tab** and
**Shift+Tab** move between controls; on the History screen, **Ctrl+F** moves to the search box; in the packing log,
**Ctrl+C** copies the whole log. On buttons, switches and choices, the blue outline appears once you use the keyboard,
as elsewhere in Windows; a text box shows it as soon as it has the focus, even after a click, and a drop-down list while
it is open.

**Discord activity**: with the Discord app open on the PC, your Discord profile can show the current screen and the
number of PKGs created (never a game name, Content ID, file name, or path), with a **Join the Discord server** button.
To hide it: Settings › General › **Show my activity on Discord**, then **Save**.

**Install**: download **`PKGExpress-win-x64.zip`** from the
[latest release](https://github.com/INF3CONxR7/PKG_Express/releases/latest). You don’t need the other files: the `.sig`
file is used by the updater, and the Source code archives that GitHub adds to every release only contain this page.
Extract the zip
wherever you like to get the **`PKGExpress-win-x64`** folder, keep it as is with its `Audio` and `Update` subfolders
(`Update` holds the updater, `PKG Express Update.exe`), without renaming any file, and run **`PKG Express.exe`** from
this folder. If the app reports that a file can’t be found
in its `Audio` folder, download the latest release again and extract the whole folder. The executables are not
Authenticode-signed, so Windows SmartScreen may show “Windows protected your PC”: click **More info**, then **Run
anyway**.

**Create a PKG**: drop the game folder (the one that contains `PARAM.SFO`, for example `PS3_GAME`) on the window or
click **Choose a folder** (Ctrl + O), check the label (Content ID: 36 characters,
`XX0000-TITLEID00_00-PACKAGENAME00000`), click **Continue**, choose the console (**PS3 with CFW or HEN** for a retail
PKG, **RPCS3 or debug console** for a debug PKG), click **Create the PKG**, then **View the PKG** at 100%. By default,
the PKG is created next to the game folder, which is never modified. A PKG that fails verification isn’t kept. On the
label screen, in the **Folder inspection** card, click the `ICON0.PNG` or `PIC1.PNG` thumbnail to enlarge it, or the
round button next to `SND0.AT3` to play or pause the menu music (played once, without looping; it stops when you leave
the label screen or change folders).

**Install the PKG**: copy it to the root of a FAT32 USB drive, plug the drive into the PS3 (CFW or HEN), and install it
from the Package Manager. A FAT32 drive can’t hold a file over 4 GB: send larger PKGs over FTP to the console’s hard
drive. On a PS3, a debug PKG must be finalized first. In RPCS3: **File › Install Packages/Raps/Edats**.

**Finalize a debug PKG**: the **Finalize a debug PKG** button, at the top right of the home screen, turns a PS3 debug
PKG into a retail PKG for a PS3 with CFW or HEN. By default, the finalized PKG is saved next to the debug PKG, with
`_retail` at the end of its name, then verified: it isn’t kept if its data doesn’t match the debug PKG’s. The debug PKG
is never modified.

**FTP upload**: run webMAN MOD or multiMAN on the PS3 (the PS3 and the PC must be on the same network), set the PS3’s
IP address (shown in the console’s Network Settings) in Settings › **FTP upload**, click **Test**, then **Save**. On the
**Your PKG is ready** screen, click **Send to the PS3 via FTP…**, then install the PKG from the console’s Package
Manager. Only the retail PKG you just created or finalized can be sent (not a debug PKG, nor an older one from
History). With **Send after creation** turned on (same section, off by default), each new retail PKG is sent on its own
as soon as it’s verified. The connection is anonymous: no password is asked for or stored.

**Updates**: the app checks GitHub at startup (**Check at startup**, on by default) or when you click **Check**, both in
Settings › **Updates**. The **Stable** channel (the default) offers only final releases; **Beta** also offers
pre-releases. When a new version is found, click **“Update X.Y.Z available”** at the top right, then **Install now**:
PKG Express closes, and the updater (`Update\PKG Express Update.exe`) downloads and installs the new version, keeping a
backup to roll back if anything goes wrong, then restarts the app. Every release is signed: a release whose signature
is missing or invalid is refused. If `PKG Express Update.exe`, `THIRD-PARTY-NOTICES.md`, and a `licenses` folder are
left next to `PKG Express.exe` after an update, they come from an earlier version. `THIRD-PARTY-NOTICES.md` and
`licenses` are no longer used: you can delete them. Delete that `PKG Express Update.exe` only if the `Update` folder
also contains `PKG Express Update.exe`; otherwise (interrupted update), keep it: it repairs the app at the next update.

**Uninstall**: delete the app folder. Settings are in the registry key `HKEY_CURRENT_USER\Software\PKGExpress`, the
history and the update log in `%LocalAppData%\PKG Express`, and the update working files in `%TEMP%\PKGExpress`. You
can delete this key and these folders too; your PKGs, their `.json` label copies, and your CSV exports stay where you
saved them.

**Credits and licenses**: PKG Express: © 2026 INF3C7ONxR7. All rights reserved. The
[PkgLens](https://github.com/primetime43/PkgLens) engine (PkgLens.Core, by primetime43, licensed under the GPL-3.0) is
used with the written permission of its author. The ATRAC3plus decoder (`Audio\PKG_Express.Atrac3Plus.dll`) is a C#
adaptation of FFmpeg’s ATRAC3+ decoder, written by Maxim Poliakovski, with shared FFmpeg code by Maxim Poliakovski,
Benjamin Larsson, Michael Niedermayer, Alexandra Hájková, and Fabrice Bellard, licensed under the GNU LGPL 2.1 or later;
as a separate file, it can be replaced with a modified version. ATRAC3 codec (`atrac3.acm`): Sony’s codec. PS3 menu
icons (`imagefont.bin`, a PS3 firmware file used to show the “emojis” of titles): property of Sony Interactive
Entertainment. Other components: [BouncyCastle](https://www.bouncycastle.org) (MIT-style license) and
[SharpCompress](https://github.com/adamhathcock/sharpcompress) (MIT), used by PkgLens.Core; the
[Space Grotesk](https://github.com/floriankarsten/space-grotesk) and [IBM Plex Mono](https://github.com/IBM/plex) fonts
(SIL Open Font License 1.1); [Lucide](https://github.com/lucide-icons/lucide) icons (ISC, and MIT for those derived
from Feather); GitHub and Discord logos (trademarks of GitHub, Inc. and Discord Inc.). Unofficial project, not
affiliated with Sony Interactive Entertainment. PlayStation and PS3 are trademarks of Sony Interactive Entertainment;
ATRAC is a trademark of Sony. RPCS3, webMAN MOD, and multiMAN are independent projects,
not part of PKG Express.

**Support**: [Discord](https://discord.gg/TbFYvqsh5z) · [Ko-fi](https://ko-fi.com/INF3C7ONxR7) · Developed by
**INF3C7ONxR7**.
