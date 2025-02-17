# Workshop with Terraform
* Infrastructure as Code(IoC)


## Step 1 : Install terraform
* https://developer.hashicorp.com/terraform/install

```
$terraform version
Terraform v1.10.5
```

## Step 2 : Create server and deploy application in digital ocean
* https://registry.terraform.io/providers/digitalocean/digitalocean/latest/docs
* https://cloud.digitalocean.com/account/api/tokens
* https://cloud.digitalocean.com/account/security

Run
```
$export TF_VAR_ssh_key=<token>
$export TF_VAR_do_token=<token>

$terraform init
$terraform apply
```

Access to URL
* http://<ip>:8080

Destroy server
```
$terraform destroy
```