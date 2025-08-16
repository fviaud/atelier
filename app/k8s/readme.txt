# Installer un Ingress Controller (par exemple, NGINX) :
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.1/deploy/static/provider/kind/deploy.yaml

#  Ajoute le label attendu à ton node Kind
kubectl label node atelier-cluster-control-plane ingress-ready=true

# verification installation :
kubectl get pods -n ingress-nginx