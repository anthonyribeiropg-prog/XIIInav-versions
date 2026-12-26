<p align="center"><img src="images/banniere.webp" width="100%" alt="Le logo XIII sort d'un liquide noir, et les vagues suivent sa forme"></p>

<h1 align="center">XIIInav</h1>

<p align="center"><b>Un navigateur Windows rapide, écrit en Rust.</b></p>

<p align="center"><a href="../../releases/latest"><b>Télécharger pour Windows 10 et 11</b></a></p>

<p align="center"><img src="images/accueil.webp" width="100%" alt="La page d'accueil : le XIII posé sur un liquide noir qui ondule"></p>

Le fond de l'accueil est un liquide noir : ta souris y laisse des vagues.

<img src="images/bande.webp" width="100%" alt="">

## Découpé : plusieurs sites dans un seul onglet

<p align="center"><img src="images/decoupe.webp" width="100%" alt="Un direct, un classement, un prix et une discussion, pris sur quatre sites et réunis dans un onglet"></p>

Prends un morceau d'une page, puis d'une autre. Ils se rangent côte à côte et restent vivants : le score bouge, la discussion défile, le prix change.

<img src="images/bande.webp" width="100%" alt="">

## Ce qui le rend différent

<p align="center"><img src="images/gestes.webp" width="100%" alt="Le menu qui limite un onglet, le menu d'envoi, et la carte où Claude demande ton accord"></p>

| | |
|---|---|
| **Limiter un onglet** | Processeur, mémoire, Internet : un clic droit, et une page trop gourmande se calme. |
| **Les piles** | Les pages ouvertes depuis une même page se rangent dans un seul onglet. |
| **Le son, onglet par onglet** | Son volume, ses basses, et la voix d'origine sur YouTube. |
| **Un assistant sur ton PC** | Il résume, cherche, règle le navigateur. Le modèle tourne chez toi, sans compte. |
| **« Treize »** | Dis son nom, donne un ordre. Il peut n'obéir qu'à ta voix, qui ne quitte pas ton PC. |
| **Claude aux commandes** | Il mène une recherche dans son onglet pendant que tu fais autre chose, et demande avant d'envoyer ou de payer. |
| **D'un PC à l'autre** | De gros fichiers envoyés avec un simple code, sans serveur au milieu. |
| **Discord** | Une page ou un fichier part dans un salon sans quitter l'onglet. |
| **Naviguer ensemble** | Jusqu'à quatre personnes sur la même page, chacune avec son curseur. |
| **Le téléphone en télécommande** | Lecture, volume, onglets, depuis le canapé. |
| **Torrents et vidéos** | Regarde un torrent avant la fin, garde une vidéo, coupe-la. |
| **Mode jeu** | Un jeu démarre, le navigateur lui rend la mémoire. |

<img src="images/bande.webp" width="100%" alt="">

## Rapide

La barre, les menus, l'accueil et les réglages sont dessinés en Rust, sans page web cachée derrière. Les sites, eux, s'affichent à la vitesse d'Edge : c'est le même moteur.

| Une page avec 17 cadres de publicité | Mémoire | Processus |
|---|---:|---:|
| XIIInav, bloqueur allumé | **301 Mo** | **10** |
| XIIInav, bloqueur éteint | 592 Mo | 24 |
| Chrome, sans bloqueur | 671 Mo | 28 |

<sub>Mesuré sur un Intel i5-14600KF. L'écart vient surtout des publicités bloquées.</sub>

<img src="images/bande.webp" width="100%" alt="">

## Sécurité

| | XIIInav | Edge | Chrome |
|---|---|---|---|
| Moteur, et pages isolées de Windows | Celui d'Edge, mis à jour par Microsoft | Oui | Oui |
| Sites d'arnaque connus bloqués | Oui, toujours | Oui | Oui |
| Bloqueur de publicités intégré | Oui | Non | Non |
| Accord demandé avant chaque téléchargement | Oui, par défaut | En option | En option |
| Historique chiffré sur le disque | Oui | Non | Non |
| Programme signé auprès de Windows | **Pas encore** | Oui | Oui |
| Équipe de sécurité et primes aux chercheurs | **Non** | Oui | Oui |

**Ce que XIIInav ajoute**

- La carte d'accord est dessinée hors de la page : un site ne peut pas cliquer à ta place.
- Une extension modifiée par un autre programme reste éteinte.
- Les jetons de connexion sont retirés des liens que tu partages.
- L'assistant et Claude ne touchent ni aux mots de passe, ni aux cartes, ni aux codes.
- Chaque mise à jour est vérifiée par une signature avant de s'installer.
- XIIInav n'envoie aucune statistique.

**Ce qu'il faut savoir**

XIIInav est jeune, fait par une seule personne, et n'a pas été audité par un tiers. Edge et Chrome ont des équipes entières pour ça. Et comme partout, un virus déjà installé sur ton PC peut lire ce que tu peux lire.

<img src="images/bande.webp" width="100%" alt="">

## Installer

1. **[Télécharge la dernière version](../../releases/latest)**, le fichier `XIIInav-….zip`.
2. Décompresse-le et ouvre `xiiinav.exe`. Pas besoin d'être administrateur.
3. Windows affiche « Windows a protégé votre ordinateur », car le programme n'est pas encore signé : *Informations complémentaires*, puis *Exécuter quand même*. Seulement si le fichier vient de cette page.
