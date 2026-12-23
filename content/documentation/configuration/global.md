---
title: Configuration Instance
weight: 2
---

## Configuration de l'instance

Aller sur `https://adresse_du_serveur/admin/`, menu **Configuration**.

### Instance

* **Nom de l'instance** : par exemple « Vigilo Montpellier »
* **URL de base** : adresse de Vigilo sans `https://` (exemple : `vigilo.jesuisundesdeux.org`)
* **Protocole** : `https`
* **Langue** : `fr-FR`
* **Fuseau horaire** : par exemple `Europe/Paris`
* **Jeu de caractères MySQL** : `utf8mb4` (à ne modifier qu'en connaissance de cause)

### Publication

* **Observations non modérées affichées au public** : ce que le public voit d'une observation en attente de
  validation — *Pas d'affichage du tout* (elle n'apparaît qu'une fois validée), *Affichées, photo pixelisée* (la vraie
  photo, pixelisée jusqu'à la validation) ou *Affichées, photo de substitution* (une image générique à la place de la
  photo)
* **Masquer le texte des observations non modérées** : quand les observations non modérées sont affichées, masque leur
  commentaire et leur explication jusqu'à la validation
* **Masquer les observations résolues depuis plus de N jours** : 0 pour ne jamais les masquer

### Bannière

Un message d'annonce affiché dans l'application (par exemple une maintenance programmée ou une nouveauté).

* **Message** : le texte affiché ; laisser vide pour ne pas afficher de bannière. Modifier le message ré-affiche la
  bannière à tout le monde, même à ceux qui l'avaient fermée.
* **Type** : *Information*, *Succès*, *Attention* ou *Alerte* (couleur et icône selon l'importance)
* **Début / Fin** (facultatifs) : la bannière n'apparaît qu'entre ces dates et heures (vide = dès maintenant / sans fin)
* **Affichage** : *Bandeau sous la barre du haut*, *Fenêtre au lancement*, ou *les deux*. Dans tous les cas, une fois
  fermée, la bannière ne se rouvre pas jusqu'au prochain message.

### Photos

* **Serveur de floutage** : si renseigné, chaque photo envoyée est transmise à ce serveur qui masque visages et plaques
  d'immatriculation. Avec Docker, le service fourni s'active avec le profil `blur` (voir
  [l'installation](/fr/documentation/installation/installation_dedie/#options)) ; laisser vide pour utiliser la variable
  `VIGILO_BLUR_URL`, ou pour publier les photos telles qu'envoyées. Si le serveur ne répond pas, la photo est conservée
  telle quelle : la modération reste le garde-fou.
* **Dimensions maximales d'une photo envoyée** (facultatif, backend ≥ 0.0.44) : une photo plus grande, en mégapixels, est
  refusée, ce qui protège la mémoire du serveur. L'application réduit déjà ses photos ; 25 convient aux autres clients
  (0 par défaut = pas de limite)
* **Limiter les tailles d'image servies** (facultatif, backend ≥ 0.0.44) : 150, 400, 800 ou 1 024 pixels de large
  seulement, pour que le cache sur le disque reste petit (désactivé par défaut)

### Anti-spam

* **Observations créées max. par IP et par 10 minutes** : au-delà, les créations depuis la même adresse sont refusées
  temporairement (60 par défaut, 0 = pas de limite)
* **Photos envoyées max. par IP et par 10 minutes** (facultatif, backend ≥ 0.0.44) : de même pour les photos, sauf avec une
  clé modérateur (0 par défaut = pas de limite)

Ces limites comptent par adresse IP : derrière un reverse proxy, déclarez-le (`VIGILO_TRUSTED_PROXIES` avec Docker),
sinon tous les visiteurs semblent avoir la même adresse. L'accueil du panneau affiche « Proxy inverse non déclaré »
quand c'est le cas (backend ≥ 0.0.44)
