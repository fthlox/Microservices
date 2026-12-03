# Services Query et Moderation : conteneurisation et déploiement Kubernetes

Cette partie couvre les services **query** et **moderation** : un Dockerfile, un Deployment et un Service pour chacun.

## 1. Rôle des services

### query (port 4002)

Service de lecture : il garde en mémoire la liste des posts avec leurs commentaires.

- `GET /posts` : renvoie tous les posts et leurs commentaires (route utilisée par le client via l'Ingress).
- `POST /events` : reçoit les événements de l'Event Bus (`PostCreated`, `CommentCreated`, `CommentUpdated`) et met à jour ses données.
- Au démarrage, il appelle `http://event-bus-srv:4005/events` pour rejouer les événements passés.

Les données sont **en mémoire** : elles sont perdues si le pod redémarre, d'où l'intérêt de rejouer les événements au démarrage. C'est aussi pour cela que le Deployment est limité à **1 réplica** (plusieurs copies auraient chacune des données différentes).

### moderation (port 4003)

Service de modération des commentaires.

- `POST /events` : reçoit les événements de l'Event Bus.
- Quand il reçoit `CommentCreated`, il marque le commentaire `rejected` s'il contient le mot « orange », sinon `approved`.
- Il renvoie ensuite un événement `CommentModerated` à l'Event Bus (`http://event-bus-srv:4005/events`).

## 2. Fichiers fournis

| Fichier | Contenu |
|---|---|
| `query/Dockerfile` | image du service query |
| `moderation/Dockerfile` | image du service moderation |
| `k8s/query-depl.yaml` | Deployment `query-depl` + Service `query-srv` (4002) |
| `k8s/moderation-depl.yaml` | Deployment `moderation-depl` + Service `moderation-srv` (4003) |

## 3. Dockerfile

Les deux services utilisent le même Dockerfile, basé sur `node:alpine` :

```dockerfile
FROM node:alpine
WORKDIR /app
COPY package.json ./
RUN npm install
COPY ./ ./
CMD ["npm", "start"]
```

- `package.json` est copié avant le reste du code : Docker réutilise le cache de `npm install` tant que les dépendances ne changent pas.
- `npm start` lance `nodemon index.js` (script défini dans `package.json`).
- Le fichier `.dockerignore` (déjà présent) exclut `node_modules`.

## 4. Construction des images

```bash
docker build -t query ./query
docker build -t moderation ./moderation
docker images
```

Les noms d'image (`query`, `moderation`) doivent correspondre au champ `image:` des Deployments.

## 5. Rendre les images visibles par le cluster

Le cluster de Docker Desktop est de type **kind** : son nœud (`desktop-control-plane`) possède son propre cache d'images, **séparé de celui de Docker**. Sans cette étape, les pods restent en `ErrImagePull`, car Kubernetes cherche l'image sur Internet.

Il faut donc copier chaque image dans le nœud :

```bash
docker save query -o query.tar
docker cp query.tar desktop-control-plane:/query.tar
docker exec desktop-control-plane ctr -n k8s.io images import /query.tar
```

Même procédure pour `moderation` (et pour tout autre service construit localement). Nettoyage ensuite :

```bash
del query.tar moderation.tar
docker exec desktop-control-plane rm /query.tar /moderation.tar
```

Les fichiers `.tar` ne doivent **pas** être ajoutés à Git.

Cette étape est à refaire à chaque nouvelle construction d'image, sur la machine qui fait tourner le cluster.

## 6. Déploiement

```bash
kubectl apply -f k8s/query-depl.yaml
kubectl apply -f k8s/moderation-depl.yaml
kubectl get pods
kubectl get svc
```

Points importants des fichiers YAML :

- `imagePullPolicy: IfNotPresent` : Kubernetes utilise l'image déjà présente dans le nœud et n'essaie pas de la télécharger.
- Les `labels` du pod (`app: query`) et le `selector` du Service doivent correspondre, sinon le Service ne trouve pas ses pods.
- Les noms et ports des Services respectent le README principal : `query-srv` (4002) et `moderation-srv` (4003). Les autres services les appellent par ces noms.
- Type `ClusterIP` : les Services ne sont accessibles qu'à l'intérieur du cluster. L'accès extérieur passe par l'Ingress.

## 7. Vérification

Les pods doivent être `1/1 Running`. Les journaux :

```bash
kubectl logs deployment/query-depl
kubectl logs deployment/moderation-depl
```

Résultat attendu : `Listening on 4002` pour query et `Listening on 4003` pour moderation.

Tant que l'Event Bus (`event-bus-srv`) n'est pas déployé, `query` affiche une erreur `getaddrinfo ENOTFOUND event-bus-srv` : c'est normal. Le service démarre quand même, sans l'historique des événements. Une fois l'Event Bus en place, relancer query pour qu'il rejoue les événements :

```bash
kubectl rollout restart deployment/query-depl
```

## 8. Test réalisé

Avec le `port-forward` du controller Ingress :

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
curl.exe http://localhost:8080/posts
```

La route `/posts` de l'Ingress atteint bien le vrai service `query` et renvoie la liste des posts (vide au départ).

## 9. Dépannage

| Problème | Cause probable | Solution |
|---|---|---|
| `ErrImagePull` / `ImagePullBackOff` | image absente du nœud kind | copier l'image dans le nœud (section 5) |
| Pod `Running` mais `ENOTFOUND event-bus-srv` | Event Bus pas encore déployé | déployer `event-bus-srv`, puis redémarrer query |
| Service injoignable | `selector` du Service différent des `labels` du pod | vérifier `app: query` / `app: moderation` |
| Ancienne version après un nouveau build | image du nœud non mise à jour | refaire la section 5, puis `kubectl rollout restart` |
| `Unable to listen on port 8080` | port déjà utilisé par un autre `port-forward` | fermer l'ancien ou utiliser un autre port |
