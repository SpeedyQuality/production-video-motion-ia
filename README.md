# Production vidéo motion, pilotée par l'IA

[![Aperçu de la page interactive](assets/img/apercu-page.jpg)](https://speedyquality.github.io/production-video-motion-ia/)

Je suis ingénieur d'affaires en protection foudre. Sur LinkedIn, je publie des vidéos courtes pour faire comprendre le métier : comment fonctionne un paratonnerre, pourquoi une pointe simple ne protège pas toute une église, ce qu'est une surtension.

Je voulais un rendu haut de gamme et des vidéos qui ne se ressemblent pas, sans logiciel de montage ni budget, sur deux postes dont un sans droits administrateur. J'ai donc monté un atelier où chacun a son rôle.

Tout repose sur des **items** modélisés une fois : bâtiments en 3D, paratonnerres reproduits d'après les plans du fabricant, calculs normatifs, rendus, ambiances sonores. Ils sont assemblés en **presets**, des scènes paramétrables. Pour chaque vidéo, je donne une phrase de brief, un agent IA compose un scénario de quelques kilo-octets, je le relis, puis ma machine fabrique la vidéo, la contrôle et la numérote. Chaque vidéo garde ainsi la même trame et la même énergie, pour un coût minime.

Quand aucun preset ne convient, l'agent écrit un nouvel item ou un nouveau preset ; je le relis avant qu'il rejoigne le catalogue. L'oscilloscope de la vidéo « Surtension » est né comme ça.

**Commencez par la [page interactive](https://speedyquality.github.io/production-video-motion-ia/)** : le flux, les items et ce qu'ils alimentent, les presets, puis un scénario réel décortiqué.

## Le fonctionnement en deux pages

[**fonctionnement.pdf**](fonctionnement.pdf) : le logigramme (qui intervient, à quel moment : consignes, items, presets, décisions, relectures, boucles de correction), puis la synthèse sur une page.

[![Logigramme du fonctionnement](assets/img/fonctionnement-p1.jpg)](fonctionnement.pdf)

## Des items réutilisés partout

[![Items et presets](assets/img/apercu-items.jpg)](https://speedyquality.github.io/production-video-motion-ia/#items)

---

Projet personnel. Les extraits viennent de vidéos réalisées pour LinkedIn, sans le carton de contact. Le code du moteur n'est pas publié.

Code de la page : licence MIT. Vidéos et images : tous droits réservés. Police Archivo : licence SIL OFL (`assets/fonts/`).
