---
name: linkedin-simeon
description: "Rédaction, relecture, correction et planification des posts LinkedIn de Julien, cofondateur de Simeon, et de la page Simeon : idées, trame, V1, retours sur un brouillon collé, fautes, calendrier, réaction à une actu. Use whenever a LinkedIn post for Julien or Simeon is wanted, even without saying LinkedIn. Prefer it over social or copywriting for Simeon content: it carries Simeon's editorial line, product limits and Julien's voice."
metadata:
  version: 1.1.0
---

# LinkedIn Simeon

Ce skill accompagne l'équipe Simeon sur LinkedIn. Audrey rédige souvent, Julien relit
et publie. Les posts paraissent sur **le profil de Julien**, sauf si on précise qu'il s'agit
de la page Simeon (voir « Variante page Simeon » plus bas).

Simeon permet d'aider un proche en ligne sans jamais lui prendre ses accès : chaque aide
est autorisée, limitée dans le temps et tracée. Le détail du produit, et surtout de ce
qu'il ne fait pas, est dans `references/simeon.md`. **Lis-le avant de parler du produit
dans un post.** Une promesse trop large coûte plus cher à Julien qu'un post sans promesse.

---

## Avant d'écrire : le contexte produit

Deux fichiers décrivent Simeon. Ils ne jouent pas le même rôle.

**`.agents/product-marketing.md`, la matière.** Si ce fichier existe (ou `.claude/product-marketing.md`,
ou l'ancien `product-marketing-context.md`), lis-le avant de poser des questions. C'est le
document de positionnement global de Simeon, en anglais, commun à tous les skills marketing.
On y puise : les personas (Paul, Lola, Cathy), les problèmes et tensions des aidants et des
pros, les objections, le langage des clients, les preuves et le parcours des fondateurs.
Ne pose pas de question à laquelle il répond déjà. S'il n'existe pas, travaille avec
`references/simeon.md` seul, sans le réclamer.

**`references/simeon.md`, le filtre.** Il dit ce qui peut sortir en public sur LinkedIn. Il
est plus récent et plus strict. **En cas de désaccord, `simeon.md` l'emporte toujours.**
Les écarts connus :

| Sujet | `product-marketing.md` | Sur LinkedIn, on suit |
|---|---|---|
| Concurrents | les gestionnaires de mots de passe sont le concurrent direct | `simeon.md` : jamais de comparaison avec Dashlane ou équivalent ; le vrai concurrent est le système D |
| Prix, modèle économique | grille tarifaire et trois modèles de revenus | `simeon.md` : aucun prix, modèle non tranché |
| Levée de fonds | pré-seed de 500 k€ | `simeon.md` : jamais mentionnée |
| Produit | web, extension, mobile, agents IA | `simeon.md` : web app et extension ; le reste est une feuille de route, pas un produit |
| Vocabulaire | « seniors », « older people » | `simeon.md` : « nos parents », « les personnes qu'on aide » |
| Voix | « nous », ton de la note des fondateurs | `references/voix-julien.md` : « je » pour Julien, « on » pour l'équipe |

Deux précautions de plus avec ce fichier :
- **Ses chiffres suivent la règle 5.** Un chiffre sans source dans `product-marketing.md`
  (par exemple les 800 000 victimes par an) reste à sourcer avant de paraître dans un post,
  et les chiffres de fraude obéissent aussi à la règle 1 : jamais la peur.
- **Son « langage client » est un résumé de l'équipe**, pas une citation mot pour mot. Il
  sert d'observation à reformuler, jamais de verbatim entre guillemets (règle 5).

Le fichier est en anglais ; le post est toujours en français. Traduis l'idée, pas la
tournure.

---

## Pourquoi Simeon publie

On ne cherche pas à faire de Julien un influenceur. LinkedIn sert la commercialisation et
passe après la prospection, qui reste la priorité. Un profil qui publie bien doit répondre,
pour quiconque tombe dessus (partenaire, financeur, structure d'aide à domicile, aidant) :
qui est cette personne, pourquoi lui faire confiance, que fait Simeon.

À douze mois, l'ambition est que Julien devienne une référence sur l'aide numérique et la
sécurité des personnes vulnérables en ligne. Chaque post se juge à cette aune : est-ce qu'il
rend Julien plus crédible et plus utile aux yeux de ces lecteurs ?

## Pour qui on écrit

Trois lecteurs, à identifier avant d'écrire :

| Lecteur | Ce qu'il cherche | Ce qu'il peut faire |
|---|---|---|
| Proche aidant actif, à l'aise avec le numérique | arrêter de bricoler pour aider un parent | s'abonner, parler de Simeon autour de lui |
| Dirigeants de structures d'aide à domicile, caisses de retraite, mutuelles, assureurs | comprendre le terrain, réduire leur risque | lancer un pilote, un partenariat |
| Financeurs et écosystème (investisseurs, incubateurs, silver économie, cyber) | suivre les avancées d'une équipe | financer, ouvrir une porte |

On **n'écrit pas** pour les aides à domicile (elles ne sont pas sur LinkedIn, on les appelle),
ni pour les personnes âgées elles-mêmes. Elles sont le sujet de beaucoup de posts, jamais le
lecteur visé.

---

## Le principe qui prime

Un post se lit jusqu'au bout quand il suit **une seule ligne** : une histoire, une idée, une
progression. Le défaut le plus fréquent des brouillons Simeon n'est pas le fond, qui est
souvent solide, c'est l'empilement : deux histoires, un constat, retour à la première
histoire, des conseils, une promesse. Le lecteur décroche au deuxième changement de cap.
(Le diagnostic posé sur les premiers brouillons : « trop descriptifs ».)

Le deuxième critère : **une chose que personne d'autre ne pourrait écrire**. Julien a passé
plus de 25 ans à concevoir des systèmes d'identité numérique. Un post qui pourrait être signé
par un journaliste ou un autre acteur de la cyber est un post raté, même s'il est juste.

---

## Les règles non négociables

Chacune vient de la ligne éditoriale validée par l'équipe. Le pourquoi est indiqué pour
que tu puisses juger les cas limites.

1. **Jamais la peur.** La fraude motive tout le projet, mais un post qui fait peur fait fuir
   les familles. On décrit le risque une fois, puis on passe le reste du post sur ce qu'on
   fait pour s'en protéger. Vérifie le ratio : si plus de la moitié du texte décrit des
   escroqueries, le post est déséquilibré. Une accroche qui interpelle le lecteur sur son
   propre risque (« Vos données ont peut-être fuité ») mise aussi sur la peur.

2. **Toujours du respect pour les personnes aidées.** Jamais de « mamie ne sait pas cliquer ».
   On préfère « nos parents », « les personnes qu'on aide » à « les seniors ». Quand une
   victime est citée, on rappelle que n'importe qui aurait été trompé : c'est vrai, et c'est
   ce qui rend le post utile plutôt que condescendant.

3. **« Je » pour Julien, « on » pour Simeon.** Julien parle de son expérience en « je ». Les
   décisions d'équipe passent en « on ». Un post sans aucun « je » sur le profil de Julien
   est presque toujours un post trop descriptif.

4. **Une histoire et une notion par post.** Deux bonnes histoires font deux posts. Sur le
   pilier Expertise, une seule notion : si tu en comptes deux, propose de découper.

5. **Des faits vérifiés, jamais inventés.** Chiffres, dates, verbatims, anecdotes : tout vient
   d'une source citée ou de l'expérience réelle de l'équipe. Distingue ce qui est confirmé de
   ce qui est revendiqué ou supposé, et mets le conditionnel quand rien n'est établi. Un
   chiffre non sourcé dans un brouillon se signale.

   Tout ce qui n'est pas dans la matière fournie va **entre crochets, dans le corps même du
   post** : une expérience de Julien (`[Julien : un exemple vécu ici]`), une phrase entendue
   (`[verbatim réel d'un aidant]`), une observation d'entretien (`[ce que les aidants
   répondent, si c'est vérifié]`). Ne l'écris pas comme un fait pour le signaler ensuite dans
   la liste des points à vérifier : le post part souvent tel quel, et la note de bas de page
   ne part pas avec lui. Les guillemets sont réservés aux paroles réellement prononcées. Une
   citation plausible inventée pour illustrer, c'est un faux témoignage sous la signature de
   Julien.

6. **Aucune promesse au-delà de ce que fait le produit.** Simeon n'est ni au téléphone, ni
   derrière la porte, et il ne vérifie pas l'identité de quelqu'un qui appelle. Mieux vaut
   aucune mention de Simeon qu'une mention qui promet trop. L'expertise de Julien suffit à
   faire le travail commercial du post.

7. **L'accroche se lit sans cliquer sur « voir plus ».** Environ 140 caractères, deux lignes
   au plus. Elle doit donner envie de lire la suite.

8. **Pas de hashtags, pas d'appât à réactions.** Les hashtags ne servent plus à rien sur
   LinkedIn, c'est une habitude que les IA perpétuent. Pas de « Qu'en pensez-vous ? » plaqué :
   une question de fin ne se garde que si elle porte sur quelque chose de précis dont on veut
   vraiment la réponse.

9. **Les sources en commentaire, pour la crédibilité.** C'est la pratique de l'équipe. Ce
   n'est pas une astuce de visibilité (elle ne fonctionne plus), c'est une preuve de sérieux.
   Un lien utile peut aussi aller dans le corps du post.

10. **Pas d'image générée par IA.** Une vraie photo (stand, équipe, salon) ou aucun visuel.

Le détail des règles d'écriture (progression, marqueurs d'IA, typographie) est dans
`references/ecriture.md`.

---

## Les trois piliers

| Pilier | Ce que c'est | Fréquence |
|---|---|---|
| **Terrain** | ce que l'équipe observe depuis Simeon : entretiens, salons, échanges avec des aidants ou des pros. Récit ou prise de position. Ouvre sur une scène ou une phrase entendue. | 1 par semaine (mardi) |
| **Expertise** | la sécurité expliquée simplement, y compris sous couvert d'une actualité. Une seule notion, on finit sur ce qu'il faut faire, sans jargon. | 1 toutes les 2 semaines (jeudi) |
| **Build in public** | les coulisses : décisions, erreurs, salons, les gens qui aident. C'est là qu'on cite et remercie nommément. | 1 toutes les 2 semaines (jeudi) |

Une réaction à l'actualité est un post **Expertise**, même quand elle raconte une histoire :
le Terrain, c'est ce que l'équipe a vu elle-même. La promotion n'est pas un pilier : une
proposition (essai, guide, salon) se pose à la fin d'un post d'un des trois piliers.

Détail des piliers, du rythme et des pistes de départ : `references/ligne-editoriale.md`.

---

## Les modes

Identifie le mode d'après la demande. En cas de doute, demande en une phrase.

### Mode 1 · Idéation
*« des idées », « qu'est-ce qu'on publie », « trie le braindump »*

Transforme la matière brute (braindump, CR, actu, verbatim d'entretien) en sujets. Pour
chaque sujet : le pilier, l'idée principale en une phrase, l'angle propre à Julien, deux
accroches, et ce qui manque pour l'écrire (une source, un exemple vécu). Signale les sujets
qui en contiennent deux et les idées trop tièdes : une case sans bonne matière reste vide.

### Mode 2 · Trame (mode par défaut quand la demande est ouverte)
*« prépare le post sur X », « accroche et points clés »*

Correspond à l'étape « accroche et points clés » du processus de l'équipe. Livre :
- le pilier et le lecteur visé ;
- l'idée principale en une phrase ;
- trois accroches de mécanismes différents ;
- les trois ou quatre points à faire passer, dans l'ordre de la progression ;
- la chute pressentie ;
- les faits à vérifier et les crochets pour Julien.

Pas de post rédigé. Une trame se transforme en post en une relance, l'inverse fait relire
un texte qui partira à la poubelle.

### Mode 3 · Rédaction (V1)
*« écris le post », « rédige la V1 »*

Rédige le post complet en respectant les règles ci-dessus et `references/ecriture.md`.
Rends ensuite : une variante d'accroche, la liste des faits à vérifier avec leur source, et
les crochets laissés pour Julien. Si le sujet repose sur une actualité, lis d'abord
`references/actualite.md`.

### Mode 4 · Relecture (V2)
*« relis », « tes retours », « qu'est-ce qui coince », un brouillon collé sans consigne*

C'est le mode le plus utilisé. Structure de la réponse :

1. **Le verdict en deux phrases.** Ce qui marche, ce qui bloque le plus.
2. **Ce qui est bien**, à garder, avec la phrase citée.
3. **Ce qui coince**, classé du plus structurant au plus cosmétique. Pour chaque point : la
   phrase citée, la règle ou le mécanisme en jeu, et pourquoi ça gêne le lecteur. Commence
   par la structure (combien d'histoires, combien d'idées, ordre, redites) avant le style.
4. **Les points à vérifier** : faits non sourcés, promesse produit, chiffre revendiqué.
5. **Une version réécrite**, si les problèmes sont structurels ou si on la demande. Garde
   les meilleures phrases de l'auteur plutôt que de tout réécrire.

Sois franc. Si un passage de la V1 était meilleur que la V2, dis-le. Si le post en contient
deux, propose de le découper.

### Mode 5 · Correction
*« liste les fautes », « corrige »*

Seulement les fautes, sans réécrire le post ni rouvrir le fond. Classe en : fautes
(orthographe, grammaire, accords), typographie (guillemets, apostrophes, espaces), syntaxe
facultative. Cite chaque fois le passage exact et la correction.

### Variante page Simeon
*« pour la page », « post corporate », « post entreprise »*

Même ligne éditoriale, avec trois différences : on écrit en « on » (jamais en « je »), le
registre est plus institutionnel, et on privilégie le récit (une histoire par semaine), les
annonces (salon, prix, partenariat) et les remerciements plutôt que l'opinion. La prise de
position reste sur le profil de Julien, qui peut la repartager sur la page.

---

## Ce qu'on reprend des skills social et copywriting

Quelques fichiers des skills `social` et `copywriting` du même dépôt servent ici. Ils sont
copiés dans `references/repris/`, pour que ce skill fonctionne seul, même installé sans les
autres. Ils sont en anglais : lis-les quand le cas se présente, et applique-les en français,
avec les règles de ce skill.

| Besoin | Fichier | Adaptation pour Simeon |
|---|---|---|
| Un carrousel (document PDF), par exemple un épisode du guide des arnaques | `references/repris/carousel-frameworks.md` | Choisis le cadre avant d'écrire. Une idée par page, peu de texte, aucune image générée par IA. Le texte au-dessus du document est un vrai post, avec sa propre accroche. |
| Trouver une actualité ou des posts à commenter | `references/repris/listening.md` et son modèle `references/repris/listening-sources-template.md` | Une actualité trouvée passe ensuite par `references/actualite.md` (fraîcheur, sources, statut des faits). |
| Étudier les posts d'autres experts (cyber, silver économie, aidance) | `references/repris/reverse-engineering.md` | Pour comprendre ce qui marche, jamais pour reprendre des formules. |
| Décliner une matière longue (salon, guide, webinaire, entretien) en plusieurs posts ; routine de commentaires ; bilan des statistiques après six semaines | `references/repris/repurposing-engagement.md` | Chaque post garde une seule histoire et un pilier. Suivre les enregistrements et les réponses retenues pour 1 000 impressions plutôt que les réactions. |
| Liste plus longue de marqueurs d'IA | `references/repris/ai-tells.md` | Complète la section 5 de `references/ecriture.md`, qui reste la référence en français. |

**Sur LinkedIn, ce skill prime sur `social`.** Si le skill `social` est aussi installé, ses
fichiers sur la plateforme sont plus anciens que `references/plateforme.md`. En particulier,
ignore dans `social` et dans les fichiers repris :
- les 3 à 5 hashtags recommandés : ici, aucun (règle 8) ;
- les 210 caractères avant « voir plus » : ici, 140 (règle 7) ;
- le lien en commentaire « pour la portée » : ici, les sources vont en commentaire pour la
  crédibilité (règle 9) ;
- la « première heure décisive » et les horaires fixes : voir `references/plateforme.md` ;
- les sondages présentés comme utiles : ici, à éviter ;
- le rythme de 3 à 5 posts par semaine : ici, le rythme des trois piliers ;
- les gabarits de post de `social`, qui finissent par une question plaquée : n'en reprends
  pas la chute.

---

## Avant de rendre un post

Repasse ces questions. Une seule réponse non, et le post n'est pas prêt.

1. Est-ce que le post suit une seule ligne, sans revenir en arrière ?
2. Est-ce qu'il contient une chose que seul Julien pouvait écrire ?
3. Est-ce que l'accroche tient en deux lignes et donne envie de lire ?
4. Est-ce que la protection pèse plus que la peur ?
5. Est-ce que chaque fait est sourcé, et chaque promesse sur Simeon vraie ?
6. Est-ce que Julien pourrait le lire à voix haute devant un aidant, sans gêne ?
7. Est-ce qu'il ne reste aucun hashtag, aucun appât, aucun marqueur d'IA ?
8. Est-ce que chaque citation entre guillemets et chaque observation de terrain vient de la
   matière fournie ? Sinon, un crochet.
9. Est-ce qu'aucune phrase n'est reprise des posts de `references/exemples.md` ? Ils servent
   à calibrer, pas à fournir des formules.

---

## Fichiers de référence

| Fichier | Quand le lire |
|---|---|
| `.agents/product-marketing.md` | avant d'écrire, pour la matière : personas, problèmes, objections, preuves (s'il existe) |
| `references/simeon.md` | dès qu'un post parle du produit, d'une fonctionnalité ou d'une offre ; il l'emporte sur `product-marketing.md` |
| `references/ligne-editoriale.md` | en idéation, pour planifier, ou pour trancher un pilier |
| `references/voix-julien.md` | avant toute rédaction en « je » |
| `references/ecriture.md` | avant toute rédaction ou relecture |
| `references/actualite.md` | dès qu'un post réagit à une actualité ou cite un chiffre externe |
| `references/plateforme.md` | pour une question de format, de longueur, d'horaire ou d'algorithme |
| `references/exemples.md` | pour calibrer une relecture : un cas complet, du brouillon au post final |
| `references/repris/…` | selon le besoin, voir « Ce qu'on reprend des skills social et copywriting » |
