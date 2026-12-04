# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :**
**Groupe :**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 noeuds 
   @NergYR ➜ /workspaces/atelier-kubernetes (main) $ kubectl get nodes
NAME               STATUS   ROLES           AGE   VERSION
k3d-lab-agent-0    Ready    <none>          13s   v1.35.5+k3s1
k3d-lab-agent-1    Ready    <none>          13s   v1.35.5+k3s1
k3d-lab-server-0   Ready    control-plane   17s   v1.35.5+k3s1

2 agents + un control plane (noeud master)
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >@NergYR ➜ /workspaces/atelier-kubernetes (main) $ docker ps
CONTAINER ID   IMAGE                            COMMAND                  CREATED              STATUS              PORTS                                                              NAMES
658dd99078da   ghcr.io/k3d-io/k3d-proxy:5.9.0   "/bin/sh -c nginx-pr…"   About a minute ago   Up 57 seconds       0.0.0.0:8081->80/tcp, [::]:8081->80/tcp, 0.0.0.0:46375->6443/tcp   k3d-lab-serverlb
6f8f07b80d6a   rancher/k3s:v1.35.5-k3s1         "/bin/k3d-entrypoint…"   About a minute ago   Up About a minute                                                                      k3d-lab-agent-1
a224045c9a85   rancher/k3s:v1.35.5-k3s1         "/bin/k3d-entrypoint…"   About a minute ago   Up About a minute                                                                      k3d-lab-agent-0
79f423d7363a   rancher/k3s:v1.35.5-k3s1         "/bin/k3d-entrypoint…"   About a minute ago   Up About a minute                                                                      k3d-lab-server-0
Docker ps montre des containers, on peut donc voir que 1 noeud correspond a 1 container.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > le deploiement a créer un pod, et 2 services, et un déploiment. 
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >
   @NergYR ➜ /workspaces/atelier-kubernetes (main) $ kubectl get pods -w
NAME                   READY   STATUS    RESTARTS   AGE
web-68d995574f-r8q4m   1/1     Running   0          97s
web-68d995574f-r8q4m   1/1     Terminating   0          105s
web-68d995574f-r8q4m   1/1     Terminating   0          105s
web-68d995574f-pbpkv   0/1     Pending       0          0s
web-68d995574f-pbpkv   0/1     Pending       0          0s
web-68d995574f-pbpkv   0/1     ContainerCreating   0          0s
web-68d995574f-r8q4m   0/1     Completed           0          105s
web-68d995574f-r8q4m   0/1     Completed           0          106s
web-68d995574f-r8q4m   0/1     Completed           0          106s
web-68d995574f-pbpkv   1/1     Running             0          6s
on peut voir que le pod a été terminé proprement, puis le pod repasse en pending (demandé par le déploiment, chaque pod éteint doit etre rallumer), ensuite quand toutes les ressources sont allouées, il peut commencer, donc il passe en créating lors duquelle il récupère notement les images. L'ancien conteneur passe en completed avant d'être complement supprimé et finalement le pod passe en running, le service n'est donc jamais interrompu.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >non il n'as pas survécu car le pod redemarre celon la config du déploiment, les modifs faites dans le container ne survivent pas.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >il a cesser de foncitonner car on utilise le pod comme cible précise et quand il se supprime, la redirection de port qui lui était liée l'est donc aussi.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >kubectl apply permet d'appliquer une configuration précisé dans un fichier yaml, ça permet de créer plusieurs services, déploiments ect...
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le selector choisit les pods qui reçoivent le trafic du Service. S'il ne correspond à aucun pod, le Service n'a aucun endpoint et les connexions échouent

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                   READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
site-75775484b-5nmfq   1/1     Running   0          80s   10.42.0.5   k3d-lab-agent-1    <none>           <none>
site-75775484b-8kt72   1/1     Running   0          18s   10.42.1.6   k3d-lab-server-0   <none>           <none>
site-75775484b-qj7vk   1/1     Running   0          18s   10.42.2.7   k3d-lab-agent-0    <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >ImagePullBackOff, kubectl get pods -l app=site, kubectl describe pod site-fc576997-6wvmc 
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >oui car il y avait 3 replicas qui ne sont pas éteint tant que le nouveau était pas up et fonctionnel

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://reimagined-space-pancake-pppv9gjj4j4c66v7-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >oui ils parlent tous les 2 a l'API de k3d

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
