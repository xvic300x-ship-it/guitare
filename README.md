# Guitare — Progressions d'accords

Outil web interactif pour composer et improviser à la guitare :

- **Onglets** : « Progressions d'accords » (styles, progressions, fretboards), « Gamme » (explorateur : choisis une gamme + une tonique, le fretboard affiche les notes, la formule en tons et en degrés chiffrés, et les accords de la gamme avec numéros romains) et « Créer une progression »
- **Créateur de progression** : bibliothèque des 216 accords (12 toniques × 18 types, tous jouables) **classée par ambiance** (joyeux et lumineux, mélancolique, flottant et suspendu, groove et blues, tendu et dramatique, brut et rock), **fenêtre accord au clic** (le son se joue et une petite fenêtre affiche la forme, les notes et la navigation de formes), bouton « + Ajouter » dédié (ou glisser-déposer dans la suite), **déplacement des accords de la suite par clic-maintenu-relâché** (ou flèches ‹ ›), × pour retirer, **favoris de tes suites** (accords + tempo + formes, rechargables), lecture au tempo choisi et fretboard des doigts sous la suite
- **Formes alternatives dans la suite** : sous « Comment le jouer », la liste « Frette N » montre toutes les façons de jouer l'accord sélectionné (clique pour choisir) ; « À côté du voisin » prend automatiquement la forme la plus proche de l'accord précédent, et « Aligner toute la suite » place toute la progression pour limiter les déplacements de main (la position des accords voisins s'affiche dans les détails)
- **Favoris datés** : chaque suite gardée aux favoris enregistre la date et l'heure de sauvegarde (ré-affichées dans la liste ; re-sauvegarder une suite existante met à jour sa date)
- **Fenêtre accord** : dans l'onglet « Créer une progression », clique un accord de la bibliothèque pour ouvrir une petite fenêtre avec son nom, ses notes (tonique en gras), le diagramme des doigts, la navigation de formes, et les boutons Écouter et + Ajouter à la suite (fermeture par ×, clic dehors ou Échap)
- **Son de guitare réaliste** : synthèse Karplus-Strong (corde pincée calculée en temps réel) — chaque note s'entend avec l'attaque et le sustain d'une vraie corde, plus de « bip » court
- **8 styles** : Rock, Blues, Metal, Pop, Jazz, Folk/Country, Funk/Soul, Shoegaze
- **Bibliothèque de progressions** classiques par style (I–IV–V, vi–IV–I–V, blues en 12 mesures, i–VI–VII métallique, ii7–V7–Imaj7…)
- Clique directement sur une progression pour la charger, ou lance l'**aléatoire** pour t'entraîner
- **Accords avec doigts** : premier fretboard montrant l'emplacement des doigts (1–4), fondamentale en rouge, + diagramme d'accord vertical (positions standard formes Mi/La, power chords)
- **Lecteur** : navigation précédent/suivant (ou par degré), flèches, tempo réglable (40–220 bpm), temps par accord (1/2/4), lecture automatique qui enchaîne les accords en strum
- **Gammes suggérées** pour improviser : le second fretboard affiche la gamme compatible (majeure, modes, mineures, pentatoniques, blues), fondamentale en rouge, notes de l'accord en cours en jaune
- Audio WebAudio : clique toute note ou diagramme pour l'entendre ; « Séquence complète » joue toute la progression au tempo choisi
- **Son de guitare réaliste** : corde pincée calculée (Karplus-Strong enrichi : deux cordes légèrement désaccordées par note, attaque avec position de médiator, déclin plus long dans les graves), résonance de caisse (105/220 Hz), légère salle, cordes réparties en stéréo, compresseur doux — pas de samples, tout est calculé dans le navigateur
- **Métronome** : patterns de batterie synthétisée (Rock, Metal, Shuffle blues, Ballade, Clic), mesure 2/4-3/4-4/4, tempo et volume réglables, indicateur de temps, synchro auto avec le lecteur (ou mode libre)
- **Favoris** : enregistre tes progressions préférées avec leur tonalité et une note perso (stockées dans le navigateur)
- **Plusieurs façons de jouer le même accord** : bouton « Forme suivante » pour cycler entre les formes Mi / La / Ré + voicings partiels (triades cordes 4·3·2 / 3·2·1, basses étouffées)
- **Notes affichées sur le fretboard** : affichage des notes (A, B, C… ou Do, Ré, Mi…) ou des numéros de doigts, au choix
- **Encadré « notes de l'accord »** : nom de toutes les notes jouées avec la tonique mise en avant (ex. Mi mineur : « Mi, Sol et Si (E, G, B) »)
- **Thème clair ou sombre** : réglage persistant dans le navigateur
- Style **Shoegaze** : mur de son, voiles Imaj7–IVadd9, rêverie, nappes, réverb I–vi–IV–IV, brume i–VII–VI–VII
- **Progressions supplémentaires** inspirées du recueil *Progressions Classics Vol. 1* (Jeffrey Kunde) : les 3 familles classiques (I–vi–IV–V, I–V–vi–IV, I–IV–V) déclinées, Pachelbel pop I–vi–iii–IV et canon I–V–vi–iii–IV, turnarounds, escaliers jazz
- **Accords vérifiés jouables** : audit automatique — aucun accord ne demande plus de 4 doigts, toutes les notes de chaque forme vérifiées par script
- **Riche palette d'accords** : extensions 6, m6, 9, maj9, m9, 7sus4, dim7, m7♭5 (demi-diminu) en plus des accords classiques — d'après le cours *Absolutely Understand Guitar* (Scotty West) ; un bouton **Arpège** joue les notes de l'accord une par une
- **Nouvelles progressions pour sortir des mêmes accords** : cycle de quartes I–IV–VII7–III7–VI7–II7–V7 et pont rythmique III7–VI7–II7–V7 (jazz), vamp funk I9–IV9, i–iv–V mineure harmonique, couleurs 6/9 (I6–IV–V–I6, IV9–I6), Imaj9–IVmaj7, jam suspendu I7sus4–IV7…
- **Gammes exotiques** dans l'explorateur : tonne entière, diminuée (½-T), lydienne ♭7, mixolydienne ♭13, alterée
- **Favoris complets** : la forme choisie de chaque accord est sauvegardée avec le favori et restaurée au chargement
- **Fretboard adaptatif** : s'affiche sans barre de défilement, sur un écran comme sur l'autre

## Utilisation

Fichier unique, sans dépendance : ouvrir `index.html` dans un navigateur.
Les ajouts issus des deux recueils (*Progressions Classics Vol. 1* de Jeffrey Kunde et *Absolutely Understand Guitar* de Scotty West) sont signalés ici et peuvent être retirés sur demande.
Site en ligne : https://xvic300x-ship-it.github.io/guitare/
