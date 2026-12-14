
# TP6 : Chaîne sécurisée

Durée estimée : ~1h30, puis finalisation de ta plateforme.

Point de départ : le pipeline déploie en dev (TP3), la supervision fonctionne (TP5).

Objectif : deux garde-fous. Le pipeline refuse une image vulnérable, le cluster refuse un pod mal décrit. Ni l'un ni l'autre ne repose sur la vigilance de quelqu'un.

Les exemples complets sont dans les slides « Scanner les images » et « Policy as code ».

## 1. Un scan bloquant dans le pipeline

Dans .github/workflows/pipeline.yml :

    Sépare la construction et le push de l'image en deux étapes.
    Entre les deux, ajoute une étape aquasecurity/trivy-action@v0.36.0 qui scanne l'image construite, avec :

Paramètre 	Valeur 	Pourquoi
severity 	HIGH,CRITICAL 	ne bloquer que sur ce qui est grave
ignore-unfixed 	true 	ne bloquer que sur ce qu'on peut corriger
exit-code 	"1" 	faire échouer l'étape, donc le pipeline

    Ajoute .github/workflows/** aux chemins qui déclenchent le pipeline, pour qu'une modification du workflow le relance.

Commite et pousse. Le pipeline doit échouer à l'étape de scan : regarde dans le journal la liste des vulnérabilités, leur package, leur version corrigée. L'image n'a pas été poussée, et rien n'a changé en dev.

## 2. Corrige l'image

L'image de base de app/Dockerfile (python:3.9-slim-buster) repose sur une Debian qui n'est plus maintenue. Remplace-la par python:3.12-slim, commite, pousse.

Le pipeline doit maintenant passer, et la nouvelle image arriver en dev. Vérifie que l'API répond toujours.

Réponds pour toi-même : pourquoi ignore-unfixed ? Que se passerait-il sans lui, sur une image dont la distribution n'est plus maintenue ?

## 3. Installe Kyverno, par ArgoCD

Ajoute deploy/argocd/kyverno.yaml : une Application nommée kyverno :
Champ 	Valeur
source.repoURL 	https://kyverno.github.io/kyverno/
source.chart 	kyverno
source.targetRevision 	3.9.1
destination.namespace 	kyverno
syncOptions 	CreateNamespace=true et ServerSideApply=true
syncPolicy 	automated avec prune: true et selfHeal: true, comme pour tes autres applications
annotation de l'Application 	argocd.argoproj.io/compare-options: ServerSideDiff=true

Dans les valeurs Helm, désactive backgroundController, cleanupController et reportsController : seul le admission controller sert ici.

## 4. Une admission policy

Dans deploy/plateforme/, écris une ValidatingPolicy (policies.kyverno.io/v1) qui refuse, dans les namespaces dev et prod, tout pod dont un conteneur ne déclare pas de limite de mémoire (resources.limits.memory). La règle s'écrit en une expression CEL : voir la slide « Une politique en CEL ».

Commite, pousse, attends la synchronisation, puis essaie :

# refusé
kubectl --context kind-plateforme -n dev run essai --image=nginx:1.27 --dry-run=server

# accepté
kubectl --context kind-plateforme -n dev run essai --image=nginx:1.27 --dry-run=server \
  --overrides='{"spec":{"containers":[{"name":"essai","image":"nginx:1.27","resources":{"limits":{"memory":"64Mi"}}}]}}'

--dry-run=server envoie la demande au cluster, qui la fait passer par l'admission, mais ne crée rien.

Vérifie aussi que ton application continue de se déployer : son déploiement déclare déjà une limite de mémoire.

## 5. Finalise ta plateforme

Le reste de la séance est à toi :

    termine ce qui n'est pas vert ;
    reconstruis tout de zéro une dernière fois (terraform destroy puis apply, puis le secret à resceller) : une plateforme qu'on n'a jamais reconstruite n'est pas reproductible ;
    relis ton historique de commits.

Pièges connus

    Unable to resolve action aquasecurity/trivy-action@0.36.0 : la version s'écrit avec un v : @v0.36.0.
    Le pipeline passe alors que l'image est vulnérable : exit-code manque, ou il est à 0.
    L'application kyverno reste OutOfSync sans raison visible : l'annotation ServerSideDiff=true manque.
    Ta propre application ne se déploie plus : ta politique est plus stricte que ton déploiement. Lis le message de refus dans les événements : kubectl -n dev get events --sort-by=.lastTimestamp.
    Tout est refusé, même un pod conforme : ton expression CEL est fausse. Teste-la sur les deux pods de l'étape 4.
    no matches for kind ValidatingPolicy : Kyverno n'est pas encore installé, ou SkipDryRunOnMissingResource=true manque sur l'application plateforme.

✅ Validation : un commit qui réintroduirait l'ancienne image de base fait échouer le pipeline, et un pod sans limite de mémoire est refusé par le cluster alors qu'un pod conforme est accepté.

Puis, tout commité et poussé :

curl -fsSL https://raw.githubusercontent.com/DeepSnowNeeL/devops-avance-support/main/verifier.sh | bash

Cases attendues en vert : les dix. Pour la case 9, le script vérifie que l'image qui tourne en dev a été déployée après l'ajout du scan : elle l'a donc passé.
