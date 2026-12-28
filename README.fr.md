# Tableau de passation

**Un tableau de passation de fin de journée pour les petites équipes, local d'abord, aucun compte, aucun abonnement : points du matin écrits en français, anglais et espagnol, interface en 76 langues.**

**Outil en ligne :** https://oviainc.github.io/handover-board/

![Déroulement : ajouter les éléments ouverts du jour, les éléments se reportent, le point du matin sort](assets/workflow.svg)

![Aperçu de l'outil : un tableau avec des lignes d'éléments ouverts et des badges d'âge](assets/preview.svg)

## Ce que nous avons construit

Nous avons construit ce tableau pour le moment que chaque petite équipe connaît : la journée se termine, une partie du travail est faite, et une autre partie a encore besoin d'un endroit pour demain. Lorsque les éléments ouverts vivent dans la mémoire, dans des fils de discussion ou sur papier, les plus discrets se perdent. Ici, chaque élément ouvert se trouve sur un seul tableau, avec un responsable et un âge, jusqu'à ce que le travail se ferme avec une note.

Avec cet outil, nous :

- Ouvrir sur une **entreprise fictive de démonstration**, Verano Studio, dont la passation de fin de journée porte cinq éléments ouverts en anglais, en français et en espagnol avec leurs responsables, leurs âges et leurs marques d'échéance déjà visibles, et deux éléments déjà fermés avec leurs notes, sous une bannière clairement indiquée, pour que le point du matin ait déjà de quoi travailler ; un clic efface la démonstration définitivement et repart de zéro
- Ajoutons un **élément ouvert** en quelques secondes : le texte, le nom du responsable, la date d'ajout et une date d'échéance facultative
- Consignons une **prochaine action** pour chaque élément ouvert : définie à l'ajout, ou définie, modifiée ou effacée plus tard depuis la liste des éléments ouverts ; l'action s'affiche sur le tableau, se compte dans une vue Par prochaine action, voyage avec la sauvegarde JSON et s'imprime sur la ligne de l'élément dans le point du matin, pour que la personne qui prend la suite parte d'une action, pas d'un sujet
- Consignons une **confirmation de réception** pour chaque élément ouvert : la personne qui prend la suite confirme par son nom depuis la liste des éléments ouverts, le tableau garde le nom et la date sur l'élément, une vue Par confirmation compte les éléments confirmés et ceux qui ne le sont pas encore, et le point du matin imprime la confirmation sur la ligne de l'élément, pour qu'une passation ne soit complète que lorsque quelqu'un l'a confirmée, pas lorsqu'elle a été écrite
- Consignons une **priorité** pour chaque élément ouvert : haute, normale ou basse, définie à l'ajout ou modifiée sur place depuis la liste des éléments ouverts ; la priorité s'affiche sur le tableau, se compte dans une vue Par priorité, voyage avec la sauvegarde JSON et s'imprime sur la ligne de l'élément dans le point du matin, avec le compte des éléments à priorité haute, pour que la personne qui prend la suite commence par ce qui ne peut pas attendre au lieu de reclasser toute la liste depuis le début
- Laissons les éléments ouverts **se reporter de jour en jour automatiquement** : le tableau montre toujours chaque élément ouvert, sans copie quotidienne et sans nouvelle liste à commencer chaque matin
- Montrons **l'âge de chaque élément ouvert en jours**, classé par badge : les éléments récents se lisent simplement, les plus anciens ressortent avec des badges plus forts, et les plus vieux ne peuvent pas se cacher
- Lisons les éléments ouverts **par responsable** dans une vue Par responsable : chaque responsable nommé au dossier avec son nombre d'éléments ouverts et sa part, l'âge de son élément ouvert le plus ancien, et ses nombres d'éléments en retard et à priorité haute, triés par nombre d'éléments ouverts puis par élément le plus ancien, les éléments sans responsable étant montrés à part sur leur propre ligne, pour que le travail porté par un seul nom trop longtemps, et le travail porté par aucun nom, soient tous deux des nombres à la passation
- Regroupons les éléments ouverts **par âge** dans une vue Par âge : frais jusqu’à deux jours, reportés de trois à six jours, et anciens à sept jours ou plus, le point du matin comptant les éléments anciens, pour qu’un élément reporté à travers de nombreuses passations se lise comme le problème chronique qu’il est, et non comme une note fraîche
- Grouper les éléments ouverts **par date d'échéance** dans une vue Par date d'échéance : en retard, à échéance aujourd'hui, à échéance dans les 7 prochains jours, à échéance plus tard, et sans date d'échéance définie, chacun avec son nombre et sa part des éléments ouverts, pour que tout le tableau se relise au regard des échéances convenues pour lui, et qu'un élément sans échéance se tienne dans son propre groupe au lieu de dériver sans être vu
- Regroupons les éléments fermés **par délai de clôture** dans une vue Par délai de clôture : chaque élément fermé selon le temps qu'il est resté ouvert, fermé le jour même, en un ou deux jours, en trois à six jours, ou après sept jours ou plus, chaque groupe avec son nombre et sa part des éléments fermés, et le délai moyen de clôture lu depuis les dates au dossier, pour que le tableau se mesure à ce qui se ferme et à la vitesse à laquelle cela se ferme, pas à ce qui s'est écrit
- Regroupons les éléments fermés **par responsable** dans une vue Fermés par responsable : chaque élément fermé selon le responsable nommé dessus, chaque responsable avec son nombre de fermés, sa part des éléments fermés, et son délai moyen de clôture lu depuis les dates au dossier, les éléments sans responsable étant montrés à part, pour que qui a réellement fermé le travail, et à quelle vitesse, soit un nombre à la passation, pas seulement qui le porte encore
- Lisons chaque élément **par mois** dans une vue Par mois : chaque élément regroupé selon le mois où il a été ajouté, le mois le plus récent d'abord, chaque mois avec ses éléments ajoutés, combien sont encore ouverts et combien se sont fermés, et sa part de tous les éléments, les éléments sans date utilisable étant montrés à part, pour que le volume et la clôture dans le temps soient des nombres à la passation, pas un total unique qui les aplatit
- Signalons les éléments **à échéance aujourd'hui** et les éléments **en retard**, lus depuis la date d'échéance au dossier, pour que l'urgence vienne du tableau et non de la mémoire
- Fermons un élément seulement avec une **note de fermeture** : le tableau demande la note, refuse une note vide, et garde la note et la date de fermeture au dossier
- Gardons les **éléments fermés visibles** dans une liste des éléments fermés, avec leurs notes de fermeture et leurs dates de fermeture, pour que la raison de la sortie d'un élément du tableau puisse toujours se relire
- Composons un **point du matin** à partir du dossier seulement : le nombre d'éléments ouverts, les éléments à échéance aujourd'hui, les éléments en retard, le plus ancien élément ouvert avec son âge, et la liste complète des éléments ouverts avec leurs responsables et leurs prochaines actions, prêt à copier dans un message ou à lire à voix haute
- Travaillons dans l'ensemble complet des langues OVIA depuis un seul **sélecteur de 76 langues**, avec le point du matin construit en français, en anglais ou en espagnol, dans la langue choisie
- Exportons et importons une **sauvegarde JSON** de tout, pour que le dossier puisse passer sur un autre appareil ou être gardé comme copie à un moment donné

## Pour qui nous l'avons construit

Les petites équipes qui transmettent le travail en fin de journée : équipes de service, studios, commerces, équipes de terrain, cabinets, bureaux, et toute équipe où une tâche commencée par une personne peut être terminée par une autre, et où le matin a besoin d'une réponse claire à une seule question, qu'est-ce qui reste ouvert.

## Les langues, correctement

L'interface porte l'ensemble complet des langues OVIA : un **sélecteur de 76 langues**, l'anglais comme source, les libellés français et espagnols rédigés à la main, et les 73 autres langues passant par le même flux de traduction que le site OVIA. Le point du matin reste rédigé en **français, en anglais ou en espagnol**, dans la langue rédigée à la main choisie pour lui. Chaque libellé, chaque marque, chaque demande de fermeture et le texte du point, dans chacune de ces trois langues, sont écrits dans cette langue, sans passer par une traduction mot à mot automatique. Le tableau bascule dans son ensemble, pour qu'une équipe puisse mener la passation dans la langue où la journée se travaille.

## Comment l'avantage se construit

- **Vos données s'accumulent ici.** Chaque élément que nous ajoutons, faisons vieillir et fermons avec une note rend le dossier plus précieux. Cet historique structuré et grandissant de ce qui est resté ouvert et de la raison de sa fermeture forme un coût de changement qu'aucune liste vierge ne peut égaler.
- **La profondeur des langues est le créneau.** Les outils de tâches mondiaux ajoutent souvent les langues comme une mince couche de traduction. Nous avons écrit tout le déroulement, les demandes de fermeture et le point du matin, en français, en anglais et en espagnol dès le départ, et l'interface porte 76 langues.
- **Le report crée l'habitude.** Un tableau qui ramène la veille tout seul s'installe dans le rythme quotidien : finir la journée, commencer la journée. Un outil qui s'installe dans ce rythme reste.
- **La note de fermeture s'accumule.** Chaque élément fermé porte sa note et sa date, pour que les tendances deviennent visibles avec le temps : quels types d'éléments traînent, quels responsables portent le travail le plus ancien, et quelles dates d'échéance glissent sans cesse.
- **L'âge est honnête.** Un élément ne peut pas paraître neuf en étant copié sur une liste fraîche. L'âge sur le tableau se compte depuis la date d'ajout, au dossier, chaque jour.
- **La priorité fait partie du dossier.** Ce qui ne peut pas attendre s'écrit sur l'élément lui-même, dans l'un de trois niveaux que toute l'équipe lit de la même façon, sans rester dans la tête de la personne qui s'en va. Les éléments à priorité haute restent visibles dans la vue Par priorité et sur leurs lignes du point, et un élément sans priorité définie se lit comme tel, pour que l'équipe entrante n'ait jamais à deviner quel élément compte le plus.
- **La confirmation boucle la boucle.** Un élément écrit n'est qu'envoyé ; il est transmis lorsque l'équipe entrante le confirme. Le nom de la personne qui confirme et la date se trouvent sur le même dossier que le responsable et la prochaine action, et les éléments que personne n'a confirmés restent visibles dans la vue Par confirmation, pour que rien ne dépende d'une réponse dans un fil de discussion pour prouver que la passation est arrivée.
- **La prochaine action fait partie du dossier.** Un élément ouvert qui ne nomme qu'un sujet dépend encore de la mémoire pour la suite. Ici, l'action se trouve sur le même dossier que le responsable et la date d'échéance, et un élément sans action se voit comme tel dans la vue Par prochaine action, pour que le tableau montre non seulement ce qui reste ouvert, mais ce qui est réellement prêt à transmettre.
- **Les échéances se relisent, elles ne se retiennent pas.** Une date d'échéance écrite sur un élément n'est qu'une marque tant que le tableau ne les relit pas toutes : la vue Par date d'échéance groupe tout le tableau selon les dates au dossier, pour que ce qui est déjà en retard, ce qui arrive cette semaine et ce qui ne porte aucune date soient des nombres à la passation, et qu'un élément sans échéance se voie comme exactement cela au lieu de vieillir en silence.
- **La responsabilité se relit, elle ne se suppose pas.** Le responsable écrit sur un élément n'est qu'une étiquette tant que le tableau ne le relit pas : la vue Par responsable compte ce que chaque nom porte réellement, l'âge de son élément le plus ancien, et la part déjà en retard ou marquée haute, et elle garde les éléments sans responsable sur leur propre ligne, pour qu'un responsable surchargé et un élément sans responsable se voient tous deux avant le début de la journée, et non après sa fin.
- **Les groupes d’âge rendent le chronique visible.** Un âge seul sur une ligne se survole facilement ; la vue Par âge regroupe tout le tableau, pour que le groupe des anciens, les éléments ouverts depuis sept jours ou plus, soit un nombre que l’équipe lit chaque jour, et qu’un tableau sans élément ancien le dise clairement.
- **La clôture se mesure, elle ne se suppose pas.** Un tableau peut paraître actif alors que rien ne se termine. La vue Par délai de clôture relit chaque élément fermé au regard des dates de son propre dossier, pour que le temps pendant lequel le travail est réellement resté ouvert, et le fait que ce temps diminue ou non, soient des nombres à la passation au lieu d'impressions.
- **Le débit se relit, il ne se suppose pas.** La charge ouverte montre qui porte encore le travail ; elle ne montre jamais qui l'a terminé. La vue Fermés par responsable relit chaque élément fermé selon le responsable dessus, avec son délai moyen de clôture, pour qu'un nom portant les éléments ouverts les plus anciens et un nom fermant le plus vite soient tous deux visibles avant l'attribution du lendemain.
- **Le temps se relit, il ne se totalise pas.** Un total unique dit combien de travail le tableau a porté en tout ; il ne dit jamais quand il est arrivé ni s'il s'est fermé. La vue Par mois relit chaque élément selon le mois où il a été ajouté, avec ses nombres d'ouverts et de fermés, pour qu'un mois chargé, un mois calme et un mois où la clôture a glissé se voient tels qu'ils sont, mois contre mois.
- **Le point voyage.** Le point du matin est un texte simple construit à partir du dossier, pour que le tableau rejoigne les personnes par les outils de messagerie qu'une équipe utilise déjà, et que de nouveaux utilisateurs découvrent le tableau par le point lui-même.

## Local d'abord et privé

Il n'y a aucun compte et aucun serveur. Tout est stocké uniquement dans le stockage local du navigateur, sur l'appareil où l'outil est utilisé. Rien n'est envoyé nulle part. Exportez une sauvegarde régulièrement, et importez-la sur un autre appareil au besoin.

## Utilisation

Ouvrez l'outil, ajoutez les éléments ouverts du jour avec leurs responsables avant la fin de la journée, et construisez le point du matin au début du jour suivant. Fermez les éléments à mesure que le travail aboutit, avec une courte note à chaque fois. Aucune étape d'inscription ne se met en travers.

## La version gérée : Run It From One Desk

Nous avons conçu le Tableau de passation comme la porte d'entrée gratuite de **Run It From One Desk**, le système OVIA pour piloter la journée depuis un seul endroit. Le tableau reste gratuit dans tous les cas, et le dossier reste le vôtre. Lorsque la passation dépasse un seul tableau, le système géré reprend le même rythme : éléments ouverts, responsables, dates d'échéance, âges et notes de fermeture gardés sur un seul bureau, le point du matin prêt avant le début de la journée, et la journée plus large, messages, documents et suivis, pilotée depuis le même endroit. Le système est simplement là lorsque le travail mérite d'être confié.

## Licence

MIT, voir `LICENSE`.
