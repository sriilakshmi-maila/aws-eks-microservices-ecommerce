# Cloud-Native Microservices E-Commerce Platform on AWS EKS

End-to-end deployment and orchestration of a polyglot **12-microservice three-tier e-commerce application** (*Stan's Robot Shop*) on **Amazon Elastic Kubernetes Service (EKS)** using **Helm**, **AWS Load Balancer Controller**, and the **Amazon EBS CSI Driver**.

---

## Architecture Overview

The application follows a **three-tier microservices architecture** deployed across multi-AZ worker nodes in AWS (`us-east-1`):

* **Presentation Tier (Frontend):** `Nginx` reverse proxy serving an `AngularJS` web interface, exposed externally via an **AWS Application Load Balancer (ALB) / LoadBalancer Service**.
* **Logic Tier (Backend Microservices):** Independent containerized services communicating internally via Kubernetes **ClusterIP DNS** (`catalogue`, `user`, `cart`, `ratings`, `shipping`, `payment`, `dispatch`) built in NodeJS, Java (Spring Boot), Python (Flask), Go, and PHP.
* **Data Tier (Databases & Messaging):**
  * **MongoDB & MySQL:** Stateful product catalog, user, ratings, and shipping distance databases backed by **AWS EBS Persistent Volumes**.
  * **Redis:** In-memory session and shopping cart caching (`StatefulSet`).
  * **RabbitMQ:** Asynchronous message queue decoupling order checkout (`payment`) from order fulfillment (`dispatch`).

---

## Tech Stack & AWS Services

* **Cloud & Orchestration:** AWS EKS (Kubernetes v1.37), EC2, VPC, IAM (OIDC), CloudFormation
* **Packaging & Networking:** Helm, Nginx Ingress / AWS Load Balancer Controller
* **Storage:** Amazon EBS CSI Driver, PersistentVolumeClaims (PVCs), StorageClasses
* **Containers & CLI:** Docker, `eksctl`, `kubectl`, `helm`, AWS CLI

---

## Deployment Workflow

1. **Provision EKS Cluster:** Created a multi-AZ EKS cluster (`us-east-1`) with managed EC2 worker nodes using `eksctl`.
2. **Configure IAM & OIDC:** Associated an IAM OIDC identity provider with the cluster to enable IAM Roles for Service Accounts (IRSA).
3. **Install Cluster Add-ons:**
   * Deployed **AWS Load Balancer Controller** via Helm to provision external ALBs for Ingress/Service routing.
   * Configured **Amazon EBS CSI Driver** for dynamic persistent volume provisioning.
4. **Deploy Application via Helm:** Installed all 12 microservices and stateful components into a dedicated `robot-shop` namespace using the Helm chart (`./EKS/helm`).
5. **Teardown & Cost Optimization:** Cleaned up all Kubernetes resources, load balancers, and CloudFormation stacks via `eksctl delete cluster` post-validation.

---

## Real-World Challenges & Troubleshooting

During deployment on **AWS EKS (v1.37)**, I encountered and resolved the following infrastructure issues:

### 1. `redis-0` StatefulSet Stuck in `Pending` State (`StorageClass` Mismatch)
* **Symptom:** 11 out of 12 pods reached `1/1 Running`, while `redis-0` remained stuck in `Pending`.
* **Diagnosis:** Ran `kubectl describe pod redis-0 -n robot-shop` and `kubectl describe pvc data-redis-0 -n robot-shop`, identifying the event: `storageclass.storage.k8s.io "standard" not found`.
* **Root Cause:** The Redis StatefulSet manifest requested a `standard` StorageClass, which is not provisioned by default on AWS EKS.
* **Resolution:** Created a `standard` StorageClass backed by the AWS EBS CSI provisioner (`EKS/06-storageclass-fix.yaml`) using `WaitForFirstConsumer` binding mode. Once applied, `data-redis-0` bound to an EBS volume and `redis-0` transitioned to `1/1 Running`.

### 2. StatefulSet `volumeClaimTemplates` Immutability During Helm Upgrade
* **Symptom:** Updating storage parameters via `helm upgrade` failed with `Forbidden: updates to statefulset spec... field is immutable`.
* **Resolution:** Deleted the existing StatefulSet (`kubectl delete statefulset redis -n robot-shop`) prior to re-running `helm upgrade --install` to apply the updated volume claim template cleanly.

### 3. CloudFormation Stack Collision & Clean Teardown
* **Symptom:** Initial cluster creation failed with `AlreadyExistsException` due to a pre-existing CloudFormation stack.
* **Resolution:** Audited active stacks using `aws cloudformation list-stacks`, provisioned an isolated cluster, and verified zero orphaned EC2 instances, EBS volumes, or Load Balancers after teardown.
