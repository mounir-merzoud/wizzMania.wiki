Voici un schéma clair ✅ :

En haut : CMakeLists.txt racine → il inclut tous les microservices.

Au milieu : chaque CMakeLists.txt de microservice → définit sa recette (dépendances, exécutable).

En bas : tu obtiens les exécutables indépendants (auth_service.exe, etc.).

Les libs partagées (httplib, jwt-cpp, JSON…) sont reliées à chaque service.

👉 Résumé :

CMake racine = chef d’orchestre.

CMake microservice = recette locale pour compiler le service.