**Bravo après la première étape vous savez tout faire!**

- Vous disposez d'un expert en tout, avec un savoir actualisé de tout ce qui se passe sur le web: c'est votre encyclopédie ambulante, votre traducteur multilingue, votre professeur dédié, votre programmeur informatique, votre rédacteur en chef, votre secrétaire de rédaction et bien plus encore !
- Quid du traitement de documents internes ? Il suffit de les stocker sur le web, pour qu'il deviennent accessibles à nos outils IA. Même les prises de notes, transformées en image, peuvent être traités  
- Vous transformez vos idées en dessins parfaits.
- Vous avez des propositions de réponses pour tout les mails que vous recevez, et plus généralement plus de 100 fonctions vous sont proposées bien adaptées à la page web active sur Chrome. Ainsi résumer une vidéo YouTube avec sa chronologie correspondante se fait en un clic.
- Vous devenez un super scientifique avec toutes les fonctionnalités de Wolfram Alpha disponible par simple requête textuelle.

J'ai demandé à ChatGPT lui-même ce qu'il en pensait. [Voilà sa réponse !](https://github.com/jpbrasile/formationIA2.0/wiki/zzz1%E2%80%90-les-m%C3%A9tiers-impact%C3%A9s-par-l'IA)

**Si l'IA peut tout faire dès à présent, je n'ai plus besoin de continuer mon tuto ?** 
La réponse est à la fois oui et non: 
- oui car les outils qui vous sont fournis sont très puissants et peuvent effectivement faire beaucoup de choses
- non car ces outils, "des Ferrari de l'IA" vous permettent certes de vous conduire très vite à votre objectif mais vous ne savez probablement pas encore la conduire. 
- La suite du tuto se fera donc essentiellement en utilisant ces outils, et ceux qu'ils nous permettront de forger, pour améliorer encore nos capacités et notre maîtrise de l'IA    

## Notre deuxième challenge : devenir programmeur grâce à l'IA

Le tableau résumant les capacités de nos outils (en fin de [Home](https://github.com/jpbrasile/formationIA2.0/wiki)) montrent une carence dans l'exécution de codes informatiques tels que Python par ces derniers. L'emploi de Python est pourtant obligatoire si on veut aller plus loin dans nos LLM. Mais rassurez vous c'est l'IA qui va faire la majeure partie du boulot!  
D'ailleurs ce wiki présentera nos requêtes associées aux hyperliens fournissant la réponse. Ainsi la réponse dans trois mois sera-t-elle différente car l'IA évolue très vite et les solutions d'aujourd'hui ne sont pas celles de demain 
## Road Map:
### Avec quels outils ?
- 4 options sont possibles:
   - **sur votre PC**: l'avantage est la simplicité du déploiement du LLM, mais il nous faut installer Python, Git ,Anaconda, LM Studio et VS Code
      - **Python** est le langage de programmation que nous allons mettre en œuvre
      - **Git** est un programme qui nous permet de "couper/coller" des logiciels hébergés par d'autres sur GitHub
      - **Anaconda** nous permet d'encapsuler les ressources nécessaires à leurs mises en œuvre dans un environnement qui ne déborde pas sur les autres (nous y reviendrons)
      - **LM Studio** permet de télécharger en un clic les LLM hébergés sur HuggingFace et de les mettre en œuvre 
        - en mode chat (il conserve alors l'historique de la conversation)
        - ou en mode API (il est alors accessible à partir d'un programme Python)
      - **VS Code** permet d'éditer le code python (ou autre) et le faire tourner dans un terminal  
    - **Sur Colab**: Il n'y a plus besoin d'installer le moindre environnement: Colab nous offre un environnement prédéfini sous forme de notebooks Jupyter
    - **Sur un PC virtuel situé sur le Cloud** : C'est une option en général payante qui vous permet de l'utiliser partout (à condition d'être connecté)
    - **Directement sur votre navigateur** :  avec [websd](https://websd.mlc.ai/#text-to-image-generation-demo)  et [web-LLM](https://github.com/mlc-ai/web-llm): les modèles sont téléchargés dans le cache lors de leurs premiers emplois. Ensuite les requêtes sont donc bien plus rapide.  


#### Travail en local : Créons notre environnement avec l'aide de l'IA :      
[- Perplexity:- Comment installer Python sur PC Windows? - Comment installer Git ? - Comment installer Anaconda ? Donne le {résultat} sous forme markdown présenté sous forme de chaîne de caractères suivant le format """ {résultat} """. N'écris rien avant, ni après.](https://github.com/jpbrasile/formationIA2.0/wiki/Python,-Git,-Colab-sur-PC)
- Avec ce prompt, je ne consomme qu'une ressource copilot de Perplexity au lieu de 3 (5 ressources renouvelées toutes les 4 heures) et j'obtiens une réponse que je peux couper/coller dans la page "z1: installation de Python, Git et anaconda sur PC).(En fait, j'ai relancé la requête sans activer copilot et ça marche très bien aussi!) 
- J'ai mis la page en hyperlien. Celle-ci comporte un hyperlien [BACK] qui permet de revenir à la page initiale. Pour avoir cet hyperlien sans sortir du mode édition, il suffit d'ouvrir une deuxième page web qui vous permet de naviguer sur le wiki .
- Je vous laisse le soin de faire de même pour LM Studio et VS code.
- Vous pouvez de la même manière créer vos propres tutos en fonction de votre contexte:

[Copilot: Tu es un professeur doué avec les enfants et spécialisé dans le langage Python. Fais moi un court simple, concis et amusant pour m'en faire comprendre les bases. Fournis moi le {résultat} sous la forme Markdown en une succession de chaîne de caractères: """ {résultat} """. N'écris rien avant, ni après.](https://github.com/jpbrasile/formationIA2.0/wiki/z1:-Cours-Python-pour-enfant) 

- Comme on est en mode "chat" avec copilot on peux lui demander des prolongements tout simplement, il se souvient du contexte (ici : pour un enfant et en mode markdown". Donc on peut poursuivre:

[copilot: et pour comprendre les fonctions ?](https://github.com/jpbrasile/formationIA2.0/wiki/z1:-suite-cours-python) 
 
 #### Travail sur le cloud: Installation de Colab et de Google drive avec l'aide de l'IA:
[- Perplexity:- Fais moi un tuto complet sous la forme d'un "cheat sheet" de Colab et de Google Drive :leurs installations, les ressources disponibles gratuitement, leurs mises en œuvre. Donne le {résultat} sous forme markdown présenté sous forme de chaîne de caractères suivant le format """ {résultat} """,N'écris rien avant, ni après.](https://github.com/jpbrasile/formationIA2.0/wiki/Python,-Git,-Colab-sur-PC)

Autres possibilités de notebook sur le cloud:  [Deepnote](https://deepnote.com/pricing) et [Kaggle](https://www.kaggle.com/) 
   
#### Disposer d'un PC virtuel gratuit :    
[perplexity:Find 6 cloud gpu free plans and put the result of your finding in a {table} that include:   name, key characteristics and web link to their site.  {table} should be in markdown format. You will output this sequence of characters : """ {table} """. Nothing else.](https://github.com/jpbrasile/formationIA2.0/wiki/z1%E2%80%90-Free-Cloud-GPU-plan)

### Avec quel LLM et environnement Python?
Notre objectif est de créer un LLM open-source qui, comme pour la version pro de ChatGPT, peut répondre à des questions complexes en:
- créant le code python susceptible de répondre à la question
- exécute ce code, le cas échéant plusieurs fois s'il est nécessaire de corriger des erreurs. 

Les LLM ayant la meilleure capacité de créer du code sont évalués dans [canAIcode](https://huggingface.co/spaces/mike-ravkine/can-ai-code-results)
![Capture d'écran 2024-01-12 143740](https://github.com/jpbrasile/formationIA2.0/assets/8331027/4d3e4fe8-3af2-4111-8a00-eb770d2edc44)
et dans [EvalPlus](https://evalplus.github.io/leaderboard.html)
![Capture d'écran 2024-01-12 144451](https://github.com/jpbrasile/formationIA2.0/assets/8331027/94b31da7-d33d-43ac-a028-250f8b34a757)

Des améliorations apparaissent très régulièrement, vous pourrez donc choisir le meilleurs candidats correspondants à vos critères en suivant les liens précédents.
- A ce jour (13/01/2024) Mistral tient la côte:
Requête HARPA: Le modèle de langage open source Mixtral 8x7B de la startup française Mistral AI a été salué dans une publication récente intitulée "Mixtral of Experts" pour sa supériorité par rapport à la concurrence. Ce modèle de langage dispose d'environ 13 milliards de paramètres, le plaçant bien au-dessus des autres modèles de taille similaire. Mistral AI met en avant plusieurs mérites de Mixtral 8x7B, notamment sa capacité à comprendre plusieurs langues, dont l'anglais et le français.

La startup Mistral AI a également publié ce modèle en tant que torrent, offrant ainsi un accès ouvert à cette technologie avancée. Cette avancée a suscité un vif intérêt dans le domaine de l'intelligence artificielle et a renforcé la position de Mistral AI sur le marché.

Le succès de Mistral AI avec Mixtral 8x7B s'est accompagné d'une importante levée de fonds, faisant de la start-up française une actrice majeure dans le domaine de l'intelligence artificielle. Elle a réussi à rivaliser avec des acteurs bien établis sur le marché, renforçant ainsi sa réputation.

Related queries:
1. [Modèles de langage open source en IA](https://www.google.com/search?q=Mod%C3%A8les+de+langage+open+source+en+IA)
2. [Startup Mistral AI](https://www.google.com/search?q=Startup+Mistral+AI)
3. [Torrents de modèles de langage AI](https://www.google.com/search?q=Torrents+de+mod%C3%A8les+de+langage+AI)
4. [Levée de fonds pour les startups en IA](https://www.google.com/search?q=Lev%C3%A9e+de+fonds+pour+les+startups+en+IA)


En local, leurs mises en œuvre avec LM Studio est très facile. Sinon sur Colab, nous demandons à Perplexity comment faire:
[perplexity: Donne un guide succinct sur la façon de mettre en œuvre un LLM de HuggingFace sur Colab](https://github.com/jpbrasile/formationIA2.0/wiki/z1:-LLM-sur-Colab)       
### Faire tourner un LLM dan Colab
Dans Colab nous activons le "run time type" T4 pour disposer d'un GPU (▼ en haut à droite).
Nous mettons le code suivant dans une cellule : 
``` Python
!pip install -qU transformers bitsandbytes accelerate

from transformers import AutoTokenizer
import transformers
import torch

model = "mlabonne/Beyonder-4x7b-v2"

tokenizer = AutoTokenizer.from_pretrained(model)
pipeline = transformers.pipeline(
    "text-generation",
    model=model,
    model_kwargs={"torch_dtype": torch.float16, "load_in_4bit": True},
)

messages = [{"role": "user", "content": "Explain what a Mixture of Experts is in less than 100 words."}]
prompt = pipeline.tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
outputs = pipeline(prompt, max_new_tokens=256, do_sample=True, temperature=0.7, top_k=50, top_p=0.95)
print(outputs[0]["generated_text"])
``` 
### Premiers cas d'école 
https://github.com/Poly186-AI-DAO/AutoGen-Snake-Game/blob/master/snake_dev_team.py

- DeepSeekCoder peut être testé sur le [cloud](https://chat.deepseek.com/coder). Il ne réussit pas à créer le code python pour le jeu Snake.
- [Mixtral-8x7B-Instruct-v0.1-GGUF y parvient](https://huggingface.co/TheBloke/Mixtral-8x7B-Instruct-v0.1-GGUF/discussions/1)
 [BACK](https://github.com/jpbrasile/formationIA2.0/wiki/02%E2%80%90-Quand-un-homme-a-faim,-il-vaut-mieux-lui-apprendre-%C3%A0-p%C3%AAcher-que-lui-donner-du-poisson)