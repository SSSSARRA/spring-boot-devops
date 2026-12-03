# spring-boot-devops

Application Spring Boot conteneurisée, déployée automatiquement avec un pipeline Jenkins (CD).

Pipeline : Git → Build & Test Maven → Docker Build → Docker Push → Déploiement MySQL → Déploiement backend-app → Vérification avec logs

- Image : backend-app:latest
- Conteneurs : mysql, backend-app
- API : http://localhost:8089/entreprise/all
