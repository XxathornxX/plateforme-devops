curl -fsSL https://raw.githubusercontent.com/DeepSnowNeeL/devops-avance-support/main/verifier.sh | bash
Vérification de la plateforme (cluster kind-plateforme). Compte deux à quatre minutes.
Outils : /usr/local/bin/kubectl /usr/bin/terraform /usr/bin/git

[ OK ]  1. Cluster et ArgoCD issus de Terraform
[ OK ]  2. Module et variables Terraform
[ECHEC]  3. Application en dev et prod par ArgoCD
         l'application api-dev est « introuvable », attendu « Synced Healthy »
[ECHEC]  4. Self-heal : un déploiement supprimé revient
         l'application ArgoCD api-dev est introuvable, rien n'a été supprimé
[ECHEC]  5. Déploiement par le pipeline
         aucun newTag dans deploy/overlays/dev/kustomization.yaml
[ECHEC]  6. SealedSecret dans git
         aucun SealedSecret commité sous deploy/
[ECHEC]  7. Dashboard RED
         aucun ConfigMap commité sous deploy/ avec le label grafana_dashboard et une requête sur http_requests_total
[ECHEC]  8. SLO et alerte
         aucune alerte BudgetErreurApi chargée dans Prometheus (namespace supervision)
[ECHEC]  9. Scan d'images bloquant
         aucun workflow dans .github/workflows/
[ECHEC] 10. Admission policy
         l'essai n'a pas pu être fait : Error from server (NotFound): namespaces "dev" not found

Dépôt : https://github.com/XxathornxX/plateforme-devops @ 7822106
Date  : 2026-10-28 16:43
Score : 4/20
Code : 1100000000

Relevé : 1100000000 https://github.com/XxathornxX/plateforme-devops 7822106 v2026-10-13

==========================================================================================

Vérification de la plateforme (cluster kind-plateforme). Compte deux à quatre minutes.
Outils : /usr/local/bin/kubectl /usr/bin/terraform /usr/bin/git

[ OK ]  1. Cluster et ArgoCD issus de Terraform
[ OK ]  2. Module et variables Terraform
[ OK ]  3. Application en dev et prod par ArgoCD
[ OK ]  4. Self-heal : un déploiement supprimé revient
[ECHEC]  5. Déploiement par le pipeline
         le tag de dev est encore « initial » : le pipeline n'a jamais déployé
[ECHEC]  6. SealedSecret dans git
         aucun SealedSecret commité sous deploy/
[ECHEC]  7. Dashboard RED
         aucun ConfigMap commité sous deploy/ avec le label grafana_dashboard et une requête sur http_requests_total
[ECHEC]  8. SLO et alerte
         aucune alerte BudgetErreurApi chargée dans Prometheus (namespace supervision)
[ECHEC]  9. Scan d'images bloquant
         aucun workflow dans .github/workflows/
[ECHEC] 10. Admission policy
         un pod sans resources.limits est accepté dans dev

Dépôt : https://github.com/XxathornxX/plateforme-devops @ 746a0bf
Date  : 2026-10-28 18:54
Score : 8/20
Code : 1111000000

Relevé : 1111000000 https://github.com/XxathornxX/plateforme-devops 746a0bf v2026-10-13


==========================================================================================

curl -fsSL https://raw.githubusercontent.com/DeepSnowNeeL/devops-avance-support/main/verifier.sh | bash

Outils présents, dépôt propre. Comparaison avec le dépôt distant (git fetch)…
Vérification de la plateforme (cluster kind-plateforme). Compte deux à dix minutes : les deux
dernières cases attendent une réaction de la plateforme (alerte, puis self-heal d'ArgoCD).
Outils : /usr/local/bin/kubectl /usr/bin/terraform /usr/bin/git

[1/10] Case 1 : Cluster et ArgoCD issus de Terraform
       · state Terraform (infra/) : une ressource kind_cluster et une helm_release
       · argocd-server disponible dans le cluster kind-plateforme
       → validée (0 s)
[2/10] Case 2 : Module et variables Terraform
       · un module commité dans infra/modules/, appelé depuis infra/, et un fichier .tfvars
       → validée (0 s)
[3/10] Case 3 : Application en dev et prod par ArgoCD
       · application ArgoCD api-dev « Synced Healthy »
       · application ArgoCD api-prod « Synced Healthy »
       → validée (0 s)
[4/10] Case 5 : Déploiement par le pipeline
       · tag de dev dans deploy/overlays/dev/kustomization.yaml, écrit par un commit de pipeline-ci
       · image exécutée par le déploiement api de dev : tag « ca29eea5 » attendu
       → validée (0 s)
[5/10] Case 6 : SealedSecret dans git
       · un SealedSecret commité sous deploy/, aucun Secret en clair dans git
       · secret api-secret de dev créé par le SealedSecret et consommé par le déploiement api
       → validée (0 s)
[6/10] Case 7 : Dashboard RED
       · ConfigMap de dashboard commité sous deploy/ (label grafana_dashboard, http_requests_total)
       → non validée (0 s), raison dans le bilan
[7/10] Case 9 : Scan d'images bloquant
       · scan Trivy bloquant (exit-code 1) dans .github/workflows/
       → non validée (0 s), raison dans le bilan
[8/10] Case 10 : Admission policy
       · essai à blanc dans dev : un pod sans resources.limits doit être refusé
       → non validée (0 s), raison dans le bilan
[9/10] Case 8 : SLO et alerte
       · alerte BudgetErreurApi chargée dans Prometheus (namespace supervision)
       → non validée (0 s), raison dans le bilan
[10/10] Case 4 : Self-heal : un déploiement supprimé revient
       · application ArgoCD api-dev présente
       · suppression du déploiement api de dev
       · attente de sa recréation par ArgoCD, pod disponible (au plus 330 s)
       → validée (4 s)

Bilan, dans l'ordre de la grille :
[ OK ]  1. Cluster et ArgoCD issus de Terraform
[ OK ]  2. Module et variables Terraform
[ OK ]  3. Application en dev et prod par ArgoCD
[ OK ]  4. Self-heal : un déploiement supprimé revient
[ OK ]  5. Déploiement par le pipeline
[ OK ]  6. SealedSecret dans git
[ECHEC]  7. Dashboard RED
         aucun ConfigMap commité sous deploy/ avec le label grafana_dashboard et une requête sur http_requests_total
[ECHEC]  8. SLO et alerte
         aucune alerte BudgetErreurApi chargée dans Prometheus (namespace supervision)
[ECHEC]  9. Scan d'images bloquant
         aucun scan Trivy dans le workflow
[ECHEC] 10. Admission policy
         un pod sans resources.limits est accepté dans dev

Dépôt : https://github.com/XxathornxX/plateforme-devops @ 21af57b
Date  : 2026-12-14 14:28
Score : 12/20
Code : 1111110000

==========================================================================================