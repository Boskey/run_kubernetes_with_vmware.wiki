# Deploy Plane Spotter App

## Overview of App
Now that we have a Kubernetes cluster, let's look at the magic of Kubernetes by deploying an application. For this exercise we will be using an app called 'planespotter' developed by the very talented @yfauser [here](https://github.com/yfauser/planespotter). Planespotter essentially lets you query Aircraft data from FAA. It has the following components
1. Front-end: User interface to take queries and showcase results
2. API App server: to retrieve data from DB
3. MySQL DB: Stores Aircraft registration data from FAA
4. Redis-server: Memory cache server to fetch data of Aircrafts currently airborne

## Deployment Procedure

With Kubernetes, each of component needed for the app is defined in the deployment YAML. The deployment YAML identifies the base container image , the dependencies needed from the infrastructure etc. The yaml files also creates a API service that frontends the component-pod.

1. Download the PlaneSpotter repo 

`git clone https://github.com/Boskey/planespotter/tree/master/kubernetes`

2. CD to planespotter/kubernetes

* `for Windows : cd planespotter\kubernetes`
* `for mac/linux : cd planespotter/kubernetes`

3. Create namespace "planespotter" and use that namespace as default

`kubectl create ns planespotter`

`kubectl config set-context kubernetes-admin@kubernetes --namespace planespotter`

4. Create a persistent volume claim for mysql

`kubectl create -f https://github.com/Boskey/planespotter/blob/master/kubernetes/mysql_claim.yaml`

5. Deploy the MySQL Pod

`kubectl create -f https://github.com/Boskey/planespotter/blob/master/kubernetes/mysql_pod.yaml`

6. Deploy the App-Server Pod 

`kubectl create -f https://github.com/Boskey/planespotter/blob/master/kubernetes/app-server-deployment_all_k8s.yaml`

7. Deploy the Frontend

`kubectl create -f https://github.com/Boskey/planespotter/blob/master/kubernetes/frontend-deployment_all_k8s.yaml`

8. Deploy Redis and the ADSB Sync Service

`kubectl create -f https://github.com/Boskey/planespotter/blob/master/kubernetes/redis_and_adsb_sync_all_k8s.yaml`

**Planespotter app is now deployed and running!**

## Publishing deployed apps ##
The planespotter  app has been deployed with micro-services created for each of the sub-components of the app, however, if you take a look at the services created they are all using the IP addresses from the clusters pool. These are not routable from outside the cluster. In order to expose a service to take incoming connections, we can create a node-port service type or a Load Balancer service type. For the plane spotter app we will be exposing the 'frontend' service with a load balancer. since we are using a cluster within VKE an AWS Load Balancer is automatically provisioned to do this. IF you are deploying the same app on Pivotal Container Service (PKS) then an NSX Load Balancer would be automatically created

Issue the below command to expose the planespotter-frontend

`kubectl expose deployment planespotter-frontend --name=planespotter-frontend-lb --port=80 --target-port=80 --type=LoadBalancer --namespace=planespotter`

Check the external URL/IP address assigned ( please wait for 2-5 minutes for the Load Balancer to be spun up)

`kubectl get svc planespotter-frontend-lb -o wide  --namespace planespotter`

Copy the URL/IP under the "External-IP" section and point your browser to that location.

**A freshly deployed app based on 4 micro-services is ready!**




