# Ingress : routage du trafic vers les microservices

Cette partie couvre l'**Ingress** et l'**Ingress controller** du projet. Elle permet d'accéder à tous les services par une seule adresse (`http://localhost`).

## 1. Principe

- **Ingress** : un objet Kubernetes (fichier YAML) qui décrit les règles de routage : « telle URL est envoyée vers tel Service ». Seul, il ne fait rien.
- **Ingress controller** : un programme qui tourne dans le cluster, lit ces règles et les applique. Ici, on utilise **ingress-nginx** (un Nginx configuré automatiquement).

```
Navigateur -> Ingress controller (ingress-nginx) -> Service -> Pods
```

## 2. Fichier fourni

`k8s/ingress-srv.yaml` : l'Ingress du projet, avec 4 chemins.

| Chemin | Service | Port | Rôle |
|---|---|---|---|
| `/posts/create` | `posts-clusterip-srv` | 4000 | création des posts |
| `/posts` | `query-srv` | 4002 | lecture des posts |
| `/posts/?(.*)/comments` | `comments-srv` | 4001 | commentaires d'un post |
| `/?(.*)` | `client-srv` | 3000 | interface React |

Points importants :

- `nginx.ingress.kubernetes.io/use-regex: "true"` est nécessaire, car les chemins `/posts/?(.*)/comments` et `/?(.*)` sont des expressions régulières.
- **L'ordre compte** : `/?(.*)` capture presque toutes les URL, il doit donc rester en dernier.
- `ingressClassName: nginx` indique que l'Ingress est géré par ingress-nginx.
- `host: localhost` : les règles ne s'appliquent que pour cette adresse.
- Les **noms et ports des Services** doivent correspondre exactement à ceux du README principal, sinon le routage échoue.

## 3. Installation du controller

Prérequis : un cluster Kubernetes actif (Docker Desktop avec Kubernetes).

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.12.0/deploy/static/provider/cloud/deploy.yaml
```

Vérification (le pod du controller doit être `1/1 Running`, les deux pods `admission` sont `Completed`, c'est normal) :

```bash
kubectl get pods -n ingress-nginx
kubectl wait --namespace ingress-nginx --for=condition=ready pod --selector=app.kubernetes.io/component=controller --timeout=120s
```

## 4. Déploiement de l'Ingress

```bash
kubectl apply -f k8s/ingress-srv.yaml
kubectl get ingress
kubectl describe ingress ingress-srv
```

Tant que les Services des autres composants n'existent pas, `describe` affiche `services "..." not found` : c'est normal.

## 5. Accès depuis Windows

Le Service du controller reçoit une adresse interne à Docker (ici `172.18.0.5`), non accessible depuis Windows. On utilise donc une redirection de port :

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

Laisser ce terminal ouvert, puis ouvrir `http://localhost:8080` dans le navigateur.

## 6. Test réalisé

Pour valider le routage sans attendre les autres services, quatre faux services (image `hashicorp/http-echo`) ont été créés avec les noms et ports du README. Chacun répond son propre nom.

| URL testée | Réponse obtenue |
|---|---|
| `/` | `client-srv` |
| `/posts` | `query-srv` |
| `/posts/create` | `posts-clusterip-srv` |
| `/posts/123/comments` | `comments-srv` |

Les quatre chemins sont correctement routés. Les faux services ont ensuite été supprimés.

## 7. Dépannage

| Problème | Cause probable |
|---|---|
| `503` ou `404` sur une URL | le Service ciblé n'existe pas ou n'a pas le bon nom/port |
| `Welcome to nginx` ou page inattendue | mauvais chemin, ou règle `/?(.*)` placée avant les autres |
| `curl` ne répond pas | le `port-forward` n'est plus lancé |
| Pods en `ErrImagePull` | l'image Docker n'est pas disponible dans le cluster |

## 8. Remarque

Le projet **ingress-nginx a été retiré par la communauté Kubernetes en mars 2026** : il ne reçoit plus de mises à jour de sécurité. Les fichiers d'installation restent disponibles, ce qui suffit pour ce TP en local. En production, on migrerait vers un autre Ingress controller ou vers **Gateway API**.
