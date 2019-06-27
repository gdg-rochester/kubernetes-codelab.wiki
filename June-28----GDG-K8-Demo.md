Sign up Google cloud at - https://cloud.google.com/ 

Enable “Kubernetes Engine API” under API and services
Open Cloud shell

Setting up the compute zone
`gcloud config set compute/zone us-central1-a`


Create VM cluster to host pods

`gcloud container clusters create gdg-demo`


Get authentication credentials to interact with the cluster.

`gcloud container clusters get-credentials gdg-demo`


Use the public container and create a new deployment “hello-server” 

`kubectl run hello-server --image=gcr.io/google-samples/hello-app:1.0 --port 8080`

List all deployments 

`kubectl get deployments`

Create new service of type “load balancer” 

`kubectl expose deployment hello-server --type="LoadBalancer"`

List all services 

`kubectl get svc`


Inspect new server by

`kubectl get service hello-server`


Open http://external-ip:8080 in new browser 

List all the pods (only 1 should be present)

`kubectl get pods`


Scale the deployment to create 5 pods

`kubectl scale deployments hello-server --replicas=5`


List all pods

`kubectl get pods`


Scale down to 3 pods

`kubectl scale deployments hello-server --replicas=3`


List all pods to confirm the scale down

`kubectl get pods`


Clean up the resources 

`gcloud container clusters delete gdg-demo`



