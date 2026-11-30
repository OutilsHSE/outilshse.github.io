# Redirection des anciens liens CDES (`outilshse.github.io`)

Contenu du dépôt GitHub `OutilsHSE/outilshse.github.io` (créé le 30/11/2026). Ce n'est pas un outil : c'est
la page qui reçoit les anciens liens `https://outilshse.github.io/<outil CDES>/…` et les ouvre à la nouvelle
adresse `https://outils.cdes.pro/hse/<Outil>/`. Elle se publie avec `basculer.js`, jamais à la main.

Les outils « à part », projets personnels de Justin sans lien avec CDES, ont quitté le compte `OutilsHSE`
le 30/11/2026 :
- les 3 outils CM3, `Planning-HSE` et `ChasseAuxRisques` sont sur un compte GitHub personnel ;
- `AnalyseSituationDangereuse` est supprimé.

Leurs anciens liens affichent « page introuvable ». Leurs données sur les appareils ne sont jamais envoyées
ni effacées. Le Quiz, lui aussi déplacé, garde sa copie CDES : son ancien lien mène à celle-ci.

## Deux temps

- **Avant la bascule (`TRANSFERT = false`)** : `node basculer.js preparer`.
  - La page ne fait qu'ouvrir la nouvelle adresse des outils qui ne sont plus servis ici : Permis, qui mène à
    l'intranet, et le Quiz.
  - Les autres outils restent servis par leurs dépôts, avec leurs données. Rien n'est transféré ni effacé.
- **Le jour de la bascule (`TRANSFERT = true`)** : `node basculer.js basculer`, environ 2 minutes. Le script :
  1. vérifie tout : droits, changements de Justin à reporter, site en ligne identique au dépôt ;
  2. publie la page avec transfert ;
  3. remplace le contenu de chaque dépôt d'outil par cette même page (`index.html` et `404.html`) ;
  4. attend que chaque ancien lien mène au nouveau site.

  Le code d'avant reste dans l'historique des dépôts.

## Le seul préalable : pouvoir écrire dans les dépôts d'outils

Le script envoie dans les dépôts du compte `OutilsHSE`. Il lui faut un droit d'écriture sur les 11 dépôts
d'outils, et Justin seul peut le donner. Deux façons :

- **Conseillée : le compte devient une organisation de CDES.** Justin, connecté à `OutilsHSE` :
  1. photo en haut à droite › **Settings** › **Organizations** ;
  2. **Turn OutilsHSE into an organization** ;
  3. propriétaire : `Plok-Code` (Idris).

  Les adresses ne changent pas. CDES garde la main sur `outilshse.github.io` pour toujours, et personne ne
  pourra reprendre ce nom.
- **À défaut :** dans chacun des 11 dépôts, **Settings** › **Collaborators** › **Add people** › `Plok-Code`.

`node basculer.js verifier` dit ce qui manque.

## Ce que fait la page (avec transfert)

1. Elle ouvre l'outil CDES demandé à sa nouvelle adresse :
   - au même chemin, avec le même `?…` et le même `#…` (liens de signature, liens `#config=…`, QR codes,
     favoris) ;
   - une adresse inconnue, ou celle d'un outil retiré comme Permis, mène à l'intranet.
2. La première fois sur un appareil, elle transfère ses données CDES vers le nouveau site : réglages,
   brouillons, envois en attente, photos et PDF.
3. Une fois le transfert confirmé, elle efface d'ici :
   - les réglages et brouillons transférés ;
   - les anciennes applis CDES installées (Intranet, CR HSE, Visite terrain BE) et leurs caches.

Les fois suivantes, la redirection est immédiate.

## Règles pour ne rien perdre

- Rien n'est effacé ici avant la confirmation du nouveau site. En cas d'échec, la page le dit et propose de
  réessayer.
- Le nouveau site n'écrase jamais rien. Si une donnée y existe déjà avec une autre valeur, la version d'ici
  est gardée.
- Seules les clés connues des outils CDES (`CLES_CDES`), inchangées depuis l'envoi, sont effacées d'ici.
  Les photos et PDF y restent en sauvegarde.
- Au-delà d'un certain volume de photos et PDF (96 ou 192 Mo selon la mémoire de l'appareil), une base n'est
  pas transférée : elle reste ici et l'utilisateur est prévenu.
- Données des outils à part : jamais envoyées ni effacées. Cela vaut pour les clés `CLES_A_PART` et pour toute
  clé qui contient « cm3 » ou commence par « planning_hse_ » ou « car_ ». La clé `analyse-accident-v1`, commune
  à AnalyseAccident (CDES) et à des outils à part, est copiée et gardée ici.

## Sécurité

- Les données sont chiffrées sur l'appareil. La clé ne voyage qu'après le `#` : elle n'est jamais envoyée à
  un serveur, et elle disparaît de l'adresse dès l'arrivée.
- Le nouveau site n'importe que si l'on arrive vraiment d'ici. Cette page n'y renvoie jamais un lien venu
  d'ailleurs : seuls les chemins des outils CDES sont suivis.
- Publiée sans adresse définitive (`A-REMPLIR`), la page n'envoie rien : l'adresse provisoire pourrait être
  prise par n'importe qui.

## Après la bascule

- **Si un outil pose problème,** le corriger sur le nouveau site, qui se republie en une minute, plutôt que
  revenir en arrière : les appareils déjà passés ont leurs données là-bas.
- **Garder le dépôt `outilshse.github.io` pour toujours** : des QR codes et des documents imprimés pointent
  vers ces liens.
- **Les dépôts d'outils peuvent devenir privés ou être supprimés quelques semaines plus tard.** Leurs liens
  tombent alors sur la page de ce dépôt, avec le même résultat : c'est vérifié par les tests.

## Tests

`node tests/tout.js`, à la racine du dépôt `outils-hse-cdes`, rejoue la bascule dans un navigateur sans
fenêtre. Il couvre :
- la page en ligne avant la bascule, sans transfert ;
- une ancienne appli installée, avec une photo de 22 Mo transférée en deux morceaux ;
- des données déjà présentes sur le nouveau site, et les outils à part intacts ;
- des dépôts remplacés par la redirection, ou dépubliés ;
- les liens piégés, le retour vers un autre site, la page sans adresse définitive, les photos trop
  volumineuses.

`node basculer.js basculer --essai` prépare la vraie bascule sans rien envoyer.

À vérifier pour de vrai, car impossible à simuler :
- sur iPhone, une appli installée sur l'écran d'accueil a son propre stockage, séparé de Safari ;
- un gros transfert, avec beaucoup de photos, sur une connexion mobile lente.
