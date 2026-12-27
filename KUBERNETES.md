# Déploiement Kubernetes (k3s) : AppGestionDesProjets

L'application tourne dans Kubernetes, à côté de Docker Compose qui reste inchangé.

| | Docker Compose | Kubernetes |
|---|---|---|
| Site | http://192.168.33.10:4200 | http://192.168.33.10:30420 |
| Base de données | volume `vagrant_mysql_data` | PVC `mysql-pvc` |

Les deux bases sont séparées : une entreprise ajoutée d'un côté n'apparaît pas de l'autre.

## Architecture

```
Navigateur -> NodePort 30420 -> frontend (Nginx) -> /api/ -> backend:8080 (Spring Boot) -> mysql:3306 -> PVC
```

## Fichiers du dossier `k8s/`

| Fichier | Rôle |
|---|---|
| `01-namespace.yaml` | Espace `gestion-projets`, séparé du reste du cluster |
| `02-secret.yaml` | Vrais identifiants MySQL, **ignoré par Git** |
| `02-secret.yaml.example` | Modèle sans vrai mot de passe, pour GitHub |
| `03-mysql-pvc.yaml` | Stockage de 2 Gi qui conserve les données |
| `04-mysql.yaml` | Service et Deployment MySQL |
| `05-backend.yaml` | Service et Deployment du backend |
| `06-frontend.yaml` | Service NodePort et Deployment du frontend |
| `.gitignore` | Empêche d'envoyer `02-secret.yaml` sur GitHub |

## Étapes

### 1. Vérifier la VM

```bash
free -h
sudo docker ps -a
sudo k3s kubectl get nodes -o wide
```

**Pourquoi :** la VM n'a que 6 Go de mémoire. SonarQube doit être arrêté (`sudo docker stop sonarqube`), sans être supprimé.

### 2. Installer k3s

k3s était déjà installé avec les bonnes options. Pour le réinstaller sur une autre VM :

```bash
curl -sfL https://get.k3s.io | sh -s - --disable traefik --node-ip 192.168.33.10
```

**Pourquoi :**
- k3s est une version légère de Kubernetes, adaptée à une petite VM.
- `--disable traefik` économise de la mémoire : le NodePort suffit.
- `--node-ip` choisit la bonne carte réseau, car la VM en a deux.

### 3. Importer les images

```bash
sudo docker save app-backend:1.0 app-frontend:1.0 | sudo k3s ctr images import -
sudo docker save mysql:8.0 | sudo k3s ctr images import -
sudo k3s crictl images | grep -E 'app-|mysql'
```

**Pourquoi :** Docker et k3s ont chacun leur propre stockage d'images. `imagePullPolicy: IfNotPresent` demande à Kubernetes d'utiliser ces copies locales.

### 4. Créer le Secret

```bash
cd /home/vagrant/depot
cp k8s/02-secret.yaml.example k8s/02-secret.yaml
chmod 600 k8s/02-secret.yaml
nano k8s/02-secret.yaml
```

**Pourquoi :** le mot de passe reste hors des autres YAML et hors de GitHub. Un Secret est seulement encodé en base64, pas chiffré : il ne faut donc pas le publier.

À faire avant le premier déploiement : MySQL n'utilise ce mot de passe que pour initialiser une base vide.

### 5. Déployer

```bash
sudo k3s kubectl apply -f k8s/01-namespace.yaml
sudo k3s kubectl apply -f k8s/
sudo k3s kubectl -n gestion-projets get pods,svc,pvc
```

## Choix techniques

- **Service `backend`** : ce nom est obligatoire, car Nginx transmet `/api/` à `http://backend:8080/`.
- **MySQL en `Recreate`** : évite deux MySQL en même temps sur le même volume.
- **`initContainer` du backend** : attend que MySQL réponde avant de lancer Spring Boot.
- **Probes** :
  - *startup* : laisse le temps de démarrer (MySQL et backend) ;
  - *readiness* : n'envoie du trafic que si le Pod est prêt. Celle du backend appelle `/entreprise/all`, donc elle vérifie aussi la base ;
  - *liveness* : redémarre un conteneur bloqué. Celle du backend teste seulement le port, pour qu'une panne de MySQL ne redémarre pas Java.
- **Limites de mémoire** : MySQL 768 Mi, backend 640 Mi, frontend 128 Mi.
- **`MaxRAMPercentage=50`** : limite le tas de Java à la moitié de la mémoire du conteneur.

## Problème rencontré et solution

**Symptôme :** MySQL mettait 4 à 5 minutes à démarrer et saturait le processeur.

**Différence trouvée :** k3s autorisait 1 048 576 fichiers ouverts, contre 8 161 dans Docker Compose.

**Solution :** `ulimit -n 8192` avant le lancement de MySQL, dans `04-mysql.yaml`. L'initialisation d'InnoDB est passée de 315 s à 1,4 s.

## Tests réalisés

| Test | Résultat |
|---|---|
| Pods | 3 sur 3 `Running` et prêts, 0 redémarrage |
| Site depuis Windows, port 30420 | HTTP 200 |
| Ajout d'une entreprise par l'API, port 30420 | HTTP 200, entreprise enregistrée |
| Suppression du Pod MySQL | Pod recréé, même volume, entreprise conservée |
| Suppression du Pod backend | Pod recréé, API de nouveau disponible |
| Docker Compose et Jenkins | Toujours en fonctionnement, données Compose inchangées |

Commandes pour refaire les tests :

```bash
# Ajouter puis afficher une entreprise
curl -H 'Content-Type: application/json' -d '{"nom":"Ma societe","adresse":"Tunis"}' http://192.168.33.10:30420/api/entreprise/add
curl http://192.168.33.10:30420/api/entreprise/all

# Supprimer le Pod MySQL, puis vérifier que les données sont là
sudo k3s kubectl -n gestion-projets delete pod -l app=mysql
sudo k3s kubectl -n gestion-projets rollout status deploy/mysql
curl http://192.168.33.10:30420/api/entreprise/all

# Supprimer le Pod backend : Kubernetes le recrée
sudo k3s kubectl -n gestion-projets delete pod -l app=backend
sudo k3s kubectl -n gestion-projets get pods -w
```

Après la suppression du Pod MySQL, l'API peut mettre une vingtaine de secondes à revenir.

## Captures à prendre

1. Nœud `Ready` : `sudo k3s kubectl get nodes -o wide`
2. Images importées : `sudo k3s crictl images | grep -E 'app-|mysql'`
3. Pods, Services et PVC : `sudo k3s kubectl -n gestion-projets get pods,svc,pvc`
4. Site ouvert sur http://192.168.33.10:30420, avec l'entreprise ajoutée
5. Suppression du Pod MySQL, puis la même entreprise toujours affichée
6. Suppression du Pod backend, puis le nouveau Pod avec un autre nom
7. Mémoire utilisée : `sudo k3s kubectl -n gestion-projets top pods`
8. Secret ignoré par Git : `git check-ignore -v k8s/02-secret.yaml`

Ne pas montrer le contenu de `02-secret.yaml` dans une capture.

## Dépannage

```bash
sudo k3s kubectl -n gestion-projets describe pod -l app=mysql
sudo k3s kubectl -n gestion-projets logs deploy/backend --tail=50
sudo k3s kubectl -n gestion-projets get events --sort-by=.lastTimestamp
```

**Attention :** ne pas supprimer `mysql-pvc` ni le namespace `gestion-projets`. Le stockage est en mode `Delete`, donc les données seraient perdues.

Pour arrêter l'application sans perdre les données :

```bash
sudo k3s kubectl -n gestion-projets scale deploy --all --replicas=0
```

Pour la relancer : même commande avec `--replicas=1`.
