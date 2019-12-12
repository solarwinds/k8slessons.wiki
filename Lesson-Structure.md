## Branch guide
The code in this workshop is divided into Lessons, each of which has
several themes. The branches contain working code summarized below.


### Lesson 0
*Themes:* understanding the function, dev flow, and containerization of the DumbStore app
  * `lesson0/0-getting-started` - understanding the Dockerfile, docker-compose.yml, main.go, Makefile

#### commands
  * `mage runCompose`

---

### Lesson 1
*Themes:* making our first K8s resources, getting grounded in kubectl

  * `lesson1/0-naive-pods` - direct Pod creation with `containerPort` exposure - naive!
  * `lesson1/1-two-services` - a Service each for Redis and for DumbStore

#### commands
  * [Resource management commands](https://github.com/solarwinds/k8slessons/wiki/Kubectl-CheatSheet#managing-resources)
  * [Pod logs commands](https://github.com/solarwinds/k8slessons/wiki/Kubectl-CheatSheet#viewing-pod-logs)

---

### Lesson 2

*Themes:* making our app more resilient, scaling up/down

  * `lesson2/0-smarter-with-deployments` - using a Deployment manifest for our app; scaling
  * `lesson2/1-deployment-with-release` - triggering a rollout
  * `lesson2/2-deployment-with-rollback` - fixing a fail with a rollback

#### commands
  * `mage dockerBuild`
  * [Resource management commands](https://github.com/solarwinds/k8slessons/wiki/Kubectl-CheatSheet#managing-resources)
  * [Pod logs commands](https://github.com/solarwinds/k8slessons/wiki/Kubectl-CheatSheet#viewing-pod-logs)
  * [Deployment commands](https://github.com/solarwinds/k8slessons/wiki/Kubectl-CheatSheet#deployments)

---

### Lesson 3

*Themes:* replacing our Redis manifests with a community Helm chart; managing auth responsibly

  * `lesson3/0-helm-for-redis` - install [Redis with Helm](https://github.com/helm/charts/tree/master/stable/redis#installing-the-chart); note construction; [understand secret](https://github.com/helm/charts/blob/master/stable/redis/templates/secret.yaml)
  * `lesson3/1-enhance-for-redis-auth` - update main.go to assume Redis auth; update Deployment spec to inject auth; Helm templating in action

#### commands
  * `helm install stable/redis`
  * `mage helmInstallRedis`
  * `APP_TAG=1.1.0 mage dockerBuild`
  * `APP_TAG=2.0.0 mage dockerBuild`
  * [Resource management commands](https://github.com/solarwinds/k8slessons/wiki/Kubectl-CheatSheet#managing-resources)
  * [Pod logs commands](https://github.com/solarwinds/k8slessons/wiki/Kubectl-CheatSheet#viewing-pod-logs)
  * [Deployment commands](https://github.com/solarwinds/k8slessons/wiki/Kubectl-CheatSheet#deployments)

---

### Lesson 4
*Themes:* no new code; use the kube dashboard to explore

#### Kubernetes Dashboard
Kubernetes comes with a [dashboard](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/) you can run to help you manage your cluster.

* First, run the public multi-manifest YAML file from GitHub to turn on the dashboard (it doesn't run by default):

`kubectl create -f https://raw.githubusercontent.com/kubernetes/dashboard/v1.10.1/src/deploy/recommended/kubernetes-dashboard.yaml`

* Turn on the proxy

`kubectl proxy`

* Navigate to `http://localhost:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/#!/login`

* You need a token!

* Follow [these instructions](https://github.com/kubernetes/dashboard/blob/master/docs/user/access-control/creating-sample-user.md#creating-sample-user) to set up the RBAC structures to create a user token

* Use the UI to explore the various Resources running in various namespaces for Dumbstore, the dashboard, and K8s itself.  What new kinds of Resources can you now go learn about? :-)



