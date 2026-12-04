# Kit analyste × Bob

## Contenu
```
bob/                                  ← à renommer en .bob une fois copié
  rules/00-principles.md              # toujours chargé, court
  skills/
    document-app/                     # documente l'application, par lots
      SKILL.md
      reference/writing-level.md      # niveau d'abstraction + exemples ❌/✅
      templates/  progress, inventory, endpoint, screen, data-model
    consolidate-docs/                 # relie les composants : règles, statuts, tables de décision, clusters, écarts
      SKILL.md
      templates/  rules-map, flows, lifecycle, decision-table, cluster-card, glossary-roles, feature-map
    write-analysis/                   # écrit OU challenge une analyse
      SKILL.md
      templates/analysis.md
      checklists/edge-cases.md
      examples/AN-2026-01-validation-lock.md   # exemple EasyTag (illustratif)
```

## Installation
1. Créer un dossier parent et y cloner tous les repos de l'application côte à côte :
   `easytag/<repo-front>`, `easytag/<repo-facade>`, `easytag/<repo-backend>`…
2. Copier le dossier `bob/` dans ce dossier parent et le **renommer en `.bob`** (avec le point). Le dossier devient invisible dans l'explorateur, c'est normal.
3. `.bob/rules/00-principles.md` est déjà réglé sur le français. Adapte la ligne des composants si tes repos ne suivent pas les suffixes `-sp`, `-fa`, `-ta`, `-en`.
4. Créer `docs/context/` dans le dossier parent et y déposer les documents métier (process engineers, Risque, product) : procédures, règles d'éligibilité, descriptions des clusters, exigences réglementaires. Sans eux, les « pourquoi » resteront `❓`.
5. Ouvrir le **dossier parent** dans Bob, en mode **Agent**.

> Pas possible d'ouvrir les repos ensemble ? Lance `document-app` dans chaque repo (mode B), copie ensuite chaque `docs/technical/` dans un dossier commun `docs/technical/<composant>/`, puis lance `consolidate-docs` sur ce dossier.

## Déroulé : une session par lot

| Session | Ce que tu écris à Bob | Ce qu'il produit |
|---|---|---|
| 1 | « Documente cette application » | `_inventory.md` + `_progress.md` (le plan des lots). Il te demande par quel composant commencer. |
| 2 … n | **Nouvelle session à chaque fois** : « Continue document-app » | Un lot (5 endpoints, 3 écrans ou 1 data model), puis la mise à jour de `_progress.md` |
| n+1 … | « Consolide la doc », puis « Continue consolidate-docs » | `_links.md`, `_flows.md`, `_rules-map.md`, `_lifecycle.md`, `_decision-tables.md`, `_clusters/`, `_glossary-roles.md`, `_gaps.md` (code vs documents métier), `_feature-map.md` (brouillon) |
| Ensuite | « Écris l'analyse pour : … » / « Challenge cette analyse » | Analyse en 5 sections, ou questions et cas limites |

**Règles d'or**
- Ne pas laisser une session s'allonger : quand Bob dit « lot terminé », ouvre une nouvelle session. La mémoire est dans `_progress.md`, pas dans la conversation.
- Après le premier lot, regarde la consommation de tokens et ajuste la taille des lots (Bob l'écrit dans `_progress.md`).
- Tu peux modifier `_progress.md` toi-même : changer l'ordre des lots, ajouter une note (« ignore le dossier legacy/ »).

## Premier essai conseillé : un seul cluster
Avant de lancer toute l'application, teste le kit sur **un cluster** (EPC ou valorisation des collatéraux) :
1. Dans `_progress.md`, après l'inventaire, limite les lots aux endpoints et écrans de ce cluster ainsi qu'à la logique de statut et d'éligibilité qui le touche.
2. Lance `document-app`, puis `consolidate-docs`, puis regarde `_decision-tables.md`, `_clusters/<cluster>.md`, `_lifecycle.md` et `_gaps.md`.
3. Juge : un testeur peut-il écrire ses cas de test sans te poser de question ? Un développeur peut-il implémenter sans deviner ? Sinon, ajuste `reference/writing-level.md` ou les templates, puis élargis.
Vérifie aussi que Bob charge bien les règles et skills depuis `.bob/` (je n'ai pas pu tester son comportement).

## Ce qu'il faut valider toi-même (Bob devine, tu décides)
1. Le **rôle de chaque composant**, dans l'inventaire, après la session 1.
2. La **feature map** : regroupements, noms, éléments non rattachés.
3. Les **règles ⚠️** de la carte des règles (valeurs qui diffèrent, vérifiées dans le front seulement) et les **❓**. Ces dernières sont ta liste de questions pour les experts.
4. Les **écarts** de `_gaps.md` : code contredit par la doc métier, ou comportement non documenté. Bob ne tranche pas, c'est toi avec l'expert concerné.
5. Les **tables de décision** et le **cycle de vie** : cellules `❓`, portée d'évaluation (projet entier ou par borrower), transitions bloquées.
6. Ensuite, remplacer les ID provisoires `R-001` par des ID métier (`ML-01`) au fur et à mesure que les règles sont confirmées.

## Niveau de détail attendu
Écrit pour un analyste, un testeur ou un PO : langage métier d'abord, valeurs précises, référence au code en fin de ligne. Les classes, interfaces et mappers sont laissés de côté. Les détails techniques ne sont gardés que s'ils changent le résultat métier (cache, traitement asynchrone, retries, sauvegarde partielle). Voir `reference/writing-level.md`. L'exemple d'analyse fourni (`AN-2026-01`) est illustratif, écrit à partir d'une description orale : remplace-le par une vraie analyse dès que tu en as une validée. Si le résultat est trop technique ou trop vague, c'est ce fichier qu'il faut ajuster.
