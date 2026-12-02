# Kit analyste × Bob — version simple

## Contenu
```
bob/      (à renommer en .bob)
  rules/00-principles.md            # toujours chargé : 7 lignes, à garder court
  skills/
    document-app/                   # documente une app depuis son code (tous ses composants)
      SKILL.md
      templates/endpoint.md         # même template pour fa, ta, en…
      templates/screen.md           # écrans du front
      templates/data-model.md
    write-analysis/                 # écrit OU challenge une analyse
      SKILL.md
      templates/analysis.md         # 5 sections
      checklists/edge-cases.md      # 13 catégories de cas limites
      examples/AN-2026-14-mixed-lines.md
```

## Installation
1. Copier le dossier `bob/` à la racine du repo et le **renommer en `.bob`** (avec le point). Pour tous tes projets : `~/.bob/`. Le point rend le dossier invisible dans l'explorateur, c'est normal.
2. Dans `00-principles.md`, remplacer le `TODO` par la langue voulue.
3. Utiliser Bob en mode **Agent**.

## Utilisation
| Tu veux… | Dis à Bob |
|---|---|
| Documenter une app | « Documente cette application » → inventaire des composants et de leur rôle, puis endpoints et écrans par lots, data model, carte des règles |
| Écrire une analyse | « Écris l'analyse pour : <la demande> » |
| Challenger une analyse ou une idée | « Challenge cette analyse » → uniquement les questions et cas limites |

## Premier test
1. Lancer `document-app` sur une petite application : l'inventaire + 3 endpoints. Vérifier que Bob a bien deviné le rôle de chaque composant.
2. Rejouer avec `write-analysis` une analyse que tu as déjà écrite à la main, et comparer.
3. Noter ce qui manque ou ce qui est en trop : c'est ce qui décidera de la suite.

## Pas encore inclus (à ajouter si le besoin se fait sentir)
Registre global des règles, feature map, fiche d'application, ADR, documentation FA/SP, synchronisation règles ↔ code.
