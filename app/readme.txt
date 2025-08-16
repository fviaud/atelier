# Build image docker 
docker build -t localhost:5000/atelier:0.1 . && docker push localhost:5000/atelier:0.1

# Install image custom atelier
kubectl apply -f ./k8s/atelier-pod.yaml

