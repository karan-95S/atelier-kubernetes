# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom : SINGH Karanpreet
**Groupe : RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > Il y a 3 noeuds qui sont affichés, il y a 2 agents avec `k3d-lab-agent-0` et `k3d-lab-agent-1` qui sont des workers qui vont exécuter les pods. Ensuite, il y a  1 server `k3d-lab-server-0` dont le rôle est d'héberger le plan de contrôle et qui décude de placer les pods. 
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >'Docker ps' montre 4 conteneurs, en soit un noeud Kubernetes est simplement un conteur Docker qui fait tourner k3s.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >Les objets Kubernetes qui ont été créés sont service, pod web.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Le pod va passer en mode 'Terminating', un nouveau pod va être créer avec un nom différent. C'est le ReplicaSet qui s'occupe de ça, l'objectif est de réparer.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, le message a disparu. Le système de fichier est éphèmere pour un conteneur, le nouveau pod va reprendre l'image 'nginx' d'origine donc la page par défaut va s'afficher.Les modifications dans un contenur sont perdue lorsque le pod est redéployer.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Quand le pod est supprimé, le tunnel pers sa cible et va se fermer donc il y aura une connexion perdu au pod dans /tmp/web.log, donc il est nécessaire de le relancer vers le nouveau pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > Le create est impératif, donc il va crée la ressource et va échouer si elle existe déjà. Le apply est déclaratif, donc on décrit l'état désiré dans un fichier YAML et Kubernetes crée la ressource si elle n'existe pas, ou va la modifier pour correspondre au fichier.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le selector permet par le label d'indiquer quels pods reçoivent le trafic du Service. S'il ne correspond à aucun pod, alors le service sera créé sans erreur mais il n'aura pas de endpoint. 

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
NAME                    READY   STATUS    RESTARTS   AGE    IP           NODE               NOMINATED NODE   READINESS GATES
site-6b9d9f4ffb-b2rgg   1/1     Running   0          5m6s   10.42.1.10   k3d-lab-agent-1    <none>           <none>
site-6b9d9f4ffb-kjfsm   1/1     Running   0          5m4s   10.42.0.9    k3d-lab-agent-0    <none>           <none>
site-6b9d9f4ffb-zzhxj   1/1     Running   0          5m5s   10.42.2.12   k3d-lab-server-0   <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod était en `ErrImagePull`, puis `ImagePullBackOff` : le tag `nginx:9.99` n'existe pas.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Le rolling update crée d'abord le nouveau pod avant de supprimer les anciens, et ne retire un ancien pod que lorsqu'un nouveau est `Ready`.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://fictional-yodel-r9rvrxpx6jjcwxq-8585.app.github.dev
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > `kubectl get deploy mario -o yaml` retrouve bien le Deployment. Oui ils parlent au même composant notamment API server de Kubernetes. Portainer va tourner dans le cluser avec un compte aux droits nécessaire.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
