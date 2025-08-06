# Jenkins K8s Helm Chart

This repository contains a Helm chart for deploying Jenkins on Kubernetes.

## Prerequisites

- Kubernetes 1.12+
- Helm 3.x

## Installation

1. Add the Jenkins Helm repository:

    ```bash
    helm repo add jenkins https://charts.jenkins.io
    helm repo update
    ```
2. Create a namespace for Jenkins (optional but recommended):

    ```bashbash
    kubectl create namespace jenkins
    ```
3. Create storage class for Jenkins
    ```
    kubectl apply -f storageclass.yaml
    ```
4. Create persistent volume for Jenkins
    ```
    kubectl apply -f pv.yaml
    # Create the directory on the host machine if it doesn't exist:
    sudo mkdir -p /mnt/data/jenkins
    sudo chmod -R 777 /mnt/data/jenkins
    ```
5. Create persistent volume claim for Jenkins
    ```bash
    kubectl apply -f pvc.yaml
    ```
6. Install the Jenkins chart:
    ```bash
    helm install jenkins jenkins/jenkins --namespace jenkins -f values.yaml
    ```
7. Verify the installation:
    ```bash
    kubectl get pods -n jenkins
    ```


## Accessing Jenkins
To access Jenkins, you can use the following command to get the admin password:

```bash
kubectl get secret --namespace jenkins jenkins -o jsonpath="{.data.jenkins-admin-password}" | base64 --decode
```     
You can then access Jenkins via the service URL. If you have set up a LoadBalancer or Ingress, you can find the URL using:

```bash
kubectl get svc --namespace jenkins
``` 


## Addition tips
1. Print password:
    ```bash
    kubectl exec --namespace jenkins -it svc/jenkins -c jenkins --   cat /run/secrets/additional/chart-admin-password && echo
    ```
2. Uninstall Jenkins:
    ```bash
    helm uninstall jenkins --n jenkins
    ```
3. Create storage class on agent node:
    ```bash
    kubectl apply -f storageclass-agent.yaml
    kubectl label node <agent-node-name> node-type=jenkins-agent
    kubectl edit configmap local-path-config -n kube-system
    # Add the following line under config.json:
    "nodeAffinityLabel": "node-type"
    kubectl rollout restart deployment local-path-provisioner -n kube-system
    ```
4. Node lablling:
    ```bash
    kubectl label node <node-name> jenkins-agent=true
    ``` 