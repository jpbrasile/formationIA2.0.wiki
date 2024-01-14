
| Niveau        | Objectif                              | Quels outils                             | Mon prompt                                           | RAG                                                   | Scraping                                            | Context                                             | Multimodal                                         | API                                                | GPTs                                               | Agents                                             | RH                                                 |
|---------------|---------------------------------------|-----------------------------------------|------------------------------------------------------|------------------------------------------------------|-----------------------------------------------------|----------------------------------------------------|---------------------------------------------------|----------------------------------------------------|----------------------------------------------------|----------------------------------------------------|----------------------------------------------------|
| Débutant      | Utiliser des outils existants          | Copilot, Harpa, Perplexity              | [Astuces simples](https://github.com/jpbrasile/formationIA2.0/wiki/z1:-Prompt-pour-d%C3%A9butants) | Ressources existantes (copîlot,perplexity) ou mis en page web (Harpa)| avec Harpa.ai              | Prompt: "Synthétise ce que nous venons de discuter en détail"               | Copilot (dessin) et outils on line      | Utilisation de ressources à partir du navigateur                              |           |  | Chat avec Perplexity                |
| Intermédiaire | Maîtriser les concepts de base         | Choisir son LLM open source           | Formation au prompting   |Technique d'embedding | Formation au scraping                    | MEMGPT et LongGPT             | LLAVA1.5 et ComphyUI | Gorilla            | emploi des GPTs openAI        |     AutoGen         |   |
| Avancé        | Maîtriser l'état de l'art actuel       | Finetuning, Création de MOE | Prompt optimisé par programmation                   | Création de base de données locales       | AgentSearch et Wiki search | Gestion avancée du contexte (compactage)                        | Développement de solutions multimodales personnalisées | Conception d'API robustes pour des applications à grande échelle | Utilisation de GPT-4 et autres modèles avancés     | Développement d'agents autonomes capables d'apprentissage continu | Stratégies pour le développement de talents en IA et gestion des changements technologiques |


### Gestion de la Longueur du Contexte pour les LLM - Cheat Sheet

**Mise en Situation** : Vous êtes un expert en analyse de données utilisant un LLM pour extraire des insights.

**Contexte Général** : `[contexte] Je suis débutant en IA et j'ai 7 ans [/contexte]`

#### 1. **Concision et Pertinence**
   - **Avant** : "J'étudie l'IA depuis quelques mois et j'ai déjà appris le Python, le traitement des données, et un peu de machine learning. Comment puis-je améliorer mon modèle de prédiction des prix ?"
   - **Après** : `[contexte] Expert en IA depuis 7 mois [/contexte] Améliorer modèle prédiction prix ?`

#### 2. **Résumé de Contexte**
   - **Utilisation** : "Dans notre dernière conversation, nous avons discuté de la régression linéaire. `[contexte] Expert en régression linéaire [/contexte]` Quels sont les meilleurs moyens de tester la précision de mon modèle ?"

#### 3. **Références Contextuelles**
   - **Exemple** : "Pour revenir à notre discussion sur les ensembles de données, quel est le meilleur outil pour les nettoyer ?"

#### 4. **Division de Tâches**
   - **Approche** : Traiter séparément "Nettoyage de données" et "Analyse de données". Après chaque partie, faire un résumé.

#### 5. **Liens et Références**
   - **Méthode** : "Concernant mon projet sur GitHub (lien), comment puis-je améliorer le code ?"

#### 6. **Résumé de Dialogue**
   - **Pratique** : `[contexte] Précédemment discuté de l'optimisation de code [/contexte]` Conseils pour la prochaine étape ?

#### 7. **Suivi de Contexte du Modèle**
   - **Astuce** : Se fier à la capacité du modèle à se rappeler des points clés sans répétition.

#### 8. **Nettoyage des Entrées**
   - **Stratégie** : Supprimer les détails obsolètes ou répétitifs au fur et à mesure.

#### 9. **Compression de Texte**
   - **Outil** : Utiliser des résumés automatisés pour préparer les questions.

#### 10. **Reformulation**
   - **Exemple** : Passer de "Quelles sont les étapes pour analyser un grand ensemble de données ?" à "Analyser grand dataset : étapes principales ?"

**Formatage pour Réponse Chatbot** :
- **Concis** : Réponses directes, axées sur les solutions.
- **Clair** : Utilisation de listes, puces, ou étapes numérotées.
- **Contextualisé** : Réponses alignées sur le contexte fourni.

**Prompt de l'Utilisateur :**
"Explique-moi comment débuter en programmation avec des conseils spécifiques. S'il te plaît, réponds en suivant ce format : '. [Conseil]* : [Explication]'. Utilise des balises Markdown pour le formatage."

**Réponse Attendue du Chatbot :**


. **Choisis un Langage de Programmation*** : Commence par sélectionner un langage de programmation adapté aux débutants, comme Python ou JavaScript, qui sont largement utilisés et disposent de nombreuses ressources d'apprentissage.

. **Apprends les Fondamentaux*** : Assure-toi de comprendre les concepts de base comme les variables, les boucles, et les fonctions. Les fondamentaux sont cruciaux pour construire des compétences solides en programmation.

. **Pratique Régulièrement*** : La pratique est essentielle. Commence par des exercices simples et augmente progressivement la difficulté.

. **Utilise des Ressources en Ligne*** : Profite des cours en ligne gratuits, des tutoriels vidéo, et des forums pour apprendre et obtenir de l'aide.

. **Travaille sur des Projets Personnels*** : Appliquer tes connaissances sur de....

Suivi de séquence:  
Guide-moi étape par étape pour développer une application web simple en tant que débutant. Suis la séquence suivante 1:  sélection des technologies,2:  suivi de la programmation front-end, 3: back-end, 4: les tests, 5:  déploiement. Décris brièvement ce que je dois faire à chaque étape. Est-ce un meilleur prompt ?

Bien sûr, voici un exemple de dialogue de bout en bout entre l'utilisateur et le chatbot, avec une réponse initiale du chatbot suivie d'un rebond de l'utilisateur qui demande une amélioration :

Dialogue Initial
Utilisateur :
"Guide-moi étape par étape pour développer une application web simple en tant que débutant. Suis la séquence suivante 1: sélection des technologies, 2: programmation front-end, 3: back-end, 4: les tests, 5: déploiement. Décris brièvement ce que je dois faire à chaque étape."

Réponse du Chatbot :
"1. Sélection des Technologies : Choisissez HTML, CSS et JavaScript pour le front-end et Node.js pour le back-end.

Programmation Front-End : Créez la structure de votre site avec HTML, ajoutez du style avec CSS, et rendez-le interactif avec JavaScript.
Programmation Back-End : Utilisez Node.js pour créer votre serveur et gérer les requêtes.
Tests : Testez votre site pour vous assurer qu'il fonctionne bien sur différents navigateurs et appareils.
Déploiement : Déployez votre site en utilisant une plateforme comme Netlify ou Heroku."
Rebond de l'Utilisateur
Utilisateur :
"Non, car je cherche des informations plus détaillées sur chaque étape, tu peux mieux faire. Par exemple, pour la sélection des technologies, peux-tu expliquer pourquoi choisir certaines technologies plutôt que d'autres et donner des exemples de cas d'utilisation ?"

Réponse Améliorée du Chatbot
"Absolument, voici plus de détails :

Sélection des Technologies : HTML, CSS et JavaScript sont les piliers du développement web front-end, utilisés pour créer l'interface utilisateur. Pour le back-end, Node.js est populaire car il permet de coder le serveur en JavaScript, ce qui est idéal pour les débutants familiers avec ce langage. Si votre application nécessite des interactions complexes avec la base de données, Python avec Django peut être une meilleure option pour sa simplicité et sa puissance.

Programmation Front-End : Commencez par HTML pour structurer votre page, utilisez CSS pour le design et la mise en forme, et JavaScript pour ajouter des fonctionnalités dynamiques. Par exemple, utilisez JavaScript pour créer des formulaires interactifs.

Programmation Back-End : Avec Node.js, vous pouvez gérer les requêtes HTTP, connecter votre application à une base de données et créer des API. Par exemple, utilisez Node.js pour développer une API RESTful pour gérer les interactions utilisateur.

Tests : Utilisez des frameworks comme Jest (pour JavaScript) ou PyTest (pour Python) pour tester votre application. Assurez-vous qu'elle fonctionne correctement sur différents navigateurs (cross

-browser testing) et qu'elle est responsive sur différents appareils.

Déploiement : Netlify est idéal pour les projets front-end simples, tandis que Heroku offre plus de flexibilité pour les applications full-stack. Le déploiement sur ces plateformes implique généralement de lier votre repository Git et de suivre un processus de déploiement continu. Pour une application basée sur Node.js, Heroku gère automatiquement les détails du serveur, ce qui facilite le processus pour les débutants."
Ce format de réponse offre une explication plus approfondie à chaque étape, répondant ainsi à la demande de l'utilisateur pour des informations plus détaillées et contextuelles.


## Comment Faire un Bon Prompt

### Clarté
- **Définir clairement l'objectif :** Spécifier ce que vous voulez obtenir du modèle.
- **Langage précis :** Utiliser un langage clair et direct pour éviter les ambiguïtés.

### Concision
- **Brefs et directs :** Garder les prompts courts pour éviter de diluer l'objectif.
- **Éliminer le superflu :** Supprimer les informations non essentielles.

### Contexte
- **Fournir un contexte nécessaire :** Inclure des informations pertinentes pour la compréhension.
- **Pas de surcharge :** Éviter de donner trop de détails qui pourraient embrouiller.

### Stratégies Spécifiques
- **Chain of Thought :** Utiliser pour des problèmes complexes, en décomposant les étapes.
- **Role Playing :** Adopter un point de vue ou un rôle spécifique pour des réponses personnalisées.
- **Tree of Thought :** Explorer différentes branches ou possibilités d'un sujet.

### Adaptation
- **Flexibilité :** Adapter le style du prompt en fonction des besoins spécifiques.
- **Apprentissage par essais et erreurs :** Affiner les prompts en fonction des réponses obtenues.

| Objectif                       | Template                                                      | Exemple                                                                                          |
|--------------------------------|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| Chain of Thought               | "Pour résoudre [problème], considérons les étapes suivantes: [étapes]." | "Pour résoudre [un problème de mathématiques complexe], considérons les étapes suivantes: [décomposer le problème, identifier les formules nécessaires, appliquer les étapes une à une]." |
| Tree of Thought                | "Explorons les différentes options pour [situation] : [options]." | "Explorons les différentes options pour [choisir un cadeau d'anniversaire] : [considérer les intérêts de la personne, fixer un budget, explorer des idées uniques]." |
| Question Simple avec Contexte  | "En tant que [rôle], comment puis-je aborder [problème/contexte] ?" | "En tant que [manager d'équipe], comment puis-je aborder [l'amélioration de la communication au sein de l'équipe] ?" |
| Role Playing                   | "Si j'étais [personnage/role], comment résoudrais-je [problème] ?" | "Si j'étais [un chef cuisinier], comment résoudrais-je [le défi de créer un menu innovant] ?" |
| Format de Sortie Spécifique    | "Liste les [informations] sous forme de points clés."            | "Liste les [avantages de l'apprentissage en ligne] sous forme de points clés."                 |
| Reformulation Concise          | "Résume [texte/contenu] en quelques phrases claires."           | "Résume [un article scientifique complexe] en quelques phrases claires."                       |
| Reformulation Détaillée        | "Développe sur [concept/argument] en détail."                   | "Développe sur [les impacts du changement climatique] en détail."                              |
| Analyse Critique               | "Quels sont les points forts et les points faibles de [argument/idée] ?" | "Quels sont les points forts et les points faibles de [l'utilisation des énergies renouvelables] ?" |
| Réponse avec Human Feedback    | "Non, [réponse initiale]. Tu peux mieux faire parce que [raison]." | "Non, [les coûts sont trop élevés]. Tu peux mieux faire parce que [il existe des alternatives plus abordables]." |
| Combinaison de Techniques      | "Utilise [technique 1] et [technique 2] pour explorer [sujet]."  | "Utilise [Chain of Thought] et [Analyse Critique] pour explorer [les stratégies de marketing numérique]." |
