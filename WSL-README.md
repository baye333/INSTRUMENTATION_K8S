# Instrumentation d'une application Flask : Prometheus, Alertmanager et Grafana sur Minikube (WSL)
 
*Par Baye Lahad — SysAdmin & Junior DevSecOps | Cloud | Développeur Fullstack*
 
Dans ce projet, on construit une petite application **Flask** équipée de capteurs (métriques), on la déploie sur **Minikube** dans **WSL Ubuntu**, puis on la surveille :
 
- **Prometheus** collecte les métriques ;
- **Grafana** les affiche dans un tableau de bord ;
- **Alertmanager** envoie un **email Gmail** quand l'application plante.
 
## Sommaire
 
1. [L'instrumentation en bref](#1-linstrumentation-en-bref)
2. [Architecture](#2-architecture)
3. [Structure du projet](#3-structure-du-projet)
4. [Prérequis et installation des outils](#4-prérequis-et-installation-des-outils)
5. [Étape 1 : démarrer Minikube](#étape-1--démarrer-minikube)
6. [Étape 2 : installer Prometheus, Grafana et Alertmanager](#étape-2--installer-prometheus-grafana-et-alertmanager)
7. [Étape 3 : corriger le DNS du cluster](#étape-3--corriger-le-dns-du-cluster)
8. [Étape 4 : l'application Flask](#étape-4--lapplication-flask)
9. [Étape 5 : construire l'image Docker](#étape-5--construire-limage-docker)
10. [Étape 6 : déployer sur Kubernetes](#étape-6--déployer-sur-kubernetes)
11. [Étape 7 : brancher Prometheus (ServiceMonitor)](#étape-7--brancher-prometheus-servicemonitor)
12. [Étape 8 : visualiser avec Grafana](#étape-8--visualiser-avec-grafana)
13. [Étape 9 : la règle d'alerte](#étape-9--la-règle-dalerte)
14. [Étape 10 : configurer l'email avec Alertmanager](#étape-10--configurer-lemail-avec-alertmanager)
15. [Étape 11 : tester l'alerte de bout en bout](#étape-11--tester-lalerte-de-bout-en-bout)
16. [Dépannage](#dépannage)
17. [Nettoyage](#nettoyage)
18. [Checklist finale](#checklist-finale)
 
## 1. L'instrumentation en bref
 
**Instrumenter** une application, c'est y ajouter des « capteurs » pour savoir ce qu'elle fait, comme les capteurs d'une maison. Il existe trois types de données :
 
| Type | Rôle | Exemple |
|---|---|---|
| **Métriques** | Des nombres mesurés dans le temps | Nombre de visites |
| **Logs** | Des messages racontant ce qui se passe | « Quelqu'un a cliqué ici » |
| **Traces** | Le chemin d'une requête dans l'application | Quelle fonction a pris du temps |
 
Ce projet couvre les **métriques** (Prometheus et Grafana) et les **alertes** (Alertmanager). Les logs (EFK) et les traces (Jaeger) sont des suites possibles.
 
### Les types de métriques Prometheus
 
| Type | Ce qu'il fait | Dans notre application |
|---|---|---|
| **Counter** | Compte une valeur qui ne fait qu'augmenter | `visites_total` : nombre de visites |
| **Gauge** | Mesure une valeur qui monte et descend | `utilisateurs_actifs` : utilisateurs connectés |
| **Histogram** | Répartit des durées dans des tranches | `temps_requete` : durée des requêtes |
| **Summary** | Comme Histogram, avec des statistiques calculées côté application | (non utilisé ici) |
 
Prometheus va chercher ces valeurs toutes les 15 secondes sur l'adresse `/metrics` de l'application. On appelle ça le **scraping**.
 
## 2. Architecture
 
```text
Windows
└── WSL2 (Ubuntu)
    ├── Docker
    └── Minikube
        ├── namespace default
        │   ├── Deployment ma-super-app (Flask, /metrics sur le port 5000)
        │   └── Service super-app (port nommé "metrics")
        └── namespace monitoring (installé par Helm : kube-prometheus-stack)
            ├── Prometheus ──(ServiceMonitor)──> scrape super-app:/metrics
            │       └── règle CrashApp (PrometheusRule)
            ├── Alertmanager ──(SMTP)──> Gmail
            ├── Grafana ──────> lit Prometheus
            └── kube-state-metrics (redémarrages des pods)
```
 
Le flux d'une alerte : l'application plante → Kubernetes la redémarre → `kube-state-metrics` compte le redémarrage → Prometheus évalue la règle `CrashApp` → il envoie l'alerte à Alertmanager → Alertmanager envoie un email.
 
## 3. Structure du projet
 
```text
super-app-monitoring/
├── app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── super-app-monitor.yaml
│   └── alert.rules.yaml
├── alertmanager/
│   └── alertmanager.example.yaml
├── grafana/
│   └── dashboard-super-app-flask.json
└── scripts/
    ├── start-ports.sh
    ├── load.sh
    ├── crash-test.sh
    └── fix-coredns.sh
```
 
## 4. Prérequis et installation des outils
 
- Windows 10/11 avec **WSL2** et **Ubuntu**
- **8 Go de RAM** pour WSL (la stack de monitoring est gourmande)
- Un compte **Gmail** avec la validation en deux étapes activée (pour les emails)
 
### Mémoire de WSL
 
Dans Windows, crée ou édite `C:\Users\TON_NOM\.wslconfig` :
 
```ini
[wsl2]
memory=8GB
processors=4
```
 
Puis dans PowerShell : `wsl --shutdown`, et relance Ubuntu.
 
### Docker
 
Installe **Docker Desktop** avec *Settings → Resources → WSL integration* activé pour Ubuntu, ou Docker Engine dans Ubuntu :
 
```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```
 
Ferme puis rouvre le terminal.
 
### kubectl, Minikube et Helm
 
```bash
sudo apt update && sudo apt install -y curl conntrack
 
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
 
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install kubectl /usr/local/bin/kubectl && rm kubectl
 
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```
 
✅ **Contrôle** :
 
```bash
docker run hello-world
minikube version
kubectl version --client
helm version
```
 
## Étape 1 : démarrer Minikube
 
```bash
minikube start --driver=docker --cpus=2 --memory=4096
kubectl get nodes
```
 
✅ **Contrôle** : le nœud `minikube` est `Ready`.
 
## Étape 2 : installer Prometheus, Grafana et Alertmanager
 
On installe tout d'un coup avec le chart Helm `kube-prometheus-stack`. La **release** s'appelle `monitoring`. Ce nom est important : il apparaît dans les labels `release: monitoring` des fichiers de l'étape 7 et de l'étape 9.
 
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace
kubectl get pods -n monitoring -w
```
 
Compte plusieurs minutes. Quitte le suivi avec `Ctrl+C` quand tout est `Running`.
 
> **Si tu as déjà installé la stack sous un autre nom**, trouve-le avec `helm list -A` et remplace `monitoring` par ce nom dans `release: monitoring` (étapes 7 et 9) et dans les noms de services des scripts (`RELEASE=ton-nom ./scripts/start-ports.sh`).
 
✅ **Contrôle** : tous les pods du namespace `monitoring` sont `Running` (ou `Completed`).
 
## Étape 3 : corriger le DNS du cluster
 
Sous WSL, Minikube a souvent un problème : le DNS interne (CoreDNS) ne résout pas les noms externes. Conséquence : Alertmanager ne peut pas joindre `smtp.gmail.com` et les emails ne partent jamais. On répare dès maintenant.
 
### `scripts/fix-coredns.sh`
 
```bash
#!/usr/bin/env bash
# Corrige le DNS du cluster (WSL) : CoreDNS utilise 8.8.8.8 et 1.1.1.1
# Symptôme corrigé : "lookup smtp.gmail.com ... server misbehaving" dans les logs d'Alertmanager.
set -e
kubectl -n kube-system get configmap coredns -o yaml \
  | sed 's#forward \. /etc/resolv.conf#forward . 8.8.8.8 1.1.1.1#' \
  | kubectl replace -f -
kubectl -n kube-system rollout restart deployment coredns
kubectl -n kube-system rollout status deployment coredns
echo "Test DNS dans le cluster :"
kubectl run dns-test --rm -i --image=busybox:1.36 --restart=Never -- nslookup smtp.gmail.com
```
 
```bash
chmod +x scripts/*.sh
./scripts/fix-coredns.sh
```
 
✅ **Contrôle** : le test final affiche des adresses IP pour `smtp.gmail.com`.
 
> Si tu supprimes le cluster (`minikube delete`), il faudra refaire cette étape.
 
## Étape 4 : l'application Flask
 
```bash
mkdir -p ~/super-app-monitoring && cd ~/super-app-monitoring
mkdir -p k8s alertmanager grafana scripts
```
 
### `app.py`
 
```python
from flask import Flask
from prometheus_client import Counter, Gauge, Histogram, generate_latest
import time, random, os
 
app = Flask(__name__)
 
# Capteur pour compter les visites
VISITES = Counter('visites_total', 'Nombre total de visites')
# Capteur pour mesurer les utilisateurs
UTILISATEURS = Gauge('utilisateurs_actifs', 'Nombre d’utilisateurs actifs')
# Capteur pour mesurer le temps
TEMPS = Histogram('temps_requete', 'Temps des requêtes')
 
 
@app.route("/")
def accueil():
    VISITES.inc()  # Compte +1 visite
    UTILISATEURS.set(random.randint(10, 100))  # Simule des utilisateurs
    with TEMPS.time():
        time.sleep(random.uniform(0.1, 0.5))  # Simule un petit délai
    return "Bienvenue dans ma super app !"
 
 
@app.route("/metrics")
def metrics():
    return generate_latest(), 200, {'Content-Type': 'text/plain'}
 
 
@app.route("/crash")
def crash():
    os._exit(1)  # Simule un problème
 
 
if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```
 
Les trois capteurs :
 
- `visites_total` (Counter) : +1 à chaque visite de `/`.
- `utilisateurs_actifs` (Gauge) : une valeur simulée entre 10 et 100.
- `temps_requete` (Histogram) : mesure la durée de chaque requête (le `sleep` simule 0,1 à 0,5 seconde).
 
Deux routes spéciales : `/metrics` (lue par Prometheus) et `/crash` (fait planter volontairement l'application pour tester l'alerte).
 
### `requirements.txt`
 
```text
flask
prometheus_client
```
 
## Étape 5 : construire l'image Docker
 
### `Dockerfile`
 
```dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir flask prometheus_client
EXPOSE 5000
CMD ["python", "app.py"]
```
 
### `.dockerignore`
 
```text
k8s/
grafana/
alertmanager/
scripts/
README.md
.git/
```
 
```bash
docker build -t ma-super-app:v1 .
minikube image load ma-super-app:v1
minikube image ls | grep ma-super-app
```
 
`minikube image load` copie l'image dans Minikube : pas besoin de Docker Hub.
 
✅ **Contrôle** : la dernière commande affiche `ma-super-app:v1`.
 
## Étape 6 : déployer sur Kubernetes
 
### `k8s/deployment.yaml`
 
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ma-super-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: super-app
  template:
    metadata:
      labels:
        app: super-app
    spec:
      containers:
        - name: super-app
          image: ma-super-app:v1
          imagePullPolicy: Never   # l'image est chargée dans Minikube, pas sur Docker Hub
          ports:
            - containerPort: 5000
```
 
### `k8s/service.yaml`
 
```yaml
apiVersion: v1
kind: Service
metadata:
  name: super-app
  labels:
    app: super-app        # le ServiceMonitor retrouve le Service avec ce label
spec:
  selector:
    app: super-app
  ports:
    - name: metrics       # le ServiceMonitor référence ce nom de port
      port: 80
      targetPort: 5000
  type: ClusterIP
```
 
```bash
kubectl apply -f k8s/deployment.yaml -f k8s/service.yaml
kubectl get pods
```
 
Teste l'application (laisse le `port-forward` tourner dans un terminal) :
 
```bash
kubectl port-forward svc/super-app 8080:80
```
 
Dans un autre terminal :
 
```bash
curl localhost:8080/
curl -s localhost:8080/metrics | grep -E "visites_total|utilisateurs_actifs|temps_requete_bucket" | head
```
 
✅ **Contrôle** : le pod est `Running`, la page répond « Bienvenue dans ma super app ! » et `/metrics` affiche tes trois métriques.
 
## Étape 7 : brancher Prometheus (ServiceMonitor)
 
Un **ServiceMonitor** dit à Prometheus : « va lire `/metrics` sur les Services qui ont tel label ». Sans lui, Prometheus ne voit pas ton application.
 
### `k8s/super-app-monitor.yaml`
 
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: super-app-monitor
  labels:
    release: monitoring   # = nom de la release Helm (helm list -A)
spec:
  selector:
    matchLabels:
      app: super-app
  endpoints:
    - port: metrics
      path: /metrics
      interval: 15s
```
 
```bash
kubectl apply -f k8s/super-app-monitor.yaml
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```
 
Ouvre `http://localhost:9090`, puis *Status → Targets*.
 
✅ **Contrôle** : une cible `super-app-monitor` est `UP`. Après une visite (`curl localhost:8080/`), la requête `visites_total` retourne une valeur dans *Graph*.
 
> Le label `release: monitoring` est **obligatoire** : la stack Helm ne retrouve que les ServiceMonitor et PrometheusRule qui portent le nom de sa release.
 
## Étape 8 : visualiser avec Grafana
 
### Se connecter
 
```bash
kubectl get secret -n monitoring monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d; echo
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```
 
Ouvre `http://localhost:3000` et connecte-toi avec l'utilisateur `admin` et le mot de passe affiché.
 
### La source de données
 
La stack crée **automatiquement** une source Prometheus : ne la recrée pas (*Connections → Data sources* pour la voir). Si tu dois en créer une à la main, l'URL est :
 
```text
http://monitoring-kube-prometheus-prometheus.monitoring:9090
```
 
(pas `localhost`, car Grafana tourne dans un pod.)
 
### Importer le dashboard prêt à l'emploi
 
1. **Dashboards → New → Import**.
2. **Upload dashboard JSON file** : choisis `grafana/dashboard-super-app-flask.json`.
3. Sélectionne la source **Prometheus**, puis **Import**.
 
Le dashboard contient 15 éléments :
 
| Section | Panneaux |
|---|---|
| **Application** | Visites totales, utilisateurs actifs, temps moyen, redémarrages, visites par seconde, temps de requête p50/p95/p99, utilisateurs dans le temps, visites cumulées, répartition des temps |
| **Kubernetes** | Redémarrages par pod, redémarrages sur 1 h, état des pods |
 
Les filtres `namespace` et `pod` en haut agissent sur les panneaux de redémarrages. Laisse-les sur « All » au début.
 
### Générer du trafic
 
Avec `port-forward` sur `8080` actif :
 
```bash
./scripts/load.sh 200
```
 
### `scripts/load.sh`
 
```bash
#!/usr/bin/env bash
# Génère des visites (port-forward 8080 actif). Usage : ./scripts/load.sh [nombre]
N=${1:-100}
for i in $(seq 1 "$N"); do
  curl -s localhost:8080/ > /dev/null
done
echo "Terminé : $N visites envoyées."
```
 
### Requêtes PromQL utiles (pour tes propres panneaux)
 
| Ce qu'on veut | Requête |
|---|---|
| Visites par seconde | `sum(rate(visites_total[1m]))` |
| Utilisateurs actifs | `avg(utilisateurs_actifs)` |
| Temps moyen d'une requête | `sum(rate(temps_requete_sum[5m])) / sum(rate(temps_requete_count[5m]))` |
| Temps p95 | `histogram_quantile(0.95, sum(rate(temps_requete_bucket[5m])) by (le))` |
| Redémarrages | `sum(kube_pod_container_status_restarts_total{namespace="default"})` |
 
Un Histogram produit trois séries : `_bucket`, `_sum` et `_count`. Utilise ces suffixes, jamais `temps_requete` tout seul.
 
✅ **Contrôle** : les panneaux Visites, Utilisateurs et Temps se remplissent.
 
## Étape 9 : la règle d'alerte
 
### `k8s/alert.rules.yaml`
 
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: alerte-crash
  labels:
    release: monitoring   # = nom de la release Helm (helm list -A)
spec:
  groups:
    - name: crash-rules
      rules:
        - alert: CrashApp
          expr: increase(kube_pod_container_status_restarts_total{namespace="default", pod=~"ma-super-app.*"}[5m]) > 2
          for: 1m
          labels:
            severity: critical
          annotations:
            summary: "Problème dans l'app !"
            description: "L'app a planté plus de 2 fois en 5 minutes."
```
 
La règle se lit ainsi : « si le pod `ma-super-app` a redémarré **plus de 2 fois en 5 minutes**, et que ça dure depuis **1 minute**, déclenche l'alerte `CrashApp` ».
 
```bash
kubectl apply -f k8s/alert.rules.yaml
```
 
✅ **Contrôle** : dans Prometheus (`http://localhost:9090`), l'onglet **Alerts** liste `CrashApp` (en vert, inactive).
 
## Étape 10 : configurer l'email avec Alertmanager
 
### 1. Créer un mot de passe d'application Gmail
 
Sur https://myaccount.google.com/apppasswords, crée un mot de passe d'application (la validation en deux étapes doit être activée). Tu obtiens 16 caractères.
 
> **Sécurité** : ce mot de passe donne accès à l'envoi d'emails depuis ton compte. Ne le colle jamais dans un chat, un dépôt Git ou une vidéo. S'il fuite, supprime-le sur la même page et crées-en un nouveau.
 
### 2. Créer `alertmanager/alertmanager.yaml`
 
Copie le modèle puis remplace les valeurs :
 
```bash
cp alertmanager/alertmanager.example.yaml alertmanager/alertmanager.yaml
```
 
```yaml
global:
  smtp_smarthost: 'smtp.gmail.com:587'
  smtp_from: 'tonemail@gmail.com'
  smtp_auth_username: 'tonemail@gmail.com'
  smtp_auth_password: 'MOT_DE_PASSE_APPLICATION_GMAIL'
  smtp_require_tls: true
route:
  receiver: "null"
  group_by: ['alertname']
  routes:
    - receiver: email-notifications
      matchers:
        - alertname = "CrashApp"
      group_wait: 10s
      repeat_interval: 1h
receivers:
  - name: "null"
  - name: email-notifications
    email_configs:
      - to: 'destinataire@gmail.com'
        send_resolved: true
```
 
- Les alertes `CrashApp` partent par email. Toutes les autres (la stack en génère quelques-unes de démonstration) vont dans le receiver `"null"` et ne sont pas envoyées.
- `send_resolved: true` : tu reçois aussi un email quand le problème est résolu.
- Le fichier `alertmanager.yaml` est dans `.gitignore`.
 
### 3. Créer le Secret et le donner à Alertmanager
 
```bash
kubectl create secret generic alertmanager-main \
  --from-file=alertmanager.yaml=alertmanager/alertmanager.yaml \
  -n monitoring --dry-run=client -o yaml | kubectl apply -f -
 
helm upgrade monitoring prometheus-community/kube-prometheus-stack -n monitoring \
  --reuse-values --set alertmanager.alertmanagerSpec.configSecret=alertmanager-main
```
 
Il n'est pas nécessaire de modifier le StatefulSet à la main : le paramètre `configSecret` du chart s'en charge.
 
### 4. Vérifier
 
```bash
kubectl get pods -n monitoring | grep alertmanager
kubectl get alertmanager -n monitoring -o jsonpath='{.items[0].spec.configSecret}'; echo
kubectl logs -n monitoring alertmanager-monitoring-kube-prometheus-alertmanager-0 -c alertmanager | tail
```
 
✅ **Contrôle** : le pod est `Running`, la 2e commande affiche `alertmanager-main`, et les logs ne montrent pas d'erreur de configuration.
 
### Modifier la configuration plus tard
 
Après toute modification de `alertmanager.yaml` (ou changement de mot de passe) :
 
```bash
kubectl create secret generic alertmanager-main \
  --from-file=alertmanager.yaml=alertmanager/alertmanager.yaml \
  -n monitoring --dry-run=client -o yaml | kubectl apply -f -
kubectl delete pod alertmanager-monitoring-kube-prometheus-alertmanager-0 -n monitoring
```
 
## Étape 11 : tester l'alerte de bout en bout
 
Une seule requête `/crash` ne suffit pas : la règle demande **plus de 2 redémarrages en 5 minutes**. Chaque crash coupe aussi le `port-forward`, donc le script le relance à chaque tour.
 
### `scripts/crash-test.sh`
 
```bash
#!/usr/bin/env bash
# Fait planter l'application 4 fois pour déclencher l'alerte CrashApp (> 2 redémarrages en 5 min).
# Utilise le port 8081 pour ne pas gêner start-ports.sh (8080).
for i in 1 2 3 4; do
  kubectl wait --for=condition=ready pod -l app=super-app --timeout=120s
  kubectl port-forward svc/super-app 8081:80 >/dev/null 2>&1 &
  PF=$!
  sleep 3
  curl -s localhost:8081/crash
  kill $PF 2>/dev/null
  sleep 8
done
kubectl get pods
```
 
```bash
./scripts/crash-test.sh
```
 
Suis ensuite l'alerte dans Prometheus (*Alerts*) :
 
| État | Signification |
|---|---|
| **Inactive** | La condition n'est pas remplie |
| **Pending** | La condition est remplie, on attend la durée `for: 1m` |
| **Firing** | L'alerte est envoyée à Alertmanager |
 
Tu peux aussi la voir dans Alertmanager (`http://localhost:9093`), puis regarder ta boîte mail, **spams compris**.
 
Pour ouvrir tous les accès d'un coup :
 
### `scripts/start-ports.sh`
 
```bash
#!/usr/bin/env bash
# Ouvre les port-forwards : app (8080), Grafana (3000), Prometheus (9090), Alertmanager (9093)
RELEASE=${RELEASE:-monitoring}
trap 'kill 0' EXIT
kubectl port-forward svc/super-app 8080:80 &
kubectl port-forward -n monitoring svc/${RELEASE}-grafana 3000:80 &
kubectl port-forward -n monitoring svc/${RELEASE}-kube-prometheus-prometheus 9090:9090 &
kubectl port-forward -n monitoring svc/${RELEASE}-kube-prometheus-alertmanager 9093:9093 &
echo "App :          http://localhost:8080"
echo "Grafana :      http://localhost:3000"
echo "Prometheus :   http://localhost:9090"
echo "Alertmanager : http://localhost:9093"
wait
```
 
Test rapide sans faire planter l'application : envoie une fausse alerte directement à Alertmanager (avec le `port-forward` sur 9093) :
 
```bash
curl -XPOST localhost:9093/api/v2/alerts -H 'Content-Type: application/json' \
  -d '[{"labels":{"alertname":"CrashApp","severity":"critical"},"annotations":{"summary":"Test email"}}]'
```
 
✅ **Contrôle** : la colonne `RESTARTS` de `kubectl get pods` est supérieure à 2, l'alerte passe en `Firing`, et l'email arrive.
 
## Dépannage
 
| Problème | Cause probable | Solution |
|---|---|---|
| `ErrImageNeverPull` | Image absente de Minikube | `minikube image load ma-super-app:v1` |
| Cible absente dans *Targets* | Label ou nom de port incorrect | Vérifier `release: monitoring`, le port nommé `metrics`, le label `app: super-app` du Service |
| Grafana « No data » sur les panneaux Application | Prometheus ne collecte pas l'application | Voir la cible dans *Targets*, tester `visites_total` dans Prometheus, lancer `./scripts/load.sh` |
| Redémarrages visibles mais pas les visites | Même cause : seul `kube-state-metrics` est collecté | Appliquer le ServiceMonitor (étape 7) |
| Règle absente dans *Alerts* | Label `release` incorrect sur la PrometheusRule | Comparer avec `helm list -A` |
| Alerte `Firing` mais aucun email | Alertmanager n'arrive pas à envoyer | Lire ses logs (voir ci-dessous) |
| `lookup smtp.gmail.com ... server misbehaving` | DNS du cluster | `./scripts/fix-coredns.sh`, puis redémarrer le pod Alertmanager |
| `535 Username and Password not accepted` | Mauvais mot de passe d'application | Régénérer, mettre à jour le Secret, redémarrer le pod |
| `i/o timeout` sur le port 587 | Port SMTP bloqué par le réseau | Tester un autre réseau ou le port 465 |
| `port-forward` coupé | Le pod a redémarré | Relancer la commande |
| Pods Prometheus `Pending` | Pas assez de RAM | Augmenter `.wslconfig`, `minikube start --memory=...` |
 
Lire les logs d'Alertmanager :
 
```bash
kubectl logs -n monitoring alertmanager-monitoring-kube-prometheus-alertmanager-0 -c alertmanager \
  | grep -iE "error|smtp|notify" | tail -20
```
 
Alertmanager n'écrit pas de ligne de succès : l'**absence de lignes `ERROR`**, et l'email reçu, indiquent que tout marche.
 
Tester le DNS dans le cluster :
 
```bash
kubectl run dns-test --rm -it --image=busybox:1.36 --restart=Never -- nslookup smtp.gmail.com
```
 
## Nettoyage
 
```bash
kubectl delete -f k8s/
helm uninstall monitoring -n monitoring
kubectl delete namespace monitoring
kubectl delete secret alertmanager-main -n monitoring --ignore-not-found
minikube stop          # ou : minikube delete (supprime tout le cluster)
```
 
Pense aussi à **supprimer le mot de passe d'application Gmail** sur https://myaccount.google.com/apppasswords quand tu n'en as plus besoin.
 
## Checklist finale
 
| Étape | Vérification |
|---|---|
| Minikube | `kubectl get nodes` : `Ready` |
| Stack de monitoring | Pods du namespace `monitoring` en `Running` |
| DNS du cluster | `nslookup smtp.gmail.com` fonctionne dans le cluster |
| Application | `/` répond, `/metrics` liste les 3 métriques |
| Prometheus | Cible `super-app-monitor` en `UP` |
| Grafana | Dashboard importé, panneaux remplis |
| Règle | `CrashApp` visible dans *Alerts* |
| Alertmanager | Secret `alertmanager-main` chargé, pas d'erreur dans les logs |
| Test | `./scripts/crash-test.sh` → `Firing` → email reçu |
 
Bon monitoring ! 🚀
 