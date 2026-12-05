# **Task 3-4 Screenshots**

### 1. Check all created resources

> mysql-read is in "Init" status cause of the network policy is restricted to `webapp-api` only, so we will update it to be both `mysql` and `webapp-api`

![1795442355685](image/README/1795442355685.png)

Upgrade Helm

![1795443931846](image/README/1795443931846.png)

See the results

![1795444540029](image/README/1795444540029.png)

1. PV/PVC Status

![1795442456139](image/README/1795442456139.png)

2. check ingress

![1795442492193](image/README/1795442492193.png)

3. Check Role & RoleBinding

![1795442538330](image/README/1795442538330.png)

4. Network Policy

![1795442606389](image/README/1795442606389.png)

5. Replca Status

![1795446501305](image/README/1795446501305.png)

6. RBAC

![1795446584018](image/README/1795446584018.png)

7. Running API Test

![1795447383002](image/README/1795447383002.png)
