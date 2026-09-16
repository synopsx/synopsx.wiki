La production et la publication des éditions critiques numériques réclament des moyens spécifiques. Alors que la [Text Encoding Initiative (TEI)](https://tei-c.org) s’est largement imposée comme standard pour les éditions savantes, la création de ces outils peut largement bénéficier de l’outillage XML. Néanmoins, les outils logiciels à la disposition des éditeurs sont actuellement limités. SynopsX est une solution de publication de corpus numériques initiée au sein de l’École normale supérieure de Lyon dans un cadre collaboratif. 

## Un cadre léger de publication et d’exposition de corpus XML

### Origine du projet

Initié par l’[Atelier des humanités numériques](https://www.ens-lyon.fr/indexation/structures-affiliees-lens-et-partenaires/atelier-des-humanites-numeriques) de l’École normale supérieure de Lyon en 2012, **SynopsX** est un cadre de publication et d’exposition de corpus XML sur le web. Ce logiciel a été développé de manière collaborative de 2013 à 2016 et est actuellement utilisé par plusieurs projets d’édition critique en France et au Canada (cf. les [exemples consultables en ligne](https://github.com/synopsx/synopsx/wiki/exemples/)).

### Fonctionnalités

**SynopsX est une application XQuery utilisant la base de données XML native et le processeur XQuery [BaseX](https://basex.org).** Plus qu’une solution clef en main, c’est un cadre de développement qui permet de facilement construire des applications web. Il a été conçu comme une solution évolutive et facilement personnalisable pour la **publication de corpus XML** (TEI, EAD…). Le logiciel permet un contrôle total sur le schéma d’URL afin de construire de véritables **applications REST**, et peut être utilisé pour exposer des corpus dans le cadre du web de données ouvertes et liées (Linked Open Data). SynopsX propose également un **système de gabarits (*templating*)** pour divers rendus des ressources, selon des correspondances prédéfinies ou personnalisées entre les données XML et les formats de sortie.

### Généricité

Comme différents partenaires ont participé au développement, trois principes ont guidé la conception du logiciel : la **collaboration**, la **mutualisation** et la **généricité**. La mise en commun autour des développements a permis de contourner plusieurs limitations propres à la recherche par projet, d’améliorer la qualité du code et de favoriser l’adoption de bonnes pratiques. Les mutualisations ont permis de mettre en commun des solutions et de favoriser la soutenabilité du logiciel. Enfin, les développements ont gagné en généricité ce qui facilite leur réutilisation et permet une meilleure pérennité des éditions. On peut dire que **SynopsX** est un exemple fécond et durable de collaboration en milieu universitaire fondé sur le modèle du logiciel libre et open source. 

### Un projet libre et open source

**Synopsx est un cadre de publication léger**, entièrement fondé sur des technologies XML à partir de la base de données XML native BaseX. Le projet est développé comme logiciel libre par une équipe de plusieurs contributeurs issus du monde académique. Il est basé sur les fonctionnalités RESTXQ implémentées par BaseX. 

**Le code du logiciel se caractérise par son extrême concision et son caractère modulaire.** Il est donc très aisé de se l’approprier et de l’adapter à ses propres besoins. Ce logiciel, qui a été présenté aux journées Cahier au début du mois de juillet est déjà en production pour différentes applications web de l’ENS Lyon. Plusieurs partenaires membres du consortium Cahier lyonnais et parisiens (ANR Ampère, et Projet des Guides de Paris notamment) participent déjà au projet.

Les sources du projet sont publiées sous GNU sur GitHub (<https://github.com/synopsx/>).

Dans son état actuel, le logiciel permet :

- une publication personnalisée de sources XML
- d’articuler la publication de sources dans des formats différents (XML-TEI, EAD, etc.)
- la liberté de définir un schème d’URL
- un système de templating
- de disposer d’un moteur de recherche sommaire

## Utilisation d’une base de données XML native

Plusieurs approches ont été proposées pour publier des corpus TEI en ligne, mais aucune solution standard ne s’est imposée. Après avoir balisé une édition, la publication d’une édition numérique reste problématique pour nombre de projets en humanités numériques. Lorsque l’on envisage la publication de corpus XML en ligne, il est souvent nécessaire d’avoir recours à des technologies hétérogènes telles que SQL, PHP, JavaScrip et évidemment HTML et CSS.

### Une pile de technologies uniforme

SynopsX utilise **une pile technologique uniforme basée sur XML**. Ce cadre de travail s’appuie notamment sur l’utilisation d’une base de données XML native libre et open source, [BaseX](https://basex.org). L’utilisation d’une base de données XML permet notamment de préserver les structures de données XML, de pouvoir travailler avec des spécifications de schémas, ainsi que de l’utilisation des technologies XML comme interface de manipulation de données (XPath, XQuery, etc.).

Par rapport à un traitement des fichiers à plat, l’utilisation d’une base de données XML est souvent beaucoup plus efficiente pour des manipulations de données complexes grâce à l’indexation des structures de données XML.

### Intérêt des bases de données XML

L’aptitude des systèmes de bases de données XML natifs à manipuler des documents XML permet d’envisager leur utilisation pour remplacer les systèmes de base de données relationnelles dans le cadre de la production d’applications web dynamique. Dans un environnement LAMP (Linux, Apache, MySql, PHP), ils peuvent par exemple judicieusement remplacer MySql. Cependant ces systèmes étant généralement développés en Java, ils impliquent de disposer d’un environnement adapté pour les déployer.

La plupart des systèmes de bases de données XML natifs proposent des fonctionnalités de type serveur qui permettent la construction d’applications web entièrement rédigées en XQuery. De ce point de vue, ils constituent souvent des solutions simples et adaptées pour la publications de sources XML lorsque l’on maîtrise les langages de la famille XML (XQuery, XPath, XSLT). Une solution de ce type permettant ainsi de se passer complètement de tout autre langage de programmation. C’est ce qui explique en grande partie la faveur actuelle de ces systèmes pour la publication de données XML-TEI.

## L’utilisation de RESTXQ

En 2012, Adam Retter a proposé une normalisation concernant l’écriture d’applications web de type REST (c’est à dire fondées sur les contraintes de l’environnement web au sens de la thèse de [Roy Fielding](https://ics.uci.edu/~fielding/pubs/dissertation/top.htm)) en utilisant des annotations XQuery. Bien qu’elle soit récente, cette proposition de spécification a déjà été implémentée par les principaux acteurs du marché. Elle permet de proposer une manière standardisée de décrire des applications web en les rendant portable d’une application à l’autre.

[RESTXQ](https://exquery.github.io/exquery/exquery-restxq-specification/restxq-1.0-specification.html) fournit donc une solution simple et élégante de publication web qui présente l’avantage d’être entièrement basée sur des standardisations. 

## Solutions comparables

### TEI Publisher

[TEI Publisher](https://teipublisher.com) est une solution avancée pour la publication de corpus XML. Initié après le développement des premières versions de SynopsX, le logiciel propose aujourd’hui des fonctionnalités étendues.

Pros

- Bonne intégration de la Text Encoding Initiative et prise en charge de TEI Simple for print
- Moteur de recherche à facettes
- Système de web components
- Importante communauté d’utilisateurs

Cons

- La prise en main du logiciel peu s’avérer complexe. 
- Solution plus monolithique, moins flexibles que SynopsX
- Fonctionne sur des modèles de documents XML limités

### Max

Développé par le pôle d’édition numérique de Caen, la dernière version de Max utilise à l’instar de SynopsX la base de données XML native BaseX. Le logiciel 

Pros

- Solution robuste inscrite dans des chaînes éditoriales bien établies
- Bonne intégration de la Text Encoding Initiative
- Système de templating

Cons

- Code plus complexe que SynopsX
- Installation parfois difficile
- Personnalisation limitée
- Schème d’URI contraint
- Pas de prise en charge d’autres formats XML que TEI

Une nouvelle version de Max est en cours de développement actif. Celle-ci devrait faciliter le déploiement de projets éditoriaux et permettre la génération de sites statiques.

### Générateurs de sites statiques

@todos

## Pourquoi utiliser SynopsX ?

Ce cadre de publication XML s’adresse principalement à des développeurs familiers avec les technologies XML.

Les coûts de développement d’une application de publication de sources XML sont souvent important. Or, il existe peu de solutions standards à la disposition des chercheurs pour la publication de ces contenus. Parfois, les logiciels existants s’avèrent complexes ou peu adaptés. L’utilisation du cadre de publication XML SynopsX permet de réduire les coûts de développement en bénéficiant d’une architecture de développement et de solutions techniques génériques. 

L’utilisation de la base de données XML native BaseX permet de disposer d’une implémentation du standard XQuery Full-text qui autorise la construction de moteurs de recherche plein texte sans avoir recours à des systèmes dédiés comme Solr ou Lucenne ce qui réduit considérablement la complexité de l’application et sa maintenance.

RESTXQ est une standardisation prometteuse qui, outre son élégance, permet de rédiger des applications web de façon entièrement déclarative avec une extrême concision. Cette simplicité garantie des modifications aisées et offre beaucoup d’autonomie dans la réalisation des projets notamment pour expérimenter divers dispositifs de publication ou faire des modifications.

Compte-tenu de la légèreté du code de SynopsX, et du fait que les besoins en matière de publication de sources XML-TEI sont très généralement comparables, il est très facile de se l’approprier pour construire notre application. 

Un tel choix présente plusieurs avantages :

- 1° il permet de bénéficier de développements déjà réalisés 
- 2° il permet d’inscrire le projet dans un cadre collectif très souple qui permet d’améliorer la qualité du code produit et la pertinence des choix de développements
- 3° il permet de bénéficier d’un logiciel également utilisé par d’autres ce qui lui garantie une meilleure maintenabilité dans le temps



