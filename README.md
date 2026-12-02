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
    consolidate-docs/                 # relie les composants : règles, flux, feature map
      SKILL.md
      templates/  rules-map, flows, feature-map
    write-analysis/                   # écrit OU challenge une analyse
      SKILL.md
      templates/analysis.md
      checklists/edge-cases.md
      examples/AN-2026-14-mixed-lines.md
```

## Installation
1. Créer un dossier parent et y cloner tous les repos de l'application côte à côte :
   `pricing/pricing-sp`, `pricing/pricing-fa`, `pricing/pricing-ta01`…
2. Copier le dossier `bob/` dans ce dossier parent et le **renommer en `.bob`** (avec le point). Le dossier devient invisible dans l'explorateur, c'est normal.
3. Dans `.bob/rules/00-principles.md`, remplacer le `TODO` par la langue voulue.
4. Ouvrir le **dossier parent** dans Bob, en mode **Agent**.

> Pas possible d'ouvrir les repos ensemble ? Lance `document-app` dans chaque repo (mode B), copie ensuite chaque `docs/technical/` dans un dossier commun `docs/technical/<composant>/`, puis lance `consolidate-docs` sur ce dossier.

## Déroulé : une session par lot

| Session | Ce que tu écris à Bob | Ce qu'il produit |
|---|---|---|
| 1 | « Documente cette application » | `_inventory.md` + `_progress.md` (le plan des lots). Il te demande par quel composant commencer. |
| 2 … n | **Nouvelle session à chaque fois** : « Continue document-app » | Un lot (5 endpoints, 3 écrans ou 1 data model), puis la mise à jour de `_progress.md` |
| n+1 … | « Consolide la doc », puis « Continue consolidate-docs » | `_links.md`, `_flows.md`, `_rules-map.md`, `_feature-map.md` (brouillon) |
| Ensuite | « Écris l'analyse pour : … » / « Challenge cette analyse » | Analyse en 5 sections, ou questions et cas limites |

**Règles d'or**
- Ne pas laisser une session s'allonger : quand Bob dit « lot terminé », ouvre une nouvelle session. La mémoire est dans `_progress.md`, pas dans la conversation.
- Après le premier lot, regarde la consommation de tokens et ajuste la taille des lots (Bob l'écrit dans `_progress.md`).
- Tu peux modifier `_progress.md` toi-même : changer l'ordre des lots, ajouter une note (« ignore le dossier legacy/ »).

## Ce qu'il faut valider toi-même (Bob devine, tu décides)
1. Le **rôle de chaque composant**, dans l'inventaire, après la session 1.
2. La **feature map** : regroupements, noms, éléments non rattachés.
3. Les **règles ⚠️** de la carte des règles (valeurs qui diffèrent, vérifiées dans le front seulement) et les **❓**. Ces dernières sont ta liste de questions pour les experts.
4. Ensuite, remplacer les ID provisoires `R-001` par des ID métier (`ML-01`) au fur et à mesure que les règles sont confirmées.

## Niveau de détail attendu
Écrit pour un analyste, un testeur ou un PO : langage métier d'abord, valeurs précises, référence au code en fin de ligne. Les classes, interfaces et mappers sont laissés de côté. Les détails techniques ne sont gardés que s'ils changent le résultat métier (cache, traitement asynchrone, retries, sauvegarde partielle). Voir `reference/writing-level.md`. Si le résultat est trop technique ou trop vague, c'est ce fichier qu'il faut ajuster.
