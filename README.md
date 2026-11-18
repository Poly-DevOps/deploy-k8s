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
minikube start
kubectl config use-context minikube
```

### Pour Docker Desktop

```bash
kubectl config use-context docker-desktop
```

Vérifiez que le cluster est opérationnel :

```bash
kubectl get nodes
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
   kubectl rollout status deployment/rancher-demo
   kubectl get deployments
   kubectl get pods
   ```

4. Supprimez le Pod autonome créé à l'étape 1 :

   ```bash
   kubectl delete -f rancher-demo-pod.yaml
   ```

5. Modifiez le nombre de réplicas en modifiant la ligne `replicas: 2` et réappliquez :

   ```bash
   kubectl apply -f rancher-demo-deploy.yaml
   kubectl get pods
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

Si un tunnel est ouvert automatiquement, laissez le terminal actif.

#### Avec Docker Desktop

1. Obtenez le **NodePort** :

   ```bash
   kubectl get service rancher-demo-service
   ```

2. Accédez à l'application à l'URL suivante :

   `http://localhost:<NodePort>`

Si l'application n'est pas accessible, utilisez :

```bash
kubectl port-forward service/rancher-demo-service 8080:8080
```

Puis accédez à `http://localhost:8080`.

---

## Étape 4 : Ajouter un Service LoadBalancer (Optionnel)

1. Modifiez `rancher-demo-svc.yaml` pour remplacer `NodePort` par `LoadBalancer` et utiliser le port 80 :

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

3. Avec **Minikube**, exécutez dans un deuxième terminal :

   ```bash
   minikube tunnel
   ```

   Laissez ce terminal actif.

   Avec **Docker Desktop**, cette commande n'est pas nécessaire.

4. Vérifiez l'adresse externe attribuée :

   ```bash
   kubectl get service rancher-demo-service
   ```

5. Accédez à l'application :

   - Minikube : `http://<EXTERNAL-IP>`
   - Docker Desktop : `http://localhost`

---

## Déployer sur EKS (AWS) – commandes de base

### Prérequis supplémentaires

- Un cluster Amazon EKS opérationnel disposant de ressources de calcul.
- AWS CLI installé et configuré.
- Les autorisations IAM et Kubernetes nécessaires.
- **AWS Load Balancer Controller** installé et configuré, ou **EKS Auto Mode** activé.

### 1. Configurer l'accès au cluster

```bash
aws eks update-kubeconfig --name "<CLUSTER_NAME>" --region "<REGION>"
kubectl get nodes
```

### 2. Déployer l'application

Réutilisez le fichier Deployment créé précédemment :

```bash
kubectl apply -f rancher-demo-deploy.yaml
```

Créez un fichier `rancher-demo-svc-eks.yaml` pour exposer l'application sur Internet :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: rancher-demo-service
  labels:
    app: rancher-demo
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
spec:
  type: LoadBalancer
  selector:
    app: rancher-demo
  ports:
  - port: 80
    targetPort: 8080
```

Appliquez la configuration :

```bash
kubectl apply -f rancher-demo-svc-eks.yaml
```

### 3. Vérifier le déploiement et le Service

```bash
kubectl get deployments
kubectl get pods
kubectl get svc rancher-demo-service
```

Accédez à l'application via le hostname affiché dans la colonne `EXTERNAL-IP`.

---

### Dépannage EKS : erreur `FailedBuildModel` et tags de subnets

Sur EKS, si le `Service` de type `LoadBalancer` reste avec `EXTERNAL-IP: <pending>` et que dans :

```bash
kubectl describe svc rancher-demo-service
```

vous voyez un message du type :

```text
Failed build model due to unable to resolve at least one subnet
(0 match VPC and tags: [kubernetes.io/role/elb])
```

alors le contrôleur ne trouve pas de subnet public éligible à la création du Load Balancer.

Les tags à utiliser sont :

- `kubernetes.io/role/elb = 1` : pour les subnets publics et les Load Balancers accessibles depuis Internet.
- `kubernetes.io/role/internal-elb = 1` : pour les subnets privés et les Load Balancers internes.

Le tag `kubernetes.io/cluster/<CLUSTER_NAME> = shared` (ou `owned`) est notamment requis par les anciennes versions (2.1.1 et antérieures) d'AWS Load Balancer Controller. Il n'est généralement plus obligatoire avec les versions récentes.

#### 1. Récupérer le VPC du cluster

```bash
aws eks describe-cluster --name "<CLUSTER_NAME>" --region "<REGION>" --query "cluster.resourcesVpcConfig.vpcId" --output text
```

Notez l'identifiant du VPC retourné.

#### 2. Récupérer les subnets du VPC et vérifier leurs tags

```bash
aws ec2 describe-subnets --region "<REGION>" --filters "Name=vpc-id,Values=<VPC_ID>" --output table
```

Depuis la console AWS, identifiez les subnets publics en vérifiant leurs tables de routage : ils doivent disposer d'une route vers un Internet Gateway.

#### 3. Ajouter les tags attendus

Ajoutez le tag suivant uniquement aux subnets publics concernés :

```bash
aws ec2 create-tags --region "<REGION>" --resources "<PUBLIC_SUBNET_ID_1>" "<PUBLIC_SUBNET_ID_2>" --tags Key=kubernetes.io/role/elb,Value=1
```

Adaptez les identifiants et le nombre de subnets à votre configuration.

Pour un Load Balancer interne, utilisez plutôt le tag `kubernetes.io/role/internal-elb` sur les subnets privés et la valeur `internal` dans l'annotation du Service.

#### 4. Vérifier que le Load Balancer est créé

```bash
kubectl get svc rancher-demo-service --watch
```

Un hostname similaire au suivant doit apparaître dans la colonne `EXTERNAL-IP` :

```text
k8s-default-rancherd-xxxx.elb.<REGION>.amazonaws.com
```

Vous pouvez alors tester l'application :

```bash
curl "http://<EXTERNAL-IP>/"
```

Ou simplement ouvrir l'URL dans un navigateur.

Si la page de `rancher-demo` apparaît, la configuration des subnets et du LoadBalancer sur EKS est correcte.

---

## Nettoyage des ressources AWS

À la fin du TP, supprimez les ressources créées afin d'éviter des frais supplémentaires :

```bash
kubectl delete -f rancher-demo-svc-eks.yaml
kubectl delete -f rancher-demo-deploy.yaml
```

Vérifiez également dans la console AWS que le Load Balancer associé a bien été supprimé.

Si le cluster EKS a été créé uniquement pour ce TP, supprimez-le ainsi que ses ressources de calcul après utilisation.

Pour revenir à votre cluster local :

```bash
kubectl config use-context minikube
```

ou :

```bash
kubectl config use-context docker-desktop
```