# Kubectl

**List a resource**

`kubectl get pods`

**Show detail for a resource**

`kubectl describe pod dumbstore-web-xyz`

**Show rollout status for a deployment**

`kubectl rollout status deployment dumbstore-web`

**Show rollout history for a deployment**

`kubectl rollout history deployment dumbstore-web`

**Set a container image on a Deployment's Pod (triggering a new rollout)**

`kubectl set image deployment dumbstore-web dumbstore-web=dumbstore:1.1.0`

