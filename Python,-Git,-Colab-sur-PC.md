## Google Colab Cheat Sheet

### Installation
- Aucune installation requise, Google Colab est une plateforme basée sur le cloud.

### Ressources Gratuites Disponibles
- Accès gratuit aux GPU et TPU pour l'exécution de code.
- Stockage gratuit sur Google Drive pour les fichiers de données.

### Mise en Œuvre
1. Accès à Google Colab :
   - Ouvrez un navigateur web et allez sur https://colab.research.google.com.
2. Création/Importation de Notebooks :
   - Cliquez sur "Fichier" > "Nouveau notebook" pour créer un nouveau notebook ou importer un existant depuis Google Drive.
3. Utilisation des Ressources Gratuites :
   - Pour accéder aux GPU/TPU, allez dans "Exécution" > "Modifier le type d'exécution" et sélectionnez le type d'accélérateur souhaité.
   - Pour accéder à Google Drive, montez votre Drive en exécutant le code suivant dans un bloc de code : 
     ```python
     from google.colab import drive
     drive.mount('/content/drive')
     ```

## Google Drive Cheat Sheet

### Installation
- Aucune installation requise, Google Drive est une application basée sur le cloud.

### Ressources Gratuites Disponibles
- 15 Go de stockage gratuit pour les comptes Google gratuits.

### Mise en Œuvre
1. Accès à Google Drive :
   - Ouvrez un navigateur web et allez sur https://drive.google.com.
2. Stockage de Fichiers :
   - Cliquez sur "Nouveau" > "Dossier" ou "Fichier" pour créer de nouveaux éléments ou importer des fichiers depuis votre appareil.
3. Partage de Fichiers :
   - Cliquez avec le bouton droit sur un fichier ou un dossier, puis sélectionnez "Partager" pour partager avec d'autres utilisateurs.

[BACK](https://github.com/jpbrasile/formationIA2.0/wiki/02%E2%80%90-Quand-un-homme-a-faim,-il-vaut-mieux-lui-apprendre-%C3%A0-p%C3%AAcher-que-lui-donner-du-poisson)