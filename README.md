# claude-skills-fr

Skills francophones pour Claude, distribuées en plugin.

Vérifié sur Claude Code : ajout du marketplace, installation et résolution des noms fonctionnent.
L'installation dans Cowork suit le même chemin (Customize > Plugins > Add marketplace), la
documentation d'Anthropic la décrit sans restriction de plan. La disponibilité dans le chat
claude.ai est en revanche décrite de façon contradictoire par la documentation officielle.

57 skills : la rédaction française irréprochable, la passation de séance entre agents,
l'interrogatoire avant décision, plus un pack marketing complet adapté au français (CRO,
copywriting, SEO, pricing, publicité, analytics, offres, prospection, relations presse, growth).

## Pourquoi ce dépôt

Claude Code lit les skills depuis le système de fichiers (`~/.claude/skills/`). Cowork et
claude.ai, eux, ne le lisent jamais : ils chargent les skills rattachées au compte. Sans source
commune, le parc de skills diverge d'une surface à l'autre.

Un plugin distribué par dépôt Git résout ça : une seule source, installable des deux côtés,
mise à jour d'un bouton.

## Installation

Le dépôt expose **deux plugins** séparés, à installer selon la surface.

| Plugin | Skills | Où l'installer |
| --- | --- | --- |
| `redaction-fr` | 18 | partout, y compris en session de code |
| `marketing-fr` | 40 | Cowork et claude.ai seulement |

Cette séparation est délibérée. Les descriptions de 50 skills coûtent environ 15 000 tokens à
chaque session, ce qui est du gaspillage quand on code. Et `skillOverrides` ne permet pas de
masquer une skill livrée par plugin : la seule granularité disponible est le plugin lui-même.

### Claude Code

```
/plugin marketplace add florianferry/claude-skills-fr
/plugin install redaction-fr@claude-skills-fr
```

### Cowork et claude.ai

Ouvrir **Customize** dans la barre latérale, onglet **Plugins**, puis **Add marketplace** et
saisir `florianferry/claude-skills-fr`. Installer ensuite `redaction-fr` et `marketing-fr`.

Le bouton **Update** de la page du marketplace récupère les dernières versions.

## Contenu

**Rédaction**

`redaction-francaise` est la seule source des règles de langue de tout le dépôt : ce qu'un texte
doit contenir, l'écriture parlée qui sonne humain (phrases entières, avis nuancé, mot courant), la
typographie française, les calques de l'anglais, les tics d'IA et les structures qui trahissent
une génération automatique, la relecture en passes, les accords et le registre tu/vous. Le
`SKILL.md` se lit avant d'écrire ; le détail des calques, des tics et des mots simples, et le
référentiel sourcé des 89 signes d’IA de l’écriture, est dans `references/`, les contrôles dans
`scripts/controles.sh`.

`copywriting` et `copy-editing` traitent l'écriture et la relecture de copy marketing.

**Séance**

`handoff` résume la conversation en cours dans un document de passation rédigé en français,
enregistré dans le dossier temporaire du système, pour qu'un autre agent reprenne le travail.
Elle ne se lance qu'à la main, par `/handoff`.

`grilling` interroge l'utilisateur sur un plan ou une décision, par séries de questions numérotées
avec une réponse recommandée, jusqu'à ce que toutes les décisions soient prises.

**Murmur**

`murmur-redaction` porte les règles rédactionnelles propres à Murmur : tiret cadratin proscrit et
son tableau de remplacement, grille de relecture, corrections relevées sur les textes de l'app et
du site. `murmur-interface` porte les textes d'interface de l'app et de Mes Chantiers : si le
texte doit exister, formules fixes, règles par type d'écran, corrections relevées.

**Développement**

`next-expert` (revue de plan et de diff pour un site Next.js 16), `build-runner` (génération de code Dart), `commit-push` (commit et push) et `retro` (rétrospective de séance) sont génériques et ne mentionnent aucun projet. `retro` est traduite de [mattpocock/skills](https://github.com/mattpocock/skills), licence MIT (texte dans `redaction/skills/retro/LICENSE`).

**Marketing**

Acquisition (`seo-audit`, `ai-seo`, `programmatic-seo`, `site-architecture`, `schema`, `ads`,
`ad-creative`, `aso`, `directory-submissions`, `public-relations`, `influencer-marketing`,
`co-marketing`), conversion (`cro`, `signup`, `popups`, `paywalls`, `ab-testing`, `pricing`,
`offers`), rétention (`onboarding`, `churn-prevention`, `emails`, `sms`, `lead-magnets`,
`referrals`, `community-marketing`), stratégie (`marketing-plan`, `marketing-council`,
`marketing-psychology`, `marketing-ideas`, `marketing-loops`, `launch`, `product-marketing`,
`competitors`, `competitor-profiling`, `customer-research`, `content-strategy`, `free-tools`,
`social`, `video`, `image`), vente (`prospecting`, `cold-email`, `revops`, `sales-enablement`),
mesure (`analytics`, `attribution`).

## Particularité de l'adaptation française

Chaque skill du pack marketing renvoie en tête à `redaction-francaise`, qui porte seule les règles
de langue : `marketing-fr` suppose donc `redaction-fr` installé. Les `description` sont réécrites en français avec les
expressions de déclenchement correspondantes, pour que la skill se charge sur une formulation
française et non sur ses mots-clés anglais d'origine.

Les 39 skills issues de la v2.0.0 amont sont traduites intégralement. Les 10 arrivées en v2.10.0
n'ont pour l'instant que leur `description` traduite et le bloc de style : le corps reste en
anglais, ce qui n'empêche ni le déclenchement en français ni une sortie en français.

## Attribution et licence

Les 39 skills de marketing dérivent de
[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
(Corey Haines, licence MIT), version de base v2.0.0. Détail des modifications dans `NOTICE.md`.

Licence MIT. Voir `LICENSE`.
