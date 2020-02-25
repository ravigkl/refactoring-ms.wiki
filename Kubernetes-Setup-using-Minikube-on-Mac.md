## Install minikube on Mac
$brew install minikube
## Start minikube with driver
$minikube start
## Open minikube dashboard
$minikube dashboard

## Once started, we can interact using kubectl CLI.
Start a server in the cluster using the below command.
$kubectl create deployment hello-minikube --image=k8s.gcr.io/echoserver:1.4
## Expose Service as NodePort
$kubectl expose deployment hello-minikube --type=NodePort --port=8080
## Open the endpoint into the browser using
$minikube service hello-minikube
## You can also start a new cluster node if is using a driver for startup
$minikube start -p cluster2
## You can stop your local cluster by running
$minikube stop
## You can also delete the minikube vm if not required to save the space
$minikube delete


