# Définition
L'utilisation du Hash Routing est une approche courante pour gérer le routage dans les Single Page Applications (SPAs) sans que le serveur n'ait besoin de connaître toutes les routes. Dans cette méthode, le chemin de l'URL après le caractère # (hash) est utilisé pour gérer le routage côté client.

# Avantages
* Simplicité sur le Serveur : Le serveur n'a besoin de servir que index.html et ne s'occupe pas des routes, car le hash n'est pas envoyé au serveur.
* Compatibilité : Le hash routing est bien supporté même par les anciens navigateurs.

# Inconvénients
* Esthétique de l'URL : Les URLs avec des hashes peuvent être moins esthétiques ou sembler moins "propres".
* Limitations SEO : Les applications utilisant le hash routing peuvent rencontrer des limitations en termes de SEO, bien que cela soit moins problématique avec les techniques modernes de SEO pour les SPAs.

# Conclusion
En utilisant le hash routing, vous pouvez éviter les problèmes liés au rechargement de la page sur des routes spécifiques dans une SPA, car le changement de route ne dépend que du côté client et ne nécessite pas une nouvelle requête au serveur pour chaque route.