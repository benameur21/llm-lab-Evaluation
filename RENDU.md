# Rendu : Évaluation 1 : Registre de modèles et déploiement par le pipeline

## Partie 4 : Analyse du script de déploiement

### 1. Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ? Qu'est-ce que cela apporte pour un retour en arrière ?

Le script vérifie la présence de la version demandée avec la commande `ollama list`. Si elle est déjà installée, il évite de télécharger et de recréer le modèle, ce qui économise du temps et de la bande passante. Lors d'un retour arrière (rollback), une ancienne version encore présente dans Ollama peut être réutilisée rapidement.

### 2. Que se passe-t-il si `MODEL_SHA256` ne correspond pas au fichier téléchargé ? Le `.env` est-il modifié ?

Si l'empreinte SHA-256 ne correspond pas, le script supprime le fichier téléchargé, affiche une erreur et s'arrête avec `exit 1`. Le déploiement échoue et le fichier `.env` reste inchangé, car sa modification intervient après la vérification. Cela permet de protéger l'intégrité du modèle déployé.

### 3. Le modèle est créé sous le nom `eps-assistant:v1`, et non `eps-assistant`. Pourquoi est-ce utile ?

L'étiquette `v1` identifie précisément la version du modèle. Elle permet de conserver plusieurs versions simultanément dans Ollama, par exemple `eps-assistant:v1` et `eps-assistant:v2`, sans les écraser. Cela facilite le versionnage, la traçabilité et le retour arrière en sélectionnant la version souhaitée dans la configuration de l'application.


## **Partie 9 : Questions de synthèse**

### 1. Pourquoi le fichier du modèle n'est-il pas dans le dépôt Git ? Qu'est-ce qui y est à la place ?

Le fichier GGUF pèse environ 2 Go. Le stocker dans Git alourdirait considérablement le dépôt et son historique. Il est donc stocké dans Amazon S3. Git contient seulement sa description dans `deploy/modele.env` : le nom, la version, le chemin S3, l'empreinte SHA-256 et le prompt système.

### 2. À quoi sert l'empreinte SHA-256 ? Que se passerait-il si quelqu'un remplaçait le fichier dans S3 sans changer `deploy/modele.env` ?

L'empreinte SHA-256 permet de vérifier l'intégrité du modèle téléchargé. Si le fichier est remplacé sans modification de l'empreinte attendue, la vérification échouera lors du prochain téléchargement et le déploiement sera interrompu avant la modification du fichier `.env`. Si la version est déjà présente dans Ollama, le script la réutilise sans téléchargement ni nouvelle vérification du fichier S3.

### 3. Pourquoi utiliser une URL d'envoi plutôt que des identifiants AWS dans Colab ?

Une URL présignée autorise temporairement l'envoi d'un fichier vers un emplacement S3 précis sans transmettre les identifiants AWS du Learner Lab à Colab. Elle limite l'accès à l'opération autorisée pendant sa durée de validité et réduit le risque de fuite des identifiants.

### 4. Le chemin S3 contient déjà la version. À quoi sert alors le versionnage du bucket ?

Les chemins `v1` et `v2` identifient les versions fonctionnelles du modèle. Le versionnage S3 conserve les anciennes versions d'un même objet lorsqu'il est remplacé ou supprimé. Il permet de récupérer une copie antérieure en cas d'écrasement accidentel.

### 5. Pourquoi le retour à v1 a-t-il été si rapide ? Que faudrait-il prévoir avec 20 versions successives ?

Le retour à v1 est rapide parce que cette version est déjà installée dans Ollama : le pipeline n'a pas besoin de la télécharger ni de la recréer. Vingt modèles de 2 Go pourraient occuper environ 40 Go, hors déduplication, alors que notre disque EC2 ne fait que 30 GiB. Il faudrait prévoir une politique de rétention, conserver uniquement les versions locales nécessaires au rollback et garder les autres dans S3.
