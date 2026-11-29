# L'histoire à écouter — deux histoires avec Lumina

Livre audio interactif pour enfants de 3 à 6 ans. Au menu de l'application, on choisit l'histoire :
- **Les trois étoiles de la fée Lumina** (~12 min) : forêt, rivière, colline ;
- **Lumina a disparu** (~10 min) : toboggan arc-en-ciel, nuages barbe à papa, château de glace, désert de sable magique.

L'enfant est le héros ou l'héroïne : au son du carillon,
il dit sa réponse à voix haute et le parent touche le bouton correspondant sur le téléphone.
Chaque choix ouvre une vraie scène différente (lapin ou hérisson, lutin musicien, mare aux canards, loutre joueuse, libellule perdue, grotte des lucioles, vieux hibou…) : 84 clips, ~12 min par écoute.

## Écouter
L'application est dans `docs/` : un site statique (HTML/JS, sans serveur) installable sur l'écran d'accueil
du téléphone (PWA) et utilisable hors connexion une fois chargé.

**Commandes du lecteur** : barre de progression avec temps écoulé et temps restant estimé, découpée par chapitre ;
anneau de compte à rebours pendant les choix ; « Répéter la question » ; pause et commandes de l'écran verrouillé ;
reprise automatique après une interruption (« Reprendre l'histoire »).
**Réglages parent** : bouton ⚙ en bas à droite. On y règle les volumes (voix, ambiance,
musique d'attente), on revient au choix précédent, on recommence le passage en cours ou l'histoire entière.

- **GitHub Pages** : Settings → Pages → *Deploy from a branch* → `main` / `/docs`.
  ⚠️ Sur un dépôt **privé**, GitHub Pages demande un compte GitHub Pro (sinon : rendre le dépôt public,
  ou brancher le dépôt sur Netlify / Cloudflare Pages, gratuits même en privé, dossier de publication `docs`).
- **En local** : `cd docs && python3 -m http.server` puis ouvrir http://localhost:8000.

## Organisation
| Chemin | Rôle |
|---|---|
| `docs/index.html` | Le lecteur, avec le menu de choix des histoires |
| `docs/histoires.json` | La liste des histoires proposées (titre, durée, dossier) |
| `source/histoire.txt` | Texte de l'histoire « Les trois étoiles » : clips, bruitages, pauses, ambiances |
| `source/lumina-disparue.txt` | Texte de l'histoire « Lumina a disparu » (même format) |
| `docs/lumina-disparue/` | Scénario, `clips.json` et clips MP3 de « Lumina a disparu » |
| `docs/scenario.json` | L'arbre de l'histoire : choix, tirages au sort, variables (couleur du sac, animal…), étoiles, délai de réponse (`choiceTimeout`, 30 s : ensuite le hasard choisit) |
| `docs/index.html` | Le lecteur (Web Audio : voix + ambiance en boucle + musique d'attente pendant les choix) |
| `docs/audio/clips/` | Les 84 clips MP3 générés (voix + bruitages mixés) |
| `docs/audio/amb/` | Ambiances en boucle (forêt, rivière, soir, nuit, grotte, accueil, féerique, berceuse, attente) |
| `docs/clips.json` | Généré : durée de chaque clip et changements d'ambiance en cours de clip |
| `tools/build_sfx.py` | Prépare les bruitages et les ambiances (télécharge les sons sources, synthétise les sons magiques) |
| `tools/gen_clips.py` | Génère les clips : synthèse vocale + insertion des bruitages + normalisation |

## Modifier l'histoire
1. Corriger le texte dans `source/histoire.txt` (et si besoin les choix dans `docs/scenario.json`).
2. Régénérer : `pip install edge-tts numpy scipy` (+ ffmpeg), puis
   `python3 tools/build_sfx.py` (une fois ; attention, il régénère aussi les ambiances communes) et
   `python3 tools/gen_clips.py --histoire trois-etoiles` ou `--histoire lumina-disparue` (ou `... P01 E1-A` pour quelques clips).
3. Vérifier la prononciation : `pip install faster-whisper` puis `python3 tools/check_fr.py` (Whisper retranscrit chaque passage et signale ceux qui ne correspondent pas au texte : mot lu à l'anglaise, à l'espagnole…).
4. Changer `CACHE` dans `docs/sw.js` (`lumina-v2`…) pour que les téléphones rechargent les nouveaux sons.

Les passages d'une même voix sont synthétisés d'un seul tenant puis découpés aux balises de bruitage (minutage des mots), pour éviter les mots isolés mal prononcés.

Voix : narrateur **Rémy**, Lumina **Éloïse** (voix neuronales Microsoft via `edge-tts`) ; les paroles entre « » des
animaux et du hibou utilisent la voix du narrateur plus aiguë / plus grave (réglages `VOICES` et `QUOTE_STYLE`).

## Crédits sonores
- Bruitages et ambiances naturelles : [BigSoundBank.com](https://bigsoundbank.com) — Joseph Sardin, sons libres de droits.
- Sons magiques (carillon, étoile, fée, scintillements), berceuse, musique d'attente : synthétisés pour ce projet.
- La boîte à musique de l'accueil joue *Le Temps des cerises* (1866, domaine public), enregistrement BigSoundBank.
