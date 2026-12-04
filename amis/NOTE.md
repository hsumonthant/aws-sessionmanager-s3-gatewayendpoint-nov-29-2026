# To check packer version
packer version

# To check AWS CLI version
aws --version

# To check AWS profile
aws configure list --profile husmonthant

# To check AWS Account true or false
aws sts get-caller-identity \
  --profile husmonthant \
  --region ap-southeast-1 \
  --no-cli-pager

# pwd
# ls -la

# To check packer Amazon plugin
packer plugins installed

# add at aws_linux_image.pkr.
# Packer Plugin ကို Configuration ထဲမှာ သတ်မှတ်မယ်
packer {
  required_plugins {
    amazon = {
      source  = "github.com/hashicorp/amazon"
      version = "1.8.4"
    }
  }
}

# To initialize packer
packer init .
packer fmt .

# packer validate
packer validate -var-file=variables.pkrvars.hcl .

# To buil custom AMI
packer build -var-file=variables.pkrvars.hcl .
