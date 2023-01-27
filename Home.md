<div align="center">
<img src="https://github.com/adorsys/ops-kubernetes-as-an-adorsys-service/raw/35251928600b411fe094c6d373fe6d56136ff6e4/docs/imgs/logo.png" width="200">
</div>

# akp - Project Overview
This wiki documents the usage of our kubernetes clusters (akp - adorsys kubernetes platform).

If you get stuck using our documentation/cluster, you can get help in slack:

🚒 [#ops](https://adorsys.slack.com/archives/C07AUDAJV)

With this setup we'll provide for you:
* a solution to deploy your application in kubernetes (argoCD)
* https endpoints for the (public) access of your application

## Developer Documentation
Check out the [Developer Documentation](devstart.md) to get started. There's everything documented for [adorsys](adorsys.com) developers.

> **Note**
>
> We also provide a [Quickstart](devquickstart.md) documentation, if you know what you're doing and only need
> a step by step overview

### Prerequisites
Before you start, you need to have the following tooling ready:
* Compiled application in a dockerimage
* Kubernetes manifests to deploy with helm or kustomize
* A Gitlab or Github Repo to these kubernetes manifests

We can help with a CI solution and everything else. But this is **not** the scope of this documentation

## Ops Documentation
### Initial Setup
> **Note**
>
> This is done once(!) and here for documentation purpose only. If we switch
> aws accounts or basic infrastructure, some tasks might be neccessary again.

Terraform should run with YOUR IAM profile configured:
```bash
# in the root folder of this repo
export AWS_PROFILE=new-profile
terraform init
terraform apply
```
Further information is available in [#56](https://github.com/adorsys/ops-adorsys-kubernetes-platform/issues/56).