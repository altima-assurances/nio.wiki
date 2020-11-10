Welcome to the nio DIL keep calm and Ctrl+C Ctrl+V!

# OBJECTIF / DESCRIPTION FONCTIONNELLE 

Ajout d'un endpoint pour filtrer tous les consentements utilisateur

# Guide d'installation

# Otoroshi

Sur l'interface d'otoroshi de l'env respectif chercher le service Nio
Dans ce service dans le menu client settings changer `Client global timeout` de 10000 à 30000
Sauvegarder et quitter

# A installer en rct sur la VM refp mais sur la VM gdpr en pprod et prod

Télécharger le jar sur l'artifactory 

http://10.0.4.44:8081/artifactory/livrables/nio/nio-1.1.0.jar

Selon l'environnement le déposer sur la VM refp en rct et sur la VM gdpr en pprod et prod dans `/$APP_PATH/nio`

Renommer l'ancien jar `nio.jar` sur la VM dans $APP_PATH/nio par `nio-1.0.0.jar` afin de garder un historique des jars

Créer un lien symbolique avec le nouveau jar
```
cd /$APP_PATH/nio
ln –sfn nio-%VERSION%.jar nio.jar
```

Redémarrer le service
`
systemctl restart nio
`

Vérifier que le service a bien démarré
`
systemctl status altima-api-dibox-webhook
`

Regarder les logs
`
tail -fn 500 /$APP_PATH/nio/logs/application.log 
`