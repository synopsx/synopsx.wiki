La production et la publication des éditions critiques numériques réclament des moyens spécifiques. Alors que la [Text Encoding Initiative (TEI)](https://tei-c.org) s’est largement imposée comme standard pour les éditions savantes, la création de ces outils peut largement bénéficier de l’outillage XML. Néanmoins, les outils logiciels à la disposition des éditeurs sont actuellement limités. SynopsX est une solution de publication de corpus numériques initiée au sein de l’École normale supérieure de Lyon dans un cadre collaboratif. 

## SynopsX, un cadre léger de publication et d’exposition de corpus XML

Initié par l’[Atelier des humanités numériques](https://www.ens-lyon.fr/indexation/structures-affiliees-lens-et-partenaires/atelier-des-humanites-numeriques) de l’École normale supérieure de Lyon en 2012, SynopsX est un cadre de publication et d’exposition de corpus XML sur le web. Ce logiciel a été développé de manière collaborative de 2013 à 2015 et est actuellement utilisé par plusieurs projets d’édition critique en France et au Canada.

SynopsX est une application XQuery utilisant la base de données XML native et le processeur XQuery [BaseX](https://basex.org). Plus qu’une solution clef en main, c’est un cadre de développement qui permet de facilement construire des applications web. Il a été conçu comme une solution évolutive et facilement personnalisable pour la publication de corpus XML (TEI, EAD…). Le logiciel permet un contrôle total sur le schéma d’URL afin de construire de véritables applications REST, et peut être utilisé pour exposer des corpus dans le cadre du web de données ouvertes et liées (Linked Open Data). SynopsX propose également un système de gabarits (*templating*) pour divers rendus des ressources, selon des correspondances prédéfinies ou personnalisées entre les données XML et les formats de sortie.

Comme différents partenaires ont participé au développement, trois principes ont guidé la conception du logiciel : la collaboration, la mutualisation et la généricité. La mise en commun autour des développements a permis de contourner plusieurs limitations propres à la recherche par projet, d’améliorer la qualité du code et de favoriser l’adoption de bonnes pratiques. Les mutualisations ont permis de mettre en commun des solutions et de favoriser la soutenabilité du logiciel. Enfin, les développements ont gagné en généricité ce qui facilite leur réutilisation et permet une meilleure pérennité des éditions. On peut dire que SynopsX est un exemple fécond et durable de collaboration en milieu universitaire fondé sur le modèle du logiciel libre et open source. 

Les sources du projet sont publiées sous GNU sur GitHub (<https://github.com/synopsx>).

Voir les [exemples consultables en ligne](https://github.com/synopsx/synopsx/wiki/exemples/)

## Utilisation d’une base de données XML

Plusieurs approches ont été proposées pour publier des corpus TEI en ligne, mais aucune solution standard ne s’est imposée. Après avoir balisé une édition, la publication d’une édition numérique reste problématique pour nombre de projets en humanités numériques.

Lorsque l’on envisage la publication de corpus XML en ligne, il est souvent nécessaire d’avoir recours à des technologies hétérogènes telles que SQL, PHP, JavaScrip et évidemment HTML et CSS.

SynopsX utilise une pile technologique uniforme basée sur XML. Ce cadre de travail s’appuie notamment sur l’utilisation d’une base de données XML native libre et open source, [BaseX](https://basex.org). L’utilisation d’une base de données XML permet notamment de préserver les structures de données XML, de pouvoir travailler avec des spécifications de schémas, ainsi que de l’utilisation des technologies XML comme interface de manipulation de données (XPath, XQuery, etc.).

Par rapport à un traitement des fichiers à plat, l’utilisation d’une base de données XML est souvent beaucoup plus efficiente pour des manipulations de données complexes grâce à l’indexation des structures de données XML.

## Utilisation de RESTXQ








