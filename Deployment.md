Technology Stach:
- [AWS Cloud](https://aws.amazon.com/)
- [Terraform Cloud](https://www.terraform.io/cloud)
- [Docker](https://www.docker.com/)
- [CircleCI](https://circleci.com/)
- [Terraform](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

Resources:
- [Docker](https://github.com/rubygarage/boilerplate/tree/feature/add-terraform/.docker) for each env
- [Terraform](https://github.com/rubygarage/boilerplate/tree/feature/add-terraform/.terraform) for each env
- [Deploy scripts](https://github.com/rubygarage/boilerplate/tree/feature/add-terraform/.deploy) for each env

How to setup and deploy:
1) Setup `[Terraform CLI 12.X](https://learn.hashicorp.com/tutorials/terraform/install-cli)`
2) Add next credentials (`REGION`, `ACCESS_KEY`, `ACCESS_SECRET_KEY`) to
  - `~/.aws/credentials`
  - `~/.aws/config`
3) Override all `boilerplate` name in `.terraform`
3) Sign up to [Terraform Cloud](https://app.terraform.io/)
4) Create two workspaces `staging` and `production`. In each workspace add  terraform variables:
  - `DB_PASSWORD`
  - `DB_USERNAME`
  - `AWS_DEFAULT_REGION`
  - `AWS_SERCET_ACCESS_KEY`
  - `AWS_ACCESS_KEY_ID`
5) **```Attention!```**

Add your ssh public key to the
  - `.terraform/staging/ssh_keys/boilerplate-api-staging.pub`
  - `.terraform/staging/ssh_keys/boilerplate-api-production.pub`.
6) Move to `.terraform/staging` perform
  - `terraform login`
  - `terraform init`
  - `terraform applay` - to raise `STAGING` server
7) Move to `.terraform/production` perform
  - `terraform login`
  - `terraform init`
  - `terraform applay` to raise `PRODUCTION` server
8) Check AWS resources and terraform state on terraform cloud!

Prepare for deploy:
1) Fill out variables in `.deploy/bin/variables.sh`
2) For push Nginx docker image to ECR run `.deploy/bin/build/nginx_image.sh --running-tag (staging or production)`
3) Manual push to staging:
 - Add AWS credentials to `.deploy/bin/variables.sh`
 - Run `.deploy/bin/deploy/staging.sh`
3) Manual push to production:
 - Add AWS credentials to `.deploy/bin/variables.sh`
 - Run `.deploy/bin/deploy/production.sh`
4) For autodeploy:
 - add `RAILS_PRODUCTION_KEY` to CircleCI variable with production master key
 - add `RAILS_STAGING_KEY` to CircleCI variable with staging master key
 - add `AWS_ACCESS_KEY_ID` to CircleCI variable
 - add `AWS_SECRET_ACCESS_KEY` to CircleCI variable
It will deploy to production after the merge to master.
It will deploy to staging after the merge to develop.
