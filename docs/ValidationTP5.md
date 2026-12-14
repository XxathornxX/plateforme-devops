
# TP5 : Supervision et SLO

Durée estimée : ~2h

Point de départ : la plateforme de la première journée fonctionne (cases 1 à 6). Avant toute chose, relance-la si besoin et vérifie-le :

curl -fsSL https://raw.githubusercontent.com/DeepSnowNeeL/devops-avance-support/main/verifier.sh | bash

Objectif : savoir, sans aller voir les logs, si ton API rend le service promis. À la fin, une panne de l'API déclenche une alerte, toute seule.

Les exemples complets sont dans les slides « Prometheus » et « SLO ».

## 1. Installe Prometheus et Grafana, par ArgoCD

Ajoute deploy/argocd/supervision.yaml : une Application nommée supervision, dont la source est le chart Helm kube-prometheus-stack :
Champ 	Valeur
source.repoURL 	https://prometheus-community.github.io/helm-charts
source.chart 	kube-prometheus-stack
source.targetRevision 	92.3.1
destination.namespace 	supervision
syncOptions 	CreateNamespace=true et ServerSideApply=true
syncPolicy 	automated avec prune: true et selfHeal: true, comme pour tes autres applications

Le chart complet est trop lourd pour un portable. Dans source.helm.values, désactive alertmanager, nodeExporter, kubeStateMetrics, defaultRules.create et la supervision des composants internes (kubeApiServer, kubelet, kubeControllerManager, coreDns, kubeEtcd, kubeScheduler, kubeProxy). Les valeurs complètes sont sur la slide « Installer la supervision ».

```python
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: supervision
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://prometheus-community.github.io/helm-charts
    chart: kube-prometheus-stack
    targetRevision: 92.3.1
    helm:
      values: |
        alertmanager:
          enabled: false
        nodeExporter:
          enabled: false
        kubeStateMetrics:
          enabled: false
        defaultRules:
          create: false
        kubeApiServer:
          enabled: false
        kubelet:
          enabled: false
        kubeControllerManager:
          enabled: false
        coreDns:
          enabled: false
        kubeEtcd:
          enabled: false
        kubeScheduler:
          enabled: false
        kubeProxy:
          enabled: false
  destination:
    name: in-cluster
    namespace: supervision
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
```


Commite, pousse, et attends Synced et Healthy (une à deux minutes).

```python
❯ kubectl --context kind-plateforme -n supervision get pods

NAME                                                   READY   STATUS    RESTARTS   AGE
prometheus-supervision-kube-prometheu-prometheus-0     2/2     Running   0          2m1s
supervision-grafana-6989578c44-xrvsx                   3/3     Running   0          35s
supervision-kube-prometheu-operator-764d59f874-7bhkq   1/1     Running   0          2m6s

```

## 2. Fais collecter les métriques de l'API

Prometheus ne devine pas quoi collecter. Ajoute un ServiceMonitor nommé api dans deploy/base/ (et dans le kustomization.yaml de la base) : il sélectionne le service par son label app: api, port http, chemin /metrics, intervalle 10s.

Vérifie dans l'interface de Prometheus que les targets de dev et de prod sont UP :
```python
kubectl --context kind-plateforme -n supervision port-forward svc/prometheus-operated 9090:9090
```

```python
http://localhost:9090/targets
```

/plateforme-devops/docs/Copie d'écran_20261214_145524.png

Dans l'onglet Query, essaie : rate(http_requests_total[1m]). Si tout est à zéro, c'est que personne n'appelle l'API : envoie quelques requêtes.

## 3. Un dashboard RED, versionné

Le dashboard n'est pas créé à la souris dans Grafana : il vit dans git, comme le reste.

    Ajoute deploy/argocd/plateforme.yaml : une Application nommée plateforme, qui surveille le dossier deploy/plateforme de ton dépôt, namespace de destination supervision, avec l'option SkipDryRunOnMissingResource=true.
    Dans deploy/plateforme/, écris un ConfigMap avec le label grafana_dashboard: "1", dont la donnée est le JSON d'un dashboard à trois panels : - Rate : requêtes par seconde, par namespace ; - Errors : part des réponses 5xx ; - Duration : 95e percentile de la durée des requêtes.

Les trois requêtes PromQL sont sur la slide « La méthode RED ». Le plus simple : construis le dashboard dans Grafana, exporte-le en JSON (Share, Export), colle-le dans le ConfigMap, puis supprime la version faite à la main.

kubectl --context kind-plateforme -n supervision port-forward svc/grafana 3000:80

# http://localhost:3000, compte admin
kubectl --context kind-plateforme -n supervision get secret grafana \
  -o jsonpath='{.data.admin-password}' | base64 -d ; echo

Le nom du service Grafana dépend de tes valeurs Helm : kubectl -n supervision get svc.

## 4. Un SLO et son alerte

Engagement : 99 % des requêtes de dev réussissent (pas de réponse 5xx). Le budget d'erreur est donc de 1 %.

Dans deploy/plateforme/, écris un PrometheusRule qui contient :

    une recording rule : la part des réponses 5xx de dev sur 2 minutes ;
    une alerte nommée BudgetErreurApi, qui se déclenche quand cette part dépasse 14,4 fois le budget, pendant 1 minute.

Commite, pousse, puis vérifie que la règle est chargée : http://localhost:9090/rules.

## 5. Provoque une panne

kubectl --context kind-plateforme -n dev port-forward svc/api 8080:80
curl "localhost:8080/chaos?erreurs=1"

###  puis, dans un autre terminal, du trafic :
while true; do curl -s -o /dev/null localhost:8080/; sleep 0.2; done

Regarde l'alerte dans http://localhost:9090/alerts : inactive, puis pending, puis firing. Regarde le panel Errors monter dans Grafana. Puis remets /chaos?erreurs=0 et observe l'alerte retomber.

Réponds pour toi-même : pourquoi l'alerte passe-t-elle par pending ? Que se passerait-il avec un seuil à 1 % au lieu de 14,4 fois le budget ?
Pièges connus

    L'application supervision reste en erreur, message metadata.annotations: Too long : l'option ServerSideApply=true manque. Les CRD de Prometheus sont trop grandes pour l'application classique.
    plateforme échoue avec could not find the requested resource : tu l'as synchronisée avant que la supervision n'installe ses CRD. Ajoute SkipDryRunOnMissingResource=true, ArgoCD réessaiera.
    La target de l'API n'apparaît pas dans Prometheus : le label du service n'est pas app: api, ou le port ne s'appelle pas http.
    Le dashboard n'apparaît pas dans Grafana : le label du ConfigMap doit être exactement grafana_dashboard: "1" (avec les guillemets : c'est une chaîne).
    Panels vides avec la mention datasource not found : dans le JSON exporté, la source de données doit être {"type": "prometheus", "uid": "prometheus"}.
    L'alerte reste inactive : sans trafic, il n'y a ni requête, ni erreur, ni taux.

## ✅ Validation : avec 100 % d'erreurs injectées et du trafic, l'alerte BudgetErreurApi passe à firing dans Prometheus en moins de quatre minutes, et le dashboard RED la montre.

Puis, tout commité et poussé, alerte retombée :

curl -fsSL https://raw.githubusercontent.com/DeepSnowNeeL/devops-avance-support/main/verifier.sh | bash

Cases attendues en vert : 7 et 8. Pour la case 8, le script injecte lui-même les erreurs, envoie du trafic, attend l'alerte, puis remet l'API à 0 % d'erreurs.
