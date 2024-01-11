# Guide d'utilisation de Google Colab et Google Drive

## Google Colab

### Installation et mise en route

Google Colab est un service basé sur le cloud qui ne nécessite aucune installation. Pour commencer à l'utiliser, suivez ces étapes :

1. Ouvrez Google Colab : Rendez-vous sur [Google Colab](https://colab.research.google.com/) et connectez-vous avec votre compte Google.
2. Créez un nouveau notebook : Une fois sur l'interface de Google Colab, cliquez sur `File > New notebook` pour créer un nouveau notebook[9].

### Utilisation des ressources disponibles

Google Colab offre un accès gratuit à des ressources de calcul, y compris des GPU. Pour utiliser un GPU, cliquez sur `Runtime > Change runtime type`, et sélectionnez `GPU` dans le menu déroulant `Hardware Accelerator`[9].

### Limitations

La version gratuite de Google Colab fonctionne avec une limite d'utilisation dynamique. Si vous atteignez cette limite, vous ne pourrez plus utiliser le GPU pendant un certain temps. La durée de cette période d'attente peut varier[2][11].

## Google Drive

### Installation

Pour installer Google Drive sur votre ordinateur, suivez ces étapes :

1. Téléchargez l'installateur de Google Drive pour votre système d'exploitation à partir de la [page de téléchargement de Google Drive](https://www.google.com/drive/download/).
2. Une fois le téléchargement terminé, ouvrez le fichier d'installation et suivez les instructions à l'écran[8].

### Utilisation des ressources disponibles

Google Drive vous permet de stocker, partager et synchroniser vos fichiers. Vous pouvez choisir les dossiers de votre ordinateur à synchroniser avec Google Drive, et accéder à tout votre contenu directement depuis votre PC ou Mac[4].

### Mise en œuvre avec Google Colab

Vous pouvez monter votre Google Drive dans votre environnement de travail Google Colab en utilisant le code suivant :

```python
import os
from google.colab import drive

MOUNTPOINT = "/content/gdrive"
DATADIR = os.path.join(MOUNTPOINT, "MyDrive")

drive.mount(MOUNTPOINT)
```



Notez que ce guide suppose que vous avez les droits d'administrateur sur votre PC. Si ce n'est pas le cas, vous devrez peut-être demander à votre administrateur système d'effectuer l'installation pour vous.


[BACK](https://github.com/jpbrasile/formationIA2.0/wiki/02%E2%80%90-Quand-un-homme-a-faim,-il-vaut-mieux-lui-apprendre-%C3%A0-p%C3%AAcher-que-lui-donner-du-poisson)