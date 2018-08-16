# Deploy Plane Spotter App

## Overview of App
Now that we have a Kubernetes cluster, let's look the magic of Kubernetes by deploying an application. For this exercise we will be using an app called 'planespotter' developed by the very talented @yfauser [here](https://github.com/yfauser/planespotter). Planespotter essentially lets you query Aircraft data from FAA. It has the following components
1. Front-end: User interface to take queries and showcase results
2. API App server: to retrieve data from DB
3. MySQL DB: Stores Aircraft registration data from FAA
4. Redis-server: Memory cache server to fetch data of Aircrafts currently airborne

## Deployment Procedure

With Kubernetes, each of component needed for the app is defined in the deployment YAML. The deployment YAML identifies the base container image , the dependencies needed from the infrastructure etc. The yaml files also creates a API service that frontends the component-pod.

1. Download the PlaneSpotter repo 
`git clone https://github.com/yfauser/planespotter.git`
2. CD to planespotter/kubernetes
* `for Windows : cd planespotter\kubernetes`
* `for mac/linux : cd planespotter/kubernetes`
2. Create namespace "planespotter" and use that namespace as default
`kubectl create ns planespotter`
`kubectl config set-context kubernetes-admin@kubernetes --namespace planespotte`r
3. create a storage class and add it to your Kubernetes environment:
`kubectl create -f storage_class.yaml`
4. Create a persistent volume claim for mysql:
`kubectl create -f mysql_claim.yaml`
5. Deploy the MySQL Pod
`kubectl create -f mysql_pod.yaml`
6.Deploy the App-Server Pod 
`kubectl create -f app-server-deployment_all_k8s.yaml`
7. Deploy the Frontend
`kubectl create -f frontend-deployment_all_k8s.yaml`
8. Deploy Redis and the ADSB Sync Service
`kubectl create -f redis_and_adsb_sync_all_k8s.yaml`

** Planespotter app is now deployed and running!**

