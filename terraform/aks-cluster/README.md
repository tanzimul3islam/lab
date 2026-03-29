# 1. Authenticate to Azure
```az login --use-device-code
az login --use-device-code

# 2. Initialize Terraform (downloads providers)
terraform init

# 3. Preview what will be created
terraform plan -var-file="terraform.tfvars"

# 4. Apply (creates resources, ~5-10 min)
terraform apply -var-file="terraform.tfvars"

# 5. Get kubectl credentials
az aks get-credentials \
  --resource-group rg-aks-demo \
  --name aks-demo-cluster

# 6. Verify cluster is running
kubectl get nodes

# Skip the confirmation prompt
terraform destroy -var-file="terraform.tfvars" -auto-approve

# Preview what will be destroyed without actually deleting
terraform plan -destroy -var-file="terraform.tfvars"
