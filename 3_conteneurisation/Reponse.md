Quel est le point d'entrée de l'application ? Quelle commande va s'executer au démarrage du conteneur ?

Le point d'entrée de l'application est le script `/docker-entrypoint.sh`.
La commande exécutée au démarrage du conteneur est `nginx -g "daemon off;"`.
L'option `daemon off;` permet de maintenir Nginx au premier plan afin que le conteneur reste en cours d'exécution. (Si Nginx se lançait en arrière-plan et que le processus principal se terminait, le conteneur s'arrêterait. C'est pourquoi l'image Nginx utilise daemon off;)

Que pouvez-vous observer ?

La modification du fichier index.html sur la machine locale n'est pas directement visible dans le conteneur en cours d'exécution. En effet, le fichier a été copié dans l'image lors de sa construction. Il est donc nécessaire de reconstruire l'image Docker, puis de supprimer et recréer le conteneur à partir de la nouvelle image pour que les modifications soient visibles dans le navigateur.
