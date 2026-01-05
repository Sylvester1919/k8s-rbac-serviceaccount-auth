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

