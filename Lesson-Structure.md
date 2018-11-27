## Branch guide
The code in this workshop is divided into Lessons, each of which has
several themes. The branches contain working code summarized below.


### Lesson 0
*Themes:* understanding the function, dev flow, and containerization of the DumbStore app
  * `lesson0/0-getting-started` - understanding the Dockerfile, docker-compose.yml, main.go, Makefile

### Lesson 1
*Themes:* making our first K8s resources, getting grounded in kubectl

  * `lesson1/0-naive-pods` - direct Pod creation with `containerPort` exposure - naive!
  * `lesson1/1-two-services` - a Service each for Redis and for DumbStore

### Lesson 2

*Themes:* making our app more resilient, scaling up/down

  * `lesson2/0-smarter-with-deployments` - using a Deployment manifest for our app; scaling
  * `lesson2/1-deployment-with-release` - triggering a rollout
  * `lesson2/2-deployment-rollback` - fixing a fail with a rollback


### Lesson 3

*Themes:* replacing our Redis manifests with a community Helm chart; managing auth responsibly

  * `lesson3/0-helm-for-redis` - install Redis with Helm; note construction
  * `lesson3/1-enhance-for-redis-auth` - update main.go to assume Redis auth; update Deployment spec to inject auth; Helm templating in action


### Lesson 4
*Themes:* no new code; use kubectl to explore the Redis installation

