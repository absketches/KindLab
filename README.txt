## Fresh setup

### Teardown

docker compose down
kind delete cluster --name bgp-lab
docker network rm bgp-lab

### Create network for Kind + FRR

docker network create \
  --subnet 172.20.0.0/16 \
  bgp-lab

### Kind cluster setup

kind create cluster --name bgp-lab --config kind/kind-config.yaml
docker network connect bgp-lab bgp-lab-control-plane
docker network connect bgp-lab bgp-lab-worker
docker network connect bgp-lab bgp-lab-worker2

### Pull docker image or load it locally for now
kind load docker-image demo-app:0.1.2 --name bgp-lab

### Instal MetalLB

kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.9/config/manifests/metallb-native.yaml

### Wait for MetalLB pods to be ready

kubectl wait --namespace metallb-system \
  --for=condition=Ready pods \
  --selector=app=metallb \
  --timeout=300s

helm upgrade --install metallb-bgp-config ./metallb/bgp-config \
  -n metallb-system

### Verify
kubectl get pods -n metallb-system
kubectl get ipaddresspools -n metallb-system
kubectl get bgppeers -n metallb-system
kubectl get bgpadvertisements -n metallb-system

### Start FRR router

docker compose up -d

We want the BGP session between MetalLB speakers and FRR to become established.

docker exec -it frr-router vtysh -c "show bgp summary"

### Install Argo CD
kubectl create namespace argocd
kubectl apply --server-side --force-conflicts -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl wait --for=condition=Ready pods --all -n argocd --timeout=300s

### Bootstrap demo app GitOps
kubectl apply -f argocd/applications/demo-app.yaml

