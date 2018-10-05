Replicasets in Kubernetes make sure that when a deployment is made 'x' number of pods for that deployment are always running. For the Planespotter frontend deployment we specified '2' replicatas to aways run, take a look at the deployment YAML for palanespotter fronend here

https://github.com/Boskey/planespotter/blob/master/kubernetes/frontend-deployment_all_k8s.yaml

**Notice where it says replica: 2**

---begin--snippet-----
> > `apiVersion: apps/v1beta1`
> > `kind: Deployment`
> > `metadata:`
> >   `name: planespotter-frontend`
> >   `namespace: planespotter`
> >   `labels:`
> >     `app: planespotter-frontend`
> >     `tier: frontend`
> > `spec:`
> >   `replicas: 2`
> >   `selector:`
> >     `matchLabels:`
> >       `app: planespotter-frontend`
> >   `template:`
> >     `metadata:`
> >       `labels:`
> >         `app: planespotter-frontend`
> >         `tier: frontend`
---end--snippet---