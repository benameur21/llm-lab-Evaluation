# Rendu : Évaluation 1 : Registre de modèles et déploiement par le pipeline

## Partie 4 : Analyse du script de déploiement

### 1. Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ? Qu'est-ce que cela apporte pour un retour en arrière ?

Le script vérifie la présence de la version demandée avec la commande `ollama list`. Si elle est déjà installée, il évite de télécharger et de recréer le modèle, ce qui économise du temps et de la bande passante. Lors d'un retour arrière (rollback), une ancienne version encore présente dans Ollama peut être réutilisée rapidement.

### 2. Que se passe-t-il si `MODEL_SHA256` ne correspond pas au fichier téléchargé ? Le `.env` est-il modifié ?

Si l'empreinte SHA-256 ne correspond pas, le script supprime le fichier téléchargé, affiche une erreur et s'arrête avec `exit 1`. Le déploiement échoue et le fichier `.env` reste inchangé, car sa modification intervient après la vérification. Cela permet de protéger l'intégrité du modèle déployé.

### 3. Le modèle est créé sous le nom `eps-assistant:v1`, et non `eps-assistant`. Pourquoi est-ce utile ?

L'étiquette `v1` identifie précisément la version du modèle. Elle permet de conserver plusieurs versions simultanément dans Ollama, par exemple `eps-assistant:v1` et `eps-assistant:v2`, sans les écraser. Cela facilite le versionnage, la traçabilité et le retour arrière en sélectionnant la version souhaitée dans la configuration de l'application.
