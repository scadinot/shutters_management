# Changelog

Toutes les évolutions notables de cette intégration sont consignées dans ce fichier.

Le format suit [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et le projet adhère au [Semantic Versioning](https://semver.org/lang/fr/).

## [Non publié]

## [0.9.30] — 2026-11-30

### Ajouté — une planification sans jour actif ne meurt plus en silence

Une sous-entrée dont la liste des jours actifs est vide n'exécute
jamais rien : le déclencheur est bien enregistré, mais aucun jour ne
satisfait la condition et aucune prochaine échéance ne peut être
calculée. La sous-entrée restait affichée « Activé », ses horaires et
ses volets renseignés, sans que rien ne se produise jamais — et sans
une ligne de journal, alors qu'un mode de déclenchement inconnu, lui,
était signalé depuis toujours.

Ce cas inscrit désormais un avertissement explicite au chargement de
l'intégration, nommant la sous-entrée et les déclencheurs concernés.

Une sous-entrée dont les deux modes valent `none` est délibérément
sans déclencheur : ses jours actifs n'ont alors aucune importance et
aucun avertissement n'est émis.

### Corrigé — documentation : le mode `none` et les capteurs `unknown`

Le README affirmait que les capteurs `next_open` / `next_close` ne
renvoient `unknown` que lorsque la sous-entrée est en pause. C'était
faux : le mode `none` et une liste de jours vide produisent le même
résultat, switch sur « Activé ». Le mode `none` n'était d'ailleurs
documenté nulle part, bien qu'il soit proposé dans l'interface.

Les trois cas sont désormais énumérés, le mode `none` est décrit dans
le tableau de configuration avec son usage — regrouper des volets pour
les notifications en laissant le pilotage à un tiers — et une entrée
de dépannage guide le diagnostic du couple « switch activé, capteurs
`unknown` ».

### Corrigé — volets : plus d'attente de 90 secondes sur un volet hors ligne

Quand un volet rapporte `unavailable` — appareil hors du réseau,
intégration pas encore chargée — Home Assistant écarte silencieusement
l'entité de l'appel de service : la commande ne lève aucune erreur,
mais rien ne bouge.

Le planificateur attendait alors les 90 secondes complètes d'un signal
de progression qui ne pouvait pas arriver, décalant d'autant la suite
de la séquence. Et le volet était malgré tout nommé dans la
notification push et dans l'annonce vocale, comme s'il avait été
actionné — ce qui annonçait un mouvement qui n'avait pas eu lieu.

Les deux modes vérifient désormais la disponibilité avant d'agir : un
volet indisponible est écarté avec un avertissement explicite, la
séquence enchaîne immédiatement sur le suivant, et seuls les volets
réellement commandés figurent dans la notification.

Un volet dont l'état est `unknown` continue d'être commandé : il est
disponible, seule sa position est indéterminée.

## [0.9.29] — 2026-11-11

### Corrigé — présence : plus de blocage quand aucune source n'est fiable

Quand toutes les entités de présence configurées passaient à `unknown` ou
`unavailable` — un redémarrage avant que le suivi de position ne remonte, une
application compagnon qui décroche — le repli rescannait le domaine `person.*`
et récupérait **les mêmes entités**, celles qui venaient d'être écartées.
`unknown` ne faisant pas partie des états d'absence, la fonction concluait
« quelqu'un est à la maison ».

Conséquence pour une planification en « seulement quand absent » : l'ouverture
et la fermeture programmées étaient sautées et les volets restaient fermés toute
la journée. Les notifications partaient aussi sur le mauvais canal — une annonce
vocale dans une maison supposée vide, et pas de notification push.

Le scan `person.*` écarte désormais les états inutilisables, comme le fait déjà
la liste configurée. Quand il ne reste aucune source exploitable, la fonction
applique le défaut qui était déjà documenté : considérer la maison vide, donc
exécuter la planification plutôt que la sauter.

## [0.9.28] — 2026-11-08

### Modifié — découpage interne, aucun changement de comportement

`__init__.py` faisait 2 278 lignes et mélangeait sept responsabilités : le
planificateur, le moteur de protection solaire, les notifications et le TTS, la
chaîne de migration v2 → v8, les services, l'enregistrement du frontend et le
cycle de vie de l'entrée. Chaque évolution touchait ce même fichier.

Le code est désormais réparti en huit modules dédiés — `scheduler.py`,
`sun_protection.py`, `notifications.py`, `presence.py`, `migrations.py`,
`services.py`, `frontend.py` — `__init__.py` ne gardant que le cycle de vie de
l'entrée, soit 233 lignes. Les imports ne vont que vers le bas d'un graphe sans
cycle : aucun module métier ne remonte vers `__init__.py`.

Il s'agit d'un **déplacement pur** : mêmes entités, mêmes services, mêmes
messages, même état persisté, mêmes seuils de décision. Aucune action n'est
requise à la mise à jour.

Une seule conséquence est visible, dans les journaux : les lignes de log portent
maintenant le nom du sous-module qui les émet
(`custom_components.shutters_management.scheduler` plutôt que
`custom_components.shutters_management`), ce qui indique directement quel
sous-système a parlé. Une configuration `logger:` existante reste valable, les
loggers enfants héritant du parent.

## [0.9.27] — 2026-09-13

### Corrigé — seuils du panneau synchronisés avec `const.py`

Le tableau « Paramètres de décision » de la vue protection solaire
affichait ses seuils **écrits en dur** dans les libellés FR et EN
(20 / 24 / 30 °C, 70 000 / 50 000 / 35 000 lx, 25 000 lx, 23 / 24 °C,
21 / 22 °C, 10 et 20 min) et dans les pastilles de couleur calculées
en Jinja (`>= 20`, `>= 30`, `>= 24`, `>= 23`). Toute modification
d'une constante dans `const.py` laissait le panneau afficher — et
colorer — d'anciennes valeurs, en contradiction avec le comportement
réel du moteur.

Les libellés sont désormais des gabarits (`{t_no_protect}`,
`{lux_mild}`, `{close_minutes}`…) remplis à la construction du
tableau depuis les constantes, et les pastilles Jinja lisent les
mêmes constantes. Le texte affiché est inchangé avec les valeurs
actuelles, à une précision près : la réouverture indique séparément
la durée lux et la durée UV.

## [0.9.26] — 2026-09-13

### Corrigé — restauration des volets arrêtés à une position approchée

À la sortie du mode soleil, un volet n'était remis à sa position
d'origine que s'il signalait **exactement** la position cible
appliquée ; sinon il était considéré comme déplacé à la main et
laissé en place. Or beaucoup de volets motorisés s'arrêtent à un
point ou deux de la valeur demandée (estimation au temps de course,
arrondis, calibration) : un volet envoyé à 50 % qui s'arrête à 49 %
**restait baissé toute la soirée**, sans que personne n'y ait touché.

La même comparaison stricte affectait la détection des mouvements
manuels : un volet arrêté à 49 % n'était jamais vu comme « arrivé à
la cible », et un vrai mouvement manuel ultérieur à l'intérieur de la
plage de trajet n'armait pas l'override.

Une tolérance `POSITION_TOLERANCE_PCT = 3` s'applique désormais :

- **restauration** : un volet à ±3 points de la cible est restauré ;
- **détection manuelle** : un volet à ±3 points de la cible est
  considéré comme arrivé ; seul un écart supérieur est un mouvement
  manuel (les petites oscillations de position sont ignorées) ; la
  plage de trajet est élargie de la même marge.

## [0.9.25] — 2026-09-13

### Corrigé — la protection solaire agit à l'expiration du debounce

Le moteur ne réévaluait la situation qu'aux **changements d'état** des
entités surveillées (`sun.sun`, lux, UV, températures). Quand un
debounce arrivait à son terme alors que les capteurs restaient
stables — luminosité constante, capteur UV toujours indisponible —
la fermeture ou la réouverture attendait la mise à jour suivante,
parfois plusieurs minutes plus tard.

Après chaque évaluation, un minuteur est désormais programmé sur
l'échéance du debounce le plus proche (fermeture lux, réouverture
lux, réouverture UV), avec une marge d'une seconde, et relance
l'évaluation à son expiration. Il est annulé dès qu'aucun debounce
n'est en cours, à l'armement de l'override manuel, au déchargement
de l'intégration et à l'arrêt de Home Assistant.

## [0.9.24] — 2026-09-13

### Corrigé — le capteur UV ne fait plus sortir du mode soleil au moindre écart

En mode soleil, la sortie sur l'indice UV était **immédiate** :

- une indisponibilité passagère du capteur UV (`unknown` /
  `unavailable`, redémarrage de l'intégration météo, perte réseau)
  rouvrait aussitôt les volets ;
- un indice qui oscille autour de `min_uv` (par ex. 2,9 / 3,0 pour un
  seuil de 3) faisait faire le yo-yo aux volets.

La sortie UV est désormais temporisée comme la sortie lux : l'indice
doit rester sous `min_uv` (ou le capteur indisponible) pendant
`UV_OPEN_DEBOUNCE_SEC = 20 min` avant de rouvrir. Un retour au-dessus
du seuil pendant ce délai annule la sortie. Un capteur UV perdu
durablement termine toujours le mode soleil (les volets ne restent
pas bloqués baissés).

Le capteur `pending_seconds` (« Debounce restant ») affiche le délai
de réouverture le plus court en cours (lux ou UV). La fermeture sur
UV (sans capteur lux) reste immédiate.

## [0.9.23] — 2026-09-13

### Corrigé — un rechargement ne rouvre plus les volets en mode soleil

Toute modification d'une sous-entrée recharge le hub. Au
déchargement, chaque protection solaire quittait le mode soleil et
**rouvrait ses volets**, qui se refermaient ~10 min plus tard après
le debounce.

Depuis la persistance de l'état (0.9.22), le mode soleil et les
positions à restaurer survivent au rechargement : le manager recréé
les reprend et les volets restent baissés. Les volets ne sont
désormais restaurés que lorsque le groupe disparaît vraiment :

- **sous-entrée supprimée** → restauration au déchargement ;
- **intégration désactivée** → restauration au déchargement ;
- **intégration supprimée** → restauration depuis l'état persisté
  (`async_remove_entry`), puis suppression du document.

### Corrigé — manager d'une sous-entrée supprimée laissé actif

Le déchargement parcourait `entry.subentries`, qui ne contient déjà
plus la sous-entrée supprimée au moment du rechargement : son
planificateur / manager restait abonné et pouvait continuer à
actionner les volets jusqu'au redémarrage de Home Assistant. Le
déchargement parcourt désormais tous les managers du hub.

### Modifié — restauration des positions

La restauration parcourt les volets **mémorisés** (et non la liste
configurée) : un volet retiré du groupe pendant le mode soleil est
bien restauré. Un volet dont la commande échoue est journalisé en
`WARNING` et n'empêche plus la restauration des autres.

## [0.9.22] — 2026-09-13

### Ajouté — l'état survit aux redémarrages de Home Assistant

Constaté en production : après le redémarrage de Home Assistant du
12/09 à 10:59, tous les switches de l'intégration avaient été
réinitialisés. Jusqu'ici tout l'état d'exécution vivait en mémoire.
Après un redémarrage :

- une planification / simulation **mise en pause** reprenait toute
  seule ;
- une protection solaire **désactivée** se réactivait ;
- l'**override manuel** (jusqu'à 04 h) était oublié ;
- si les volets étaient baissés par la protection solaire, les
  **positions d'origine** étaient perdues : à la sortie du mode
  soleil, rien n'était restauré (ou la position baissée était
  re-mémorisée comme « position d'origine »).

Ces informations sont désormais persistées dans
`.storage/shutters_management.state` (un document par hub, indexé
par sous-entrée, écriture différée de 10 s et vidée à l'arrêt de
HA) et rechargées au démarrage : `paused` pour les planifications ;
`enabled`, `in_sun_mode`, positions mémorisées / appliquées et
`override_until` pour chaque protection solaire. L'état des
sous-entrées supprimées est purgé au rechargement, et le document est
supprimé avec le hub.

Pour qu'un mode soleil restauré ne soit pas quitté à tort (volets
rouverts) sur un capteur encore `unavailable` au boot :

- la protection solaire n'évalue plus rien tant que Home Assistant
  n'a pas fini de démarrer (première évaluation sur
  `homeassistant_started`), ni pendant l'arrêt ;
- les changements d'état des volets pendant ces phases ne sont plus
  interprétés comme un mouvement manuel ;
- `sun` est déclaré en `after_dependencies` dans le manifest.

## [0.9.21] — 2026-09-13

### Corrigé — mode séquentiel : une erreur sur un volet n'interrompt plus la séquence

Retour terrain : lors d'une ouverture séquentielle de 9 volets, une
`Device communication error` sur le 4ᵉ volet remontait jusqu'à
l'appelant (bouton, automatisation). Les 5 volets suivants
n'étaient jamais commandés et aucune notification n'était envoyée.

Désormais, chaque appel `cover.<service>` est isolé :

- un volet dont l'appel échoue est journalisé en `WARNING`
  (`Failed to call cover.open_cover on cover.xxx: …; continuing with
  the next cover`) puis ignoré — l'attente de progression est
  sautée pour lui ;
- la file continue avec le volet suivant ;
- la notification (push + TTS) est toujours envoyée à la fin et ne
  liste que les volets réellement actionnés ;
- si **tous** les volets ont échoué, aucune notification n'est
  envoyée (pas de message « Volets ouverts : » vide).

Côté code, `_async_call_sequential` retourne maintenant la liste des
volets actionnés. Le mode groupé (non séquentiel) est inchangé.

### Corrigé — capteurs « Prochaine ouverture / fermeture » figés

Retour terrain : les capteurs `sensor.<nom>_next_open` /
`sensor.<nom>_next_close` d'une simulation de présence affichaient
une heure déjà passée pendant des heures.

Les capteurs ne se rafraîchissaient que sur le signal émis après
une action réellement exécutée (ou une pause / reprise). Un
déclenchement **ignoré** (jour inactif, présence à la maison en mode
« uniquement en absence »), **différé** par le décalage aléatoire,
ou abandonné à la revérification ne publiait rien : le capteur
gardait l'échéance qui venait de passer jusqu'à la prochaine action
effective.

Désormais, `_async_trigger` émet le signal de mise à jour dès que le
déclencheur se produit, quelle que soit la suite : les capteurs
basculent immédiatement sur l'échéance suivante.

## [0.9.20] — 2026-06-11

### Modifié — mode séquentiel : avancer dès 50 % de course du volet en cours

En mode séquentiel (`CONF_SEQUENTIAL_COVERS = True`),
l'intégration attendait jusqu'ici que **chaque** volet atteigne
son état terminal (`open` / `closed`) avant de lancer le suivant.
Pour 3 volets à course 25 s, la séquence durait donc ~75 s.

Le mode séquentiel garde son comportement d'enchaînement, mais
le **trigger d'avancement** devient hybride **position-OU-état** :
on libère la queue dès que **l'une** des conditions est vraie :

- `state == target_state` (le volet a fini, par ex. trajet
  instantané ou volet déjà en position), **ou**
- `current_position` a franchi le seuil `COVER_SEQUENCE_TRIGGER_PERCENT = 50`
  dans le bon sens : `>= 50` à l'ouverture, `<= 50` à la fermeture.

Pour 3 volets à course 25 s, la séquence dure désormais
~50 s au lieu de ~75 s (~33 % de gain) tout en gardant l'effet
visuel d'enchaînement (les volets ne partent pas tous en même
temps).

Les drivers minimalistes qui ne publient pas `current_position`
(ex. RFY sans feedback) continuent de fonctionner sur le
fallback état terminal — comportement v0.9.19 préservé. Le
timeout `COVER_ACTION_TIMEOUT_SECONDS = 90 s` reste actif pour
les drivers muets.

Côté code, `_async_wait_for_cover_state` devient
`_async_wait_for_cover_progress` pour refléter sa nouvelle
sémantique.

## [0.9.19] — 2026-06-02

### Corrigé — tube de base du wedge conditionnel selon l'extent vertical

Retour utilisateur (capture annotée) après la v0.9.18 sur une
configuration **façade orientée Nord** : le tube de base du
wedge apparaît comme un trait horizontal parasite au sol côté
N.

**Pourquoi cette config est particulière** : à une latitude
tempérée (~49.5°), la trajectoire solaire d'été ne traverse pas
vraiment la fenêtre azimutale d'un wedge N-facing (NW-N-NE,
arc 60°) — sauf très brièvement au tout début / tout fin de
journée. `upperElForCol(i)` clampe alors à `minElRad` pour
quasiment tous les `i`, le wedge mesh devient (presque)
entièrement aplati à hauteur de `min_elevation`, et le tube de
base se confond visuellement avec l'anneau d'horizon en
formant un trait parasite.

Pour les façades S / E / W bien exposées, le wedge a une
étendue verticale importante (~50° à midi pour une façade sud)
et son tube de base sert de repère visuel utile à hauteur
`min_elevation` — il faut le conserver dans ce cas nominal
(cf. v0.9.15 où sa suppression inconditionnelle avait été
rejetée par l'utilisateur).

**Fix** : le tube de base du wedge est désormais conditionnel
à l'étendue verticale du wedge. Si
`max(upperElForCol(i) - lowerElForCol(i)) < 10°`, le tube est
omis (le wedge mesh translucide continue à matérialiser sa
propre bordure inférieure). Sinon le tube est dessiné comme
avant (`CurvePath` + `LineCurve3` v0.9.14).

Le seuil de 10° couvre largement les façades S/E/W bien
exposées (étendue verticale en général > 30°) et exclut les
façades N à latitudes tempérées (étendue verticale ≈ 0-5°).

## [0.9.18] — 2026-06-02

### Modifié — fix le vrai trait parasite : extrapolation du top outline du wedge

Retour utilisateur après la v0.9.17 (capture annotée) : le
contour du wedge marqué en rouge est correct et doit être
**conservé**, mais un trait parasite continuait à partir du
bord du wedge vers l'extérieur (visible sortant à gauche de la
scène). Et l'utilisateur a précisé : « remet le day path ».

**Nouvelle cause racine** : le **top outline** du wedge
(trajectoire d'été) et les deux **arêtes latérales** utilisaient
encore un `THREE.CatmullRomCurve3`. Le spline Catmull-Rom
extrapole tangentiellement aux extrémités — il continue la
courbe quelques fractions de degré au-delà du premier et du
dernier point. Pour le top outline c'était particulièrement
visible : la trajectoire d'été tangente à l'horizon dans le
plan azimutal au bord du wedge produisait une « queue » qui
sortait du wedge en ligne quasi horizontale.

**Fix appliqué** :

- **Top outline du wedge** : remplacement du
  `THREE.CatmullRomCurve3` par un `THREE.CurvePath` de
  `THREE.LineCurve3` segments. Plus d'extrapolation, le tube
  s'arrête net aux bornes azimutales du wedge. Les 25 samples
  conservent un rendu visuellement lisse.
- **Arêtes latérales du wedge** : même fix pour cohérence —
  pas d'extrapolation au-dessus / en dessous des bornes
  `[minElRad, upperElForCol(colIndex)]`.
- **`_buildDayPath` restauré** (annule la v0.9.17) avec deux
  améliorations héritées de la v0.9.16 + un raffinement :
  - `CurvePath` de `LineCurve3` (déjà v0.9.16) pour supprimer
    l'extrapolation spline.
  - Filtre d'élévation passé de `>= 0` à **`>= 1°`** pour
    qu'aux extrémités (lever / coucher du soleil) le centre du
    tube soit à `y ≈ 0.192` (au lieu de `0.058` à 0.3°
    d'élévation), suffisamment au-dessus du sol pour que le
    bord du tube (rayon 0.07 m) ne dépasse plus le disque
    vert.

## [0.9.17] — 2026-06-02

### Modifié — suppression complète du day path sur la vue 3D

Quatrième et dernière itération sur le « trait parasite »
signalé depuis la v0.9.13. Captures successives annotées par
l'utilisateur :

- v0.9.14 : bornage du tube de base du wedge — sans effet sur
  le trait pointé.
- v0.9.15 : suppression du tube de base — « tu as enlevé la
  mauvaise ligne », donc le tube de base est utile, on l'a
  restauré en v0.9.16.
- v0.9.16 : remplacement du `CatmullRomCurve3` du day path par
  un `CurvePath` de `LineCurve3` (élimination de l'extrapolation
  spline) — sans effet visible sur le trait pointé.

**Cause racine identifiée** : même sans extrapolation spline,
le **rayon de 0.07 m** du tube du day path le faisait visuellement
**déborder sous le disque vert** près du lever / coucher du
soleil. Les premiers et derniers points conservés par
`_buildDayPath` étaient à ≈ 0.3° d'élévation, soit y ≈ 0.058
sur la dome — le rayon du tube descendait alors jusqu'à
y ≈ -0.012, sous le disque (y = 0). Pour le wedge base, le
seuil `min_elevation` (≥ 5°, typiquement 15°) gardait au
contraire le tube bien au-dessus du sol.

**Fix retenu** : **suppression complète** du `_buildDayPath`
(appel dans `_build()` + définition de la méthode). Le day
path n'apportait aucune information décisionnelle — le wedge
matérialise déjà la zone d'acceptance, et la position courante
du soleil reste visible via la sphère `_sunSphere`. Plutôt
qu'un nouveau correctif géométrique fragile (filtre
d'élévation > 1°, troncature, etc.), retrait pur et simple.

## [0.9.16] — 2026-06-02

### Corrigé — la « mauvaise ligne » sur la vue 3D était le day path, pas la base du wedge

Reprise après le retour utilisateur sur la v0.9.15 : « tu as
enlevé la mauvaise ligne ». Re-analyse des captures montrant
le trait qui dépasse :

- **Vrai coupable** : le **day path** (trajectoire du soleil
  sur la journée courante, tracée par `_buildDayPath`) utilisait
  un `THREE.CatmullRomCurve3`. Les points sources sont filtrés à
  `elevation >= 0`, donc les extrémités (premier et dernier
  point conservés) se trouvent juste au-dessus de l'horizon, à
  une élévation très basse. Le spline Catmull-Rom **extrapole
  alors aux extrémités** et plonge sous l'horizon (élévation
  négative), produisant un petit débordement de tube qui sort
  par le disque vert près du lever et du coucher du soleil —
  exactement le « trait horizontal qui dépasse à la base » de
  la v0.9.13, et la « mauvaise ligne » de la v0.9.15.
- **Fix appliqué au day path** : remplacement du
  `CatmullRomCurve3` par un `THREE.CurvePath` de
  `THREE.LineCurve3` segments — pas d'extrapolation, le tube
  s'arrête net juste au-dessus de l'horizon des deux côtés. Les
  ≈96 échantillons (15 min de pas) gardent un rendu polyligne
  visuellement lisse.
- **Restauration de l'outline de base du wedge** (annule la
  v0.9.15) dans sa forme v0.9.14, c'est-à-dire en `CurvePath`
  de `LineCurve3` (bornes strictes, sans extrapolation). C'est
  un repère visuel utile pour localiser le seuil
  `min_elevation` ; la suppression complète en v0.9.15 était
  une mauvaise direction.

## [0.9.15] — 2026-06-02

### Modifié — suppression complète du tube d'outline à la base du wedge 3D

Suite au retour utilisateur après la v0.9.14 (capture annotée
montrant un quadrilatère parasite au pied de la maison) : même
borné à l'arc azimutal du wedge, le tube de base se situait
sur l'anneau d'horizon et, combiné aux deux arêtes latérales,
formait visuellement un quadrilatère fermé autour de la maison
au niveau du sol.

Suppression complète du tube de la base (`useUpper = false`) :
le mesh translucide du wedge matérialise déjà sa propre bordure
inférieure, et l'arc du sommet (trajectoire d'été) + les deux
arêtes latérales suffisent à dessiner le contour du wedge sans
charger visuellement le bas de la scène.

## [0.9.14] — 2026-06-02

### Modifié — nettoyage visuel de la carte 3D Sun Protection

Sur retour utilisateur (capture annotée), trois éléments
parasitaient la carte 3D du drill-down Protection solaire :

- **Suppression des 3 tuiles d'état en haut** (« VOLET / Ouvert
  · 1/1 volet », « SOLEIL / 222° · élévation 57° »,
  « FAÇADE / 270° · Δ -48° »). L'information était déjà
  présente ailleurs dans le drill-down (carte « État de la
  décision » + entités du header) — doublon visuel. Suppression
  du DOM (`<div class="overlay-top">`), du CSS associé
  (`.overlay-top`, `.card`, `.label`, `.value`, `.sub`,
  `.status-*`), des refs `_uiRefs`, et des écritures DOM
  mortes dans `_updateSun()` (`azValue`, `elValue`,
  `facadeValue`, `deltaValue`) et `_updateShutter()`
  (`statusValue`, `statusSub`). `_updateShutter()` se simplifie
  à ne calculer que `coverage` (le pilote du mesh 3D du volet),
  l'animation du shutter mesh reste inchangée.
- **Suppression de la légende souris en bas** (« Glisser :
  rotation · Molette : zoom · Clic-droit : pan ») — les
  utilisateurs HA connaissent les conventions Three.js.
  Suppression du DOM (`<div class="overlay-bottom">`), du CSS,
  et de la clé `hint` de `DEFAULT_LABELS`.
- **Correction du trait horizontal débordant sur la base du
  wedge.** L'outline tube de la base était construit avec une
  `THREE.CatmullRomCurve3` sur 25 points strictement
  colinéaires (tous à l'élévation `minElRad`) ; le spline
  extrapolait alors aux extrémités, produisant un petit
  débordement de tube hors de l'arc azimutal (visible
  au-dessus du repère « N » sur la capture). La base est
  désormais construite avec un `THREE.CurvePath` de
  `THREE.LineCurve3` segment par segment — pas d'extrapolation
  spline, le tube s'arrête net aux bornes de l'arc. Le sommet
  (trajectoire d'été) conserve son `CatmullRomCurve3` puisque
  ses points suivent une vraie courbe et le rendu y est
  correct.

`DEFAULT_LABELS` purgé des clés devenues mortes (`shutter`,
`sun`, `facade`, `hint`, `elevation_prefix`, `closed`,
`partial_open`, `cover_count_singular`, `cover_count_plural`).
Les libellés et sous-titres encore consommés par
`_classifySun()` (qui pilote la teinte du `_coneMesh`) sont
conservés.

## [0.9.13] — 2026-06-01

### Ajouté — voyant coloré par critère dans « Conditions de fermeture »

Suite à un retour utilisateur sur la v0.9.12 : « il était demandé
des couleurs sur chacun des paramètres participant à la décision,
pas une bannière globale ».

- **Une nouvelle colonne « État » est ajoutée à chaque table de
  critères** (sections 1 à 5 de « Conditions de fermeture » et
  table « Configuration de la sous-entrée »). Chaque ligne porte
  une pastille calculée live en Jinja à partir des capteurs de
  marge déjà exposés par le moteur :
  - 🟢 le critère est satisfait (contribue à fermer) ;
  - 🔴 le critère bloque actuellement la décision ;
  - ⚪ le critère n'est pas applicable (capteur optionnel non
    configuré, valeur indéterminable, ou condition cadre comme
    « régime canicule » dont la non-activation n'est pas un
    blocage).
- **Chaque sous-titre H3 de section porte aussi une pastille
  agrégée** sur ses lignes obligatoires (par ex.
  « ### 1. 🟢 Position du soleil »). 🟢 quand toutes les lignes
  obligatoires sont satisfaites, 🔴 dès qu'au moins une bloque,
  ⚪ si une donnée requise est indéterminable.
- **Implémentation**. Les emojis Unicode portent leur propre
  couleur dans la police, sans CSS — c'est la voie fiable dans
  une carte Markdown HA (le sanitizer strippe `style`). Les
  conditions reproduisent la logique du moteur
  (`__init__.py:_compute_decision`) : marges signées
  (`elevation_margin ≥ 0`, `lux_margin ≥ 0`, `uv_margin ≥ 0`,
  `azimuth_diff ≤ arc`), seuil chaleur (`temp_outdoor ≥ 20 °C`)
  et confort intérieur adaptatif au régime extérieur (canicule
  ≥ 30 → bypass, chaud 24–30 → T°int ≥ 23, mi-saison 20–24 →
  T°int ≥ 24).
- **Section 6 (Temporisation)** garde la même table sans
  colonne État : ses lignes (compteurs de debounce) ne sont pas
  des critères bloquants.
- **Table « Configuration de la sous-entrée »** : 🟢 pour tous
  les paramètres systématiquement renseignés (orientation,
  demi-arc, élévation min, UV min, position cible). Le capteur
  de T° intérieure, seul champ optionnel, est ⚪ quand non
  configuré.
- **Deux nouveaux helpers internes** côté `panel.py` :
  - `dot(state_entity, cond_template)` — un test live sur
    un capteur.
  - `section_dot(checks)` — agrégat sur plusieurs critères.

## [0.9.12] — 2026-06-01

### Corrigé — couleurs de « État de la décision » désormais visibles

- **Les couleurs sémantiques introduites en v0.9.11 ne
  s'affichaient pas.** La carte Markdown de Home Assistant fait
  passer le HTML par un sanitizer qui **supprime l'attribut
  `style`** ; les `<span style="color: var(--…-color)">` étaient
  donc rendus sans couleur (seul le gras `<strong>` survivait).
- **Le statut courant devient une bannière `<ha-alert>`.**
  `ha-alert` est l'élément natif whitelisté par le sanitizer et
  le seul moyen fiable d'obtenir des couleurs thématisées dans
  une carte Markdown. Le type de l'alerte est calculé en Jinja
  à partir de l'état brut, puis le libellé humain vient de
  `state_translated()` :
  - `warning` (orange) — protection `active` ou `pending_close` ;
  - `error` (rouge) — `no_sensor` (problème de configuration) ;
  - `info` (bleu, défaut) — contrôle utilisateur
    (`override`, `disabled`) et tous les états de veille
    (`below_horizon`, `out_of_arc`, `lux_too_low`, `uv_too_low`,
    `temp_too_cold`, `room_too_cool`, `unknown`, `unavailable`).
  La palette à quatre teintes de `ha-alert` n'a pas de gris
  neutre : les états de veille, auparavant gris, sont repliés
  sur `info` (bleu).
- **Mise en page hybride.** La bannière colorée répond
  immédiatement à « pourquoi suis-je dans cet état ? », et les
  deux indicateurs secondaires (**Protection active**,
  **Override manuel**) restent dans la table compacte en
  dessous, en gras (`<strong>`) sans couleur — l'inline `style`
  étant de toute façon strippé.

## [0.9.11] — 2026-06-01

### Modifié — polissage du drill-down Protection solaire

Suite logique de la refonte v0.9.10, traitement des derniers
points d'aspérité de la vue détaillée d'une protection solaire,
sur retour d'écran live :

- **Carte « État de la décision » humanisée**. Les trois cellules
  affichaient encore des chaînes brutes
  (`below_horizon`, `off`, `unknown`) :
  - **Statut courant** passe par `state_translated('sensor.X')`,
    qui consomme les traductions enum définies dans
    `translations/{fr,en}.json` → « Soleil trop bas »,
    « Soleil hors arc », « Actif », etc.
  - **Protection active** rend « Active »/« Inactive » via un
    `{% if is_state('binary_sensor.X', 'on') %}` (le
    `binary_sensor` n'expose pas de `device_class`, donc
    `state_translated` y retournerait juste `on`/`off`).
  - **Override manuel** rend « Aucun » quand aucun override
    n'est actif (en gris), ou « Jusqu'à HH:MM » (en bleu gras)
    suivi de la note de réinitialisation. La note était
    précédemment affichée même sans override actif, ce qui
    induisait en erreur — elle est désormais conditionnelle.
- **Couleurs sémantiques** dans cette même carte, via
  `<span style="color: var(--…-color)">`. Les couleurs reposent
  sur les variables CSS du thème HA actif (clair/sombre), donc
  aucune valeur en dur :
  - **orange** (`--warning-color`) pour les états d'alerte
    (`active`, `pending_close`) et la protection active ;
  - **bleu** (`--info-color`) pour les états de contrôle
    utilisateur (`override`, `disabled`) et l'override actif ;
  - **rouge** (`--error-color`) pour `no_sensor` (problème de
    configuration) ;
  - **gris** (`--secondary-text-color`) pour les conditions
    naturelles non remplies (`below_horizon`, `out_of_arc`,
    `lux_too_low`, `uv_too_low`, `temp_too_cold`, `room_too_cool`)
    et les fallbacks (`unknown`, `unavailable`).
- **Formatage local des nombres**. Les templates Jinja qui
  injectaient des valeurs brutes (`5.13°`, `340.0 lx`,
  `20.08 °C`) sont passés par deux nouveaux helpers de
  formatage : `num0` (arrondi à l'entier) pour l'élévation, le
  décalage azimutal, la luminosité, l'indice UV et le compteur
  de temporisation, et `num1` (1 décimale, virgule en FR via
  `replace('.', ',')`) pour les températures intérieures et
  extérieures.
- **Capteur de T° intérieure live**. La section
  Configuration affichait l'identifiant technique du capteur
  (`sensor.sonde_maurane_temperature`) ; elle affiche désormais
  la valeur live (`22,8 °C`) ; quand `temp_indoor_entity` est
  vide, la mention « non configuré » est conservée.
- **Libellés des jauges « Marges » raccourcis**. Les anciens
  libellés (`Marge lux`, `Marge élévation`, `Marge UV`,
  `Écart d'azimuth`) étaient tronqués dans la grille à 4
  colonnes (« Marge éléva… ») ; ils deviennent `Lux`,
  `Élévation`, `UV`, `Azimut` (le titre « Marges » de la
  section reste explicite).
- **Plage de la jauge lux élargie** de `[-LUX_STANDARD,
  LUX_STANDARD] = [-50 000, 50 000]` à `[-LUX_MILD, LUX_MILD]
  = [-70 000, 70 000]`. En régime mi-saison (T°ext < 24 °C), le
  seuil de fermeture vaut `LUX_MILD = 70 000 lx`, ce qui peut
  amener la marge à `≈ -70 000 lx` ; l'aiguille collait donc
  au minimum sur la vue précédente.

## [0.9.10] — 2026-05-29

### Modifié — carte « État de la décision » (ex « Paramètres de décision »)

- **Refonte complète** de la carte de récapitulatif des
  paramètres de décision dans le drill-down Protection solaire,
  suite à un retour utilisateur : la version v0.9.7 « contenait
  des anglicismes » et « manquait de clarté ».
- **Trois principes** :
  1. **Statut en haut** : la première section affiche l'état
     décisionnel courant (statut, protection active, override),
     pour répondre immédiatement à « pourquoi suis-je dans cet
     état ? ».
  2. **Pipeline narratif** : six sous-sections numérotées 1 à 6,
     dans l'ordre exact de `_compute_decision`
     (`__init__.py:1219-1330`) — position du soleil, température
     extérieure, luminosité, indice UV, confort intérieur,
     temporisation.
  3. **Format homogène** : chaque section a la même structure —
     sous-titre clair, un mini-paragraphe explicatif, puis une
     table à 3 colonnes constantes (Critère / Valeur actuelle /
     Condition).
- **Vocabulaire 100 % français.** Remplacement systématique des
  anglicismes : *gate* → décrit en prose · *brackets adaptatifs*
  → « régime adaptatif » · *debounce* → « temporisation » ·
  *sustained* → « tenu » / « pendant » · *close/open* →
  « fermeture/réouverture ». Les libellés EN suivent la même
  structure mais conservent un anglais idiomatique.
- **Configuration sous-entrée en fin de carte** : les valeurs
  statiques (orientation, demi-arc, élévation minimale, UV
  minimum, position cible, capteur de température intérieure)
  ferment la carte avec un mini-paragraphe d'introduction.

## [0.9.9] — 2026-05-25

### Modifié — carte 3D

- **Base du triangle calée sur `min_elevation`.** Le bord inférieur
  du wedge est désormais une ligne droite parallèle à l'horizon,
  à l'élévation `min_elevation` configurée dans la sous-entrée
  Sun Protection (15° par défaut). C'est exactement le seuil de
  décision Python (`__init__.py:_compute_decision` retourne
  `below_horizon` quand `elevation < min_elevation`), donc le
  wedge matérialise désormais visuellement la zone où la
  protection peut effectivement se déclencher.
- Le **sommet** du wedge continue à épouser la trajectoire
  réelle du soleil au **solstice d'été** (21 juin), clippée à la
  fenêtre `[orientation − arc, orientation + arc]`. La courbe
  reste utile pour visualiser l'enveloppe annuelle maximale.
- Remplace le bord inférieur calé sur la trajectoire du solstice
  d'hiver introduit en v0.9.5 : ce repère astronomique ne
  correspondait pas au seuil de décision utilisé par le moteur,
  ce qui pouvait dérouter quand le `min_elevation` et la
  trajectoire d'hiver divergeaient (par exemple `min_elevation =
  15°` en Normandie où le soleil d'hiver descend jusqu'à 17° à
  midi).

## [0.9.8] — 2026-05-25

### Corrigé — cockpit

- **Titres de sections orphelins.** Les titres « Planifications »,
  « Simulations de présence », « Protections solaires » et
  « Volets configurés » pouvaient se retrouver dans une colonne
  différente de leur contenu (tiles ou liste d'entities) à cause
  de l'auto-layout multi-colonnes de Lovelace. Chaque section
  est désormais enveloppée dans un `vertical-stack` qui force
  l'auto-layout à traiter titre + contenu comme un seul bloc
  (même fix pattern que la section « Marges » en v0.8.3).
- **Tuile Protection solaire non cliquable hors des icônes.**
  Depuis le passage au `glance` en v0.9.7, seules les icônes des
  4 entités (Statut, Lux, Face, Élév.) étaient cliquables et
  ouvraient la pop-up « more-info » par défaut ; le
  `tap_action: navigate` au niveau carte n'avait aucun effet.
  Chaque entité du `glance` porte désormais son propre
  `tap_action: navigate` vers le drill-down, restaurant le
  comportement « clic n'importe où sur la carte ouvre la sous-vue »
  du v0.9.6 sous tile.

## [0.9.7] — 2026-05-13

### Ajouté — dashboard plus riche

- **Tuiles cockpit Protection solaire enrichies.** Chaque tuile
  passe d'un simple `tile` à un `glance` qui affiche directement
  le statut courant, la lecture lux, l'indicateur « soleil face
  à la façade » et l'élévation. La carte reste cliquable d'un
  bloc pour ouvrir le drill-down — accès en un seul clic, mais
  avec le résumé d'état visible avant de cliquer.
- **Liste globale « Volets configurés »** dans le cockpit, listant
  l'ensemble des `cover.*` utilisés par toutes les sous-entrées
  (planifications, simulations de présence, protections
  solaires), dédupliqués et triés alphabétiquement. Donne un
  accès direct à chaque volet sans devoir entrer dans une
  sous-vue spécifique.
- **Carte « Paramètres de décision »** dans le drill-down
  Protection solaire. Tableau markdown structuré qui répertorie
  **toutes** les variables de la décision avec leur valeur
  courante **et** leur seuil, groupées en sections :
  - Géométrie du soleil (élévation, écart d'azimuth, hystérésis
    de sortie).
  - Luminosité avec les brackets adaptatifs selon T°ext
    (mild / standard / heatwave).
  - UV (gate optionnel).
  - Températures intérieure et extérieure avec leurs seuils.
  - Hystérésis et debounce (10 min fermeture, 20 min réouverture,
    reset à 04 h).
  - Configuration de la sous-entrée (orientation, arc,
    min_elevation, min_uv, position cible, capteur intérieur).
  - Décision finale (statut, protection active, override).

  Les valeurs courantes sont injectées via Jinja
  (`{{ states('sensor...') }}`) et se rafraîchissent à chaque
  changement d'état ; les seuils statiques sont substitués au
  build et reflètent les constantes du moteur de décision
  Python.

## [0.9.6] — 2026-05-09

### Corrigé — jauges de marges

- **« L'entité n'est pas numérique »** sur la jauge **Marge lux**
  (et symétriquement sur la **Marge UV**) quand la condition de
  protection ne s'applique pas. Cas reproductible : capteur de
  luminosité extérieure configuré, mais température extérieure
  inférieure à 20 °C (`T_OUTDOOR_NO_PROTECT`). Dans cette
  situation, le moteur de décision Python renvoie
  `lux_close_threshold = None` (la protection est désactivée car
  on veut conserver le gain solaire), donc
  `sensor.<groupe>_sun_protection_lux_margin` passe en état
  `unknown` et la `gauge` Lovelace surfaçait l'erreur.
- Les quatre jauges de marges (`lux`, `élévation`, `UV`, `écart
  d'azimuth`) sont désormais enveloppées dans une carte
  `conditional` qui les masque proprement quand l'entité n'a pas
  de valeur numérique. Elles réapparaissent automatiquement dès
  que la lecture redevient valide (par exemple lever du soleil +
  réchauffement extérieur).
- Aucun changement de sémantique côté capteurs : `None` reste
  l'expression correcte du fait « la protection ne s'applique
  pas aujourd'hui » ; on évite simplement de l'afficher comme une
  erreur.

## [0.9.5] — 2026-05-09

### Modifié — carte 3D

- **Le triangle de vérité épouse les véritables courbes du soleil
  aux solstices.** Auparavant le wedge était un rectangle
  sphérique : sa base et son sommet étaient à élévation constante
  (l'élévation à midi des deux solstices). Cela ignorait que
  l'élévation du soleil varie avec l'azimuth tout au long de la
  journée.
- Désormais, pour chaque azimuth de la fenêtre d'acceptance
  `[orientation − arc, orientation + arc]` :
  - le **bord inférieur** suit la trajectoire effective du soleil
    le **21 décembre** (solstice d'hiver) ;
  - le **bord supérieur** suit la trajectoire effective du soleil
    le **21 juin** (solstice d'été).
- Aux azimuths où la trajectoire d'un solstice ne passe pas (ex.
  azimuth très à l'est en hiver à haute latitude), le bord
  correspondant retombe sur l'horizon (élévation 0°), de sorte
  que le wedge épouse fidèlement l'enveloppe annuelle des
  positions solaires possibles.
- Nouveau helper module-level `solsticeArc(latDeg, lonDeg, summer,
  fromAzDeg, toAzDeg, segments)` qui échantillonne la trajectoire
  toutes les 5 min et interpole l'élévation à l'azimuth ciblé.
- Repli sur le rectangle solsticial constant (comportement v0.9.4)
  quand la latitude est invalide ou que les deux trajectoires
  sont collées (cas pathologique polaire).

## [0.9.4] — 2026-05-09

### Corrigé — carte 3D

- **Triangle de vérité deux fois trop étroit.** La carte 3D
  interprétait le champ `arc` comme la largeur **totale** du cône
  d'acceptance et la divisait par deux pour son demi-angle.
  Or le moteur de décision Python utilise `arc` comme
  **demi-largeur** (`if diff > arc: out_of_arc`), donc le cône
  effectif s'étend sur `2·arc` au total. Avec `arc = 40°` le wedge
  visuel ne couvrait que ±20° au lieu de ±40°, faisant croire que
  le soleil sortait de la zone de protection alors que
  l'intégration la considérait active. La carte trace désormais le
  wedge avec `halfAng = degToRad(arc)`, parfaitement aligné sur la
  fenêtre de décision Python.

## [0.9.3] — 2026-05-09

### Modifié — carte 3D

- **Triangle de vérité borné par l'enveloppe annuelle des
  élévations.** La base et le sommet du wedge ne sont plus
  rattachés au seuil `min_elevation` et au zénith ; ils suivent
  désormais les positions du soleil aux solstices à midi solaire
  pour la latitude configurée :
  - sommet ≈ `90° − |φ| + 23,45°` (clampé à 90°) — élévation
    maximale possible (solstice d'été à midi) ;
  - base ≈ `90° − |φ| − 23,45°` (clampé à 0°) — élévation
    minimale annuelle à midi (solstice d'hiver).

  À titre d'exemple, en Normandie (φ ≈ 49,5°) le wedge s'étend de
  ~17° à ~64°. La latitude est lue depuis `hass.config.latitude`
  (déjà transmise par le panneau Lovelace en v0.9.0). Quand la
  latitude n'est pas configurée, repli sur l'ancien comportement
  `[horizon, zénith]`. Pour les latitudes polaires où la fenêtre
  d'enveloppe serait trop étroite (< 5°), même repli pour conserver
  un wedge visible.
- **Contour fermé.** Avec un sommet désormais inférieur au zénith,
  les deux arêtes inclinées ne se rejoignent plus en un point. Un
  quatrième tube outline trace l'arc supérieur du wedge à
  l'élévation maximale, fermant le polygone visuellement.
- Le `min_elevation` configuré dans la sous-entrée n'est plus
  utilisé pour la géométrie du wedge — il continue à régir le
  moteur de décision côté Python (le seuil au-dessous duquel la
  protection ne se déclenche jamais).

## [0.9.2] — 2026-05-06

### Modifié — carte 3D

- **Lignes plus visibles.** WebGL clamp les `LineBasicMaterial` à 1
  pixel d'épaisseur côté navigateur. Les éléments structurants
  (cercle d'horizon, repères des points cardinaux, trajectoire
  diurne du soleil) sont désormais rendus via des géométries
  volumiques (`TorusGeometry` pour l'horizon, `BoxGeometry` pour
  les ticks, `TubeGeometry` pour la course du soleil) avec une
  épaisseur réelle.
- **Triangle de vérité plus contrasté.** L'opacité par défaut du
  cône d'incidence passe de 0.10 à 0.22 ; en cas de soleil dans
  l'arc, elle monte jusqu'à 0.40 (au lieu de 0.12). Trois tubes
  d'outline (arc inférieur + deux arêtes inclinées) en orange
  clair (`#ffd089`) délimitent désormais le wedge même quand son
  remplissage devient sombre (état hors-arc).
- **Base du triangle alignée sur `min_elevation`.** Le wedge ne
  démarre plus à l'horizon (élévation 0°) mais à la valeur
  configurée `min_elevation` de la sous-entrée Sun Protection,
  reflet exact de la frontière de décision : le moteur n'active
  jamais la protection si `elevation < min_elevation`. Le visuel
  ne suggère plus une zone d'action qui n'existe pas.

## [0.9.1] — 2026-05-06

### Corrigé — carte 3D

- **L'overlay « Volet » de la carte 3D affichait l'état recommandé
  par le soleil au lieu de l'état réel des volets contrôlés.**
  Cas typique : la nuit, le label restait « Ouvert » alors que les
  volets étaient fermés, parce que la classification basée sur la
  position du soleil renvoyait un `coverage = 0`.
- La carte reçoit désormais la liste des `cover.*` du groupe
  Protection solaire et **agrège leur état** depuis
  `hass.states` :
  - lecture de `attributes.current_position` (convention HA :
    0 = fermé, 100 = ouvert) avec repli sur `state` (`open` /
    `closed` / `opening` / `closing`) ;
  - moyenne arithmétique sur les volets dont l'état est connu
    (les `unavailable` / `unknown` sont ignorés) ;
  - label formaté : « Ouvert » (≥ 95%), « Fermé » (≤ 5%),
    « N% ouvert » sinon, avec couleur cohérente (vert / orange /
    rouge) ;
  - le mesh 3D du volet matérialise désormais la vraie position
    (1 − moyenne / 100), pas la recommandation soleil.
- La classification soleil reste utilisée pour la coloration du
  cône d'incidence et du rayon soleil → fenêtre (information
  distincte de l'état réel des volets).

## [0.9.0] — 2026-05-06

### Ajouté — visualisation 3D de la position du soleil

- **Carte Lovelace `custom:shutters-sun-3d-card`** servie par
  l'intégration : scène Three.js avec maison, fenêtre orientée
  selon la sous-entrée, dôme céleste (méridiens, cercles
  d'élévation, repères cardinaux), cône d'incidence reflétant l'arc
  configuré, soleil positionné en azimuth/élévation, rayon vers la
  fenêtre, intensité lumineuse adaptative, trajectoire du jour.
- **Aucun token HA requis** : la carte reçoit l'objet `hass`
  authentifié de la part du runtime Lovelace et lit
  `sun.sun.attributes.azimuth/elevation` directement (pas de
  round-trip REST, pas de bearer token longue durée à gérer).
- **Three.js 0.160 + OrbitControls vendor** dans le repo
  (`custom_components/shutters_management/frontend/`) — pas de
  dépendance CDN, pas d'aléa réseau, pas de risque CSP.
- **Enregistrement automatique** du module via
  `frontend.add_extra_js_url` au setup du hub : aucune intervention
  utilisateur dans Lovelace > Resources.
- **Latitude propagée** depuis `hass.config.latitude` pour tracer la
  trajectoire diurne du soleil au-dessus de l'horizon.
- **OrbitControls** : drag = rotation de la caméra, molette = zoom,
  clic-droit = pan ; les paramètres existent par défaut.

### Modifié — drill-down sun-protection

- La carte SVG statique (data URI) et l'`entities` Position du
  soleil sont **remplacées** par la carte 3D.
- Les jauges de marges et le `history-graph` lux + T° intérieure
  restent inchangés (information opérationnelle distincte).
- Les helpers `_arc_path` / `_arc_data_uri` sont retirés de
  `panel.py` (devenus inutiles).

## [0.8.3] — 2026-05-06

### Modifié — section « Marges »

- **Titre « Marges » et jauges regroupés** dans une même
  `vertical-stack`. Avant ce correctif, l'auto-layout multi-colonnes
  de Lovelace pouvait orpheliner le titre dans une colonne et
  pousser les jauges dans une autre.
- **Jauges sur une seule ligne** via `horizontal-stack` (au lieu de
  l'ancienne grille 2×2 carrée). Le rendu reste lisible quel que
  soit le nombre de jauges affichées (2, 3 ou 4 selon les capteurs
  configurés au hub) et évite la dernière ligne dépareillée quand
  une jauge est omise.
- **Carte du soleil + Position du soleil** également empilées dans
  une `vertical-stack` pour rester regroupées dans la même colonne
  (la position numérique apparaît directement sous l'arc) plutôt
  que d'être dispatchées dans deux colonnes différentes.

## [0.8.2] — 2026-05-06

### Corrigé — panneau « Shutters Management »

- **Carte du soleil vide.** Le `markdown` card de Home Assistant
  filtre les balises `<svg>` au moment du rendu (sanitization HTML),
  ce qui laissait le bloc « Carte du soleil » sans contenu. Le SVG
  est désormais généré sous forme d'image `data:image/svg+xml;utf8,…`
  et affiché via une carte `picture`. Compromis assumé : le marqueur
  dynamique du soleil disparaît ; en remplacement, une carte
  « Position du soleil » expose les valeurs numériques azimuth /
  élévation et le binaire « Soleil face à la façade ».
- **Jauge « Marge lux » en erreur** (« L'entité n'est pas
  numérique ») quand aucun capteur lux n'est configuré au hub. Les
  jauges **Marge lux**, **Marge UV** et la série **lux** du
  graphique d'historique ne sont désormais générées que lorsque le
  capteur correspondant est branché. Les marges « Élévation » et
  « Écart d'azimuth » restent toujours présentes (calculées depuis
  `sun.sun`).

### Modifié — ergonomie

- **Bouton « Retour au cockpit » fusionné avec le titre.** Sur
  chaque sous-vue, l'ancienne grosse carte boutonnée est remplacée
  par un en-tête compact (carte `markdown` unique) contenant un lien
  navigation `[← Retour au cockpit](/shutters-management/cockpit)`
  au-dessus du titre `## ...`. HA intercepte les liens relatifs en
  routage in-app (pas de rechargement).
- **Boutons « Tester l'ouverture » / « Tester la fermeture »
  compacts**, intégrés en lignes d'une carte `entities` au lieu de
  deux gros `button` cards horizontaux. Même traitement pour les
  boutons globaux **Tout en pause** / **Tout reprendre** du cockpit
  pour cohérence visuelle.

## [0.8.1] — 2026-05-05

### Corrigé

- **Panneau « Shutters Management » vide.** L'enregistrement v0.8.0
  ne créait que l'entrée de barre latérale ; le `<ha-panel-lovelace>`
  charge ensuite le dashboard via `hass.data["lovelace"].dashboards`,
  qui n'était pas peuplé — d'où une page blanche. La v0.8.1 ajoute
  un `LovelaceConfig` en mémoire qui rebuild la configuration depuis
  l'entrée du hub à chaque appel `async_load`. `lovelace` est ajouté
  aux dépendances du manifest pour garantir l'ordre de setup.

## [0.8.0] — 2026-05-05

### Ajouté — Tableau de bord intégré

- **Panneau « Shutters Management » dans la barre latérale.** Une icône
  permanente ouvre un tableau de bord Lovelace généré automatiquement,
  qui visualise toutes les sous-entrées en un coup d'œil.
- **Vue cockpit.** Liste tous les groupes par type (planifications,
  simulations de présence, protections solaires) sous forme de tuiles
  cliquables. Inclut le bandeau présence du foyer et deux boutons
  globaux *Tout en pause* / *Tout reprendre*.
- **Vue drill-down par sous-entrée.** Chaque tuile navigue vers une
  sous-vue dédiée :
  - Pour les planifications et simulations : prochaines ouvertures /
    fermetures, liste des volets pilotés, boutons de test.
  - Pour les protections solaires : carte du soleil avec arc configuré
    et position courante (SVG inline animé via templates Jinja),
    quatre jauges pour les marges (lux, élévation, UV, écart
    d'azimuth), graphique d'évolution des dernières 60 minutes
    (lux + température intérieure) et récapitulatif de la
    configuration.
- **Aucune dépendance HACS.** Le panneau utilise uniquement des cartes
  natives (`tile`, `entities`, `gauge`, `markdown`, `history-graph`,
  `grid`, `button`).
- **Multilingue.** Les libellés du panneau sont automatiquement en
  français ou en anglais selon la langue de Home Assistant.
- **Reconstruction automatique.** Le panneau est mis à jour
  immédiatement lorsqu'on ajoute, supprime ou reconfigure une
  sous-entrée (ou que l'on modifie la liste de présence du hub) ;
  aucun redémarrage n'est requis.

## [0.7.1] — 2026-05-05

### Modifié

- **Sélecteur de présence multi-entités** au hub : on peut désormais
  désigner plusieurs personnes (ou groupes) directement, sans devoir
  passer par un `group.*` intermédiaire. Le foyer est considéré
  *absent* quand toutes les entités configurées rapportent un état
  d'absence.

### Corrigé

- Le sélecteur d'entité de présence du hub ne ré-affichait pas la
  valeur déjà enregistrée à la réouverture du formulaire (la donnée
  était bien persistée, seule la pré-saisie manquait).
- Repli sur `person.*` quand l'entité de présence configurée est
  indisponible, plutôt que de considérer à tort que les occupants sont
  présents.

### Migration automatique (v7 → v8)

- L'entité de présence stockée comme chaîne en v0.7.0 est convertie en
  liste à un élément. Aucune action requise.

## [0.7.0] — 2026-05-04

> Premier remaniement du **stockage** des modes de notification depuis
> leur introduction en v0.4.0 : les clés `notify_mode` et `tts_mode`
> changent de niveau (hub → sous-entrée). Une migration automatique
> v6 → v7 préserve les valeurs existantes.

### Modifié — modes de notification par sous-entrée

Les modes **Notifications push** et **Annonces vocales** sont
désormais réglés **par sous-entrée** (planification, simulation de
présence, protection solaire) au lieu d'être globaux au hub. Le hub
ne porte plus que les **canaux** : services notify, moteur TTS,
enceintes — plus l'entité de présence partagée.

### Ajouté

- **Mode « Présence uniquement »** pour les annonces vocales : le
  TTS se déclenche uniquement quand au moins une personne est à la
  maison (symétrique de « Absence uniquement » côté notifications).
- **Entité de présence au hub** : un seul réglage partagé par toute
  l'intégration (anciennement par simulation de présence). Les modes
  « Absence uniquement » / « Présence uniquement » l'utilisent comme
  source unique, avec repli sur les entités `person.*`.
- **Notifications côté Protection solaire** : les groupes émettent
  maintenant des notifications/TTS sur leurs propres ouvertures et
  fermetures automatiques (auparavant silencieux).

### Migration automatique v6 → v7

- Les modes `notify_mode` / `tts_mode` du hub sont copiés vers chaque
  sous-entrée existante.
- `tts_mode=away_only` est remappé à `disabled` (l'option n'existe
  plus dans la nouvelle UI ; reconfigurer manuellement si besoin).
- `presence_entity` est lifté depuis la première simulation de
  présence non vide vers le hub.

## [0.6.3] — 2026-05-04

### Modifié — UX des formulaires

Tous les réglages des formulaires de configuration sont désormais
regroupés dans des **panneaux repliés par défaut**, pour réduire
l'encombrement visuel et harmoniser la présentation entre les
différents types de configuration.

- **Hub** : les panneaux **Notifications push** et **Annonce vocale**
  sont désormais repliés par défaut (comme **Capteurs de protection
  solaire** déjà l'était).
- **Planification** : nouveau panneau replié **Jours actifs**.
- **Simulation de présence** : nouveaux panneaux repliés **Jours
  actifs**, **Décalage aléatoire** et **Conditions de présence**.
- **Protection solaire** : nouveaux panneaux repliés **Orientation et
  exposition**, **Seuils de déclenchement** et **Capteur intérieur**.

Aucune migration de données : seul le rendu du formulaire change, les
données stockées dans les sous-entrées restent inchangées.

## [0.6.2] — 2026-05-04

### Corrigé

- Erreur de validation **« Entity is neither a valid entity ID nor a
  valid UUID »** lors de la soumission du formulaire du hub quand un
  champ capteur optionnel (lux, UV, température extérieure) est laissé
  vide. La même correction est appliquée aux champs `temp_indoor_entity`
  (groupe Protection solaire), `presence_entity` (Simulation de
  présence) et `tts_engine` (Annonce vocale).

### Modifié

- Libellés des champs **Capteur de luminosité extérieure** et
  **Capteur d'indice UV** dans les paramètres du hub : formulation
  plus claire indiquant qu'ils sont optionnels et expliquant leur
  rôle (utilisé seul, en repli ou en complément).

## [0.6.1] — 2026-05-04

### Ajouté — entités de diagnostic pour Sun Protection

Chaque groupe **Protection solaire** expose désormais 15 nouvelles
entités classées sous **Diagnostic** (masquées par défaut sur les
dashboards, accessibles dans les cards et automatisations) qui
explicitent le moteur de décision et aident à calibrer les seuils.

**Suivi du calcul (4 sensors)** :

- `sensor.{groupe}_sun_protection_status` — statut traduit (`enum` :
  Désactivé, Override manuel, Aucun capteur, Soleil sous l'horizon,
  Hors arc, Trop froid dehors, Lux trop bas, UV trop bas, Pièce trop
  fraîche, Fermeture en attente, Actif).
- `sensor.{groupe}_sun_protection_lux_threshold` — seuil lux adaptatif
  effectif selon la T_ext (35 000 / 50 000 / 70 000 lux), `unknown`
  quand pas de gate lux.
- `sensor.{groupe}_sun_protection_pending_seconds` — secondes restantes
  dans le debounce close (10 min) ou open (20 min). `0` hors fenêtre.
- `sensor.{groupe}_sun_protection_override_until` (`timestamp`) —
  prochain reset 04:00 quand l'override manuel est armé.

**Lectures contextualisées par groupe (6 sensors)** :

- `sensor.{groupe}_sun_protection_sun_azimuth` (°) — azimut sun.sun.
- `sensor.{groupe}_sun_protection_sun_elevation` (°) — élévation sun.sun.
- `sensor.{groupe}_sun_protection_lux` (lx, `illuminance`) — relais du
  capteur lux configuré au hub.
- `sensor.{groupe}_sun_protection_uv_index` — relais UV.
- `sensor.{groupe}_sun_protection_temp_outdoor` (°C, `temperature`).
- `sensor.{groupe}_sun_protection_temp_indoor` (°C, `temperature`).

**Écarts dérivés pour calibrer (4 sensors)** :

- `sensor.{groupe}_sun_protection_azimuth_diff` (°) —
  `|azimuth − orientation|`.
- `sensor.{groupe}_sun_protection_elevation_margin` (°) —
  `elevation − min_elevation` (négatif → soleil trop bas).
- `sensor.{groupe}_sun_protection_lux_margin` (lx) —
  `lux − seuil_courant`.
- `sensor.{groupe}_sun_protection_uv_margin` —
  `uv − min_uv`.

**Indicateur géométrique pur (1 binary_sensor)** :

- `binary_sensor.{groupe}_sun_facing` — `on` quand
  `azimuth ∈ [orientation ± arc]` ET `elevation ≥ min_elevation`,
  indépendamment de lux/UV/temp/override/switch. Aide à valider
  l'arc et le seuil d'élévation.

### Tests

- Nouveau `tests/test_sun_protection_entities.py` (15 cas) couvrant
  les 6 propriétés diagnostic du manager
  (`azimuth`, `elevation`, `azimuth_diff`, `is_sun_facing`,
  `lux_close_threshold`, `pending_seconds`) ainsi que l'état
  superficiel des 14 sensors + 1 binary_sensor.
- Suite complète : 179 tests verts.

## [0.6.0] — 2026-05-04

### Refonte de la protection solaire

L'algorithme de protection solaire passe d'un simple test
**élévation + azimut + UV** à une logique combinée
**lux + UV + température extérieure + température pièce** avec
hystérésis, debounce et respect d'un override manuel. Le but : ne plus
fermer inutilement en mi-saison ou ciel couvert, ne plus rouvrir au
moindre nuage, et respecter les actions manuelles de l'utilisateur
jusqu'au lendemain matin.

### Modifié — schéma & configuration

- **Hub** : nouveaux capteurs (tous optionnels) regroupés dans une
  section repliable « Capteurs de protection solaire » :
  - `lux_entity` — capteur de luminosité extérieure (lux), capteur
    *primaire* de l'algorithme.
  - `uv_entity` — capteur d'indice UV (conservé depuis v0.5.x),
    *alternative* ou *complément additif* au lux.
  - `temp_outdoor_entity` — capteur de température extérieure (°C).
- **sun_protection** (par groupe) :
  - `min_uv` (conservé depuis v0.5.x) — utilisé seulement si un
    capteur UV est configuré au hub.
  - Nouveau champ optionnel `temp_indoor_entity` — capteur de
    température de la pièce ciblée. Sans ce capteur, le critère de
    température pièce est sauté.

### Quatre modes d'activation au choix

| Capteurs configurés | Comportement |
|---------------------|--------------|
| **lux seul** | Seuils lux adaptatifs (T_ext) + debounce 10/20 min. |
| **UV seul** | `uv ≥ min_uv` (sans debounce — l'UV évolue lentement). |
| **lux + UV** | **Les deux** doivent être satisfaits (défense en profondeur). |
| **rien** | Feature désactivée (status `no_sensor`). |

### Ajouté — logique d'activation

- **Table de seuils adaptatifs lux** (codée en dur) :
  - `T_ext < 20 °C` → jamais de fermeture (gain solaire bienvenu).
  - `20 ≤ T_ext < 24` → ferme dès `lux ≥ 70 000` ET `T_pièce ≥ 24 °C`.
  - `24 ≤ T_ext < 30` → ferme dès `lux ≥ 50 000` ET `T_pièce ≥ 23 °C`.
  - `T_ext ≥ 30` (canicule) → ferme dès `lux ≥ 35 000`, `T_pièce`
    ignorée (pré-protection).
  - Sans capteur `T_ext`, on retombe sur le seuil standard 50 000.
- **Hystérésis** : la réouverture utilise des seuils plus larges que
  la fermeture pour éviter le yoyo aux limites. Arc + 15°, élévation
  - 5°, lux de réouverture 25 000.
- **Debouncing** (lux uniquement) : le lux doit dépasser le seuil
  pendant **10 minutes** pour fermer (absorbe les éclats de soleil),
  et descendre sous le seuil de réouverture pendant **20 minutes**
  pour rouvrir (absorbe les nuages qui passent).
- **Override manuel** : si l'utilisateur déplace un volet à la main
  pendant le mode soleil, l'automatisme s'arrête pour cette façade
  jusqu'à **04:00 le lendemain**. Programmé via `async_track_time_change`.

### Ajouté — attributs binary_sensor

`binary_sensor.{groupe}_sun_protection_active` expose désormais :

- `lux`, `uv_index`, `temp_outdoor`, `temp_indoor` — valeurs lues à
  l'instant T (`null` si capteur absent).
- `override_until` — ISO 8601 du prochain reset, ou `null`.
- `status` enrichi : `disabled`, `override`, `no_sensor`,
  `below_horizon`, `out_of_arc`, `temp_too_cold`, `lux_too_low`,
  `uv_too_low`, `room_too_cool`, `pending_close`, `active`.

### Migration v5 → v6 — additive (zéro perte)

- **Aucune purge** : `uv_entity` (hub) et `min_uv` (sun_protection)
  restent intacts. Les installations existantes basées sur l'UV
  continuent de fonctionner sans modification.
- Les nouveaux capteurs (`lux_entity`, `temp_outdoor_entity`,
  `temp_indoor_entity`) restent absents jusqu'à ce que l'utilisateur
  les configure via **Paramètres → Appareils et services → Shutters
  Management → Configurer** (et reconfigure du groupe pour T_pièce).
- Migration purement de version (5 → 6) sans réécriture de schéma.

### Tests

- Réécriture étendue de `tests/test_sun_protection.py` (28 cas) :
  helpers de seuils, gates d'activation, table adaptative,
  hystérésis arc/élévation, debounce close/open, **gate UV
  (seul / combiné / drop pendant sun mode)**, override + reset
  04:00, switch enable/disable, no_sensor.
- Nouveau `test_migration_v5_to_v6_preserves_uv` dans
  `tests/test_migration.py`.

## [0.5.8] — 2026-05-03

### Corrigé

- **Suite de la v0.5.7** : la chaîne vide `""` utilisée pour masquer le label
  redondant du sélecteur d'entités provoquait un fallback côté frontend HA,
  qui ré-affichait alors la clé brute « covers ». Le label interne devient
  désormais « Sélection » (FR) / « Selection » (EN), distinct du titre de la
  section « Volets à piloter » / « Shutters to control » et donc non
  redondant. (Une tentative intermédiaire avec un espace insécable a été
  rejetée par Hassfest qui interdit les chaînes vides ou composées
  uniquement d'espaces.)

## [0.5.7] — 2026-05-03

### Corrigé

- **Label « Volets à piloter » dupliqué** dans la section repliable des
  Planifications, Simulations de présence et Protections solaires. Le titre
  de la section et le label du champ sélecteur d'entités étaient identiques,
  rendant le second redondant. Le label interne du champ est désormais vide
  côté FR/EN ; seul le titre de la section reste affiché.

## [0.5.6] — 2026-05-03

### Changé

- **Volets à piloter dans une section repliable** (Planification, Simulation
  de présence et Protection solaire). Le sélecteur multi-entités est désormais
  encapsulé dans un groupe « Volets à piloter » (FR) / « Shutters to control »
  (EN), identique aux groupes Ouverture et Fermeture.

## [0.5.5] — 2026-05-03

### Changé

- **Boutons d'action renommés.** « Tester l'ouverture / la fermeture »
  deviennent « Ouverture / Fermeture » (FR) et « Test open / Test close »
  deviennent « Opening / Closing » (EN). Reflète leur usage légitime dans des
  automatisations (`button.press`).
- Pour les nouvelles installations, l'entity_id passe de
  `button.<nom>_test_open` / `_test_close` à `button.<nom>_open` / `_close`.
- **Compatibilité préservée** : le `unique_id` interne reste identique. Les
  installations existantes conservent leur entity_id (`_test_open` /
  `_test_close`) et leurs automatisations continuent de fonctionner sans
  changement.

## [0.5.4] — 2026-05-03

### Ajouté

- **Mode « Sans » pour les déclencheurs Ouverture et Fermeture** (Planification
  et Simulation de présence). Sélectionner « Sans » pour un sens désactive
  entièrement ce déclencheur : le volet s'ouvre (ou se ferme) uniquement via
  l'autre sens, sans déclenchement automatique opposé.
  - Nouveau mode interne `none` dans `TRIGGER_MODES`.
  - Quand `mode = none`, aucun `async_track_*` n'est enregistré.
  - `next_open()` / `next_close()` retournent `None` → capteur en état `unknown`.
  - Le mode apparaît en premier dans le dropdown : **Sans** / Heure fixe /
    Lever du soleil / Coucher du soleil.

## [0.5.3] — 2026-05-03

### Supprimé

- **Code mort post-`single_config_entry`** : depuis v0.5.2, HA core
  intercepte toutes les tentatives de second flow hub avant d'atteindre
  `async_step_user` (`config_entries.py:1460`). En conséquence :
  - `_abort_if_unique_id_configured()` retiré de `async_step_user`
    (jamais déclenché en présence d'une entrée existante).
  - Clé `config.abort.already_configured` retirée de `strings.json`,
    `translations/fr.json` et `translations/en.json` (jamais affichée).

Les `config_subentries.*.abort.already_configured` (détection de noms
dupliqués sur les sous-entrées Planification, Simulation de présence et
Protection solaire) sont conservés — toujours actifs.

## [0.5.2] — 2026-05-03

### Corrigé

- **`single_config_entry` déplacé dans `manifest.json`** : le frontend HA
  ne lit ce flag que depuis le manifest (`loader.py:455`), jamais sur la
  classe `ConfigFlow`. L'attribut de classe ajouté en v0.5.1 était sans
  effet et a été retiré. Désormais, cliquer sur « Ajouter un pont »
  alors qu'un hub existe déjà déclenche le dialogue HA standard
  *« Cette intégration n'autorise qu'une seule configuration »* (au lieu
  de notre message `already_configured` custom).

### Note

Le bouton « Ajouter un pont » **reste visible** sur la page de détail de
l'intégration : c'est le comportement standard de HA pour les intégrations
de type `hub`. `single_config_entry` ne masque pas le bouton, il rend le
flow non fonctionnel et affiche un message localisé au clic.

## [0.5.1] — 2026-05-03

### Corrigé

- **Bouton « Ajouter un pont » masqué** quand l'intégration est déjà
  configurée : `single_config_entry = True` est désormais déclaré sur le
  `ConfigFlow` du hub. Il devenait inutile (et trompeur) puisque l'unique
  hub est créé au premier setup.
- Message d'abandon `already_configured` mis à jour pour refléter les trois
  types de sous-entrée (Planification, Simulation de présence, Protection
  solaire) au lieu de mentionner uniquement « instance ».

## [0.5.0] — 2026-05-02

### Ajouté

- **Nouveau type de sous-entrée « Simulation de présence »** (clé interne
  `presence_simulation`). Trois types de groupe sont désormais proposés via
  « Ajouter un service » : **Planification**, **Simulation de présence**,
  **Protection solaire**.
- La Simulation de présence reprend le formulaire de Planification et y
  ajoute les quatre champs dédiés à la simulation : `randomize`,
  `random_max_minutes`, `only_when_away`, `presence_entity`.

### Modifié

- **Planification (sous-entrée `instance`)** : les champs `randomize`,
  `random_max_minutes`, `only_when_away` et `presence_entity` sont retirés
  du formulaire. La planification redevient strictement déterministe.
- Libellés : « Planning de présence » → **« Planification »** (FR) /
  « Presence schedule » → **« Schedule »** (EN). Le switch « Simulation
  active » devient simplement **« Activé »** / **« Enabled »** (la clé de
  traduction `simulation_active` reste inchangée pour ne pas casser les
  `entity_id` existants).
- Le scheduler ignore désormais `randomize` / `only_when_away` /
  `presence_entity` pour les sous-entrées `instance`, même si ces clés
  subsistent dans `subentry.data`.

### Migration (v4 → v5)

- Toutes les sous-entrées `instance` existantes deviennent des
  Planifications. Les quatre champs de simulation sont **purgés** de leur
  `data` lors du chargement. Pour retrouver le comportement d'avant
  (aléa / condition d'absence), créer une sous-entrée
  **« Simulation de présence »**.
- Les `entity_id` (`switch.{...}_simulation_active`,
  `sensor.{...}_next_open`, `sensor.{...}_next_close`,
  `button.{...}_test_open`, `button.{...}_test_close`) sont conservés.

## [0.4.11] — 2026-05-02

### Corrigé

- **Sous-titre du device** : nettoyage du champ `model` résiduel (« Presence
  schedule » / « Sun protection ») persisté dans le device registry HA depuis
  les v0.4.8/v0.4.9. La v0.4.10 avait supprimé ce champ du code mais HA ne
  nettoyait pas la valeur en cache lors d'un simple reload.
- Migration ajoutée dans `async_setup_entry` : à chaque chargement, les
  devices liés au hub voient leur `model` mis à `None` via
  `device_registry.async_update_device(device.id, model=None)`. La migration
  est idempotente (skip si déjà à `None`).

> Pour les installs sur v0.4.10 : la mise à jour vers v0.4.11 nettoie
> automatiquement le sous-titre au prochain redémarrage / reload.

## [0.4.10] — 2026-05-02

### Modifié

- **Nom du device traduit par type** (FR/EN), via `translation_key` sur
  `DeviceInfo` et nouvelle section `device` dans `strings.json` /
  `translations/{en,fr}.json` :
  - Sous-entrée `instance` → « Planning de présence » (FR) / « Presence
    schedule » (EN)
  - Sous-entrée `sun_protection` → « Protection solaire » (FR) / « Sun
    protection » (EN)
- **Suppression du champ `model`** (`Presence schedule` / `Sun protection`),
  devenu redondant avec le nom traduit. Le champ n'était de toute façon pas
  traduit par HA.
- **Suppression de `name=subentry.title`** dans les `DeviceInfo` (écrasé par
  `translation_key` côté HA — code mort). Le nom de la pièce reste affiché
  par la carte parente (subentry).

### Supprimé

- Constantes `DEVICE_MODEL_INSTANCE` et `DEVICE_MODEL_SUN_PROTECTION` dans
  `const.py`.

> **Note** : pour les installations existantes, recharger l'intégration
> (`Settings > Devices > Shutters Management > … > Reload`) pour que HA
> recalcule le nom du device avec la nouvelle traduction.

## [0.4.9] — 2026-05-02

### Corrigé

- **Nom du device sur la carte** : restauration au titre de la sous-entrée
  (« Bureau », « Chambres », « Séjour ») au lieu de la clé brute « instance »
  ou « sun_protection » qui s'affichait depuis la v0.4.7.
- Cause racine : `translation_key` avait été ajouté sur `DeviceInfo` pour une
  tentative d'icône via `icons.json`, mécanisme non supporté par HA. Sans
  traduction correspondante dans `strings.json`, HA tombait en fallback sur
  la clé brute, ce qui écrasait le `name=subentry.title`. Référence :
  `homeassistant/helpers/device_registry.py:871-881`
  (`translations.get(full_translation_key, translation_key)`).
- Le champ `model` ajouté en v0.4.8 (« Presence schedule » / « Sun protection »)
  reste en place et continue de différencier les deux familles de devices.

> **Note** : pour les installations existantes, recharger l'intégration
> (`Settings > Devices > Shutters Management > … > Reload`) pour que HA
> recalcule le nom du device depuis `DeviceInfo`.

## [0.4.8] — 2026-05-02

### Ajouté

- **Champ `model` sur les devices** pour différencier visuellement les deux
  familles de sous-entrées dans la fiche détaillée HA :
  - Sous-entrée `instance` → `model = "Presence schedule"`
  - Sous-entrée `sun_protection` → `model = "Sun protection"`
  - Libellés en anglais car `DeviceInfo.model` n'est pas traduit par HA.
  - Centralisés dans `const.py` (`DEVICE_MODEL_INSTANCE`,
    `DEVICE_MODEL_SUN_PROTECTION`) pour éviter les divergences entre
    plateformes (switch, sensor, button, binary_sensor).
- C'est le pattern utilisé par toutes les intégrations natives (Shelly,
  TP-Link, ZHA, Z-Wave JS, MQTT) pour distinguer plusieurs types de devices
  d'une même intégration.

> **Limitation HA documentée** : l'icône du device card dans la liste de
> l'intégration ne peut pas être personnalisée par device pour un
> `DeviceEntryType.SERVICE`. Aucune section `device` dans `icons.json`,
> aucun champ `icon` sur `DeviceInfo` — vérifié sur HA 2026.x et 100+
> intégrations natives. Le champ `model` est le seul levier officiel.

## [0.4.7] — 2026-05-02

### Ajouté

- **Icônes MDI** par entité via `icons.json` : chaque entité affiche
  désormais une icône distinctive dans le tableau de bord et les listes
  d'entités HA.
  - Switch simulation active → `mdi:calendar-clock`
  - Switch protection solaire → `mdi:weather-sunny`
  - Binary sensor protection solaire active → `mdi:sun-angle`
  - Sensor prochaine ouverture → `mdi:blinds-open`
  - Sensor prochaine fermeture → `mdi:blinds`
  - Bouton tester ouverture → `mdi:arrow-up-circle-outline`
  - Bouton tester fermeture → `mdi:arrow-down-circle-outline`
- `translation_key` sur chaque `DeviceInfo` (`"instance"` /
  `"sun_protection"`) pour préparer les noms de devices traduits dans
  les futures versions de HA.

> **Note** : les sections `device` et `services` d'`icons.json` ne sont
> pas acceptées par hassfest dans la version HA actuelle — seule la
> section `entity` est prise en charge. Les icônes des device cards de la
> vue intégration restent donc génériques.

## [0.4.6] — 2026-05-02

### Ajouté

- **Protection solaire par orientation** — nouveau type de sous-entrée
  `sun_protection` à créer depuis le hub :
  - Orientation (8 cardinaux N/NE/E/SE/S/SO/O/NO), arc d'exposition
    (±°), élévation solaire minimale, indice UV minimum, position cible.
  - Abaisse les volets exposés automatiquement quand le soleil fait face à
    l'orientation configurée.
  - Restauration automatique de la position d'origine à la sortie du mode
    soleil (sauf mouvement manuel détecté).
  - Le scheduler de présence **gagne toujours** en cas de conflit.
  - S'applique en permanence (indépendant de la détection de présence).
- **Capteur UV optionnel** au niveau du hub (`uv_entity`) : si renseigné,
  l'activation du groupe n'a lieu qu'au-dessus du seuil UV configuré.
- Deux nouvelles entités par groupe de protection solaire :
  - `switch.<groupe>` — activer/désactiver le groupe
  - `binary_sensor.<groupe>_active` — vrai quand les volets sont en mode
    soleil (attributs : élévation, azimut, UV, statut)
- Plateforme `binary_sensor` ajoutée à l'intégration.

### Correctifs

- Clés du sélecteur d'orientation en minuscules (`n/ne/e/…`) pour
  satisfaire la règle hassfest `[a-z0-9-_]+`.
- `entity_id` dérivé de la `translation_key` anglaise (stable quel que
  soit la locale active à l'installation).
- Snapshots protégés contre les positions intermédiaires émises par HA
  pendant le mouvement d'un volet vers la position commandée.

### Tests

- Nouvelle suite `tests/test_sun_protection.py` (10 tests).
- Couverture du config flow étendue aux groupes `sun_protection`
  (création, erreurs de validation, reconfiguration, persistance de
  `uv_entity`).

## [0.4.5] — 2026-05-01

### Modifié

- **Sélecteur radio « Quand envoyer »** (3 boutons) à la place des
  cases à cocher `notify_when_away_only` / `tts_when_away_only` :
  chaque section de canal expose désormais un seul sélecteur avec les
  options **Sans / Toujours / Absence uniquement**, traduit en FR et EN.
  - **Sans** : canal désactivé (même si des services/enceintes sont
    renseignés).
  - **Toujours** : envoi après chaque action d'ouverture ou fermeture.
  - **Absence uniquement** : envoi seulement quand la présence est
    détectée absente.
- **Panneau hub en 2 sections autonomes** (suppression de la section
  intermédiaire « Notifier uniquement en mode absence »). Chaque
  canal est désormais auto-suffisant :
  - **Notifications push** : `notify_services` + sélecteur de mode.
  - **Annonce vocale** : `tts_engine`, `tts_targets` + sélecteur de
    mode.
- **Libellés raccourcis** et options flow renommé en
  « Paramètres du hub ».

### Schéma — migration v3 → v4

- Les booléens `notify_when_away_only` et `tts_when_away_only` sont
  remplacés par `notify_mode` et `tts_mode` (valeurs : `disabled` /
  `always` / `away_only`).
- `async_migrate_entry` fait la conversion automatiquement au
  premier démarrage après la mise à jour : si les services push
  étaient vides → `disabled` ; si `notify_when_away_only=True` →
  `away_only` ; sinon → `always`.  Identique côté TTS.
- `config_flow.py` passe à `VERSION = 4`.

### Tests

- Réécriture des helpers `_setup_hub` / `_setup_tts_hub` avec les
  nouveaux paramètres `notify_mode` / `tts_mode`.
- Nouveau test `test_no_notification_when_mode_disabled` et
  `test_no_tts_when_mode_disabled`.
- `test_migration_v3_to_v4_converts_boolean_flags` remplace le
  précédent test « noop » de la v3.
- Suite complète : **90 tests verts**.

## [0.4.4] — 2026-05-01

### Modifié

- **Réorganisation du panneau hub** en 3 sections HA repliables, dans
  l'ordre demandé par les utilisateurs :
  1. **Notifier uniquement en mode absence** : les deux toggles
     existants (`notify_when_away_only` et `tts_when_away_only`)
     groupés visuellement, libellés cette fois comme « Appliquer aux
     services de notification » et « Appliquer aux annonces vocales ».
  2. **Services de notification** : champ `notify_services`.
  3. **Annonce vocale** : champs `tts_engine` et `tts_targets`.
- Le toggle `sequential_covers` reste au top-level (au-dessus des
  sections), car il configure le scheduler et non le canal de notif.
- L'options flow du hub présente la même structure pour rester
  cohérent.
- **Données stockées inchangées** : `_normalize_hub` aplatit les
  sections après soumission, `entry.data` garde sa structure plate
  v0.4.3 (clés `notify_services`, `notify_when_away_only`, etc.). Les
  installs existantes continuent donc de marcher tel quel — pas de
  migration de schéma.

### Ajouté

- **Traduction de `reconfigure_successful`** : après l'édition d'une
  instance via le bouton « Modifier », HA affiche désormais
  « Configuration mise à jour. » (FR) ou « Configuration updated. »
  (EN) au lieu de la clé technique brute. Couvert par
  `config_subentries.instance.abort.reconfigure_successful` dans
  `strings.json` + `translations/{en,fr}.json`.

### Tests

- Adaptation des deux tests `test_hub_user_flow_creates_singleton` et
  `test_hub_options_flow_updates_notification_settings` pour soumettre
  un `user_input` imbriqué par section (le flatten fait par
  `_normalize_hub` est testé indirectement via les assertions sur
  `entry.data`, qui reste plate).
- Suite complète : **88 tests verts**.

## [0.4.3] — 2026-05-01

### Ajouté

- **Annonces vocales sur enceintes connectées** (Google Home, Nest,
  Sonos, …) en complément des notifications push. Trois nouveaux
  champs au niveau du hub :
  - **« Moteur d'annonce vocale (TTS) »** : sélection d'une entité
    `tts.*` (le provider TTS, ex. `tts.cloud`, `tts.google_translate_en_com`).
  - **« Enceintes connectées pour les annonces »** : multi-select
    d'entités `media_player.*`.
  - **« Annoncer uniquement en absence »** : toggle dédié, **indépendant**
    du toggle équivalent côté push notifications.
- Quand le moteur TTS et au moins une enceinte sont configurés, chaque
  action open/close déclenche en plus un appel `tts.speak` qui fait
  parler les enceintes en parallèle. Le message est compact, dédié à
  l'oral :
  - FR : `« Volets ouverts : Salon, Cuisine, Chambre. »`
  - EN : `« Shutters opened: Living Room, Kitchen, Bedroom. »`
- Push et TTS sont **strictement indépendants** : un échec d'un canal
  (provider TTS injoignable, enceinte éteinte, notifier cassé)
  n'empêche jamais l'autre canal de partir, ni l'action sur les volets.
- Les deux toggles « away-only » étant séparés, on peut router
  finement — par exemple, push toujours, mais TTS uniquement en
  absence.

### Modifié

- Bump `manifest.json` : `0.4.2` → `0.4.3`.
- `_async_send_notifications` est découpée en deux helpers internes
  (`_async_send_push_notifications` et `_async_send_tts_announcements`)
  pour rendre l'isolation des canaux explicite et évoluable.

### Tests

- Nouveau `tests/test_tts_announcements.py` (11 cas) :
  pas d'appel sans engine, pas d'appel sans targets, message en FR,
  message en EN, action open / close, format compact à virgules
  (jamais de `\n`), toggle away-only TTS qui skip à la maison et
  qui parle en absence, indépendance des deux toggles away-only,
  TTS cassé qui ne bloque pas le cover, scheduler unloaded qui
  silence aussi le TTS.
- Suite complète : **88 tests verts** (77 + 11).

### Pourquoi ce canal séparé

Une notification push est silencieuse et nominative ; une annonce
vocale est ambiante et **immédiate** — on entend depuis n'importe
quelle pièce que les volets bougent. Les deux sont
complémentaires plutôt qu'alternatifs, d'où le découplage complet
(toggles d'absence indépendants, robustesse cross-canal).

## [0.4.2] — 2026-05-01

### Modifié

- **Format des notifications** : le corps du message liste désormais
  **chaque volet sur sa propre ligne**, dans **l'ordre où le scheduler
  les a réellement actionnés** (= ordre du `random.shuffle` en mode
  séquentiel, ordre de la configuration en mode parallèle). Le
  comptage `(N)` est remplacé par cette énumération nominative.
  - Avant (v0.4.1) : `Volets ouverts (3)`
  - Après (v0.4.2) :
    ```
    Volets ouverts :
    Bureau gauche
    Bureau droit
    Bureau fond
    ```
- Chaque volet est rendu via son `friendly_name` (celui que l'on voit
  dans Lovelace), avec fallback sur l'`entity_id` si le state n'est
  pas disponible ou n'expose pas de `friendly_name`. Localisation
  FR/EN inchangée.
- Bump `manifest.json` : `0.4.1` → `0.4.2`.

### Tests

- `tests/test_notifications.py` enrichi : assertion ligne par ligne
  sur le nouveau format, nouveau test
  `test_notification_lists_covers_in_processing_order` qui verrouille
  l'ordre du shuffle dans le body, nouveau test
  `test_notification_falls_back_to_entity_id_without_friendly_name`
  pour le fallback.
- Suite complète : **76 tests verts** (74 + 2).

### Pourquoi ce changement

Une notification « Volets ouverts (3) » indique qu'il s'est passé
quelque chose mais ne dit pas **lesquels** ; sur une instance qui
contrôle 5–6 volets, l'utilisateur préfère savoir que c'est bien
« Salon + Cuisine + Chambre 1 » plutôt qu'un compteur opaque.
L'ordre traité est aussi exposé pour permettre de déboguer un
réseau radio capricieux : si le 3ᵉ volet a un comportement bizarre,
on voit dans la notif qu'il est bien passé en 3ᵉ position.

## [0.4.1] — 2026-05-01

### Ajouté

- **Mode séquentiel + aléatoire** pour l'actionnement des volets, opt-in
  via une nouvelle option **« Actionner les volets l'un après l'autre,
  dans un ordre aléatoire »** dans la configuration du hub
  (« Configurer » sur la device card du hub).
- Quand l'option est activée, à chaque déclenchement (planning,
  `run_now`, boutons « Tester ») la liste des volets est mélangée puis
  parcourue **un par un** : chaque appel `cover.open_cover` /
  `cover.close_cover` est lancé en `blocking=True` puis le scheduler
  attend que le state du volet passe à sa cible (`open` / `closed`)
  avant de passer au suivant.
- **Garde-fou de 90 s** par volet (`COVER_ACTION_TIMEOUT_SECONDS`) :
  un volet qui n'updaterait jamais son state (driver minimaliste,
  panne moteur) ne bloque pas la queue ; un warning est loggé et la
  séquence continue avec le volet suivant.
- Si le scheduler est déchargé en plein milieu d'une séquence
  (suppression de la subentry, redémarrage HA), la queue s'interrompt
  proprement.

### Modifié

- Le mode par défaut **reste l'appel groupé** (1 seul `cover.<service>`
  sur la liste complète, comportement v0.4.0). Aucun comportement
  visible ne change si vous ne touchez pas à la nouvelle option.
- Notifications inchangées : un seul message envoyé à la fin de la
  séquence, jamais un par volet.
- Bump `manifest.json` : `0.4.0` → `0.4.1`.

### Tests

- Nouveau `tests/test_sequential_covers.py` (6 cas) :
  rétrocompatibilité du mode batché, mode séquentiel exécute N appels,
  ordre aléatoire wired up via `random.shuffle`, attente effective du
  state cible, sortie propre sur timeout, target `closed` pour close.
- Suite complète : **74 tests verts**.

### Pourquoi cette option

Le burst parallèle d'origine envoie en quelques millisecondes N
commandes au cluster radio (Z-Wave, Zigbee, RF433). Sur les réseaux
chargés, certaines commandes peuvent se perdre ou être dépriorisées,
laissant un volet en travers. Le mode séquentiel + aléatoire :

1. **Évite la collision réseau** en sérialisant les commandes.
2. **Renforce la simulation de présence** : un humain n'ouvre pas
   tous ses volets simultanément ; l'ordre aléatoire brouille
   davantage les routines détectables depuis l'extérieur.

## [0.4.0] — 2026-05-01

### Refactor majeur — passage au modèle hub + subentries

- **Nouvelle architecture** : l'intégration n'expose plus une `ConfigEntry`
  par planning de volets, mais **une seule entry « hub » singleton** qui
  porte la configuration partagée (services de notification) et regroupe
  chaque planning sous forme de **`ConfigSubentry`** de type `instance`.
- Pattern `ConfigSubentryFlow` (HA ≥ 2025.3, stable depuis 2026.x) — voir
  l'exemple `homeassistant/components/energyid/` qui sert de modèle.
- `manifest.json` : `version` `0.3.5` → `0.4.0`, `integration_type`
  `service` → `hub`.

### Ajouté — notifications partagées

- **Section « Notifications »** dans le config flow et l'options flow du
  hub : multi-select des services `notify.*` à appeler après chaque
  action open/close (suggestions auto-complétées via
  `hass.services.async_services()`, saisie libre acceptée pour les
  notifiers nommés dynamiquement).
- Toggle **« seulement en absence »** (`notify_when_away_only`) : limite
  l'envoi aux situations où la motivation initiale s'applique
  (« quelqu'un — l'intégration — vient d'agir sur la maison »).
- Messages **localisés FR/EN** (`Volets ouverts (N)` / `Shutters closed
  (N)`), titre = nom de la subentry.
- Une notification cassée (notifier mal configuré, intégration tierce
  indisponible) **ne bloque jamais** l'action sur les volets : appel
  cover effectué d'abord, notify avec `blocking=False` ensuite.

### Migration v2 → v3 — automatique et conservatrice

- Au boot (`async_setup`), toutes les entries v0.3.x sont **promues en
  subentries d'un hub auto-créé** :
  1. La 1ʳᵉ entry v2 rencontrée est convertie **en place** en hub
     (`unique_id="_global"`, `data[CONF_TYPE]="hub"`, `version=3`) ;
     ses paramètres d'instance sont déplacés dans une subentry homonyme.
  2. Les entries v2 suivantes sont absorbées comme subentries du hub puis
     supprimées de l'index `core.config_entries`.
- **`unique_id` préservé sur chaque subentry** → les `entity_id`
  (`sensor.bureau_next_open`, `button.rdc_test_close`, etc.) restent
  identiques. Aucune automation utilisateur n'est cassée.

### Modifié

- `ShuttersScheduler.__init__(hass, hub_entry, subentry)` au lieu de
  `(hass, entry)`. Les paramètres d'instance se lisent depuis
  `subentry.data` ; les paramètres de notification depuis
  `hub_entry.data` (relus à chaque appel pour suivre les changements de
  l'options flow sans reload).
- Les entities (`sensor`, `switch`, `button`) sont rattachées à la
  bonne subentry via `async_add_entities(..., config_subentry_id=…)` —
  l'UI HA affiche désormais 1 device par instance, sous le device hub.
- `signal_state_update` est scopé par `subentry_id` (et plus par
  `entry_id`) — les sensors/switches d'une instance ne réagissent qu'à
  leurs propres events.
- Services `run_now`, `pause`, `resume` : itèrent désormais
  `hass.data[DOMAIN]` qui est indexé par `subentry_id`. Comportement
  visible inchangé (broadcast à toutes les instances).

### Tests

- Refactor complet de la suite : nouvelle fixture commune
  `setup_integration` qui produit un hub v3 avec une subentry « Bureau »,
  helpers `get_only_subentry_id()` et `build_hub_with_instance()` dans
  `conftest.py`.
- `tests/test_config_flow.py` réécrit : couvre le flow hub (création +
  abort singleton + options) et le flow subentry (création + erreurs +
  duplicate + reconfigure).
- **Nouveau** `tests/test_migration.py` (4 cas) : promotion d'une entry
  isolée, fold de 2 entries en 1 hub, no-op sur hub natif, préservation
  du `unique_id` pour la stabilité des entity_id.
- **Nouveau** `tests/test_notifications.py` (10 cas) : liste vide,
  open/close, multi-services, toggle away-only, localisation FR/EN,
  robustesse face à un notifier cassé, cibles malformées.
- Suite complète : **66 tests verts**.

### Note de migration utilisateur

- **Aucune action requise**. Au premier démarrage en v0.4.0, vos entries
  v0.3.x sont converties automatiquement en subentries d'un hub
  « Shutters Management » singleton. Les `entity_id`, les noms de
  devices, les automations, les cards Lovelace continuent de
  fonctionner sans modification.
- Pour configurer les notifications, ouvrez **Paramètres → Appareils
  et services → Shutters Management → Configurer** : multi-select des
  services `notify.*` + toggle d'absence.
- Pour ajouter un nouveau planning, allez sur la device card du hub
  et cliquez sur **« + »** (« Add a shutter schedule » / « Ajouter un
  planning de volets »).

## [0.3.5] — 2026-04-30

### Corrigé

- Bump de la version de l'intégration `0.3.4` → `0.3.5` dans `manifest.json`.
- **Vraie correction du bug d'`entity_id` traduit** introduit par HA quand `_attr_has_entity_name = True` + `_attr_translation_key` + `_attr_device_info[name]` sont combinés.
- La v0.3.4 utilisait `_attr_suggested_object_id`, **propriété fantôme** : Home Assistant ne lit jamais cet attribut comme source d'`entity_id`. Dans `homeassistant/helpers/entity.py`, seule la *property* `Entity.suggested_object_id` est consultée — et elle retourne le nom traduit. La valeur passée via `_attr_suggested_object_id` finissait dans `object_id_base` (priorité plus basse que le nom traduit), donc le bug subsistait pour 4 entités sur 5 (`next_open`, `next_close`, `test_open`, `test_close`).
- v0.3.5 utilise le **pattern documenté** par `entity_platform.py:823-845` : assignation directe de `self.entity_id = "<platform>.<prefix>_<translation_key>"` dans `__init__`. HA capte alors la valeur dans `internal_integration_suggested_object_id` (priorité maximale), bypassant entièrement la lookup de traduction.
- La helper `_build_suggested_object_id(entry, translation_key)` est remplacée par `_build_entity_id(platform, entry, translation_key)` dans `custom_components/shutters_management/entities.py` :
  - `f"{platform}.{entry.unique_id}_{translation_key}"` quand `unique_id` est défini ;
  - `f"{platform}.{slugify(entry.title)}_{translation_key}"` en fallback.
- Chaque classe d'entité (`ShuttersNextTriggerSensor`, `ShuttersSimulationSwitch`, `ShuttersRunNowButton`) pose désormais `self.entity_id = suggested` dans son `__init__` lorsque la helper renvoie une valeur non `None`.
- Vérifié empiriquement : les `entity_id` sont maintenant `sensor.<slug>_next_open`, `sensor.<slug>_next_close`, `button.<slug>_test_open`, `button.<slug>_test_close`, `switch.<slug>_simulation_active` quelle que soit la langue HA active. Les libellés affichés dans les cartes du dashboard restent localisés (ils dépendent du `translation_key`, pas de l'`entity_id`).

### Note de migration

- **Identique à v0.3.4** : les entités créées avant ce correctif conservent leur `entity_id` historique, le registry HA stocke l'`entity_id` à la création initiale et ne le recalcule pas. Pour basculer sur les nouveaux IDs anglais, deux options :
  1. Renommer manuellement chaque entité depuis **Paramètres → Appareils et services → Shutters Management → cliquer sur l'entité → modifier l'`entity_id`**.
  2. Supprimer puis recréer l'instance après redémarrage HA.
- Aucune migration de schéma. Le `unique_id`, le `translation_key`, le scheduler, les services et le config_flow sont strictement inchangés.

### Tests

- `tests/test_entities.py` : la classe `TestBuildSuggestedObjectId` est renommée `TestBuildEntityId` et chaque cas est mis à jour pour la nouvelle signature `_build_entity_id(platform, entry, translation_key)`. Ajout d'un test `test_platform_prefix_is_respected` qui couvre les 3 plateformes (`sensor`, `button`, `switch`).
- `tests/test_sensor.py` et `tests/test_multi_instance.py` : 3 assertions hardcodées (`next_opening` / `next_closing`) ajustées vers les nouveaux IDs anglais stables (`next_open` / `next_close`).
- Suite complète : **50 tests verts** (49 existants ajustés + 1 nouveau).

## [0.3.4] — 2026-04-30

### Corrigé

- Bump de la version de l'intégration `0.3.3` → `0.3.4` dans `manifest.json`.
- **Correction d'un bug latent côté Home Assistant** : sans `_attr_suggested_object_id`, HA dérive l'`object_id` d'une entité du **nom traduit dans la langue active au moment de la création**. Concrètement, une instance ajoutée alors que l'UI HA est en français produisait des `entity_id` français (par ex. `button.bureau_tester_l_ouverture`, `sensor.bureau_prochaine_fermeture`) plutôt que les identifiants anglais stables attendus (`button.bureau_test_open`, `sensor.bureau_next_close`), et ce **même si le `translation_key` est anglais**.
- 4 entités sur 5 étaient sensibles à la langue de création : `sensor next_open`, `sensor next_close`, `button test_open`, `button test_close`. Le `switch simulation_active` n'était pas impacté car son libellé fr/en est identique.
- Le correctif (transposé du fix `pool_control` v0.0.21) introduit une helper partagée `custom_components/shutters_management/entities.py::_build_suggested_object_id(entry, translation_key)` qui calcule un `object_id` stable :
  - `f"{entry.unique_id}_{translation_key}"` quand `entry.unique_id` est défini ;
  - `f"{slugify(entry.title)}_{translation_key}"` en fallback pour les entries héritées sans `unique_id`.
- Chaque classe d'entité (`ShuttersNextTriggerSensor`, `ShuttersSimulationSwitch`, `ShuttersRunNowButton`) pose `self._attr_suggested_object_id` dans son `__init__` après la fixation du `translation_key`.

### Note de migration

- **Les entités créées avant ce correctif conservent leur `entity_id` historique** tant que leur `unique_id` reste inchangé : HA stocke l'`entity_id` au moment de la création initiale dans le registry et ne le recalcule pas à partir du `suggested_object_id` lors d'un rechargement.
- Pour bénéficier des nouveaux IDs anglais, deux options :
  1. Renommer manuellement chaque entité depuis **Paramètres → Appareils et services → Shutters Management → cliquer sur l'entité → modifier l'`entity_id`**.
  2. Supprimer puis recréer l'instance (les `entity_id` régénérés à la nouvelle création seront stables et anglais quelle que soit la langue HA).
- Aucune migration de schéma n'est nécessaire ; le `unique_id`, le `translation_key` et la logique métier (scheduler, services, config_flow) sont strictement inchangés.

### Tests

- Ajout de `tests/test_entities.py` : 5 cas couvrent la helper (`entry=None`, `unique_id` défini, renommage du titre sans impact, fallback `slugify(entry.title)` quand `unique_id` est `None` ou `""`).
- Suite complète : **49 tests verts** (44 + 5 nouveaux).

## [0.3.3] — 2026-04-28

### Modifié

- Bump de la version de l'intégration `0.3.2` → `0.3.3` dans `manifest.json`.
- **Configuration plus compacte** :
  - Les deux sections « Ouverture » et « Fermeture » sont désormais **repliées par défaut** (`collapsed: True`) au lieu d'être ouvertes. Les défauts (`fixed`, `08:00:00`, `21:00:00`, offset `0`) couvrent ~90 % des usages, donc le formulaire tient sur une fraction de la hauteur précédente. Un clic suffit pour déplier la section et personnaliser un déclencheur.
  - Le sélecteur de **jours actifs** passe de `SelectSelectorMode.LIST` (7 lignes empilées verticalement, ~280 px) à `SelectSelectorMode.DROPDOWN` (un seul champ avec les jours sélectionnés affichés en chips, ~50 px). C'est l'idiome utilisé par les intégrations core HA qui gèrent les jours de la semaine (`trafikverket_train`, `trafikverket_ferry`, `workday`).

### Pas de breaking change

Aucune modification du schéma, du payload, des tests, du scheduler, des entités ou des services. Le format de données pour `days` reste une liste de chaînes (`["mon", "tue", ...]`), seul le rendu UI change. Les 44 tests existants passent sans modification.

### Limite connue

HA ne propose pas (encore) de sélecteur **tableau / grille** pour les jours de la semaine. `SelectSelectorMode` n'expose que `DROPDOWN` et `LIST`, et `SelectSelectorConfig` n'a pas d'option de colonnes. Le dropdown multi-select avec chips reste l'alternative compacte la plus propre disponible.

## [0.3.2] — 2026-04-28

### Modifié

- Bump de la version de l'intégration `0.3.1` → `0.3.2` dans `manifest.json`.
- **Configuration : panneau unique** — l'écran « Ajouter une intégration » et l'options flow regroupent désormais tous les champs sur **un seul écran**, avec deux sections repliables « Ouverture » et « Fermeture », affichées ouvertes par défaut. Plus de wizard en 2 étapes. Les champs `time` et `offset` sont visibles ensemble dans chaque section ; les libellés indiquent lequel est utilisé selon le mode (`heure fixe` vs `lever/coucher du soleil`).
- Implémentation via `homeassistant.data_entry_flow.section`, mécanisme natif HA utilisé par 10+ intégrations core.
- `_normalize` aplatit les sous-dictionnaires de sections avant validation, donc le reste du code (scheduler, entités) lit toujours `entry.data[CONF_OPEN_MODE]` etc. sans changement.

### Pas de breaking change

Aucune migration de schéma. Les entries v0.3.1 existantes continuent de fonctionner telles quelles ; en v0.3.1, le second step n'écrivait que `*_time` *ou* `*_offset` selon le mode, donc une entrée sunrise n'a pas de `*_time` (et inversement). Avec le nouveau panneau unique, les champs éventuellement absents de `data` sont simplement pré-remplis avec les valeurs par défaut (`DEFAULT_OPEN_TIME`, `DEFAULT_CLOSE_OFFSET`, etc.) à l'affichage, et le scheduler ignore au runtime celui qui ne correspond pas au mode actif. Le scheduler, les entités, les services et les `entity_id` sont strictement inchangés.

### Pas de réactivité côté UI

L'idéal aurait été que les champs `time` / `offset` apparaissent et disparaissent en fonction du `mode` choisi dans le même panneau. **Cette réactivité n'est pas disponible** dans Home Assistant aujourd'hui (vérifié dans `data_entry_flow.py` et `selector.py` du venv HA 2026.x : aucun mécanisme `depends_on`/`visibility`/`show_if`). Le frontend ne re-rend pas un schéma sur changement d'un champ peer. La solution avec sections reste la plus propre alternative actuellement.

## [0.3.1] — 2026-04-28

### Ajouté

- **Déclencheurs solaires** : chaque événement (ouverture / fermeture) peut désormais être configuré dans l'un des trois modes :
  - `fixed` (défaut, comportement historique) — déclenchement à une heure fixe.
  - `sunrise` — déclenchement au lever du soleil.
  - `sunset` — déclenchement au coucher du soleil.

  Pour les modes solaires, un **décalage signé en minutes** (-360 à +360) peut être appliqué, par exemple `+30` pour 30 minutes après le lever, ou `-15` pour 15 minutes avant le coucher. Le décalage aléatoire (`randomize` / `random_max_minutes`) reste appliqué **en plus** du décalage solaire.
- Étape conditionnelle `triggers` dans le config flow et l'options flow : après avoir choisi les modes en étape 1, l'utilisateur ne voit en étape 2 que les champs pertinents (heure fixe **ou** offset signé) pour chaque événement.
- 4 tests dans `tests/test_sun_trigger.py` :
  - délégation à `get_astral_event_next` avec offset positif (sunrise),
  - offset négatif (sunset -30 min),
  - filtrage des jours inactifs (boucle jusqu'à un jour actif),
  - chemin sunrise dans le config flow saute le champ `open_time`.

### Modifié

- Bump de la version de l'intégration `0.3.0` → `0.3.1` dans `manifest.json`.
- `_build_schema` remplacé par deux helpers : `_build_step1_schema` (tout sauf time/offset) et `_build_triggers_schema` (time XOR offset selon le mode).
- `_make_handler` accepte désormais un paramètre `now` optionnel : `async_track_time_change` passe `now`, `async_track_sunrise/sunset` rappellent sans argument.
- `next_open()` / `next_close()` passent par un nouveau `_next_for(time_key, mode_key, offset_key, default_mode)` qui dispatche selon le mode. La logique solaire (`_next_sun`) boucle sur jusqu'à 8 jours pour atterrir sur un jour actif.

### Pas de changement breaking

Les entries v0.3.0 existantes n'ont pas `CONF_OPEN_MODE` / `CONF_CLOSE_MODE` dans leur `data` ; le code retombe sur `MODE_FIXED` par défaut, donc le comportement reste strictement identique. Aucune migration de schéma n'est nécessaire.

## [0.3.0] — 2026-04-27

### Ajouté

- **Multi-instance** : on peut désormais créer plusieurs entrées indépendantes de l'intégration sous le même domaine (ex. « Bureau », « RDC », « Étage »), chacune avec ses propres volets, horaires, jours actifs et mode absence. Chaque entrée crée son propre device dans Home Assistant et expose ses 5 entités sous ce device.
- Champ « Nom de l'instance » (`CONF_NAME`) requis dans le config flow et dans l'options flow. Sert de titre de l'entrée, de nom du device, et de préfixe pour les `entity_id` générés (par exemple `sensor.bureau_next_opening`, `sensor.rdc_next_opening`).
- `async_migrate_entry` qui passe les entrées v1 pré-existantes en v2 en injectant `CONF_NAME = entry.title` (transparent pour l'utilisateur, aucune action requise).
- 4 tests dans `tests/test_multi_instance.py` : coexistence de deux entrées, isolation de la pause entre instances, signal scopé par `entry_id`, migration v1→v2.

### Modifié

- `SIGNAL_STATE_UPDATE` (constante globale) remplacée par une fabrique `signal_state_update(entry_id)` qui retourne un nom de signal par entry. Les entités d'une instance ne reçoivent plus les notifications de l'autre.
- `DeviceInfo.name` des entités sensor/switch/button est désormais dérivé de `entry.title` au lieu d'être figé sur `"Shutters Management"`.
- `_attr_suggested_object_id` retiré ; avec `_attr_has_entity_name = True` Home Assistant génère lui-même un `entity_id` propre `<platform>.<device_slug>_<entity_slug>`.
- Renommer une instance via l'options flow synchronise désormais le titre de l'entry **et** le nom du device dans le device registry.
- `ConfigFlow.VERSION` passe de `1` à `2`.

### Note importante

> **Les entity_ids des installations existantes restent intacts.** Le `unique_id` (préfixé par `entry.entry_id` depuis v0.2.1) et l'`entity_id` stocké dans le registry sont préservés. Seuls les `entity_id` générés pour les **nouvelles** entrées créées en v0.3.0 utilisent le slug du nom (ex. `bureau`, `rdc`).

> **Services broadcast inchangés** : les services `shutters_management.run_now` / `pause` / `resume` agissent toujours sur **toutes** les instances. Le ciblage par instance via `target` est reporté à v0.3.1.

## [0.2.5] — 2026-04-27

### Ajouté

- Assets de marque embarqués dans `custom_components/shutters_management/brand/` :
  - `icon.png` (256×256) — icône carrée standard.
  - `icon@2x.png` (512×512) — icône haute résolution.
  - `logo.png` (768×256) — logo horizontal « Shutters Management » avec l'icône et le wordmark.
  - `logo@2x.png` (1536×512) — logo haute résolution.

  Depuis Home Assistant 2026.3, le frontend charge directement ces fichiers locaux pour afficher l'icône et le logo de l'intégration sur la page « Ajouter une intégration » et dans « Appareils et services ». Le check `brands` de la validation HACS passe désormais sans nécessiter de PR sur le repo `home-assistant/brands`.

### Modifié

- Bump de la version de l'intégration `0.2.3` → `0.2.5` dans `manifest.json`. La version intermédiaire 0.2.4 a été retirée des releases parce que son tag Git avait été placé sur le mauvais commit, ce qui rendait l'archive `v0.2.4.zip` incohérente ; ses fonctionnalités sont incluses ici.
- **Version minimale de Home Assistant relevée à 2026.3.0** dans `hacs.json` — c'est la première version qui charge les assets de marque embarqués. (Le schéma `manifest.json` des intégrations custom n'accepte pas de champ `homeassistant` ; HACS bloque l'installation sur les versions antérieures avant que le code n'arrive sur disque.)
- Section « Prérequis » du README mise à jour.
- **Options flow simplifié** : l'écran « Configurer » s'ouvre désormais directement sur le formulaire d'édition, sans menu intermédiaire. Les anciennes entrées « Tester : ouvrir maintenant », « Tester : fermer maintenant » et « Mettre la simulation en pause / Reprendre la simulation » sont retirées de l'options flow.

### Supprimé

- `async_step_run_open`, `async_step_run_close`, `async_step_pause_simulation`, `async_step_resume_simulation` dans `config_flow.py` (les actions correspondantes restent disponibles via les boutons `button.shutters_management_test_open` / `test_close` et le switch `switch.shutters_management_simulation_active` exposés depuis la v0.2.1, ainsi que via les services `shutters_management.run_now` / `pause` / `resume`).
- Étape intermédiaire `configure` de l'options flow (fusionnée dans `init`).
- Clés de traduction `options.step.init.menu_options`, `options.step.configure`, `options.abort.action_run`, `options.abort.simulation_paused`, `options.abort.simulation_resumed`.

> **Note de migration HA** : si vous tournez sur une version de Home Assistant antérieure à 2026.3, restez sur la v0.2.3 jusqu'à votre prochaine mise à jour HA. La v0.2.5 ne se chargera pas sur HA &lt; 2026.3.

> **Note** : aucune fonctionnalité n'est perdue par la simplification de l'options flow. Les actions sont toujours déclenchables depuis le dashboard (boutons + switch) et depuis les services Home Assistant.

## [0.2.3] — 2026-04-27

Release essentiellement de documentation et de maintenance autour de la v0.2.2 (qui contient les véritables nouveautés fonctionnelles : tests, CI, `entity_id` stables).

### Ajouté

- `CHANGELOG.md` au format [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) couvrant l'historique de v0.1.0 à v0.2.3.
- Section « Notes de migration » dans le README, regroupant la note v0.2.1 (`binary_sensor` → `switch`) et la note v0.2.2 sur les `entity_id` traduits des installations FR existantes.

### Modifié

- Bump de la version de l'intégration `0.2.2` → `0.2.3` dans `manifest.json`.
- `ROADMAP.md` recentré sur les évolutions à venir : les sections « Livré » des versions passées sont retirées et l'historique détaillé est délégué au `CHANGELOG.md`. Restyle ensuite selon la présentation Motivation / Piste technique inspirée de [voltapeak_loops/ROADMAP](https://github.com/scadinot/voltapeak_loops/blob/main/ROADMAP.md).
- Synchronisation du README : structure du dépôt mise à jour, références `tests.yml` corrigées en `tests.yaml`, mention des workflows additionnels.

### Pas de changement fonctionnel

Aucun changement de code dans l'intégration. Seules les méta-données (`manifest.json`) et la documentation (`README.md`, `ROADMAP.md`, `CHANGELOG.md`) évoluent. Compatibilité strictement identique à v0.2.2.

## [0.2.2] — 2026-04-27

### Ajouté

#### Tests et CI

- Suite de tests unitaires (`tests/`) couvrant le config flow, l'options flow, l'init/unload, la logique du scheduler (next_open/next_close, pause, présence, run_now), les sensors, le switch et les boutons. **36 tests, couverture 84 %**.
- Workflow GitHub Actions `.github/workflows/tests.yaml` exécutant `pytest` avec couverture sur Python 3.12 et 3.13 à chaque push `main` et chaque pull request.
- Workflow GitHub Actions `.github/workflows/Validate Hassfest.yaml` (push, pull request, cron quotidien).
- Workflow GitHub Actions `.github/workflows/Validate HACS.yaml` (push, pull request, cron quotidien).
- Badges CI dans le README : `Tests`, `Hassfest`, `HACS`.

#### `entity_id` stables

- Identifiants techniques EN figés pour les nouvelles installations : `sensor.shutters_management_next_opening`, `sensor.shutters_management_next_closing`, `switch.shutters_management_simulation_active`, `button.shutters_management_test_open`, `button.shutters_management_test_close`. Le nom d'affichage reste traduit. Mise en œuvre via `_attr_suggested_object_id` (pattern canonique HA) — les renommages utilisateur via l'UI sont préservés.
- Trois tests `test_*_entity_id*_is_stable_english` qui vérifient via le registry que les `entity_id` finaux correspondent au slug EN attendu.

### Modifié

- Manifest `manifest.json` réordonné selon les règles hassfest (`domain`, `name`, puis ordre alphabétique).

### Corrigé

- Hassfest : ajout d'un `CONFIG_SCHEMA = cv.config_entry_only_config_schema(DOMAIN)` qui signale explicitement que l'intégration n'accepte pas de configuration YAML.

> **Note de migration** : les installations existantes en français (ou autre langue non-EN) conservent leurs `entity_id` traduits stockés dans le registry — c'est volontaire pour ne pas casser les automations existantes. Pour aligner sur les exemples du README, renommez manuellement chaque entité depuis **Paramètres → Appareils et services → Shutters Management** puis clic sur l'entité → modifier l'`entity_id`.

## [0.2.1] — 2026-04-27

### Ajouté

- `switch.shutters_management_simulation_active` : basculable, expose et contrôle l'état actif/pause de la simulation depuis le dashboard.
- `button.shutters_management_test_open` : déclenche immédiatement une ouverture des volets configurés.
- `button.shutters_management_test_close` : déclenche immédiatement une fermeture.

### Supprimé

- `binary_sensor.shutters_management_simulation_active` (remplacé par le switch).

### Breaking change

- Le `binary_sensor.shutters_management_simulation_active` introduit en v0.2.0 a été remplacé par le `switch.shutters_management_simulation_active`. Les automations existantes doivent être mises à jour pour pointer vers le switch (les états restent `on` / `off`). Selon votre registre des entités, l'ancien `binary_sensor` peut rester présent comme entité obsolète ou indisponible après la mise à jour ; vous pouvez le supprimer manuellement du registre.

## [0.2.0] — 2026-04-26

### Ajouté

- Service `shutters_management.run_now` (champ obligatoire `action` : `open` ou `close`) pour forcer un déclenchement immédiat.
- Services `shutters_management.pause` et `shutters_management.resume` pour suspendre temporairement la simulation.
- `sensor.shutters_management_next_opening` : horodatage du prochain déclenchement d'ouverture.
- `sensor.shutters_management_next_closing` : horodatage du prochain déclenchement de fermeture.
- `binary_sensor.shutters_management_simulation_active` : état actif / en pause de la simulation.
- Menu d'options avec entrées « Tester ouverture / fermeture » et « Mettre en pause / Reprendre ».
- Étape de confirmation dans le config_flow si `only_when_away` est coché alors qu'aucune `person.*` ni `presence_entity` n'est disponible.

## [0.1.1] — 2026-04-26

### Corrigé

- Erreur 500 lors de la réouverture de l'options flow.

## [0.1.0] — 2026-04-25

### Ajouté

- Configuration entièrement par interface graphique (`config_flow` + `OptionsFlow`).
- Sélection multiple d'entités `cover.*` pilotées simultanément.
- Heures d'ouverture et de fermeture indépendantes, en heure locale.
- Choix des jours actifs (lundi – dimanche).
- Décalage aléatoire optionnel, plafonné automatiquement avant minuit pour ne pas déborder sur le jour suivant.
- Mode « uniquement en absence » avec entité de présence explicite ou repli automatique sur l'ensemble des `person.*` du système.
- Ré-évaluation des conditions au moment exact de l'exécution différée.
- Annulation propre des déclencheurs et des callbacks différés au déchargement / rechargement.
- Traductions français et anglais.

[Non publié]: https://github.com/scadinot/shutters_management/compare/0.9.30...HEAD
[0.9.30]: https://github.com/scadinot/shutters_management/compare/0.9.29...0.9.30
[0.9.29]: https://github.com/scadinot/shutters_management/compare/0.9.28...0.9.29
[0.9.28]: https://github.com/scadinot/shutters_management/compare/0.9.27...0.9.28
[0.9.27]: https://github.com/scadinot/shutters_management/compare/0.9.26...0.9.27
[0.9.26]: https://github.com/scadinot/shutters_management/compare/0.9.25...0.9.26
[0.9.25]: https://github.com/scadinot/shutters_management/compare/0.9.24...0.9.25
[0.9.24]: https://github.com/scadinot/shutters_management/compare/0.9.23...0.9.24
[0.9.23]: https://github.com/scadinot/shutters_management/compare/0.9.22...0.9.23
[0.9.22]: https://github.com/scadinot/shutters_management/compare/0.9.21...0.9.22
[0.9.21]: https://github.com/scadinot/shutters_management/compare/0.9.20...0.9.21
[0.9.20]: https://github.com/scadinot/shutters_management/compare/0.9.19...0.9.20
[0.9.19]: https://github.com/scadinot/shutters_management/compare/0.9.18...0.9.19
[0.9.18]: https://github.com/scadinot/shutters_management/compare/0.9.17...0.9.18
[0.9.17]: https://github.com/scadinot/shutters_management/compare/0.9.16...0.9.17
[0.9.16]: https://github.com/scadinot/shutters_management/compare/0.9.15...0.9.16
[0.9.15]: https://github.com/scadinot/shutters_management/compare/0.9.14...0.9.15
[0.9.14]: https://github.com/scadinot/shutters_management/compare/0.9.13...0.9.14
[0.9.13]: https://github.com/scadinot/shutters_management/compare/0.9.12...0.9.13
[0.9.12]: https://github.com/scadinot/shutters_management/compare/0.9.10...0.9.12
[0.9.11]: https://github.com/scadinot/shutters_management/compare/0.9.10...0.9.11
[0.9.10]: https://github.com/scadinot/shutters_management/compare/0.9.9...0.9.10
[0.9.9]: https://github.com/scadinot/shutters_management/compare/0.9.8...0.9.9
[0.9.8]: https://github.com/scadinot/shutters_management/compare/0.9.7...0.9.8
[0.9.7]: https://github.com/scadinot/shutters_management/compare/0.9.6...0.9.7
[0.9.6]: https://github.com/scadinot/shutters_management/compare/0.9.5...0.9.6
[0.9.5]: https://github.com/scadinot/shutters_management/compare/0.9.4...0.9.5
[0.9.4]: https://github.com/scadinot/shutters_management/compare/0.9.3...0.9.4
[0.9.3]: https://github.com/scadinot/shutters_management/compare/0.9.2...0.9.3
[0.9.2]: https://github.com/scadinot/shutters_management/compare/0.9.1...0.9.2
[0.9.1]: https://github.com/scadinot/shutters_management/compare/0.9.0...0.9.1
[0.9.0]: https://github.com/scadinot/shutters_management/compare/0.8.3...0.9.0
[0.8.3]: https://github.com/scadinot/shutters_management/compare/0.8.2...0.8.3
[0.8.2]: https://github.com/scadinot/shutters_management/compare/0.8.1...0.8.2
[0.8.1]: https://github.com/scadinot/shutters_management/compare/0.8.0...0.8.1
[0.8.0]: https://github.com/scadinot/shutters_management/compare/0.7.1...0.8.0
[0.7.1]: https://github.com/scadinot/shutters_management/compare/0.7.0...0.7.1
[0.7.0]: https://github.com/scadinot/shutters_management/compare/0.6.3...0.7.0
[0.6.3]: https://github.com/scadinot/shutters_management/compare/0.6.2...0.6.3
[0.6.2]: https://github.com/scadinot/shutters_management/compare/0.6.1...0.6.2
[0.6.1]: https://github.com/scadinot/shutters_management/compare/0.6.0...0.6.1
[0.6.0]: https://github.com/scadinot/shutters_management/compare/0.5.8...0.6.0
[0.5.8]: https://github.com/scadinot/shutters_management/compare/0.5.7...0.5.8
[0.5.7]: https://github.com/scadinot/shutters_management/compare/0.5.6...0.5.7
[0.5.6]: https://github.com/scadinot/shutters_management/compare/0.5.5...0.5.6
[0.5.5]: https://github.com/scadinot/shutters_management/compare/0.5.4...0.5.5
[0.5.4]: https://github.com/scadinot/shutters_management/compare/0.5.3...0.5.4
[0.5.3]: https://github.com/scadinot/shutters_management/compare/0.5.2...0.5.3
[0.5.2]: https://github.com/scadinot/shutters_management/compare/0.5.1...0.5.2
[0.5.1]: https://github.com/scadinot/shutters_management/compare/0.5.0...0.5.1
[0.5.0]: https://github.com/scadinot/shutters_management/compare/0.4.11...0.5.0
[0.4.11]: https://github.com/scadinot/shutters_management/compare/0.4.10...0.4.11
[0.4.10]: https://github.com/scadinot/shutters_management/compare/0.4.9...0.4.10
[0.4.9]: https://github.com/scadinot/shutters_management/compare/0.4.8...0.4.9
[0.4.8]: https://github.com/scadinot/shutters_management/compare/0.4.7...0.4.8
[0.4.7]: https://github.com/scadinot/shutters_management/compare/0.4.6...0.4.7
[0.4.6]: https://github.com/scadinot/shutters_management/compare/0.4.5...0.4.6
[0.4.5]: https://github.com/scadinot/shutters_management/compare/0.4.4...0.4.5
[0.4.4]: https://github.com/scadinot/shutters_management/compare/0.4.3...0.4.4
[0.4.3]: https://github.com/scadinot/shutters_management/compare/0.4.2...0.4.3
[0.4.2]: https://github.com/scadinot/shutters_management/compare/0.4.1...0.4.2
[0.4.1]: https://github.com/scadinot/shutters_management/compare/0.4.0...0.4.1
[0.4.0]: https://github.com/scadinot/shutters_management/compare/0.3.5...0.4.0
[0.3.5]: https://github.com/scadinot/shutters_management/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/scadinot/shutters_management/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/scadinot/shutters_management/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/scadinot/shutters_management/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/scadinot/shutters_management/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/scadinot/shutters_management/compare/v0.2.5...v0.3.0
[0.2.5]: https://github.com/scadinot/shutters_management/compare/v0.2.3...v0.2.5
[0.2.3]: https://github.com/scadinot/shutters_management/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/scadinot/shutters_management/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/scadinot/shutters_management/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/scadinot/shutters_management/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/scadinot/shutters_management/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/scadinot/shutters_management/releases/tag/v0.1.0
