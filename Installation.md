L'installation s'effectue à partir du fichier war de l'application.
Si vous ne possédez pas ce fichier, il peut être généré à partir du code source disponible sur github et en suivant le README.

**Pré-requis**
* Java >= 11
* Tomcat >= 9
* Une base de données MySQL

**Déploiement**
1. Dézipper le fichier war.
2. Dupliquer le fichier WEB-INF/classes/application.sample.properties en WEB-INF/classes/application.properties.
3. Configurer l'application dans le fichier application.properties créé.
4. Déplacer le répertoire de l'application dans le dossier webapps de Tomcat ou configurer ce dernier pour ajouter le context dans server.xml
5. Démarrer le Tomcat
6. Dans un navigateur, se rendre à l'url indiquée dans la paramètre "app.url" (renseigné dans application.properties)

**Profils**
MonDossierWeb identifie 3 profils potentiels : admin, enseignant, étudiant.



