# Référentiel 1 : l’écriture qui fait IA

Référentiel des signes qui font qu’un texte français « sonne IA », pour écrire et relire tout texte destiné à des lecteurs français. Établi d’abord pour les textes de murmurapp.fr (un site de bricolage et de rénovation), d’où les exemples tirés des travaux ; les signes valent pour tout sujet. Fusion de deux recherches sourcées, l’une sur des sources anglaises, l’autre sur des sources françaises, menées le 6 décembre 2026. Les liens sont ceux que ces recherches ont ouverts, rien de plus.

## En bref

1. Un texte « fait IA » quand il aligne des formules toutes faites, des phrases de même longueur et des promesses sans fait précis.
2. Aucun signe pris seul ne prouve qu’une IA a écrit : c’est leur accumulation dans un même passage qui doit alerter.
3. Les signes les plus sûrs touchent le fond : pas de chiffre, pas de nom, pas d’avis, des sources vagues ou inventées.
4. Viennent ensuite des tournures qui reviennent en série : « ce n’est pas X, c’est Y », « il est important de noter », « en conclusion », les listes de trois.
5. Certains signes repérés en anglais ne valent pas en français : nos guillemets « » et nos apostrophes courbes sont la norme, pas un indice.
6. Le remède n’est pas de bannir une liste de mots, mais de remettre un fait, un avis et la voix de quelqu’un qui connaît le chantier.

## Les 12 signes à retenir en priorité

| N° | Signe | Ce qu’on voit |
| --- | --- | --- |
| E73 | Aucun détail concret | ni chiffre, ni lieu, ni geste : la phrase vaudrait pour n’importe quel sujet |
| E31 | « Ce n’est pas X, c’est Y » | une idée que personne n’a avancée, niée pour en grossir une autre |
| E21 | Ouverture d’époque | « À l’heure où… », « Dans un monde en constante évolution… » |
| E22 | « Il est important de noter que » | le texte annonce le point au lieu de le dire |
| E23 | Connecteurs en série | « De plus », « Par ailleurs », « En outre » en tête de chaque phrase |
| E1 | Adjectifs d’importance | « crucial », « essentiel », « primordial » toutes les trois phrases |
| E32 | Queue de phrase en « -ant » | « …, témoignant de l’essor des matériaux biosourcés » |
| E24 | Conclusion qui résume | « En somme, bien isoler sa maison est essentiel » |
| E57 | Rythme métronome | phrases et paragraphes tous de la même longueur |
| E64 | Ton neutre, aucun avis | « Chaque solution a ses avantages et ses inconvénients » |
| E74 | Autorité vague | « Les experts recommandent… », sans nom ni lien |
| E75 | Chiffres et références inventés | une norme, un pourcentage ou un témoignage que personne ne peut vérifier |

Deux signes sont plus probants encore, mais rares dans un texte relu : les restes de conversation avec le chatbot (E19) et les traces techniques ou crochets à compléter (E20). Quand ils sont là, le texte n’a pas été relu.

## Comment lire ce référentiel

**Fiabilité**, pour chaque signe :

- **fort** : appuyé par une mesure sur un grand nombre de textes, ou par au moins cinq sources indépendantes qui concordent ;
- **moyen** : plusieurs praticiens d’accord, sans mesure ;
- **faible** : une seule source, ou signe contesté.

Les mesures chiffrées viennent presque toutes de textes anglais. Quand un signe n’a été mesuré qu’en anglais, la fiche le précise. Les exemples français tirés de recherches anglaises sont des transpositions, pas des citations.

Quelques mots employés plus bas :

- **corpus** : un grand ensemble de textes qu’on compare, par exemple des millions de résumés d’articles ;
- **ajustement** (ou RLHF) : la phase où un modèle apprend à plaire, en suivant les notes que des humains donnent à ses réponses ;
- **« ×28 »** : le mot apparaît 28 fois plus souvent qu’attendu dans les textes humains comparables.

Le tiret cadratin est noté [tiret] dans les exemples : on ne le reproduit pas ici.

---

## 1. Vocabulaire

### E1. Adjectifs d’importance décrétée

- **Ce que c’est** : « crucial », « essentiel », « fondamental », « primordial » posés pour dire qu’une chose compte, au lieu de montrer pourquoi.
- **Exemple** : « Il est crucial de bien préparer son support avant de peindre. »
- **Réécriture** : « Sur un mur poussiéreux, la peinture accroche mal et finit par cloquer. »
- **Pourquoi ça sonne IA** : le modèle reprend les mots les plus fréquents des blogs et de la presse dont il a appris, une sorte de « langue moyenne ».
- **Fiabilité** : **fort**, une dizaine de sources françaises concordantes, et « crucial » figure parmi les mots relevés par les experts de l’étude de Russell en anglais ; c’est la fréquence qui compte (un toutes les trois ou quatre phrases), pas le mot seul.
- **Sources** : [Daria Viktorova][daria], [Flint][flint], [iasignal][iasignal], [Babeleur][babeleur], [Echosciences, G. Desagulier][echo], [mylittlebigweb][mlbw], [Pilote Expertise][pilote], [humanizer-fr][humfr], [BDM, mots][bdmmots], [Russell et al.][russell].

### E2. Grands noms et images usées : paysage, mosaïque, pierre angulaire, au cœur de

- **Ce que c’est** : de grands mots abstraits ou des images figées qui remplacent une relation précise : « paysage », « écosystème », « véritable témoignage de », « pierre angulaire », « au cœur des enjeux ».
- **Exemple** : « Dans le paysage actuel de la rénovation, l’isolation est au cœur des enjeux. »
- **Réécriture** : « Isolez d’abord la toiture, ensuite les murs. »
- **Pourquoi ça sonne IA** : des mots de roman ou de discours plaqués sur un texte pratique ; en anglais, « tapestry » (tapisserie) apparaît 155 fois plus souvent chez GPT-4o que chez des humains.
- **Fiabilité** : **fort**, mesuré en anglais et relevé par cinq sources françaises.
- **Sources** : [Reinhart et al.][reinhart], [Wikipédia EN][wpen], [Tropes][tropes], [Russell et al.][russell], [Pilote Expertise][pilote], [humanizer-fr][humfr], [Falia][falia], [Prompt Inspiration][promptinsp], [Roonaworks][roona].

### E3. Le style nominal : des noms partout, peu de verbes

- **Ce que c’est** : on transforme les actions en noms (« la mise en œuvre de l’optimisation de… ») au lieu d’employer le verbe. Les linguistes appellent cela des **nominalisations**. En français, les textes générés ont plus de noms, de « nous », de « devoir », et moins de verbes, de « être » et de « falloir ».
- **Exemple** : « La mise en œuvre de l’optimisation de la consommation énergétique permet l’amélioration du confort. »
- **Réécriture** : « Si vous chauffez moins de pièces vides, la facture baisse et la maison reste aussi confortable. »
- **Pourquoi ça sonne IA** : les modèles ajustés écrivent 1,5 à 2 fois plus de ces noms abstraits que les humains ; la phrase paraît dense mais ne montre personne faire quoi que ce soit.
- **Fiabilité** : **fort**, mesuré en anglais sur des articles et des dissertations, et en français sur des discours (vœux présidentiels imités par ChatGPT) ; à vérifier pour des textes web.
- **Sources** : [Reinhart et al.][reinhart], [Herbold et al.][herbold], [Labbé, Labbé et Savoy][labbe], [Proactive Academy][proactive].

### E4. Les mots-marqueurs mesurés en anglais (« delve » et sa famille)

- **Ce que c’est** : des verbes et adjectifs de style dont la fréquence a bondi après fin 2022 : « delve » (se pencher sur, plonger dans), « underscore » (souligner), « showcase » (mettre en valeur), « meticulous » (minutieux), « intricate » (complexe), « commendable » (remarquable).
- **Exemple** : « Cet article se penche sur les subtilités de l’enduit à la chaux et souligne le travail minutieux qu’il demande. »
- **Réécriture** : « L’enduit à la chaux se pose en trois couches, avec un temps de séchage entre chacune. »
- **Pourquoi ça sonne IA** : sur 15 millions de résumés scientifiques, « delves » a été multiplié par 28 ; ces mots arrivent souvent en grappe.
- **Fiabilité** : **moyen**, fort sur un grand corpus anglais mais faible pour juger un texte seul ; les listes vieillissent vite, varient d’un modèle à l’autre, et les humains reprennent ces mots à l’oral.
- **Sources** : [Kobak et al.][kobak], [Liang et al.][liang], [Juzek et Ward][juzek], [Reinhart et al.][reinhart], [Wikipédia EN][wpen], [Simon Willison][willison], [Yakura et al.][yakura], [BEA 2025][bea].

### E5. Le verbe « être » évité

- **Ce que c’est** : « s’impose comme », « constitue », « se révèle être », « fait figure de », « se positionne comme », « dispose de » à la place de « est » et « a ».
- **Exemple** : « La laine de bois s’impose comme une solution de choix pour les combles. »
- **Réécriture** : « La laine de bois isole aussi contre la chaleur de l’été. »
- **Pourquoi ça sonne IA** : le modèle remplace le verbe simple par un verbe de réclame, surtout quand il réécrit un texte.
- **Fiabilité** : **moyen**, plusieurs praticiens, recoupé par une mesure française qui montre que ChatGPT emploie moins « être ».
- **Sources** : [Wikipédia EN][wpen], [Tropes][tropes], [humanizer-fr][humfr], [Pilote Expertise][pilote], [Assistouest][assistouest], [Labbé, Labbé et Savoy][labbe].

### E6. Superlatifs invérifiables : incontournable, révolutionnaire, inégalé

- **Ce que c’est** : une promesse sans preuve, typique des textes commerciaux générés.
- **Exemple** : « L’outil incontournable pour réussir vos travaux. »
- **Réécriture** : « Il calcule la colle et le joint qu’il vous faut pour votre surface. »
- **Pourquoi ça sonne IA** : le modèle choisit le mot que la majorité des pages du même sujet emploient déjà, si bien que toutes les pages finissent par se ressembler.
- **Fiabilité** : **moyen**, cinq praticiens, mais la publicité humaine use des mêmes mots depuis toujours.
- **Sources** : [Ampliris][ampliris], [WeMakeHub][wemake], [Daria Viktorova][daria], [Flint][flint], [Proactive Academy][proactive], [Adebayo][adebayo].

### E7. Mots de brochure : solutions, sur mesure, fluide, intuitif, innovant, niché au cœur de

- **Ce que c’est** : vocabulaire de plaquette commerciale ou de dépliant touristique, interchangeable d’une entreprise à l’autre : « solutions », « expertise », « sur mesure », « robuste », « intuitif », « fluide », « de nouvelle génération », « valeur ajoutée », « cadre exceptionnel ».
- **Exemple** : « Des solutions sur mesure, dans un cadre exceptionnel, au cœur de votre projet. »
- **Réécriture** : « On adapte le devis à vos murs : hauteur, état, accès. »
- **Pourquoi ça sonne IA** : ces adjectifs allongent la phrase sans rien prouver, et c’est le registre par défaut du modèle quand rien de précis ne lui est donné.
- **Fiabilité** : **moyen**, plusieurs praticiens en français et en anglais, sans mesure ; le registre touristique (« niché », « vibrant ») recule depuis 2024.
- **Sources** : [Falia][falia], [Pilote Expertise][pilote], [WeMakeHub][wemake], [ia-top][iatop], [Adebayo][adebayo], [ScanSlop][scanslop], [DEV][devto], [Tropes][tropes], [Wikipédia EN][wpen].

### E8. Verbes valises : optimiser, tirer parti, booster, libérer le potentiel

- **Ce que c’est** : des verbes vagues ou gonflés qui conviennent à n’importe quel objet et cachent ce que le lecteur fait vraiment.
- **Exemple** : « Cet outil vous permet d’optimiser votre chantier et de libérer tout son potentiel. »
- **Réécriture** : « Cet outil vous évite d’acheter deux fois trop de carrelage. »
- **Pourquoi ça sonne IA** : test simple : remplacez le verbe par un autre verbe vague ; si le sens ne bouge pas, il ne disait rien.
- **Fiabilité** : **moyen**, praticiens d’accord, aucune mesure.
- **Sources** : [iasignal][iasignal], [ia-top][iatop], [WeMakeHub][wemake], [Adebayo][adebayo].

### E9. Les périphrases « permettre de », « mettre en place », « mettre en œuvre »

- **Ce que c’est** : un verbe d’action remplacé par une tournure générique plus longue.
- **Exemple** : « Cette méthode permet de réduire le temps de séchage. »
- **Réécriture** : « Cette méthode réduit le temps de séchage. »
- **Pourquoi ça sonne IA** : ces tournures sont très fréquentes dans la presse et les textes administratifs dont le modèle a appris, donc choisies par défaut.
- **Fiabilité** : **moyen**, quatre praticiens ; la prose administrative humaine fait pareil.
- **Sources** : [Daria Viktorova][daria], [Pilote Expertise][pilote], [humanizer-fr][humfr], [mylittlebigweb][mlbw].

### E10. Verbes de commentaire : mettre en lumière, souligner, témoigner de, s’inscrire dans

- **Ce que c’est** : des verbes qui commentent un fait au lieu de le donner.
- **Exemple** : « Ce chantier met en lumière l’importance de la ventilation. »
- **Réécriture** : « Sans ventilation, la salle de bain a moisi en un hiver. »
- **Pourquoi ça sonne IA** : le texte dit qu’une chose est importante au lieu de montrer ce qui arrive ; « underscore » (souligner) fait partie des mots les plus en excès en anglais.
- **Fiabilité** : **moyen**, trois praticiens français, appuyés par la mesure anglaise sur « underscore ».
- **Sources** : [humanizer-fr][humfr], [Assistouest][assistouest], [Pilote Expertise][pilote], [Kobak et al.][kobak].

### E11. « Véritable » devant un nom

- **Ce que c’est** : « véritable » posé devant un nom pour le gonfler : « un véritable atout », « un véritable partenaire ».
- **Exemple** : « Ce parquet est un véritable atout pour votre salle de bain. »
- **Réécriture** : « Ce parquet supporte les éclaboussures d’une salle de bain. »
- **Pourquoi ça sonne IA** : le mot remplace la preuve ; il revient chez le modèle comme un réflexe.
- **Fiabilité** : **moyen**, cinq praticiens, sans mesure.
- **Sources** : [Roonaworks][roona], [Ampliris][ampliris], [humanizer-fr][humfr], [Pilote Expertise][pilote], [ia-top][iatop].

### E12. Adverbes qui font sérieux : profondément, véritablement, tout simplement

- **Ce que c’est** : des adverbes d’intensité ou de sincérité qui donnent du poids à une phrase banale : « profondément », « fondamentalement », « sincèrement », « vraiment », « tout simplement ».
- **Exemple** : « Un conseil qui marche vraiment, tout simplement. »
- **Réécriture** : « Posez le premier rang au cordeau, le reste suit droit. »
- **Pourquoi ça sonne IA** : effet de profondeur sans contenu.
- **Fiabilité** : **moyen**, plusieurs praticiens anglophones, aucune mesure.
- **Sources** : [Tropes][tropes], [Hacker News][hn], [Max Read][maxread].

### E13. Locutions toutes faites repérées par comptage

- **Ce que c’est** : des expressions ordinaires prises une à une, mais bien plus fréquentes dans les textes générés : « jouer un rôle clé », « apporter un éclairage précieux », « laisser une empreinte indélébile », « à l’ère du numérique ».
- **Exemple** : « Le choix de l’isolant joue un rôle clé dans la réussite de votre projet. »
- **Réécriture** : « Comparez les isolants sur leur résistance thermique, la lettre R indiquée sur l’emballage : plus elle est haute, mieux ça isole. »
- **Pourquoi ça sonne IA** : des millions de textes générés, comparés à des textes humains du même sujet, montrent ces expressions 2 à 200 fois plus souvent.
- **Fiabilité** : **moyen**, mesuré en anglais, mais les listes marchent pour ChatGPT et tombent près du hasard sur Claude.
- **Sources** : [GPTZero, vocabulaire][gptzvoc], [BEA 2025][bea], [Wikipédia EN][wpen].

### E14. Le même objet renommé à chaque phrase

- **Ce que c’est** : pour ne pas répéter un mot, le texte change de nom à chaque phrase : « la chape… ce revêtement… cette couche… ce support ».
- **Exemple** : « Coulez la chape. Laissez sécher ce revêtement. Poncez ensuite cette couche avant de traiter le support. »
- **Réécriture** : « Coulez la chape, laissez-la sécher, puis poncez-la. »
- **Pourquoi ça sonne IA** : le modèle évite la répétition par principe ; dans un texte technique, le lecteur croit qu’il y a plusieurs objets.
- **Fiabilité** : **moyen**, plusieurs sources, mais les auteurs dont le français n’est pas la langue maternelle évitent aussi la répétition.
- **Sources** : [Wikipédia EN][wpen], [Tropes][tropes], [no-ai-slop][noslop], [Daria Viktorova][daria], [humanizer-fr][humfr], [Pilote Expertise][pilote].

### E15. Calques de l’anglais : faire du sens, adresser, supporter, éventuellement, impact

- **Ce que c’est** : des mots français pris au sens anglais : « faire du sens » (*make sense*), « adresser un problème » (*address*), « supporter » pour accepter un format, « éventuellement » pour finalement, « digital » pour numérique, « impact » pour effet, « au final ».
- **Exemple** : « L’appli supporte les plans 3D, ce qui fait du sens et aura éventuellement un impact sur vos coûts. »
- **Réécriture** : « L’appli lit les plans 3D ; à terme, vous achetez moins de matériaux en trop. »
- **Pourquoi ça sonne IA** : le modèle a d’abord appris en anglais, avec des correcteurs souvent non francophones.
- **Fiabilité** : **moyen**, les calques sont bien établis (OQLF), mais leur lien avec l’IA est moins documenté que leur lien avec la traduction automatique.
- **Sources** : [OQLF, faire du sens][oqlfsens], [OQLF, adresser][oqlfadr], [OQLF, impact][oqlfimpact], [OQLF, emprunts sémantiques][oqlfsem], [Daria Viktorova][daria], [Proactive Academy][proactive], [humanizer-fr][humfr], [Wikipédia FR][wpfr].

### E16. Quantités vagues

- **Ce que c’est** : « de nombreux », « généralement », « divers », sans aucun chiffre.
- **Exemple** : « De nombreux propriétaires rencontrent généralement ce problème. »
- **Réécriture** : « C’est la question qu’on nous pose le plus en hiver. » (si c’est vrai)
- **Pourquoi ça sonne IA** : le modèle n’a pas de chiffre, il remplit avec une quantité floue.
- **Fiabilité** : **faible**, une seule source.
- **Sources** : [Echosciences, G. Desagulier][echo].

### E17. Lexique lyrique et sensations prêtées aux idées

- **Ce que c’est** : des images d’ambiance (« suspendu », « murmuré », « vibrant », « l’écho des anciens murs ») et des sensations collées à des idées.
- **Exemple** : « Votre maison murmure son histoire, comme une promesse suspendue. »
- **Réécriture** : « Sous le papier peint, on a trouvé un enduit à la chaux d’origine. »
- **Pourquoi ça sonne IA** : le modèle associe des mots sans rien avoir vu ni senti, et empile les images.
- **Fiabilité** : **faible** pour un site pratique, le signe vaut surtout pour la fiction ; les listes de mots ont été mesurées en anglais puis traduites.
- **Sources** : [Max Read][maxread], [Tropes][tropes], [Loumina][loumina], [BDM, mots][bdmmots], [JDN][jdn].

### E18. « Pourquoi X compte »

- **Ce que c’est** : calque de *why X matters* ou *this matters*.
- **Exemple** : « Pourquoi l’étanchéité compte. »
- **Réécriture** : « Une douche mal étanchée peut abîmer le plancher en dessous. »
- **Pourquoi ça sonne IA** : tic mesuré chez Claude Opus 5.5, 116 et 92 fois plus fréquent que chez les humains, en anglais.
- **Fiabilité** : **faible** en français, la mesure porte sur l’anglais.
- **Sources** : [Brief IA][briefia], [Clubic][clubic].

---

## 2. Formules toutes faites

### E19. Restes de conversation avec le chatbot

- **Ce que c’est** : des phrases adressées à la personne qui parlait au chatbot, collées telles quelles : « J’espère que cela vous aide ! », « Souhaitez-vous que je… », « Voici une proposition de texte : », « En tant que modèle de langage », « À la date de ma dernière mise à jour ».
- **Exemple** : « À ma connaissance, à la date de ma dernière mise à jour, la réglementation sur les garde-corps… »
- **Réécriture** : citer le texte en vigueur et sa date, ou ne rien dire.
- **Pourquoi ça sonne IA** : c’est un copier-coller sans relecture.
- **Fiabilité** : **fort**, quasi une preuve quand c’est présent, mais de plus en plus rare : les refus types ont disparu des modèles récents.
- **Sources** : [Wikipédia EN][wpen], [Radio-Canada][radiocan], [Next][next], [humanizer-fr][humfr].

### E20. Traces techniques et champs à compléter

- **Ce que c’est** : des crochets laissés vides, des marqueurs internes ou des paramètres dans les liens : « [Nom de votre entreprise] », « XX € », « contentReference[oaicite:1] », liens qui finissent par « utm_source=chatgpt.com ».
- **Exemple** : « Contactez [Votre nom] au [numéro] pour un devis à XX €. »
- **Réécriture** : compléter, ou supprimer.
- **Pourquoi ça sonne IA** : le modèle produit un gabarit et personne ne le relit ; « utm_source=chatgpt.com » prouve que ChatGPT a touché le lien, pas forcément qu’il a écrit le texte.
- **Fiabilité** : **fort**, le signe le plus net qu’aucun humain n’a relu la page.
- **Sources** : [Wikipédia EN][wpen], [Wikipédia FR][wpfr], [ScanSlop][scanslop], [ia-top][iatop], [Radio-Canada][radiocan].

### E21. L’ouverture d’époque

- **Ce que c’est** : une première phrase qui situe le sujet dans « le monde d’aujourd’hui » avant de dire quoi que ce soit : « À l’heure où… », « De nos jours… », « À l’ère de… », « Dans un monde en constante évolution… ».
- **Exemple** : « Dans un monde en constante évolution, la rénovation énergétique est devenue un enjeu majeur. »
- **Réécriture** : commencer par la phrase suivante, ou par un fait : « Isoler les combles coûte en général bien moins cher qu’isoler les murs. »
- **Pourquoi ça sonne IA** : ouverture par défaut, presque identique d’un texte généré à l’autre ; test : supprimer la première phrase de chaque section, le texte ne perd rien.
- **Fiabilité** : **fort**, une dizaine de sources françaises et des études anglaises qui la relèvent.
- **Sources** : [Flint][flint], [Ampliris][ampliris], [Babeleur][babeleur], [iasignal][iasignal], [BDM, mots][bdmmots], [CNFN][cnfn], [WeMakeHub][wemake], [Pilote Expertise][pilote], [Proactive Academy][proactive], [humanizer-fr][humfr], [Russell et al.][russell], [Herbold et al.][herbold], [ScanSlop][scanslop], [GPTZero, vocabulaire][gptzvoc].

### E22. « Il est important de noter que »

- **Ce que c’est** : une amorce qui annonce le point au lieu de l’énoncer : « Il convient de souligner que », « Il est essentiel de noter que ».
- **Exemple** : « Il est important de noter que le béton cellulaire craint l’eau. »
- **Réécriture** : « Le béton cellulaire craint l’eau. »
- **Pourquoi ça sonne IA** : héritage des mises en garde didactiques des premiers chatbots ; la phrase garde le même sens une fois l’amorce coupée.
- **Fiabilité** : **fort**, huit sources françaises et le guide de Wikipédia anglaise.
- **Sources** : [Daria Viktorova][daria], [iasignal][iasignal], [Ampliris][ampliris], [BDM, mots][bdmmots], [JDN][jdn], [Prompt Inspiration][promptinsp], [humanizer-fr][humfr], [Tablette Tactile][tablette], [Wikipédia EN][wpen], [Tropes][tropes].

### E23. Connecteurs de dissertation en série

- **Ce que c’est** : « En outre », « Par ailleurs », « De plus », « En effet », « Ainsi », « Force est de constater », « Dans cette optique » posés en tête de presque chaque phrase ou paragraphe.
- **Exemple** : « Par ailleurs, il convient de vérifier l’humidité. En outre, le support doit être sain. De plus, … »
- **Réécriture** : « Vérifiez aussi l’humidité du mur. » Ou des liens qui font vraiment tourner l’idée : « or », « sauf que », « par contre ».
- **Pourquoi ça sonne IA** : le modèle balise chaque idée ; les connecteurs empilent au lieu de relier.
- **Fiabilité** : **fort**, neuf sources françaises ; un connecteur isolé ne signe rien, c’est la série.
- **Sources** : [Daria Viktorova][daria], [iasignal][iasignal], [Ampliris][ampliris], [humanizer-fr][humfr], [Assistouest][assistouest], [mylittlebigweb][mlbw], [Pilote Expertise][pilote], [Next][next], [JDN][jdn], [Wikipédia EN][wpen], [Tropes][tropes].

### E24. La conclusion qui résume : « En conclusion », « En somme », « Vous l’aurez compris »

- **Ce que c’est** : un dernier paragraphe qui répète l’introduction, souvent prolongé d’une ouverture vague sur l’avenir ; parfois un petit résumé à la fin de chaque section.
- **Exemple** : « En somme, bien isoler sa maison est essentiel pour un avenir plus durable. »
- **Réécriture** : finir sur l’action à mener : « Avant de signer, demandez au poseur l’épaisseur prévue et la résistance thermique de l’isolant. »
- **Pourquoi ça sonne IA** : le modèle « termine toujours par une conclusion propre », avec la même formule d’un texte à l’autre ; un humain finit souvent plus sec.
- **Fiabilité** : **fort**, dix sources françaises et deux études anglaises.
- **Sources** : [Daria Viktorova][daria], [Flint][flint], [iasignal][iasignal], [Ampliris][ampliris], [Roonaworks][roona], [Wikipédia FR][wpfr], [Prompt Inspiration][promptinsp], [BDM, mots][bdmmots], [mylittlebigweb][mlbw], [ia-top][iatop], [Wikipédia EN][wpen], [Herbold et al.][herbold], [Russell et al.][russell], [Tropes][tropes], [DEV][devto].

### E25. La flatterie d’entrée

- **Ce que c’est** : un compliment avant la réponse, un enthousiasme sans objet : « Excellente question ! », « Absolument ! », « Vous avez tout à fait raison de vous poser la question ».
- **Exemple** : « Excellente question ! Voici tout ce qu’il faut savoir sur le ragréage. »
- **Réécriture** : répondre directement : « Un ragréage se coule sur un sol sec et propre, en une seule fois. »
- **Pourquoi ça sonne IA** : les notes données par les humains pendant l’ajustement favorisent les réponses qui vont dans leur sens ; OpenAI a même retiré en avril 2025 une version de GPT-4o jugée trop flatteuse.
- **Fiabilité** : **fort** pour l’origine (recherches d’Anthropic et d’OpenAI) ; dans un article publié, c’est un reste de conversation, plus rare mais très net.
- **Sources** : [Anthropic][anthropic], [OpenAI, flatterie][oaisyco], [PCWorld][pcworld], [humanizer-fr][humfr], [ia-top][iatop], [Assistouest][assistouest].

### E26. Le texte qui annonce ce qu’il va faire : « Plongeons dans… », « Dans cet article, nous allons voir »

- **Ce que c’est** : le texte parle de lui-même au lieu d’avancer : « Plongeons dans l’univers de… », « Explorons… », « Décortiquons tout cela », « Comme nous l’avons vu… ».
- **Exemple** : « Plongeons ensemble dans l’univers de la peinture à la chaux. Dans cet article, nous allons voir comment la choisir. »
- **Réécriture** : entrer dans le sujet : « La peinture à la chaux se pose sur un mur ancien qui doit respirer. »
- **Pourquoi ça sonne IA** : un reste du ton de conversation, traduit de *let’s dive in* ; il traite le lecteur en débutant.
- **Fiabilité** : **moyen**, beaucoup de sources, mais le classement vient d’outils anglophones, et « delve » a reculé ; la rédaction scolaire et le SEO humain font pareil.
- **Sources** : [BDM, mots][bdmmots], [JDN][jdn], [CNFN][cnfn], [Pilote Expertise][pilote], [Assistouest][assistouest], [humanizer-fr][humfr], [MagicPost][magicpost], [Tropes][tropes], [no-ai-slop][noslop], [Russell et al.][russell].

### E27. La fausse révélation

- **Ce que c’est** : la promesse d’un secret avant un point banal : « Ce que personne ne vous dit », « Et c’est là que ça devient intéressant ».
- **Exemple** : « Ce que personne ne vous dit sur le carrelage : il faut un joint. »
- **Réécriture** : « Laissez un joint entre les carreaux : sans lui, ils finissent par se soulever. »
- **Pourquoi ça sonne IA** : un suspense emprunté aux réseaux sociaux, et une omniscience que rien n’appuie.
- **Fiabilité** : **moyen**, praticiens anglophones, aucune mesure.
- **Sources** : [Tropes][tropes], [no-ai-slop][noslop].

### E28. « N’hésitez pas à… »

- **Ce que c’est** : politesse automatique de fin, vidée de sens.
- **Exemple** : « N’hésitez pas à nous contacter pour toute question. »
- **Réécriture** : « Écrivez-nous, on répond sous 48 h. » (si c’est vrai)
- **Pourquoi ça sonne IA** : le modèle ferme presque chaque texte de la même façon.
- **Fiabilité** : **moyen**, tic cité par six sources, mais formule humaine bien plus ancienne que les IA : elle ne prouve rien seule.
- **Sources** : [Ampliris][ampliris], [iasignal][iasignal], [ia-top][iatop], [WeMakeHub][wemake], [humanizer-fr][humfr], [Assistouest][assistouest].

### E29. « Malgré ces quelques contraintes… »

- **Ce que c’est** : les difficultés sont citées pour être aussitôt balayées par une note positive.
- **Exemple** : « Malgré ces quelques contraintes, le béton ciré reste un choix incontournable. »
- **Réécriture** : « Le béton ciré se raye et se tache ; si vous cuisinez beaucoup, prévoyez un vernis. »
- **Pourquoi ça sonne IA** : formule de clôture optimiste ; le signe est la formule, pas le fait de parler des défauts.
- **Fiabilité** : **moyen**, deux sources anglophones qui concordent.
- **Sources** : [Wikipédia EN][wpen], [Tropes][tropes].

### E30. Formules de mail traduites et clôtures empilées

- **Ce que c’est** : ouverture calquée sur l’anglais et formules de fin en cascade.
- **Exemple** : « J’espère que ce message vous trouve bien. […] N’hésitez pas à revenir vers moi. Je reste à votre entière disposition. Bien cordialement, »
- **Réécriture** : « Bonjour Paul, voici le devis de jeudi. […] Bonne journée, »
- **Pourquoi ça sonne IA** : traduction de *I hope this email finds you well*, et le réflexe de fermer deux fois.
- **Fiabilité** : **faible**, une seule source, même si le calque saute aux yeux.
- **Sources** : [ia-top][iatop].

---

## 3. Structures de phrase

### E31. « Ce n’est pas X, c’est Y » et « Non seulement X, mais aussi Y »

- **Ce que c’est** : nier une idée que personne n’a avancée pour la remplacer par une plus grande. Les rhétoriciens parlent d’**épanorthose** (se corriger pour renchérir).
- **Exemple** : « Ce n’est pas qu’une peinture, c’est une véritable protection pour vos murs. »
- **Réécriture** : « Cette peinture empêche l’humidité de traverser le mur. »
- **Pourquoi ça sonne IA** : la prose publicitaire en est pleine et l’ajustement récompense l’assurance ; mesuré à plus de 100 fois la fréquence humaine chez un modèle OpenAI récent. Trois tournures de ce type dans un passage court sont un fort indice.
- **Fiabilité** : **fort**, le signe le plus cité, des deux côtés, et mesuré ; LinkedIn le vise nommément. Exception : le contraste qui corrige un fait vérifiable reste légitime.
- **Sources** : [Boggia][boggia], [Wikipédia EN][wpen], [Tropes][tropes], [Hacker News][hn], [no-ai-slop][noslop], [Kessler][kessler], [DEV][devto], [Futurism][futurism], [Les Actus du Net][actusnet], [Brief IA][briefia], [humanizer-fr][humfr], [Pilote Expertise][pilote], [Ampliris][ampliris], [iasignal][iasignal], [Daria Viktorova][daria], [Assistouest][assistouest], [ia-top][iatop], [Falia][falia], [MagicPost][magicpost].

### E32. La queue de phrase en « -ant » qui commente

- **Ce que c’est** : un bout de phrase au **participe présent** (la forme en « -ant ») ajouté à la fin pour donner une portée au fait : « soulignant », « témoignant de », « garantissant ainsi », « ouvrant la voie à ».
- **Exemple** : « Le chanvre isole bien, témoignant de l’essor des matériaux biosourcés. »
- **Réécriture** : « Le chanvre isole bien. » Et s’arrêter là.
- **Pourquoi ça sonne IA** : les modèles ajustés en écrivent 2 à 5 fois plus que les humains ; c’est un avis glissé en fin de phrase, sans source.
- **Fiabilité** : **fort**, mesuré en anglais et relevé par cinq sources françaises.
- **Sources** : [Reinhart et al.][reinhart], [Wikipédia EN][wpen], [Tropes][tropes], [no-ai-slop][noslop], [Kessler][kessler], [Daria Viktorova][daria], [humanizer-fr][humfr], [Pilote Expertise][pilote], [Assistouest][assistouest], [Falia][falia].

### E33. La liste de trois par réflexe

- **Ce que c’est** : trois adjectifs, trois bénéfices, trois exemples, même quand deux seulement sont vrais ; en slogan : « Simple, rapide, efficace ».
- **Exemple** : « Une solution pratique, durable et esthétique pour gagner du temps, de l’argent et de la sérénité. »
- **Réécriture** : garder le nombre juste et le prouver : « Rapide : une matinée pour une pièce de 10 m². » (chiffre à vérifier)
- **Pourquoi ça sonne IA** : la triade donne une impression d’analyse complète à un propos mince.
- **Fiabilité** : **moyen**, plus de quinze sources la citent, mais c’est un procédé classique de rhétorique : seul l’automatisme signe.
- **Sources** : [Wikipédia EN][wpen], [Kessler][kessler], [Tropes][tropes], [Russell et al.][russell], [DEV][devto], [Robots Ate My Homework][robots], [Proactive Academy][proactive], [Ampliris][ampliris], [iasignal][iasignal], [Babeleur][babeleur], [humanizer-fr][humfr], [Pilote Expertise][pilote], [Falia][falia], [Assistouest][assistouest], [Roonaworks][roona], [ia-top][iatop].

### E34. La question suivie de sa réponse : « Le résultat ? »

- **Ce que c’est** : le texte se pose une question que personne ne pose et répond aussitôt : « Le problème ? », « La solution ? », « Pourquoi c’est important ? Parce que… ».
- **Exemple** : « Le résultat ? Une maison plus chaude. »
- **Réécriture** : « Depuis l’isolation des combles, le séjour garde deux degrés de plus. » (si c’est mesuré)
- **Pourquoi ça sonne IA** : un procédé de publicité appliqué partout.
- **Fiabilité** : **moyen**, beaucoup de praticiens, une mesure indirecte sur LinkedIn en anglais.
- **Sources** : [Tropes][tropes], [Falia][falia], [Assistouest][assistouest], [Babeleur][babeleur], [Roonaworks][roona], [Proactive Academy][proactive], [MagicPost][magicpost].

### E35. Le deux-points qui ménage le suspense

- **Ce que c’est** : un deux-points qui prépare une chute courte, ou qui annonce une liste : « Le secret : une bonne préparation. »
- **Exemple** : « Le plus beau : il s’adapte à tous les sols. »
- **Réécriture** : « Il se pose sur du carrelage existant, sans le casser. »
- **Pourquoi ça sonne IA** : une mise en scène à la place d’une phrase complète ; le procédé se défend quand il est choisi, pas quand il revient partout.
- **Fiabilité** : **moyen**, plusieurs praticiens, aucune mesure.
- **Sources** : [no-ai-slop][noslop], [DEV][devto], [Robots Ate My Homework][robots], [Ampliris][ampliris].

### E36. La triple négation avant la chute

- **Ce que c’est** : on empile les « pas de » avant le vrai propos.
- **Exemple** : « Pas de stress, pas de mauvaise surprise, juste des travaux réussis. »
- **Réécriture** : « Le prix du devis est ferme : s’il manque du matériau, c’est pour nous. » (si c’est la vraie offre)
- **Pourquoi ça sonne IA** : une tension fabriquée par la négation, cousine de E31.
- **Fiabilité** : **moyen**, deux sources qui concordent.
- **Sources** : [Tropes][tropes], [Wikipédia EN][wpen].

### E37. La maxime de fin et la chute qui « frappe »

- **Ce que c’est** : une phrase courte qui sonne comme une citation, souvent en fin de section : « C’est toute la différence. », « Le plus cher, c’est de refaire. », « Ça change tout. ».
- **Exemple** : « Une bonne rénovation, c’est d’abord une bonne préparation. »
- **Réécriture** : couper, ou dire l’affirmation précise : « Comptez une journée de préparation pour une journée de peinture. » (ordre de grandeur à vérifier)
- **Pourquoi ça sonne IA** : effet de clôture sans information ; quand on demande au modèle d’écrire moins « IA », il remplace ses tirets par ces petites phrases qui cherchent toutes l’effet.
- **Fiabilité** : **moyen**, plusieurs praticiens des deux langues, aucune mesure.
- **Sources** : [Tropes][tropes], [no-ai-slop][noslop], [Robots Ate My Homework][robots], [humanizer-fr][humfr], [Christelle Sérou][serou], [Pilote Expertise][pilote].

### E38. La phrase surchargée

- **Ce que c’est** : plusieurs propositions et plusieurs groupes coordonnés (« A et B », « X, Y et Z ») dans une même phrase.
- **Exemple** : « Une ventilation et une gestion de l’humidité adaptées protègent non seulement la structure et les finitions, mais améliorent aussi le confort et la qualité de l’air. »
- **Réécriture** : « Une maison bien ventilée garde des murs secs. Vous respirez mieux, et la peinture tient plus longtemps. »
- **Pourquoi ça sonne IA** : mesuré : 2,31 propositions par phrase chez ChatGPT-3 contre 1,81 chez les humains.
- **Fiabilité** : **moyen**, mesuré en anglais, mais variable d’un modèle à l’autre.
- **Sources** : [Herbold et al.][herbold], [Reinhart et al.][reinhart], [Russell et al.][russell].

### E39. « Que vous soyez X ou Y »

- **Ce que c’est** : une fausse inclusion de tous les publics.
- **Exemple** : « Que vous soyez bricoleur débutant ou expert confirmé, ce guide est fait pour vous. »
- **Réécriture** : écrire pour un lecteur : « Si vous n’avez jamais posé de carrelage, commencez par une petite pièce. »
- **Pourquoi ça sonne IA** : le modèle ne sait pas pour qui il écrit, il couvre tout le monde ; une source parle de « presque une signature ».
- **Fiabilité** : **moyen**, trois sources, mais formule marketing humaine courante.
- **Sources** : [Roonaworks][roona], [Falia][falia], [CNFN][cnfn].

### E40. Les débuts de phrase répétés

- **Ce que c’est** : plusieurs phrases de suite qui commencent par les mêmes mots : « Cette approche… Cette approche… », « Vous voulez… Vous cherchez… Vous rêvez de… ». Les rhétoriciens parlent d’**anaphore**.
- **Exemple** : « Cette méthode réduit les coûts. Cette méthode simplifie la pose. Cette méthode limite les déchets. »
- **Réécriture** : « Avec cette méthode, la pose va plus vite et vous jetez moins de chutes. »
- **Pourquoi ça sonne IA** : le modèle reprend le gabarit de la phrase précédente.
- **Fiabilité** : **moyen**, trois sources françaises et une anglaise.
- **Sources** : [Daria Viktorova][daria], [humanizer-fr][humfr], [Pilote Expertise][pilote], [Tropes][tropes].

### E41. Répondre à une objection que personne n’a faite

- **Ce que c’est** : le texte se défend contre un reproche absent.
- **Exemple** : « Entendons-nous bien, il ne s’agit pas de tout casser. »
- **Réécriture** : supprimer la défense, dire ce qu’on fait : « On garde le carrelage et on pose par-dessus. »
- **Pourquoi ça sonne IA** : même mécanique que E31 : on invente un adversaire pour avoir quelque chose à corriger.
- **Fiabilité** : **faible**, deux sources.
- **Sources** : [humanizer-fr][humfr], [Falia][falia].

### E42. La fausse étendue : « Des petits travaux aux grandes rénovations »

- **Ce que c’est** : « de X à Y » dont les deux bornes ne sont sur aucune échelle commune, ou qui suggère une ampleur sans la décrire.
- **Exemple** : « De la conception à la réalisation, du rêve à la réalité, nous vous accompagnons. »
- **Réécriture** : nommer les cas réels : « Salle de bain, cuisine, isolation des combles. »
- **Pourquoi ça sonne IA** : un effet d’ampleur sans inventaire.
- **Fiabilité** : **faible**, une source dans chaque langue.
- **Sources** : [Tropes][tropes], [Pilote Expertise][pilote].

### E43. Le recadrage « plutôt que »

- **Ce que c’est** : le texte corrige la façon dont le lecteur devrait comprendre une chose.
- **Exemple** : « Il faut voir ce tableau comme un point de départ plutôt que comme une règle. »
- **Réécriture** : « Ces prix sont ceux de 2026 en Île-de-France ; ailleurs, comptez un peu moins. » (exemple à adapter)
- **Pourquoi ça sonne IA** : tendance récente relevée en 2026 par Wikipédia anglaise.
- **Fiabilité** : **faible**, une source, qui la juge elle-même moins sûre que les autres.
- **Sources** : [Wikipédia EN][wpen].

### E44. Les paires d’adjectifs collés

- **Ce que c’est** : des couples figés de deux qualités.
- **Exemple** : « Un guide clair et précis, simple et efficace. »
- **Réécriture** : un seul adjectif vrai, ou un fait : « Douze étapes, chacune avec sa photo. »
- **Pourquoi ça sonne IA** : le modèle double les qualités par réflexe de rythme.
- **Fiabilité** : **faible**, une source.
- **Sources** : [mylittlebigweb][mlbw].

---

## 4. Ponctuation et typographie

### E45. Le Markdown resté visible

- **Ce que c’est** : astérisques, dièses, « --- » affichés tels quels dans une page publiée.
- **Exemple** : « \*\*Important :\*\* » avec ses astérisques ; « ### Étape 2 » en texte brut.
- **Réécriture** : mettre en forme dans l’outil de publication, ou retirer.
- **Pourquoi ça sonne IA** : le chatbot répond en Markdown (un code de mise en forme) ; collé dans un outil qui ne le lit pas, le code reste visible.
- **Fiabilité** : **fort**, preuve d’un copier-coller depuis un chatbot.
- **Sources** : [Wikipédia EN][wpen], [Wikipédia FR][wpfr], [humanizer-fr][humfr].

### E46. Une majuscule à chaque mot des titres

- **Ce que c’est** : titres et objets de mail écrits à l’anglaise, avec une majuscule à chaque mot.
- **Exemple** : « Réussir Sa Rénovation De Salle De Bain »
- **Réécriture** : « Réussir sa rénovation de salle de bain »
- **Pourquoi ça sonne IA** : un texte « pensé en anglais » puis rendu en français ; c’est aussi une faute en français.
- **Fiabilité** : **fort**, huit sources des deux langues. Seuls les marques et les titres d’œuvres anglais y échappent.
- **Sources** : [Wikipédia FR][wpfr], [Proactive Academy][proactive], [ia-top][iatop], [Falia][falia], [Pilote Expertise][pilote], [humanizer-fr][humfr], [Wikipédia EN][wpen], [Tropes][tropes].

### E47. Le tiret cadratin en incise ou en liant

- **Ce que c’est** : un tiret long pour une incise, une chute ou pour enchaîner deux idées, là où le français met une virgule, des parenthèses ou un deux-points.
- **Exemple** : « Le devis est prêt [tiret] il ne manque que votre accord. »
- **Réécriture** : « Le devis est prêt, il ne manque que votre accord. »
- **Pourquoi ça sonne IA** : les modèles ont appris sur des livres anciens et de la presse riches en tirets ; GPT-4o en mettait environ dix fois plus que GPT-3.5.
- **Fiabilité** : **moyen**, et en recul : signe historique de ChatGPT, mais Claude Opus 5.5 en emploie 99 % de moins qu’Opus 5, et le tiret reste un signe français légitime. Quand on l’interdit, les modèles mettent des virgules et des points en excès à la place. Voir les faux amis.
- **Sources** : [Sean Goedecke][goedecke], [Plagiarism Today][plagtoday], [Wikipédia EN][wpen], [DEV][devto], [Futurism][futurism], [Daria Viktorova][daria], [iasignal][iasignal], [Babeleur][babeleur], [Loumina][loumina], [Wikipédia FR][wpfr], [Ampliris][ampliris], [ia-top][iatop], [Assistouest][assistouest], [Proactive Academy][proactive], [humanizer-fr][humfr], [Siècle Digital][siecle], [BDM, tiret][bdmtiret], [Clubic][clubic], [Brief IA][briefia], [Le Soleil][soleil].

### E48. Le gras partout et les puces à étiquette grasse

- **Ce que c’est** : chaque puce commence par un mot en gras suivi de deux-points, ou du gras dans chaque phrase.
- **Exemple** : « **Durabilité** : un revêtement qui dure. **Esthétique** : un rendu élégant. **Entretien** : un jeu d’enfant. »
- **Réécriture** : « Ce sol se lave à l’eau claire et ne craint pas les chaises. »
- **Pourquoi ça sonne IA** : le format de réponse du chatbot transposé dans un article ; un repère donné : 10 à 15 éléments en gras pour 2 500 mots, pas plus.
- **Fiabilité** : **moyen**, beaucoup de sources, mais gras et listes sont normaux dans bien des documents humains.
- **Sources** : [Wikipédia EN][wpen], [Russell et al.][russell], [Tropes][tropes], [Hacker News][hn], [Wikipédia FR][wpfr], [humanizer-fr][humfr], [Assistouest][assistouest], [ia-top][iatop], [Falia][falia].

### E49. Les émojis en titres et en puces

- **Ce que c’est** : ✅ ❌ 🚀 💡 en tête de puces, de titres ou de cartes.
- **Exemple** : « ✅ Devis gratuit ✅ Sans engagement 🚀 Résultat garanti »
- **Réécriture** : « Le devis est gratuit, vous n’êtes engagé qu’à la signature. »
- **Pourquoi ça sonne IA** : réflexe des premiers modèles, repris par les gabarits de pages générées.
- **Fiabilité** : **moyen**, signe plus net sur les anciens modèles ; sur LinkedIn, c’est aussi une convention humaine.
- **Sources** : [Wikipédia EN][wpen], [Futurism][futurism], [ScanSlop][scanslop], [ia-top][iatop], [Falia][falia], [Proactive Academy][proactive], [humanizer-fr][humfr].

### E50. La virgule avant « et » dans une énumération

- **Ce que c’est** : une virgule avant le dernier « et » d’une liste, à l’anglaise.
- **Exemple** : « Poncez, dépoussiérez, et appliquez la sous-couche. »
- **Réécriture** : « Poncez, dépoussiérez et appliquez la sous-couche. »
- **Pourquoi ça sonne IA** : influence de l’anglais, où cette virgule est courante.
- **Fiabilité** : **faible**, deux sources.
- **Sources** : [Daria Viktorova][daria], [Babeleur][babeleur].

### E51. Le point-virgule de dissertation

- **Ce que c’est** : des points-virgules en série dans un texte grand public.
- **Exemple** : « Le plâtre sèche vite ; il se ponce facilement ; il se peint dès le lendemain. »
- **Réécriture** : « Le plâtre sèche vite et se ponce sans peine. Vous pouvez peindre le lendemain. »
- **Pourquoi ça sonne IA** : ponctuation « académique » que peu de gens tapent sur un site.
- **Fiabilité** : **faible**, une source.
- **Sources** : [iasignal][iasignal].

### E52. Les guillemets droits ou anglais

- **Ce que c’est** : "mot" ou “mot” au lieu de « mot », parfois mélangés dans le même texte.
- **Exemple** : Le "petit plus" de cette peinture.
- **Réécriture** : Le « petit plus » de cette peinture.
- **Pourquoi ça sonne IA** : sortie collée sans relecture, typographie anglaise.
- **Fiabilité** : **faible** et contesté : une source soutient l’inverse (ChatGPT produit des « » quand l’humain tape des guillemets droits) ; beaucoup d’humains tapent des guillemets droits.
- **Sources** : [Proactive Academy][proactive], [Ampliris][ampliris], [humanizer-fr][humfr], [Prompt Inspiration][promptinsp].

### E53. Espaces avant la ponctuation : absentes, ou trop parfaites

- **Ce que c’est** : soit pas d’espace avant « : ; ? ! » (norme anglaise), soit une typographie impeccable partout (espaces insécables, « É », « œ », points de suspension en un seul caractère) que peu d’humains tapent à la main.
- **Exemple** : « Isolation: par où commencer? »
- **Réécriture** : appliquer la norme française partout, de façon homogène.
- **Pourquoi ça sonne IA** : la typographie anglaise passe dans les sorties ; à l’inverse, un modèle bien réglé est plus régulier qu’un humain au clavier.
- **Fiabilité** : **faible** dans les deux sens : les correcteurs (Word, Antidote) posent ces espaces tout seuls, et la norme québécoise n’en met pas avant « ; ? ! ».
- **Sources** : [Proactive Academy][proactive], [Falia][falia], [Prompt Inspiration][promptinsp], [mylittlebigweb][mlbw].

### E54. Les apostrophes mélangées

- **Ce que c’est** : apostrophes droites et courbes mélangées dans un même texte.
- **Exemple** : « l'enduit » puis « l’enduit » deux lignes plus bas.
- **Réécriture** : l’apostrophe courbe partout.
- **Pourquoi ça sonne IA** : des morceaux générés collés à du texte tapé ; c’est un signe d’assemblage, pas forcément d’IA.
- **Fiabilité** : **faible**, deux sources.
- **Sources** : [Wikipédia FR][wpfr], [Ampliris][ampliris].

### E55. Les flèches et symboles décoratifs

- **Ce que c’est** : des caractères que personne ne tape au clavier, surtout les flèches.
- **Exemple** : « Préparation → Pose → Finition »
- **Réécriture** : « Préparez le mur, posez, puis faites les finitions. »
- **Pourquoi ça sonne IA** : le modèle les produit sans effort, un humain rarement.
- **Fiabilité** : **faible**, pour les flèches seulement.
- **Sources** : [Tropes][tropes], [Wikipédia EN][wpen].

### E56. Le texte sans la moindre aspérité

- **Ce que c’est** : aucune coquille, aucune parenthèse, aucune tournure parlée ; ou au contraire des passages parfaits qui alternent avec des passages fautifs (texte assemblé).
- **Exemple** : un guide de 2 000 mots sans une faute ni une phrase qu’on dirait au téléphone.
- **Réécriture** : garder la voix de l’auteur, ses mots à lui, ses parenthèses.
- **Pourquoi ça sonne IA** : la prose humaine mélange tirets, parenthèses et petites fautes.
- **Fiabilité** : **faible** : un texte relu par un correcteur ou écrit par un professionnel est aussi propre, et Wikipédia anglaise juge la grammaire parfaite non fiable.
- **Sources** : [Russell et al.][russell], [Wikipédia EN][wpen], [CNFN][cnfn], [Roonaworks][roona], [mylittlebigweb][mlbw], [Wikipédia FR][wpfr].

---

## 5. Rythme et forme

### E57. Le rythme métronome

- **Ce que c’est** : des phrases de longueur proche (15 à 20 mots), des paragraphes égaux, des sections toutes de la même taille.
- **Exemple** : quatre paragraphes de trois phrases de 18 mots chacune.
- **Réécriture** : laisser une phrase longue quand l’idée l’est, une phrase de trois mots quand elle tranche.
- **Pourquoi ça sonne IA** : un modèle écrit à un niveau constant, un humain varie ; selon Graphite, la longueur uniforme des phrases est l’écart le plus durable entre modèles et humains.
- **Fiabilité** : **fort**, huit sources françaises et une mesure sur du français (phrases « trop standardisées ») ; le signe est l’uniformité, pas la longueur.
- **Sources** : [Ampliris][ampliris], [Roonaworks][roona], [CNFN][cnfn], [Proactive Academy][proactive], [Assistouest][assistouest], [Pilote Expertise][pilote], [Prompt Inspiration][promptinsp], [Labbé, Labbé et Savoy][labbe], [Brief IA][briefia], [GPTZero, burstiness][gptzburst], [Russell et al.][russell], [Herbold et al.][herbold], [Robots Ate My Homework][robots], [Daria Viktorova][daria].

### E58. Le plan gabarit : intertitres partout, même schéma à chaque section

- **Ce que c’est** : un intertitre à chaque paragraphe, des sections qui suivent toutes le même moule (description, avantages, limites, prix), des intertitres en question en série, des sections « Les défis à relever », « Perspectives », « Pourquoi c’est important », et une dernière section « Conclusion ».
- **Exemple** : cinq isolants traités chacun en « Avantages / Inconvénients / Prix », puis « Conclusion ».
- **Réécriture** : partir de la décision du lecteur ; traiter à fond ce qui compte, le reste en deux lignes ; un intertitre qui donne l’information (« L’enduit à la chaux laisse respirer les murs anciens »).
- **Pourquoi ça sonne IA** : le gabarit de réponse du chatbot appliqué à un article.
- **Fiabilité** : **moyen**, beaucoup de sources, mais un comparatif humain bien fait a aussi un plan régulier, et les titres en question sont une pratique SEO humaine.
- **Sources** : [Wikipédia EN][wpen], [Tropes][tropes], [Hacker News][hn], [Herbold et al.][herbold], [CNFN][cnfn], [Wikipédia FR][wpfr], [Roonaworks][roona], [Proactive Academy][proactive].

### E59. Des listes à puces là où il faudrait un raisonnement

- **Ce que c’est** : des puces et des tableaux pour des idées qui demandent à être reliées ; puces toutes de même forme et de même longueur.
- **Exemple** : cinq puces de six mots, toutes commençant par un infinitif, pour expliquer pourquoi un mur est humide.
- **Réécriture** : un paragraphe qui relie la cause et le remède ; des puces seulement pour de vraies étapes.
- **Pourquoi ça sonne IA** : le format par défaut du chatbot.
- **Fiabilité** : **moyen**, cinq sources ; la documentation technique et les fiches pratiques humaines sont aussi en listes.
- **Sources** : [Wikipédia FR][wpfr], [Proactive Academy][proactive], [Assistouest][assistouest], [Ampliris][ampliris], [Echosciences, G. Desagulier][echo].

### E60. Les phrases d’un mot pour marteler

- **Ce que c’est** : une suite de phrases très courtes pour faire de l’effet.
- **Exemple** : « Simple. Rapide. Efficace. » ; « Et c’est tout. Vraiment tout. »
- **Réécriture** : « La pose prend une matinée et ne demande qu’une spatule. »
- **Pourquoi ça sonne IA** : un rythme d’affiche appliqué à tout le texte ; en français, ce staccato tombe d’autant plus à plat qu’il n’est pas idiomatique.
- **Fiabilité** : **moyen**, deux sources de praticiens qui concordent.
- **Sources** : [Tropes][tropes], [no-ai-slop][noslop].

### E61. Le nombre annoncé

- **Ce que c’est** : le texte annonce combien d’éléments il va donner avant de les dérouler.
- **Exemple** : « Trois raisons à cela : la vitesse, le coût, la fiabilité. » ; « Plusieurs options s’offrent à vous : »
- **Réécriture** : entrer par le premier élément : « C’est plus rapide, et moins cher. »
- **Pourquoi ça sonne IA** : un plan visible qui remplace la phrase.
- **Fiabilité** : **faible**, une source par langue.
- **Sources** : [Tropes][tropes], [Ampliris][ampliris].

### E62. Une seule idée délayée

- **Ce que c’est** : la même idée reformulée plusieurs fois pour paraître complète.
- **Exemple** : trois paragraphes qui disent tous « bien préparer le support est essentiel ».
- **Réécriture** : le dire une fois, avec le geste : « Lessivez, rincez, laissez sécher 24 h. »
- **Pourquoi ça sonne IA** : la longueur sert à faire sérieux.
- **Fiabilité** : **faible**, signe peu documenté.
- **Sources** : [Tropes][tropes], [Wikipédia EN][wpen].

---

## 6. Ton

### E63. L’importance gonflée

- **Ce que c’est** : chaque sujet est rattaché à un enjeu plus grand, un tournant, un héritage : « marque un tournant », « ouvre la voie à », « s’inscrit dans une démarche globale ».
- **Exemple** : « Cette nouvelle colle marque un tournant pour les carreleurs. »
- **Réécriture** : « Cette colle laisse plus de temps pour ajuster les carreaux avant de prendre. »
- **Pourquoi ça sonne IA** : le modèle remplace les faits précis par un langage général et positif, une « régression vers la moyenne ».
- **Fiabilité** : **fort**, sources nombreuses et concordantes des deux langues.
- **Sources** : [Wikipédia EN][wpen], [no-ai-slop][noslop], [Tropes][tropes], [Russell et al.][russell], [Wikipédia FR][wpfr], [humanizer-fr][humfr], [Pilote Expertise][pilote].

### E64. Le ton neutre qui ne tranche jamais

- **Ce que c’est** : le texte présente tous les angles, reste poliment consensuel, sans émotion ni position : de la « langue de bois ».
- **Exemple** : « Chaque solution présente des avantages et des inconvénients : tout dépend de vos besoins. »
- **Réécriture** : « Dans une maison d’avant 1948, évitez les plaques de plâtre collées sur les murs : un enduit chaux-chanvre laisse le mur sécher. »
- **Pourquoi ça sonne IA** : c’est « le style de beaucoup de monde, donc de personne » ; la voix lisse vient aussi de l’entraînement commercial et de sécurité.
- **Fiabilité** : **fort**, six sources françaises et l’étude de Russell.
- **Sources** : [Wikipédia FR][wpfr], [CNFN][cnfn], [Roonaworks][roona], [Ampliris][ampliris], [mylittlebigweb][mlbw], [Echosciences, G. Desagulier][echo], [Russell et al.][russell], [Max Read][maxread], [Hacker News][hn].

### E65. Aucun « à mon avis », aucun « en général »

- **Ce que c’est** : pas de marque d’opinion ni de nuance rattachée à quelqu’un : ni « je pense », ni « dans la plupart des chantiers », ni « en général ». Tout est affirmé de façon impersonnelle.
- **Exemple** : un conseil de choix de peinture sans un seul « le plus souvent » ni « je partirais plutôt sur ».
- **Réécriture** : « Sur un mur de cuisine, on part en général sur une peinture satinée : elle se lessive mieux. »
- **Pourquoi ça sonne IA** : mesuré : 0,06 marque de nuance pour 100 mots chez les humains, 0,02 chez ChatGPT-3 et 0,00 chez ChatGPT-4.
- **Fiabilité** : **fort**, mesuré sur des dissertations anglaises ; à pondérer selon le genre de texte.
- **Sources** : [Herbold et al.][herbold], [Russell et al.][russell], [Wikipédia EN][wpen].

### E66. Les précautions empilées

- **Ce que c’est** : plusieurs réserves dans une même phrase.
- **Exemple** : « Il pourrait être intéressant d’envisager éventuellement une sous-couche. »
- **Réécriture** : « Sur un mur neuf, mettez une sous-couche. »
- **Pourquoi ça sonne IA** : prudence de principe ; l’étude Graphite en relève aussi chez les modèles OpenAI récents.
- **Fiabilité** : **moyen**, trois praticiens et une mesure en anglais.
- **Sources** : [ia-top][iatop], [humanizer-fr][humfr], [Daria Viktorova][daria], [Brief IA][briefia].

### E67. « Peu d’informations sont disponibles »

- **Ce que c’est** : des réserves sur l’état des sources, souvent pour masquer un vide.
- **Exemple** : « D’après les informations disponibles, cette technique serait peu répandue. »
- **Réécriture** : dire ce qu’on sait et d’où on le tient, ou couper.
- **Pourquoi ça sonne IA** : le modèle ne sait pas et le dit de façon vague.
- **Fiabilité** : **moyen**, relevé par le guide de Wikipédia anglaise.
- **Sources** : [Wikipédia EN][wpen].

### E68. Le registre trop soutenu

- **Ce que c’est** : aucune tournure familière, des formules impersonnelles là où un humain donnerait un conseil.
- **Exemple** : « Il est déconseillé de poncer sans masque. »
- **Réécriture** : « Ne poncez jamais sans masque. »
- **Pourquoi ça sonne IA** : les humains emploient « juste », « vraiment », des mots du quotidien.
- **Fiabilité** : **faible** : les modèles récents écrivent plus familier, et un expert qui se fiait à ce signe a raté presque tous les textes d’un modèle récent.
- **Sources** : [Russell et al.][russell], [Reinhart et al.][reinhart].

### E69. La connivence forcée

- **Ce que c’est** : passage soudain au « on » ou au « vous » complice.
- **Exemple** : « On est tous passés par là. » ; « Votre premier réflexe sera sans doute de… »
- **Réécriture** : décrire la situation : « Quand l’eau perle sous l’évier, coupez d’abord l’arrivée. »
- **Pourquoi ça sonne IA** : proximité jouée, sans expérience derrière.
- **Fiabilité** : **faible**, praticiens anglophones seulement.
- **Sources** : [Tropes][tropes], [Hacker News][hn].

### E70. « Imaginez… » et les analogies qui simplifient trop

- **Ce que c’est** : « Imaginez un monde où… », « C’est un peu comme… », « Voyez cela comme… », et les images de voyage, de boussole, de socle, d’iceberg.
- **Exemple** : « Imaginez votre maison comme un organisme vivant. »
- **Réécriture** : dire le fait ; une source propose au plus une image pour 1 500 mots.
- **Pourquoi ça sonne IA** : l’analogie remplace l’explication et traite le lecteur en enfant.
- **Fiabilité** : **faible**, une source par langue.
- **Sources** : [Tropes][tropes], [Pilote Expertise][pilote].

### E71. La fausse confidence

- **Ce que c’est** : un aveu personnel poli, sans risque, qui sonne joué.
- **Exemple** : « Et oui, je l’avoue, je suis fan de ce carrelage. »
- **Réécriture** : un avis motivé : « Je le conseille pour une entrée : il ne marque pas. »
- **Pourquoi ça sonne IA** : la sincérité est imitée, pas vécue.
- **Fiabilité** : **faible**, une source.
- **Sources** : [Tropes][tropes].

### E72. Les émotions lissées

- **Ce que c’est** : des sentiments simples et consensuels, sans hésitation ni ambivalence.
- **Exemple** : « Les propriétaires sont ravis du résultat. »
- **Réécriture** : « Elle a mis un mois à aimer le gris anthracite. » (si c’est vrai)
- **Pourquoi ça sonne IA** : « trop lisse pour être honnête ».
- **Fiabilité** : **faible**, deux sources.
- **Sources** : [Loumina][loumina], [Daria Viktorova][daria].

---

## 7. Fond et contenu

### E73. Aucun détail concret

- **Ce que c’est** : pas de chiffre, de date, de lieu, de nom ni de geste précis ; des exemples qui valent pour n’importe quel sujet.
- **Exemple** : « Bien choisir ses matériaux est la clé d’un projet réussi. »
- **Réécriture** : « Pour une salle de bain, prenez une plaque de plâtre hydrofuge (la verte) : la plaque standard gonfle à l’humidité. »
- **Pourquoi ça sonne IA** : c’est la cause commune de presque tous les autres tics : sans information précise, le modèle remplit. Test du concurrent : si la phrase reste vraie avec le nom d’un autre site, elle ne dit rien.
- **Fiabilité** : **fort**, la source la plus citée et mesurée : écrire avec un modèle ajusté réduit la variété des idées et des mots.
- **Sources** : [Wikipédia EN][wpen], [Russell et al.][russell], [Padmakumar et He][padma], [Loumina][loumina], [Ampliris][ampliris], [Roonaworks][roona], [Falia][falia], [mylittlebigweb][mlbw], [WeMakeHub][wemake], [Pilote Expertise][pilote].

### E74. L’autorité vague

- **Ce que c’est** : une autorité anonyme à la place d’une source : « Les experts s’accordent à dire », « Selon de nombreuses études », « Les professionnels recommandent ».
- **Exemple** : « Les experts recommandent d’isoler par l’extérieur. »
- **Réécriture** : citer la source réelle (DTU, ADEME, notice du fabricant) ou retirer.
- **Pourquoi ça sonne IA** : le modèle imite le ton de l’article sourcé sans avoir de source ; les outils connectés au web collent parfois ces phrases à de vraies sources qui ne disent pas cela.
- **Fiabilité** : **fort**, six sources ; toute donnée chiffrée sans lien ni date est suspecte.
- **Sources** : [Wikipédia EN][wpen], [Tropes][tropes], [no-ai-slop][noslop], [humanizer-fr][humfr], [Assistouest][assistouest], [mylittlebigweb][mlbw].

### E75. Chiffres, références et témoignages inventés

- **Ce que c’est** : statistiques rondes sans origine, normes ou études qui n’existent pas, références sans pagination, citations mal attribuées, témoignages invérifiables.
- **Exemple** : « Selon le DTU 99.9 de 2019, … » (référence fictive) ; « Jusqu’à 30 % d’économies » sans source.
- **Réécriture** : vérifier chaque référence à la source d’origine, ou retirer.
- **Pourquoi ça sonne IA** : les pages de ce genre contiennent d’habitude des chiffres, alors le modèle en met, sans que personne les ait mesurés ; les erreurs de fait trahissent mieux l’IA que la ponctuation.
- **Fiabilité** : **fort** pour les références vérifiables, **moyen** pour les chiffres marketing. Sur un site de travaux, c’est le signe qui compte le plus : une norme inventée a des conséquences.
- **Sources** : [ScanSlop][scanslop], [Wikipédia EN][wpen], [Plagiarism Today][plagtoday], [Russell et al.][russell], [Wikipédia FR][wpfr], [mylittlebigweb][mlbw].

### E76. Des citations qui parlent toutes comme le texte

- **Ce que c’est** : dans un article, toutes les citations ont le même ton que le reste et tombent en fin de paragraphe.
- **Exemple** : « « Ce projet marque une étape importante pour notre maison », confie un propriétaire. »
- **Réécriture** : une vraie phrase de quelqu’un, avec ses mots : « « On a perdu trois semaines à cause du plâtrier », raconte Hélène, à Nantes. » (si elle l’a dit)
- **Pourquoi ça sonne IA** : le modèle écrit les citations avec sa propre voix ; les experts de l’étude de Russell l’ont relevé dans 22,3 % de leurs justifications.
- **Fiabilité** : **moyen**, une étude.
- **Sources** : [Russell et al.][russell].

### E77. Des témoins aux prénoms passe-partout

- **Ce que c’est** : des personnages ou témoins génériques, sans nom de famille ni détail vérifiable.
- **Exemple** : « Marie, propriétaire à Lyon, a enfin trouvé la solution. »
- **Réécriture** : un témoin réel, nommé avec son accord, ou pas de témoin.
- **Pourquoi ça sonne IA** : en anglais, « Emily » ou « Sarah » apparaissent dans environ 63 % des articles de GPT-4o et 70 % de ceux de Claude 3.5 Sonnet d’un même corpus.
- **Fiabilité** : **moyen**, une étude, effet fort, mesuré en anglais.
- **Sources** : [Russell et al.][russell].

### E78. Le réflexe américain

- **Ce que c’est** : des exemples, unités, normes et habitudes d’un autre pays posés par défaut.
- **Exemple** : dans un guide français, des pieds et des pouces, des prix en dollars, ou la maison à ossature bois comme cas général.
- **Réécriture** : les mètres, les euros, les normes françaises (DTU), la maçonnerie comme cas le plus courant.
- **Pourquoi ça sonne IA** : les suggestions des modèles tirent l’écriture vers un style occidental, surtout américain, et effacent les détails locaux.
- **Fiabilité** : **moyen**, une étude solide, transposition au français à vérifier.
- **Sources** : [Cornell][cornell].

### E79. Les notions inventées

- **Ce que c’est** : des étiquettes forgées qui sonnent établies sans être définies.
- **Exemple** : « Attention au piège de la fausse économie et à l’effet domino des finitions. »
- **Réécriture** : décrire le cas : « Un carrelage bon marché qui se fend oblige à tout redéposer. »
- **Pourquoi ça sonne IA** : le modèle admet, quand on lui demande, avoir forgé le terme.
- **Fiabilité** : **faible**, praticiens anglophones seulement.
- **Sources** : [Tropes][tropes], [Hacker News][hn].

### E80. Le lien flou : « lié à », « en lien avec »

- **Ce que c’est** : une relation vague à la place de la relation exacte.
- **Exemple** : « Ces fissures sont liées à l’humidité. »
- **Réécriture** : « L’eau qui remonte du sol fait gonfler l’enduit, qui se fissure. »
- **Pourquoi ça sonne IA** : le modèle sait que deux choses vont ensemble, pas comment.
- **Fiabilité** : **faible**, une source.
- **Sources** : [Wikipédia EN][wpen].

### E81. La fausse évidence : « l’erreur classique », « comme chacun sait »

- **Ce que c’est** : présenter un point comme connu de tous pour lui donner du poids.
- **Exemple** : « L’erreur classique : peindre sans sous-couche. »
- **Réécriture** : « Sans sous-couche, un plâtre neuf boit la peinture et il faut une couche de plus. »
- **Pourquoi ça sonne IA** : un consensus emprunté, que rien ne montre.
- **Fiabilité** : **faible**, une source.
- **Sources** : [Tropes][tropes].

---

## 8. Textes marketing

### E82. « Plus qu’un X, un Y »

- **Ce que c’est** : la version slogan de E31, et sa variante de repli quand « ce n’est pas X, c’est Y » est évité.
- **Exemple** : « Plus qu’une application, un compagnon de chantier. » ; « Nous ne vendons pas des outils, nous construisons des projets. »
- **Réécriture** : « L’application garde vos devis, vos achats et vos photos au même endroit. »
- **Pourquoi ça sonne IA** : la figure est récompensée dans la publicité et les posts de motivation, d’où sa place en sortie ; quand un tic connu disparaît, un autre prend sa place, le total reste stable.
- **Fiabilité** : **fort**, même base mesurée que E31 ; mais la formule publicitaire humaine est bien plus ancienne que les IA.
- **Sources** : [Boggia][boggia], [DEV][devto], [Brief IA][briefia], [Clubic][clubic].

### E83. Le titre d’accueil interchangeable

- **Ce que c’est** : un titre qui resterait vrai pour n’importe quel produit.
- **Exemple** : « Donnez vie à vos projets en toute simplicité. » ; « La solution tout-en-un pour vos travaux. »
- **Réécriture** : un verbe d’action, une tâche, un résultat : « Chiffrez vos travaux pièce par pièce avant d’appeler un artisan. »
- **Pourquoi ça sonne IA** : test : remplacez le nom du produit ; si la phrase convient à un logiciel de comptabilité ou à un promeneur de chiens, elle ne dit rien.
- **Fiabilité** : **moyen**, plusieurs praticiens, aucune mesure.
- **Sources** : [ScanSlop][scanslop], [Adebayo][adebayo], [DEV][devto], [Falia][falia].

### E84. Slogans en paires et « X sans Y »

- **Ce que c’est** : des fragments parallèles l’un sous l’autre, la formule « faire X sans subir Y », l’impératif-slogan.
- **Exemple** : « Un savoir-faire qui dure. Un service qui rassure. » ; « Rénover sans stress. »
- **Réécriture** : « La même équipe du premier au dernier jour. » (si c’est vrai)
- **Pourquoi ça sonne IA** : une rime facile qui remplace la promesse précise.
- **Fiabilité** : **moyen**, deux sources.
- **Sources** : [Falia][falia], [Babeleur][babeleur].

### E85. Les pages de site toutes sur le même moule

- **Ce que c’est** : accueil au slogan abstrait, cartes de services identiques, page « À propos » sans date, nom ni lieu, FAQ de questions que personne ne pose, témoignages sans nom, méta-descriptions toutes taillées pareil.
- **Exemple** : FAQ « Pourquoi nous choisir ? » ; témoignage « Service au top ! » signé « Client satisfait ».
- **Réécriture** : une FAQ tirée des vraies questions reçues ; un témoignage nommé, ou retiré.
- **Pourquoi ça sonne IA** : le modèle remplit chaque case du gabarit d’un site avec ce qu’on y trouve d’habitude.
- **Fiabilité** : **moyen**, une agence web qui détaille page par page, recoupée par les guides sur les témoignages inventés.
- **Sources** : [Falia][falia], [ScanSlop][scanslop].

### E86. L’étiquette de catégorie ronflante

- **Ce que c’est** : une catégorie abstraite à la place de ce que fait le produit.
- **Exemple** : « La plateforme intelligente de nouvelle génération pour la rénovation. »
- **Réécriture** : moins de douze mots, un verbe, une tâche : « Comparez trois devis ligne par ligne. »
- **Pourquoi ça sonne IA** : une formule de présentation commune à des dizaines de start-up.
- **Fiabilité** : **faible**, une source.
- **Sources** : [Adebayo][adebayo].

### E87. Les cartes de fonctionnalité vides

- **Ce que c’est** : un émoji, un titre de deux mots, une phrase qui répète le titre et promet sans preuve.
- **Exemple** : « 🔒 Sécurité. Vos données sont entre de bonnes mains. »
- **Réécriture** : « Vos plans restent privés : personne d’autre ne les voit sans votre lien. » (si c’est le fonctionnement réel)
- **Pourquoi ça sonne IA** : le gabarit « carte » rempli sans rien à dire.
- **Fiabilité** : **faible**, une source.
- **Sources** : [ScanSlop][scanslop].

### E88. Les chiffres-trophées en gras

- **Ce que c’est** : des chiffres de preuve sociale mis en vedette ; ou des faits banals attribués à une source pour faire sérieux.
- **Exemple** : « **594** chantiers accompagnés »
- **Réécriture** : « Depuis 2024, nous avons suivi 594 chantiers. » (si c’est vrai)
- **Pourquoi ça sonne IA** : la mise en scène du chiffre compte plus que le chiffre.
- **Fiabilité** : **faible**, deux sources.
- **Sources** : [Babeleur][babeleur], [Wikipédia FR][wpfr].

### E89. Les appels à l’action mis en scène

- **Ce que c’est** : « Prêt à transformer votre intérieur ? », « Relisez cette phrase », « Ça change tout ».
- **Exemple** : « Prêt à transformer votre intérieur ? Lancez-vous dès maintenant ! »
- **Réécriture** : « Créer mon premier chantier »
- **Pourquoi ça sonne IA** : l’information est mise en scène au lieu d’être donnée.
- **Fiabilité** : **faible**, une source.
- **Sources** : [Pilote Expertise][pilote].

---

## Non documenté

Signes que l’on soupçonnait, mais qu’aucune source ouverte ne documente comme tics d’IA. À garder, si on le souhaite, comme règles maison d’un projet, pas comme signes sourcés.

- **Mélange du « tu » et du « vous » dans un même texte** : non documenté ; probable sur des textes assemblés, jamais attesté.
- **« En toute sérénité », « sans effort »** : non documenté ; seul « fluide » est cité.
- **« Et si… ? » en accroche**, **« Bien plus que… »** : non documenté ; seul « plus qu’un X, un Y » l’est (E82).
- **« En termes de »** : non documenté, ni comme calque par l’OQLF, ni comme tic d’IA.
- **L’avertissement « consultez un professionnel » en fin de texte** : non documenté ; Next relève même que les chatbots n’en mettent presque plus sur les questions médicales.

---

## Faux amis

Ce qui ressemble à un signe d’IA mais n’en est pas un, ou qui est la norme en français.

- **Les guillemets « » et les apostrophes courbes** : Wikipédia anglaise les compte parmi les signes ; en français, c’est la typographie correcte. Les correcteurs (Word, Antidote) les posent tout seuls, comme les espaces insécables. [Wikipédia EN][wpen], [Tropes][tropes], [Prompt Inspiration][promptinsp]
- **Le tiret cadratin** : beaucoup d’humains l’emploient, certains journaux l’ont dans leur charte, les traitements de texte le substituent tout seuls ; en français, il sert aux dialogues et aux incises de l’édition. Il recule chez les modèles récents (99 % de moins chez Claude Opus 5.5), et des auteurs y renoncent pour éviter le soupçon, ce qui n’améliore rien. Chez Murmur, il est proscrit pour des raisons de typographie, pas parce qu’il prouverait une IA. [Hacker News][hn], [Plagiarism Today][plagtoday], [Clubic][clubic], [BDM, tiret][bdmtiret], [Le Soleil][soleil]
- **Une grammaire soignée, un registre soutenu** : un rédacteur professionnel ou un texte passé au correcteur est aussi propre ; Wikipédia anglaise juge ces signes non fiables. [Wikipédia EN][wpen]
- **La liste de trois bien employée, le contraste, le deux-points d’annonce** : des procédés enseignés depuis Aristote. Le signe est l’automatisme, pas l’usage. Le contraste qui corrige un fait vérifiable reste légitime. [Robots Ate My Homework][robots], [Pilote Expertise][pilote]
- **Un connecteur isolé** (« De plus ») : signal faible ; c’est la série qui compte. [Wikipédia EN][wpen], [humanizer-fr][humfr]
- **« N’hésitez pas à »** : formule humaine bien plus ancienne que les IA ; elle ne compte que si elle s’ajoute à d’autres signes.
- **Les titres en question, les listes dans une fiche pratique, les émojis sur LinkedIn** : pratiques humaines courantes du SEO, de la documentation technique et des réseaux. [Wikipédia FR][wpfr], [ia-top][iatop]
- **Les auteurs dont la langue maternelle est autre** : vocabulaire plus restreint, phrases plus régulières ; des détecteurs ont classé 61,22 % de dissertations humaines d’étudiants étrangers comme écrites par une IA. Au Nigeria, « delve » est un mot courant. [Stanford HAI][stanford], [Simon Willison][willison]
- **Les humains qui écrivent comme les IA** : après la sortie de ChatGPT, « delve » et « meticulous » ont bondi jusque dans des conférences et podcasts humains ; des rédacteurs reprennent les formules après relecture par une IA. Un mot-marqueur dans un texte récent peut donc venir d’un humain. [Yakura et al.][yakura], [Wikipédia EN][wpen], [Roonaworks][roona]
- **La traduction automatique** : elle produit des calques et des fautes de typographie très proches. [Wikipédia FR][wpfr]
- **L’absence de sources, un style régulier** : fréquents dans de vieux textes écrits avant les IA, et chez un bon rédacteur. [Wikipédia EN][wpen]
- **La norme québécoise** : pas d’espace avant « ; ? ! », ce qui n’a rien d’un signe d’IA.

---

## Limites

- **Personne ne détecte l’IA à coup sûr.** Des lecteurs ordinaires trouvent la bonne réponse dans 55,4 % des cas (65,1 % après entraînement), à peine mieux que pile ou face, et se trompent le plus quand ils sont le plus sûrs d’eux. Une étude française arrive au même constat. [étude tchèque][tcheque], [Alavoine et al.][jeptaln]
- **Les détecteurs se trompent aussi.** Celui d’OpenAI repérait 26 % des textes générés et accusait 9 % des textes humains ; il a été retiré en 2023. D’autres affichent 8 à 24 % de faux positifs, et la plupart échouaient sur du français. [OpenAI, classifieur][oaiclass], [Next][next], [mylittlebigweb][mlbw]
- **Les experts réussissent mieux, en croisant les indices.** Cinq annotateurs qui utilisent beaucoup les IA, en votant, n’ont mal classé qu’un article sur 300, en combinant des signes de toutes les familles plutôt qu’une liste de mots. [Russell et al.][russell]
- **Les tics se déplacent.** Quand un marqueur devient connu, les modèles le perdent et un autre le remplace ; les listes de mots vieillissent et dépendent du modèle. [Brief IA][briefia], [Clubic][clubic], [BEA 2025][bea], [Wikipédia EN][wpen]
- **Chercher la répétition et l’uniformité, pas une phrase isolée.** Un « crucial » ou un tiret seul ne dit rien ; trois signes de familles différentes dans un même passage, qui reviennent d’un texte à l’autre, disent quelque chose. [Wikipédia FR][wpfr], [Boggia][boggia], [Loumina][loumina]
- **Le but n’est pas zéro tic**, mais le niveau d’un rédacteur humain du même genre de texte. [Boggia][boggia]

---

## Ce que disent les études sur la confiance

- **L’étiquette « IA » coûte de la confiance** : environ un demi-point de moins sur une échelle de 11 pour un média dont les articles portent la mention, alors que l’exactitude perçue des articles ne baisse pas. La pénalité disparaît quand les sources utilisées sont listées. [Nieman Lab][nieman]
- **Il suffit d’y croire** : des poèmes présentés comme générés sont moins bien notés, qu’ils le soient ou non (écart moyen, d = −0,51). [Porter et Machery][porter]
- **Le message qui se veut sincère perd le plus** : dans le marketing qui joue sur l’émotion, croire qu’une IA a écrit réduit le bouche-à-oreille et la fidélité ; l’effet faiblit pour un message factuel ou quand l’IA n’a fait que relire. [NYIT, Kirk et Givi][nyit]
- **Les lecteurs se méfient** : un sondage Raptive (2025), cité par une agence, donne une confiance en baisse d’environ 48 % devant un contenu perçu comme généré. Chiffre de seconde main. [Falia][falia]
- **Les plateformes sanctionnent** : sur LinkedIn, les posts anglais avec « The result? » ont environ 4,8 % de portée en moins, selon un éditeur d’outil, et LinkedIn vise nommément « ce n’est pas X, c’est Y ». [MagicPost][magicpost], [Les Actus du Net][actusnet]

Pour Murmur : un texte qui « sonne IA » perd moins sur l’information pure (un prix, une étape) que sur ce qui prétend à l’expérience ou à l’attention portée au lecteur : témoignage, conseil personnel, page de marque.

---

## Sources

Sources anglaises :

- Wikipédia EN : <https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing>
- Kobak et al. : <https://arxiv.org/html/2406.07016v5>
- Liang et al. : <https://arxiv.org/html/2403.07183>
- Reinhart et al. : <https://arxiv.org/html/2410.16107v2>
- Juzek et Ward : <https://arxiv.org/html/2412.11385v1>
- Boggia : <https://arxiv.org/pdf/2607.21498>
- Russell et al. : <https://arxiv.org/html/2501.15654v2>
- étude tchèque : <https://arxiv.org/html/2505.01877v3>
- Herbold et al. : <https://ar5iv.labs.arxiv.org/html/2304.14276>
- Padmakumar et He : <https://arxiv.org/html/2309.05196v3>
- Yakura et al. : <https://arxiv.org/html/2409.01754v3>
- Cornell : <https://news.cornell.edu/node/330798>
- Porter et Machery : <https://pmc.ncbi.nlm.nih.gov/articles/PMC11564748>
- Stanford HAI : <https://hai.stanford.edu/news/ai-detectors-biased-against-non-native-english-writers>
- OpenAI, classifieur : <https://openai.com/index/new-ai-classifier-for-indicating-ai-written-text>
- OpenAI, flatterie : <https://openai.com/index/sycophancy-in-gpt-4o/>
- Anthropic : <https://www.anthropic.com/news/towards-understanding-sycophancy-in-language-models>
- Nieman Lab : <https://www.niemanlab.org/2023/12/most-readers-want-publishers-to-label-ai-generated-articles-but-trust-outlets-less-when-they-do/>
- NYIT, Kirk et Givi : <https://nyit.edu/?p=25677>
- BEA 2025 : <https://aclanthology.org/2025.bea-1.71>
- GPTZero, vocabulaire : <https://gptzero.me/ai-vocabulary>
- GPTZero, burstiness : <https://support.gptzero.me/hc/en-us/articles/15130070230551-How-do-I-interpret-burstiness-or-perplexity>
- Sean Goedecke : <https://seangoedecke.com/em-dashes/>
- Plagiarism Today : <https://www.plagiarismtoday.com/2025/06/26/em-dashes-hyphens-and-spotting-ai-writing/>
- Simon Willison : <https://simonwillison.net/2024/Apr/18/delve>
- Max Read : <https://maxread.substack.com/p/will-ai-writing-ever-be-good>
- Tropes : <https://tropes.fyi/>
- Hacker News : <https://news.ycombinator.com/item?id=47291513>
- no-ai-slop : <https://github.com/petergyang/no-ai-slop>
- Kessler : <https://www.linestotake.com/p/how-to-spot-ai-writing-chatgpt-chatbots>
- Robots Ate My Homework : <https://robotsatemyhomework.substack.com/p/ai-writing-patterns>
- Futurism : <https://futurism.com/chatgpt-weird-way-talking-see-it-everywhere>
- DEV : <https://dev.to/alichherawalla/why-your-landing-page-reads-like-chatgpt-wrote-it-and-how-to-fix-it-d>
- ScanSlop : <https://scanaislop.com/blog/ai-slop-website-examples/>
- Adebayo : <https://adamadebayo.substack.com/p/5-steps-to-fix-your-homepage-hero>
- PCWorld : <https://www.pcworld.com/article/2749193/chatgpt-users-annoyed-by-the-ais-incessantly-phony-positivity.html>

[wpen]: https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
[kobak]: https://arxiv.org/html/2406.07016v5
[liang]: https://arxiv.org/html/2403.07183
[reinhart]: https://arxiv.org/html/2410.16107v2
[juzek]: https://arxiv.org/html/2412.11385v1
[boggia]: https://arxiv.org/pdf/2607.21498
[russell]: https://arxiv.org/html/2501.15654v2
[tcheque]: https://arxiv.org/html/2505.01877v3
[herbold]: https://ar5iv.labs.arxiv.org/html/2304.14276
[padma]: https://arxiv.org/html/2309.05196v3
[yakura]: https://arxiv.org/html/2409.01754v3
[cornell]: https://news.cornell.edu/node/330798
[porter]: https://pmc.ncbi.nlm.nih.gov/articles/PMC11564748
[stanford]: https://hai.stanford.edu/news/ai-detectors-biased-against-non-native-english-writers
[oaiclass]: https://openai.com/index/new-ai-classifier-for-indicating-ai-written-text
[oaisyco]: https://openai.com/index/sycophancy-in-gpt-4o/
[anthropic]: https://www.anthropic.com/news/towards-understanding-sycophancy-in-language-models
[nieman]: https://www.niemanlab.org/2023/12/most-readers-want-publishers-to-label-ai-generated-articles-but-trust-outlets-less-when-they-do/
[nyit]: https://nyit.edu/?p=25677
[bea]: https://aclanthology.org/2025.bea-1.71
[gptzvoc]: https://gptzero.me/ai-vocabulary
[gptzburst]: https://support.gptzero.me/hc/en-us/articles/15130070230551-How-do-I-interpret-burstiness-or-perplexity
[goedecke]: https://seangoedecke.com/em-dashes/
[plagtoday]: https://www.plagiarismtoday.com/2025/06/26/em-dashes-hyphens-and-spotting-ai-writing/
[willison]: https://simonwillison.net/2024/Apr/18/delve
[maxread]: https://maxread.substack.com/p/will-ai-writing-ever-be-good
[tropes]: https://tropes.fyi/
[hn]: https://news.ycombinator.com/item?id=47291513
[noslop]: https://github.com/petergyang/no-ai-slop
[kessler]: https://www.linestotake.com/p/how-to-spot-ai-writing-chatgpt-chatbots
[robots]: https://robotsatemyhomework.substack.com/p/ai-writing-patterns
[futurism]: https://futurism.com/chatgpt-weird-way-talking-see-it-everywhere
[devto]: https://dev.to/alichherawalla/why-your-landing-page-reads-like-chatgpt-wrote-it-and-how-to-fix-it-d
[scanslop]: https://scanaislop.com/blog/ai-slop-website-examples/
[adebayo]: https://adamadebayo.substack.com/p/5-steps-to-fix-your-homepage-hero
[pcworld]: https://www.pcworld.com/article/2749193/chatgpt-users-annoyed-by-the-ais-incessantly-phony-positivity.html

Sources françaises :

- Wikipédia FR : <https://fr.wikipedia.org/wiki/Aide:Identifier_l%27usage_d%27une_IA_g%C3%A9n%C3%A9rative>
- Labbé, Labbé et Savoy : <https://arxiv.org/abs/2411.18382>
- Alavoine et al. : <https://aclanthology.org/2024.jeptalnrecital-trad.11.pdf>
- Echosciences, G. Desagulier : <https://www.echosciences-normandie.fr/articles/vocabulaire-et-diversite-linguistique-comment-l-ia-appauvrit-le-langage>
- OQLF, faire du sens : <https://vitrinelinguistique.oqlf.gouv.qc.ca/23499/les-emprunts-a-langlais/emprunts-syntaxiques/lemprunt-deconseille-faire-du-sens>
- OQLF, adresser : <https://vitrinelinguistique.oqlf.gouv.qc.ca/21459/les-emprunts-a-langlais/emprunts-semantiques/emploi-deconseille-de-lemprunt-adresser>
- OQLF, impact : <https://vitrinelinguistique.oqlf.gouv.qc.ca/23312/les-emprunts-a-langlais/emprunts-semantiques/emploi-deconseille-de-lemprunt-impact>
- OQLF, emprunts sémantiques : <https://vitrinelinguistique.oqlf.gouv.qc.ca/les-emprunts-a-langlais/emprunts-semantiques>
- Daria Viktorova : <https://dariadecrypteia.substack.com/p/les-tics-de-langage-de-chatgpt>
- Flint : <https://generationia.flint.media/p/dejouer-tics-langage-chatgpt>
- Clubic : <https://www.clubic.com/actualite-632470-les-textes-de-claude-opus-5-5-sont-plus-humains-mais-l-ia-laisse-encore-des-traces.html>
- Brief IA : <https://www.briefia.fr/article/llm-13-000-tournures-trahissent-l-ecriture-des-ia>
- Les Actus du Net : <https://www.lesactusdunet.com/2026/07/06/linkedin-part-en-guerre-contre-la-bouillie-dia-et-vise-meme-le-fameux-ce-nest-pas-x-cest-y/>
- Next : <https://next.ink/article/71730/comment-tenter-didentifier-textes-emanant-dintelligences-artificielles-generatives>
- Radio-Canada : <https://ici.radio-canada.ca/nouvelle/2010600/chat-gpt-regenerate-response-as-an-ai-plagiat>
- BDM, tiret : <https://www.blogdumoderateur.com/tiret-cadratin-mort-vive-tiret-cadratin/>
- BDM, mots : <https://www.blogdumoderateur.com/chatgpt-mots-utilises-chatbot/>
- JDN : <https://www.journaldunet.com/management/emploi-cadres/1539365-im1-collegue-utilise-chatgpt/>
- Le Soleil : <https://lesoleil.sn/le-decodeur/chronique/le-tiret-cadratin-cette-fausse-preuve-dun-texte-ecrit-par-lintelligence-artificielle-par-cheikh-tidiane-ndiaye/>
- Siècle Digital : <https://siecledigital.fr/2025/05/12/ce-detail-typique-de-chatgpt-permet-de-savoir-si-vous-avez-utilise-chatgpt-et-voici-comment-leviter/>
- Tablette Tactile : <https://www.tablette-tactile.net/tendances/ces-tournures-de-phrase-indiquent-que-chatgpt-a-redige-ce-message-1116700/>
- humanizer-fr : <https://github.com/ferr079/humanizer-fr>
- Pilote Expertise : <https://www.pilote-expertise.fr/digital/guides/ecrire-avec-claude-sans-que-ca-sente-lia>
- Falia : <https://falia.co/perspectives/conception-de-site-web/tics-ia-redaction-web/>
- Ampliris : <https://www.ampliris.fr/blog/signes-texte-ecrit-par-ia>
- ia-top : <https://ia-top.fr/guides/eviter-patterns-ia-mails/>
- Assistouest : <https://assistouest.fr/blog/web/pattern-ia-nettoyer-vos-textes-et-ecrire-pour-le-web/>
- iasignal : <https://www.iasignal.com/blog/mots-chatgpt-trop-utilises>
- Proactive Academy : <https://proactiveacademy.fr/blog/ia/ia-redaction-francais-naturel/>
- Roonaworks : <https://roonaworks.com/blog/texte-ecrit-par-ia-reconnaitre>
- mylittlebigweb : <https://mylittlebigweb.com/blogue/comment-detecter-texte-genere-par-chatgpt/>
- CNFN : <https://cnfn.fr/blog/comment-reconnaitre-un-texte-redige-par-chatgpt/>
- Prompt Inspiration : <https://prompt-inspiration.com/blog/chatgpt/comment-reconnaitre-un-texte-ecrit-par-chatgpt>
- Loumina : <https://www.loumina.fr/blog-reconnaitre-un-texte-d-ia-les-tics-de-chatgpt>
- Babeleur : <https://babeleur.be/detecteur-tics-ia.html>
- WeMakeHub : <https://wemakehub.com/mots-a-bannir-en-copywriting/>
- Christelle Sérou : <https://christelleserou.substack.com/p/reperer-tics-chatgpt-preserver-style>
- MagicPost : <https://magicpost.in/fr/blog/mots-ia-a-eviter-sur-linkedin>

[wpfr]: https://fr.wikipedia.org/wiki/Aide:Identifier_l%27usage_d%27une_IA_g%C3%A9n%C3%A9rative
[labbe]: https://arxiv.org/abs/2411.18382
[jeptaln]: https://aclanthology.org/2024.jeptalnrecital-trad.11.pdf
[echo]: https://www.echosciences-normandie.fr/articles/vocabulaire-et-diversite-linguistique-comment-l-ia-appauvrit-le-langage
[oqlfsens]: https://vitrinelinguistique.oqlf.gouv.qc.ca/23499/les-emprunts-a-langlais/emprunts-syntaxiques/lemprunt-deconseille-faire-du-sens
[oqlfadr]: https://vitrinelinguistique.oqlf.gouv.qc.ca/21459/les-emprunts-a-langlais/emprunts-semantiques/emploi-deconseille-de-lemprunt-adresser
[oqlfimpact]: https://vitrinelinguistique.oqlf.gouv.qc.ca/23312/les-emprunts-a-langlais/emprunts-semantiques/emploi-deconseille-de-lemprunt-impact
[oqlfsem]: https://vitrinelinguistique.oqlf.gouv.qc.ca/les-emprunts-a-langlais/emprunts-semantiques
[daria]: https://dariadecrypteia.substack.com/p/les-tics-de-langage-de-chatgpt
[flint]: https://generationia.flint.media/p/dejouer-tics-langage-chatgpt
[clubic]: https://www.clubic.com/actualite-632470-les-textes-de-claude-opus-5-5-sont-plus-humains-mais-l-ia-laisse-encore-des-traces.html
[briefia]: https://www.briefia.fr/article/llm-13-000-tournures-trahissent-l-ecriture-des-ia
[actusnet]: https://www.lesactusdunet.com/2026/07/06/linkedin-part-en-guerre-contre-la-bouillie-dia-et-vise-meme-le-fameux-ce-nest-pas-x-cest-y/
[next]: https://next.ink/article/71730/comment-tenter-didentifier-textes-emanant-dintelligences-artificielles-generatives
[radiocan]: https://ici.radio-canada.ca/nouvelle/2010600/chat-gpt-regenerate-response-as-an-ai-plagiat
[bdmtiret]: https://www.blogdumoderateur.com/tiret-cadratin-mort-vive-tiret-cadratin/
[bdmmots]: https://www.blogdumoderateur.com/chatgpt-mots-utilises-chatbot/
[jdn]: https://www.journaldunet.com/management/emploi-cadres/1539365-im1-collegue-utilise-chatgpt/
[soleil]: https://lesoleil.sn/le-decodeur/chronique/le-tiret-cadratin-cette-fausse-preuve-dun-texte-ecrit-par-lintelligence-artificielle-par-cheikh-tidiane-ndiaye/
[siecle]: https://siecledigital.fr/2025/05/12/ce-detail-typique-de-chatgpt-permet-de-savoir-si-vous-avez-utilise-chatgpt-et-voici-comment-leviter/
[tablette]: https://www.tablette-tactile.net/tendances/ces-tournures-de-phrase-indiquent-que-chatgpt-a-redige-ce-message-1116700/
[humfr]: https://github.com/ferr079/humanizer-fr
[pilote]: https://www.pilote-expertise.fr/digital/guides/ecrire-avec-claude-sans-que-ca-sente-lia
[falia]: https://falia.co/perspectives/conception-de-site-web/tics-ia-redaction-web/
[ampliris]: https://www.ampliris.fr/blog/signes-texte-ecrit-par-ia
[iatop]: https://ia-top.fr/guides/eviter-patterns-ia-mails/
[assistouest]: https://assistouest.fr/blog/web/pattern-ia-nettoyer-vos-textes-et-ecrire-pour-le-web/
[iasignal]: https://www.iasignal.com/blog/mots-chatgpt-trop-utilises
[proactive]: https://proactiveacademy.fr/blog/ia/ia-redaction-francais-naturel/
[roona]: https://roonaworks.com/blog/texte-ecrit-par-ia-reconnaitre
[mlbw]: https://mylittlebigweb.com/blogue/comment-detecter-texte-genere-par-chatgpt/
[cnfn]: https://cnfn.fr/blog/comment-reconnaitre-un-texte-redige-par-chatgpt/
[promptinsp]: https://prompt-inspiration.com/blog/chatgpt/comment-reconnaitre-un-texte-ecrit-par-chatgpt
[loumina]: https://www.loumina.fr/blog-reconnaitre-un-texte-d-ia-les-tics-de-chatgpt
[babeleur]: https://babeleur.be/detecteur-tics-ia.html
[wemake]: https://wemakehub.com/mots-a-bannir-en-copywriting/
[serou]: https://christelleserou.substack.com/p/reperer-tics-chatgpt-preserver-style
[magicpost]: https://magicpost.in/fr/blog/mots-ia-a-eviter-sur-linkedin
