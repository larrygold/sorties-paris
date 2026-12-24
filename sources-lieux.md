
# Où trouver les événements de chaque lieu

Ce fichier sert à la veille hebdomadaire de Sorties Paris. Chaque lieu a sa clé (entre accents graves), qu'on utilise dans le champ `v` des événements. Pour une suggestion acceptée, la clé est `s-` suivi de son identifiant.

Mention « (à confirmer) » : la page n'a pas encore été vérifiée. La veille la corrige si elle ne marche pas et met à jour la date de vérification.

## Méthode de la veille

1. Ouvrir la page « Agenda » du lieu. Si elle ne se charge pas, essayer « Aussi ».
2. En secours, chercher sur le web : `<nom du lieu> agenda <mois> <année>`. Les pages paris.fr/evenements, 75.agendaculturel.fr, unidivers.fr et agenda.parisjetaime.com donnent souvent la date, l'heure et le prix.
3. Ne garder que ce qui a lieu dans Paris intra-muros. Les conférences doivent rester accessibles, pas trop techniques (modèle : les Lundis Philo de Charles Pépin).
4. Noter les vrais horaires. Pour un cycle ou une pièce, noter les jours de la semaine et leurs heures (champ `sched`). Pour un marché, un festival ou une expo ouvert tous les jours, mettre `"daily":true`, ou un `sched` avec les horaires. Si les jours ne sont pas connus, ne mettre ni `sched` ni `daily` : l'événement va dans « Dates inconnues » et n'est rattaché à aucune date. Si la date annoncée n'est pas certaine, ajouter `"tbc":true` : l'événement va dans « Dates inconnues ou à confirmer ». Ce qui est ouvert tous les jours ou presque (au moins 5 jours par semaine) s'affiche dans la section « Tous les jours ».
5. Marquer `"outdoor":true` ce qui se passe en plein air (marchés, illuminations, balades guidées, fêtes de quartier, expositions en extérieur…). Les jours de beau temps, l'appli met ces sorties en avant ; en chercher activement, surtout parmi les événements exceptionnels.
6. Indiquer l'état des places quand la billetterie l'affiche, et retirer ce qui est complet.
7. Chaque semaine, revérifier les événements à venir déjà dans l'agenda : places, horaire, prix, annulation. Les corrections vont dans `weekly-data.patch`, sous la clé `"AAAA-MM-JJ|Titre exact"`, par exemple {"st":"ok"}, {"t":"19:00","end":"20:30"}, {"price":"12 €"}, {"st":"complet"} (l'événement disparaît) ou {"cancel":true}. Les clés des événements passés sont supprimées.

## Sources transversales

- Que faire à Paris, week-end : https://www.paris.fr/quefaire/week-end
- Que faire à Paris, recherche par lieu : https://www.paris.fr/evenements (chercher le nom du lieu)
- Agenda culturel Paris : https://75.agendaculturel.fr/ (une page par lieu)
- Paris je t'aime : https://agenda.parisjetaime.com/
- Unidivers : https://unidivers.fr/ (horaires détaillés)

## MK2 Institut — `mk2odeon` `mk2bib` `mk2bastille` `mk2gambetta` `mk2loire` `mk2nation`

- Agenda : https://www.mk2.com/evenements-en-avant/evenements-mk2-institut
- Aussi : https://www.mk2.com/evenements/cycles-de-conferences
- Astuce : les pages mk2.com se chargent en JavaScript et restent illisibles pour la veille ; la page « Aussi » (cycles de conférences) donne au moins la prochaine date de chaque cycle et sa salle (vérifié le 15 novembre 2026). La page d'un cycle liste ses séances par salle. La clé du lieu dépend de la salle (Odéon, Bibliothèque, Bastille, Gambetta, Quai de Loire, Nation). Les Lundis Philo sont à l'Odéon.

## Théâtre de la Concorde — `concorde`

- Agenda : https://theatredelaconcorde.paris/programmation/scenes-ouvertes/
- Billetterie : https://billetterie.theatredelaconcorde.paris/list/events (la meilleure source : heures et « Sold out » pour chaque rencontre)
- Aussi : l'article paris.fr « la thématique de [mois] au Théâtre de la Concorde » (un par mois), par exemple https://www.paris.fr/evenements/la-confiance-la-thematique-de-novembre-au-theatre-de-la-concorde-126381
- Astuce : la billetterie et les pages paris.fr de chaque rencontre donnent l'heure exacte. Les séries (spectacles, chorale) y apparaissent sans horaire : la page paris.fr de l'événement donne les dates.

## Institut du monde arabe — `ima`

- Agenda : https://www.imarabe.org/fr/agenda (vérifié le 24 décembre 2026)
- Billetterie : https://billetterie.imarabe.org/list/events (vérifié le 22 novembre 2026 : la meilleure source, avec le mot « Complet » par séance)
- Astuce : cycle Falsafa (philosophie arabe), Jeudis de l'IMA. Les conférences « Histoires d'art » ont lieu au Grand Palais, pas à l'IMA. L'IMA Comedy Club (fin janvier) se propose comme festival.

## Académie du Climat — `climat`

- Agenda : https://www.academieduclimat.paris/
- Aussi : https://www.paris.fr/lieux/academie-du-climat-19860
- Astuce : au 22 novembre 2026, l'Académie accueille des personnes en hébergement d'urgence et a réduit ses activités ; la page d'accueil ne montre que trois rendez-vous. Fermée du 25 décembre 2026 au 4 janvier 2027.

## Sciences Po — `scpo`

- Agenda : https://www.sciencespo.fr/fr/evenements/ (la liste se charge en JavaScript, vide pour la veille au 15 novembre 2026 ; ouvrir directement les pages d'événements connues)

## La Bellevilloise — `belle`

- Agenda : https://www.labellevilloise.com/ (vérifié le 15 novembre 2026 ; heures et prix sur la page de chaque événement)
- Aussi : https://www.paris.fr/evenements (chercher « Bellevilloise »)

## Collège de France — `cdf`

- Agenda : https://www.college-de-france.fr/fr/agenda
- Aussi : « Les grands rendez-vous de [mois] » sur https://www.college-de-france.fr/fr/actualites
- Astuce : c'est gratuit et sans inscription, il faut venir 30 minutes avant. Ne garder que les grands événements et colloques grand public, pas les cours spécialisés. L'agenda est paginé : ouvrir aussi https://www.college-de-france.fr/fr/agenda?page=1 (et suivantes) pour les semaines d'après. Les « dialogues » du cours de Claire Denis (lundis 15h) invitent des personnalités.

## BnF – Le Collège à la Bibliothèque — `bnf`

- Agenda : https://www.bnf.fr/fr/agenda
- Aussi : https://www.bnf.fr/fr/agenda?quoi%5B0%5D=2585 (conférences seulement, vérifié le 24 décembre 2026)

## Maison de l'Amérique latine — `mal`

- Agenda : https://www.mal217.org/fr/agenda

## ENS Ulm — `ens`

- Agenda : https://www.ens.psl.eu/agenda (vérifié le 29 novembre 2026 ; la page de chaque événement donne la salle et le lien Eventbrite ; garder les EntretiENS et les tables rondes ouvertes à tous)

## Gaîté Lyrique — `gaite`

- Agenda : https://www.gaite-lyrique.net/agenda (vérifié le 22 novembre 2026 ; heures et intervenants sur la page de chaque rencontre)
- Aussi : pages par mois, qui se lisent mieux que la pagination : https://www.gaite-lyrique.net/agenda/2027/01/ , https://www.gaite-lyrique.net/agenda/2027/02/ (vérifié le 24 décembre 2026)

## IRIS – Pascal Boniface — `iris`

- Agenda : https://www.iris-france.org/evenements/ (vérifié le 24 décembre 2026 : de nouveau des débats ouverts au public sur place, 2 bis rue Mercœur, gratuits sur inscription ; écarter les visioconférences réservées aux adhérents)

## Philosophie Magazine — `philomag`

- Agenda : https://www.philomag.com/ (rubrique événements ; site bloqué pour la lecture automatique au 15 novembre 2026, passer par une recherche web)

## Maison de la Poésie — `poesie`

- Agenda : https://www.maisondelapoesieparis.com/
- Aussi : programme par mois, https://maisondelapoesieparis.com/programme/?mois=202701 (remplacer AAAAMM ; vérifié le 24 décembre 2026). Rencontres en général à 10 € (adhérents 5 €).

## Institut d'études avancées — `iea`

- Agenda : https://www.paris-iea.fr/fr/evenements

## Le Grand Continent — `gc`

- Agenda : https://legrandcontinent.eu/fr/evenements/debats
- Aussi : https://www.billetweb.fr/ (chercher « Grand Continent »)
- Astuce : la page des débats se lit bien (vérifié le 29 novembre 2026) ; elle mêle débats parisiens (souvent à l'ENS, 29 ou 45 rue d'Ulm) et étrangers (Aoste) : ne garder que Paris. Elle ne montre pas les cycles sur Billetweb : « Introduction à la géopolitique » (jeudis) et « Décoder la grande élection » de Jean-Yves Dormagen (lundis 19h30-21h à l'Institut Curie, 12 rue Lhomond, du 11 janvier au 8 mars 2027, https://www.billetweb.fr/cycle-decoder-la-grande-election). « Introduction à la géopolitique » s'est terminé le 17 décembre 2026.

## Maisons de la vie associative et citoyenne — type `asso`

Événements associatifs et citoyens ouverts à tous : apéros citoyens, soirées inter-associatives, rencontres, débats et conférences d'associations, ateliers gratuits pour adultes. Ils vont dans `weekly-data.events` avec `"type":"asso"` (et des thèmes `th` si c'est un débat). Ne pas garder les permanences, les formations réservées aux associations ni les activités pour enfants.

### MVAC du Quartier latin (5e et 6e) — `mvac5`

- Agenda : https://www.paris.fr/lieux/maison-de-la-vie-associative-et-citoyenne-du-quartier-latin-5e-et-6e-arrondissements-3320 (vérifié le 24 décembre 2026 : horaires et fermetures seulement, aucun événement ; l'agenda de l'Union rationaliste est la meilleure source)
- Aussi : https://mairie05.paris.fr/pages/maison-des-associations-10928 ; https://union-rationaliste.org/agenda/ (Rencontres Sciences et culture, en général un jeudi à 19h, gratuit sur inscription HelloAsso) ; page Facebook maisonasso0506
- Astuce : soirées inter-associatives deux fois par an (juin et décembre). Fermée pendant les vacances de Noël (du 21 décembre au 2 janvier en 2025-2026).

### MVAC du 11e — `mvac11`

- Agenda : https://www.paris.fr/lieux/maison-de-la-vie-associative-et-citoyenne-du-11e-arrondissement-3279 (vérifié le 24 décembre 2026 ; la recherche sur paris.fr/evenements donne peu de résultats)
- Aussi : https://www.jds.fr/paris/administration-et-mairie/maison-de-la-vie-associative-et-citoyenne-du-11e-arrondissement-25253_L ; unidivers.fr
- Astuce : apéro citoyen chaque premier jeudi du mois, 19h-21h, gratuit (https://www.paris.fr/evenements/apero-citoyen-103173). Fermée du 19 décembre 2026 au 4 janvier 2027.

## Maison Heinrich Heine — `heine`

- Agenda : https://www.maison-heinrich-heine.org/ (vérifié le 15 novembre 2026 ; heure et intervenants sur la page de chaque événement)

## Maison de la Chimie — `chimie`

- Astuce : la salle accueille des colloques d'autres organisateurs. Chercher « Maison de la Chimie conférence grand public ».

## Péniche Nanna — `nanna`

- Astuce : chercher « Studio Descartes anti-conférence » sur paris.fr.

## Le Consulat Voltaire (tiers-lieu) — `consulat`

- Agenda : https://leconsulat.org/agenda/

## Librairie de Paris — `libparis`

- Agenda : https://www.librairie-de-paris.fr/ (le site bloque la lecture ; injoignable le 15 novembre 2026)
- Aussi : https://www.parislibrairies.fr/agenda.php (filtrer sur Librairie de Paris ; injoignable aussi le 15 novembre 2026, passer par une recherche web)

## Presse

### Le Monde — `lemonde` (35 € maximum)

- Agenda : https://ateliers.lemonde.fr/ (bloqué pour la lecture automatique au 15 novembre 2026 : passer par une recherche web, unidivers ou paris.fr)
- Aussi : chercher « Le Monde Festival » et « soirée Le Monde » avec le mois.
- Festivals du groupe : le Festival du Monde (septembre), et les festivals de M, le magazine du Monde, sur des sous-domaines dédiés (par exemple https://festival15ansdem.lemonde.fr/, site qui bloque la lecture automatique ; passer par Time Out ou paris.fr). Chercher aussi « festival M le magazine du Monde » et « Le Monde au Grand Rex ».

### Libération — `libe`

- Agenda : https://www.liberation.fr/evenements/ (bloqué pour la lecture automatique au 24 décembre 2026 : passer par une recherche web)
- Aussi : « Université Libé » sur https://www.pantheonsorbonne.fr/ (page injoignable le 15 novembre 2026)

### Courrier international — `courrier`

- Agenda : https://www.courrierinternational.com/ (rubrique événements)

### Le 1 hebdo – Les Lundis du 1 — `le1`

- Agenda : https://le1hebdo.fr/ (redirige vers le1.com ; au 24 décembre 2026, les Lundis du 1 sont devenus un podcast, sans événement public)

### Télérama — `telerama`

- Agenda : https://www.telerama.fr/ (rubrique « Télérama Dialogues »)
- Aussi : l'agora du Théâtre de la Ville, en partenariat avec Télérama : chercher « Théâtre de la Ville agora Télérama » sur paris.fr/evenements.

## Lieux des suggestions acceptées

### Fondation Jean-Jaurès — `s-jaures`

- Agenda : https://www.jean-jaures.org/accueil/evenements/ (vérifié le 24 décembre 2026 ; l'ancienne adresse /evenements renvoie une erreur)
- Astuce : l'heure n'est donnée que sur la page de chaque événement (souvent 18h30–20h30).

### Collège des Bernardins — `s-bernardins`

- Agenda : https://www.collegedesbernardins.fr/agenda
- Astuce : garder les grandes soirées-débats (19h30–21h, 12 € · réduit 6 € · soutien 25 €), pas les cours de théologie ni les pauses déjeuner. La page d'un événement affiche à la fois « Complet », « Annulé » et « Dernières places » : ces étiquettes ne veulent rien dire, l'état des places reste donc inconnu.

### Mémorial de la Shoah — `s-memorial`

- Agenda : https://www.memorialdelashoah.org/ (« programme » de la période en cours)
- Aussi : https://www.paris.fr/evenements (chercher « Mémorial de la Shoah »). Les pages paris.fr donnent l'heure et le prix.
- Billetterie : https://billetterie.memorialdelashoah.org/fr/evenements/rencontres (vérifié le 29 novembre 2026 : date, heure et prix de chaque rencontre ; écarter celles de Drancy, hors Paris)

### Théâtre de la Porte Saint-Martin — `s-portestmartin`

- Agenda : https://www.portestmartin.com/
- Billetterie : https://billetterie.portestmartin.fr/

### Le Lucernaire — `s-lucernaire`

- Agenda : https://www.lucernaire.fr/ (la page d'accueil ne montre que théâtre et cinéma ; les rencontres sont sur https://www.lucernaire.fr/event/)
- Aussi : https://www.paris.fr/evenements (chercher « Grand entretien Lucernaire »)
- Astuce : il y a aussi l'Impro-Philo de Laurence Devillairs, un mardi par mois à 19h30 (https://www.lucernaire.fr/theatre/impro-philo/).

### Les Plateaux Sauvages — `s-plateaux`

- Agenda : https://www.lesplateauxsauvages.fr/ (vérifié le 15 novembre 2026 ; programmation complète sur https://lesplateauxsauvages.fr/26-27-programmation/)

### Le Carreau du Temple — `s-carreau`

- Agenda : https://www.lecarreaudutemple.eu/
- Aussi : https://75.agendaculturel.fr/le-carreau-du-temple
- Astuce : cycle de rencontres de Salomé Saqué.

### La Maison des Canaux — `s-canaux`

- Agenda : https://lamaisondescanaux.fr/ (le site interdit la lecture automatique, constaté le 15 novembre 2026)
- Aussi : https://www.sortiraparis.com/en/lieux/82888-house-of-canals

## Festivals — type `fest`

Un festival se traite comme un lieu : on ne l'ajoute jamais directement à l'agenda, on le **propose** dans l'onglet Lieux. La veille l'écrit dans `weekly-data.sugs` sous la forme {"id","why","venue":{"name","arr","addr","url","about","kind":"festival"},"events":[…avec "type":"fest"]}. Il n'apparaît dans l'agenda qu'une fois accepté (clé `s-<id>`). On ne repropose pas un festival refusé (rejectedSugs). La même règle vaut pour un nouveau lieu qui n'est pas encore suivi (sans "kind":"festival").

- Agenda culturel, festivals du mois : https://75.agendaculturel.fr/festival/
- Gaîté Lyrique, festivals : https://www.gaite-lyrique.net/agenda/festival/
- Ville de Paris, « Les petits bonheurs parisiens de [mois] » : https://www.paris.fr/pages/les-petits-bonheurs-parisiens-de-novembre-25228
- Sortiraparis, « Que faire en [mois] à Paris » et le guide du week-end
- Time Out Paris, actualités : https://www.timeout.fr/paris/actualites
- Nuits de la lecture (janvier) : https://www.paris.fr/evenements/nuits-de-la-lecture-2027-le-programme-complet-127054
- Livres Hebdo, « Festivals littéraires : les incontournables de [mois] » (se lit bien, vérifié le 29 novembre 2026)
- Astuce : proposer TOUS les festivals parisiens à plusieurs événements, même si le thème n'est pas a priori dans ses goûts (par exemple VIEUX, le Festival : conférences, débats, food, cinéma, concerts, sport). Idées, littérature, cinéma, danse, cirque, food, salons grand public, fêtes de quartier. Les festivals de musique ont aussi leur place, sauf les énormes festivals de l'été (Lollapalooza, Solidays, Rock en Seine, We Love Green, Fête de l'Humanité…). Exclus aussi : les festivals réservés aux enfants et les marchés professionnels.
- Programme de l'année : https://parisjetaime.com/sortie-paris/135451/treteaux-nomades (calendrier des fêtes et festivals de Paris) et https://75.agendaculturel.fr/festival/ (festivals mois par mois, se lit bien).

### Festival StreetPress — `s-streetpress`

- Agenda : https://www.gaite-lyrique.net/agenda/2026/festival-streetpress/ (programme et horaires par salle)

### Rencontres Internationales Paris/Berlin — `s-ripb`

- Agenda : https://www.paris.fr/evenements/les-rencontres-internationales-paris-berlin-2026-126378

### Festival des 15 ans de M — `s-m15` · Paris en toutes lettres — `s-toutesl`

- Festivals annuels (novembre), terminés pour 2026 : rien à chercher avant l'automne 2027.

### Festivals acceptés en décembre 2026

- Nuits de la lecture — `s-nuitslecture` : https://www.paris.fr/evenements/nuits-de-la-lecture-2027-le-programme-complet-127054
- VIEUX, le Festival — `s-vieux` : https://www.vieuxlefestival.fr/
- De bouche à oreille (Centquatre) — `s-bouchoreille` : https://75.agendaculturel.fr/festival/
- Bastet Festival — `s-bastet` : https://75.agendaculturel.fr/festival/
- CinéBaltique — `s-cinebaltique` : https://75.agendaculturel.fr/festival/cinebaltique-festival-des-cinemas-estonien-letton-et-lituanien.html
- Amnesty Film Festival — `s-amnestyff` : https://www.paris.fr/evenements/amnesty-film-festival-2027-17eme-edition-129726
- Festival Allers-Retours (musée Guimet) — `s-allersretours` : https://www.sortiraparis.com/en/what-to-do-in-paris/cinema-series/articles/356409-allers-retours-festival-2027-sinophone-cinema-returns-to-the-guimet-museum
- Nouvel An chinois dans le 13e — `s-nouvelanchinois` : https://75.agendaculturel.fr/festival/nouvel-an-chinois-a-paris.html
- BiblioMania le Salon — `s-bibliomania` : https://75.agendaculturel.fr/festival/
- Festival Effractions (Gaîté Lyrique) — `s-effractions` : https://www.gaite-lyrique.net/agenda/festival/
- Festival du film d'aventure de Paris — `s-aventure` : https://www.terdav.com/festival (au 24 décembre 2026, dates 2027 pas encore publiées)
- Hyper Weekend Festival (Maison de la Radio) — `s-hyperweekend` : https://hyperweekendfestival.fr/ (22-24 janvier 2027 ; concerts à l'Auditorium à 20h et 22h30, au Studio 104 dès 17h)
- Festival Sons d'hiver — `s-sonsdhiver` : https://www.sonsdhiver.org/ (seul lieu parisien : Théâtre de la Cité internationale, 14e)
- Astuce : les événements de ces festivals sont dans `weekly-data.sugs` ; on les corrige à leur place.

## Lieux des événements exceptionnels — `gpalais` `defense` `tuileries` `champs` `notredame` `orsay40` `ldh` `parisfr`

- Grand Palais : https://www.grandpalais.fr/ ; patinoire d'hiver : https://legrandpalaisdeglace.fr/billetterie/
- Marchés de Noël : guide Sortiraparis des marchés de Noël de l'année.
- Musée d'Orsay : https://www.musee-orsay.fr/fr/programme/agenda (lecture automatique interdite au 24 décembre 2026 ; passer par paris.fr/evenements. Les 40 ans d'Orsay sont terminés.)
- `parisfr` : sélections de https://www.paris.fr/quefaire/week-end
- Astuce : pour les grands rendez-vous du mois, le guide Sortiraparis « What to do in Paris in [month] » se lit bien (vérifié le 22 novembre 2026) ; 75.agendaculturel.fr/festival/ et la page « petits bonheurs parisiens » de paris.fr étaient injoignables ce jour-là.

## Quand un lieu est ajouté

Si une nouvelle suggestion est acceptée ou si un lieu est ajouté dans l'appli, lui ajouter ici une section avec sa clé, la page de son agenda et une astuce.
