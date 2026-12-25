# TP30 — Industrialiser un livrable avec Jenkins

Une application Spring Boot minimale devient un livrable vérifié : un `Jenkinsfile` déclaratif l'emballe, la teste, construit son image Docker et **prouve qu'elle démarre réellement** avant de considérer le build comme réussi.

## Les quatre étapes

| Étape | Action | Ce qui est vraiment vérifié |
|---|---|---|
| `Git Clone` | `git branch: 'main', url: …` | enregistre la source SCM nécessaire au webhook GitHub |
| `Build` | `mvn clean install -B` | compilation **et** tests unitaires ; rapport publié via `junit` |
| `Create Docker Image` | `docker build -t zaka47/pos .` | image construite en multi-stage |
| `Run` | `docker run` + boucle de `curl` | smoke test sur `/info`, échec du build si l'application ne répond pas |

Le `Run` mérite l'attention : 40 tentatives espacées de 3 secondes interrogent `http://host.docker.internal:8585/info`. Sans ce test, un pipeline peut être « vert » alors que le conteneur est mort au démarrage — cas très courant avec une erreur de configuration.

Deux détails de robustesse : `docker rm -f $CONTAINER_NAME || true` évite l'échec sur un conteneur résiduel, et le bloc `post { always { docker ps -a … } }` trace l'état du conteneur même en cas d'échec.

## Environnement Jenkins

| Élément | Valeur |
|---|---|
| Image Jenkins | `jenkins/jenkins:lts-jdk17` |
| Outil Maven | déclaré sous le nom `maven` (référencé dans `tools { maven 'maven' }`) |
| Déclencheur | webhook GitHub sur `github-webhook/` (exposé en local via ngrok) |
| Variables | `IMAGE_NAME`, `CONTAINER_NAME`, `HOST_PORT=8585`, `APP_PORT=8282` |

Le nom `maven` dans le `Jenkinsfile` doit correspondre **exactement** à celui déclaré dans *Manage Jenkins → Tools*, sinon le pipeline s'arrête sur « Unable to find a tool ».

## Vérification manuelle

```bash
docker run -d --name test-pos -p 8585:8282 zaka47/pos
curl http://localhost:8585/           # "Hello from New Test :)"
curl http://localhost:8585/info       # "POS service built by the Jenkins pipeline"
curl http://localhost:8585/actuator/health
```

L'application écoute sur `8282` dans le conteneur, publié sur `8585` côté hôte.

## Captures

![Vue des étapes du pipeline](docs/01-stage-view.png)

![Build réussi après push GitHub](docs/02-build-github-push.png)

![Application en ligne dans le conteneur](docs/03-running-app.png)

![Réponse de l'application](docs/04-hello.png)

## Structure

```
jenkins/Jenkinsfile     # pipeline déclaratif, 4 étapes + smoke test
Dockerfile              # multi-stage : maven 3.9 / temurin 17 → jre-alpine
src/main/java/com/oussama/pos/  # PosApplication, HelloController (/, /info)
src/main/resources/application.properties  # port 8282, endpoints health/info
docs/                   # captures
```

Le `Dockerfile` sépare la compilation de l'exécution : `maven:3.9-eclipse-temurin-17` pour le build (avec `dependency:go-offline` en couche cachée), puis `eclipse-temurin:17-jre-alpine` pour l'image finale. Le `finalName` du `pom.xml` est `pos`, d'où le `target/pos.jar`.

## Tests

```bash
mvn -q test
```

`HelloControllerTest` vérifie les deux endpoints sans lancer de conteneur.

Stack : Jenkins LTS (JDK 17) · Maven 3.9 · Spring Boot 3.3.5 · Java 17 · Docker multi-stage · GitHub webhook
