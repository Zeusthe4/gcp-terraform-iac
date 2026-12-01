# Infrastructure as Code with Terraform

![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-Compute_Engine-4285F4?logo=googlecloud&logoColor=white)
![Status](https://img.shields.io/badge/Lab-Completed-brightgreen)

## Overview
Hands-on lab completed on Google Skills (Google Cloud Skills Boost) where I used
Terraform to define, provision, and manage Google Cloud infrastructure as code
instead of configuring resources manually in the console.

## Objectives
- Understand Infrastructure as Code (IaC) and the benefits of declarative provisioning
- Configure the Google Cloud provider in Terraform
- Provision cloud resources using Terraform configuration files
- Manage the infrastructure lifecycle (create, modify, destroy)

## Tools & Technologies
| Tool | Purpose |
|------|---------|
| Terraform | Infrastructure as Code |
| Google Cloud Platform | Target cloud environment |
| Cloud Shell | Execution environment |
| [e.g. Compute Engine / VPC / Cloud Storage] | Resources provisioned |

## What I Built
I wrote Terraform configuration to provision a Compute Engine VM instance on a VPC network, then modified the
configuration and re-applied it to see how Terraform handles changes.

## Workflow
1. **Set up the environment**: authenticated in Cloud Shell and verified the Terraform installation
2. **Wrote the configuration**: defined the provider and resources in `main.tf`
3. **Initialized**: `terraform init` to download the provider plugins
4. **Planned**: `terraform plan` to preview changes before applying
5. **Applied**: `terraform apply` to create the infrastructure
6. **Verified**: confirmed the resources in the Google Cloud console
7. **Modified / destroyed**: `terraform destroy` to tear down infrastructure

## Key Commands
```bash
terraform init      # Initialize working directory and install providers
terraform fmt       # Format configuration files
terraform validate  # Check configuration syntax
terraform plan      # Preview changes
terraform apply     # Provision infrastructure
terraform destroy   # Tear down infrastructure
```

## Example Configuration
```hcl
cat <<'EOF' > ~/.customize_environment
# Set up HashiCorp repository and install Terraform
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y terraform
EOF
bash ~/.customize_environment

terraform {
  required_providers {
    google = {
      source = "hashicorp/google"
      version = "3.5.0"
    }
  }
}

provider "google" {

  project = "PROJECT ID"
  region  = "REGION"
  zone    = "ZONE"
}

resource "google_compute_network" "vpc_network" {
  name = "terraform-network"
}

resource "google_compute_instance" "vm_instance" {
  name         = "terraform-instance"
  machine_type = "e2-micro"
  tags         = ["web", "dev"]

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-12"
    }
  }

  network_interface {
    network = google_compute_network.vpc_network.name
    access_config {
    }
  }
}

resource "google_compute_address" "vm_static_ip" {
  name = "terraform-static-ip"
}
```

## Screenshots
[Screenshot 1](https://github.com/user-attachments/assets/79613d2e-7892-48f8-9668-58cd67939661)

[Screenshot 2](https://github.com/user-attachments/assets/8f8976c6-9280-4b11-8e3f-32d60a9ff0b0)

[Screenshot 3](https://github.com/user-attachments/assets/3ef648bb-bb11-4534-914a-4ece103ec049)

[Screenshot 4](https://github.com/user-attachments/assets/f8d86881-7854-4d87-a8fb-b20665f102d6)

[Screenshot 5](https://github.com/user-attachments/assets/7ac8c77f-6435-49df-a2bd-12e1bba73eaf)


## Key Takeaways
- Terraform is declarative: I describe the desired state and it works out how to get there
- `plan` before `apply` makes changes predictable and reviewable
- Infrastructure defined in code is repeatable, version-controllable, and easier to audit
- It is interesting that braces in the wrong place can totally distort the entire Terraform configuration; being very careful is mandatory!

## References
- [Terraform Google Provider documentation](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
- [Google Cloud Skills Boost](https://www.cloudskillsboost.google)
