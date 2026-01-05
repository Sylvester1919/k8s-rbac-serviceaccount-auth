# k8s-rbac-serviceaccount-auth
Kubernetes RBAC using custom Role, RoleBinding and ServiceAccount
# Kubernetes RBAC with Custom Role, RoleBinding & ServiceAccount

## 📌 Project Overview
This project demonstrates **ServiceAccount-based authentication** and **custom Role-Based Access Control (RBAC)** in Kubernetes.

The goal is to restrict a pod so that it can **only read pod information** within a namespace and **cannot perform any write operations**, following the **principle of least privilege**.

---

## 🎯 Objective
- Use a **ServiceAccount** for pod authentication
- Create a **custom Role** with limited permissions
- Bind the Role to the ServiceAccount using **RoleBinding**
- Verify access from inside the pod

---

## 🏗️ Architecture Flow
Pod
↓
ServiceAccount (Authentication Identity)
↓
RoleBinding (Maps identity to permissions)
↓
Role (Authorization Rules)
↓
Kubernetes API Server


---

## 🧩 Components Used

| Component | Description |
|---------|-------------|
| Namespace | Isolates resources and RBAC scope |
| ServiceAccount | Provides identity to the pod |
| Role | Defines allowed actions on resources |
| RoleBinding | Connects Role to ServiceAccount |
| Pod | Used to verify RBAC behavior |

---

## 🔐 RBAC Rules Defined

| Resource | Allowed Actions |
|--------|-----------------|
| Pods | get, list, watch |
| Pods | create, update, delete ❌ |

---

## 🚀 Step-by-Step Execution

### 1️⃣ Create Namespace
kubectl apply -f namespace.yaml
kubectl apply -f serviceaccount.yaml   # Create ServiceAccount
kubectl apply -f role.yaml             # Create Custom Role
kubectl apply -f rolebinding.yaml      # Create RoleBinding
kubectl apply -f pod.yaml              # Deploy Test Pod
kubectl get pod -n dev                 # Verify Pod

🧪 RBAC Verification

kubectl exec -it rbac-test-pod -n dev -- sh  # Exec into the Pod
kubectl get pods -n dev
kubectl delete pod rbac-test-pod -n dev

Output:
root@controlplane:~# kubectl exec -it rbac-test-pod -n dev -- sh
sh-5.2$ kubectl delete pod rbac-test-pod -n dev
Error from server (Forbidden): pods "rbac-test-pod" is forbidden: User "system:serviceaccount:dev:pod-reader-sa" cannot delete resource "pods" in API group "" in the namespace "dev"
sh-5.2$ exit
exit
command terminated with exit code 1

📌 Key Learnings

Pods authenticate using ServiceAccounts, not human kubeconfigs

Roles define permissions but are ineffective without RoleBinding

RBAC can be scoped at the namespace level

Least-privilege access improves cluster security

🌍 Real-World Use Case

This pattern is commonly used by applications such as monitoring, logging, or auditing tools that require read-only access to Kubernetes resources without exposing cluster-admin credentials.

🏁 Conclusion

This project demonstrates a practical and secure implementation of Kubernetes RBAC using ServiceAccounts, custom Roles, and RoleBindings. It validates authorization rules by executing Kubernetes API operations from inside the pod, reflecting real-world production behavior.



