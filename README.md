````markdown
# Déploiement de l'application `rancher-demo` avec Kubernetes

Ce guide permet de déployer l'application `rancher-demo` sur un cluster Kubernetes. Il est compatible avec **Minikube** et **Docker Desktop**.

---

## Prérequis

- Kubernetes activé sur :
  - **Minikube** ([guide d'installation](https://minikube.sigs.k8s.io/docs/start/))
  - **Docker Desktop** ([guide d'installation](https://www.docker.com/products/docker-desktop/))
- Outil nécessaire :
  - `kubectl` installé

---

## Configurer le contexte Kubernetes

### Pour Minikube

```bash
kubectl config use-context minikube
minikube start
````

### Pour Docker Desktop

```bash
kubectl config use-context docker-desktop
```

---

## Étape 1 : Créer et configurer un Pod

1. Créez un fichier `rancher-demo-pod.yaml` et ajoutez le contenu suivant :

   ```yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: rancher-demo-pod
   spec:
     containers:
     - name: rancher-demo
       image: salahgo/rancher-demo
       ports:
       - containerPort: 8080
   ```

2. Appliquez la configuration :

   ```bash
   kubectl apply -f rancher-demo-pod.yaml
   ```

3. Vérifiez que le Pod est créé :

   ```bash
   kubectl get pods
   ```

---

## Étape 2 : Passer à un Déploiement

Un **Deployment** permet de gérer les Pods de façon plus robuste.

1. Créez un fichier `rancher-demo-deploy.yaml` avec le contenu suivant :

   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: rancher-demo
     labels:
       app: rancher-demo
   spec:
     replicas: 2
     selector:
       matchLabels:
         app: rancher-demo
     template:
       metadata:
         labels:
           app: rancher-demo
       spec:
         containers:
         - name: rancher-demo
           image: salahgo/rancher-demo
           ports:
           - containerPort: 8080
   ```

2. Appliquez le fichier de déploiement :

   ```bash
   kubectl apply -f rancher-demo-deploy.yaml
   ```

3. Vérifiez le déploiement et les Pods créés :

   ```bash
   kubectl get deployments
   kubectl get pods
   ```

4. Modifiez le nombre de réplicas en modifiant la ligne `replicas: 2` et réappliquez :

   ```bash
   kubectl apply -f rancher-demo-deploy.yaml
   ```

---

## Étape 3 : Exposer l'application avec un Service NodePort

1. Créez un fichier `rancher-demo-svc.yaml` avec le contenu suivant :

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: rancher-demo-service
     labels:
       app: rancher-demo
   spec:
     type: NodePort
     selector:
       app: rancher-demo
     ports:
     - port: 8080
       targetPort: 8080
   ```

2. Appliquez le fichier :

   ```bash
   kubectl apply -f rancher-demo-svc.yaml
   ```

3. Vérifiez le service créé :

   ```bash
   kubectl get services
   ```

### Accéder à l'application

#### Avec Minikube

```bash
minikube service rancher-demo-service
```

#### Avec Docker Desktop

1. Obtenez le **NodePort** :

   ```bash
   kubectl get service rancher-demo-service
   ```

2. Accédez à l'application à l'URL suivante :
   `http://localhost:<NodePort>`

---

## Étape 4 : Ajouter un Service LoadBalancer (Optionnel)

1. Modifiez `rancher-demo-svc.yaml` pour remplacer `NodePort` par `LoadBalancer` :

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: rancher-demo-service
     labels:
       app: rancher-demo
   spec:
     type: LoadBalancer
     selector:
       app: rancher-demo
     ports:
     - port: 80
       targetPort: 8080
   ```

2. Appliquez les modifications :

   ```bash
   kubectl apply -f rancher-demo-svc.yaml
   ```

3. Vérifiez l'adresse IP externe attribuée :

   ```bash
   kubectl get service rancher-demo-service
   ```

4. Accédez à l'application via l'adresse IP ou le hostname affiché.

---

## Déployer sur **EKS (AWS)** – commandes de base

```bash
# 1) Récupérer/mettre à jour le kubeconfig du cluster EKS
aws eks update-kubeconfig --name <CLUSTER_NAME> --region <REGION>

# 2) Déployer (réutilise les mêmes manifests que ci-dessus)
kubectl apply -f rancher-demo-pod.yaml
kubectl apply -f rancher-demo-deploy.yaml
kubectl apply -f rancher-demo-svc.yaml

# 3) Vérifier l’endpoint du Service
kubectl get svc rancher-demo-service

# (optionnel) Revenir à Minikube ou Docker Desktop
kubectl config use-context minikube
# ou
kubectl config use-context docker-desktop
```

---

### Dépannage EKS : erreur `FailedBuildModel` et tags de subnets

Sur EKS, si le `Service` de type `LoadBalancer` reste avec `EXTERNAL-IP: <pending>` et que dans :

```bash
kubectl describe svc rancher-demo-service
```

tu vois un message du type :

```text
Failed build model due to unable to resolve at least one subnet (0 match VPC and tags: [kubernetes.io/role/elb])
```

alors le problème vient des **subnets du VPC** : ils ne sont pas tagués pour être utilisés par le Load Balancer.

L’objectif est de taguer les subnets du cluster avec :

* `kubernetes.io/role/elb = 1` (pour un Load Balancer public / internet-facing)
* `kubernetes.io/cluster/<CLUSTER_NAME> = shared` (ou `owned`)

> Pour un Load Balancer **interne** (non exposé sur Internet), on utiliserait plutôt
> `kubernetes.io/role/internal-elb = 1`.

#### 1) Récupérer la liste des subnets du cluster

```bash
aws eks describe-cluster --name <CLUSTER_NAME> --region <REGION> \
  --query "cluster.resourcesVpcConfig.subnetIds" \
  --output text
```

Note les IDs retournés (par exemple `subnet-abc123 ...`).

#### 2) (Optionnel) Vérifier les tags existants

```bash
aws ec2 describe-subnets \
  --region <REGION> \
  --subnet-ids <SUBNET_ID_1> <SUBNET_ID_2> <SUBNET_ID_3> \
  --output table
```

Tu verras la section `Tags` pour chaque subnet.

#### 3) Ajouter les tags attendus par EKS

Exemple générique (à adapter) :

```bash
aws ec2 create-tags \
  --region <REGION> \
  --resources <SUBNET_ID_1> <SUBNET_ID_2> <SUBNET_ID_3> \
  --tags Key=kubernetes.io/role/elb,Value=1 \
         Key=kubernetes.io/cluster/<CLUSTER_NAME>,Value=shared
```

#### 4) Vérifier que le Load Balancer est créé

Après quelques instants :

```bash
kubectl get svc rancher-demo-service
```

Tu dois voir un `EXTERNAL-IP` de la forme :

```text
k8s-default-rancherd-xxxx.elb.<REGION>.amazonaws.com
```

Tu peux alors tester l’application :

```bash
curl http://<EXTERNAL-IP>/
```

ou simplement ouvrir l’URL dans un navigateur.

Si la page de `rancher-demo` apparaît, la configuration des subnets et du LoadBalancer sur EKS est correcte.

```