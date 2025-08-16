# Installation Docker :
sudo apt-get update && sudo apt-get install -y ca-certificates curl gnupg && sudo install -m 0755 -d /etc/apt/keyrings && curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null && sudo apt-get update && sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl start docker && sudo systemctl enable docker && docker --version
sudo usermod -aG docker $USER && newgrp docker && docker ps

# Installation Kind :
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.22.0/kind-linux-amd64 && chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind

# Add registry Local
docker run -d -p 5000:5000 --restart=always --name kind-registry registry:2

# Créez le cluster Kind avec cette configuration :
kind create cluster --name atelier-cluster --config ./kind/kind-config.yaml

# Test push image nginx
docker pull nginx:alpine && docker tag nginx:alpine localhost:5000/nginx:alpine && docker push localhost:5000/nginx:alpine
docker exec kind-registry apk add --no-cache curl && docker exec kind-registry curl -X GET http://localhost:5000/v2/_catalog

# Installation K9S :
curl -Lo k9s.tar.gz https://github.com/derailed/k9s/releases/download/v0.32.4/k9s_Linux_amd64.tar.gz && tar -xzf k9s.tar.gz && sudo mv k9s /usr/local/bin/ && rm k9s.tar.gz

# Installation kubectl :
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl" && chmod +x kubectl && sudo mv kubectl /usr/local/bin/

# test Pod nginx
kubectl create namespace atelier && kubectl apply -f ./demo/demo.yaml