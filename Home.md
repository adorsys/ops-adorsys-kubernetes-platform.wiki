# Project Overview
This wiki documents our bootstrapped kubernetes clusters.

If you get stuck using our documentation/cluster, you can get help:

🚒 [#ops](https://adorsys.slack.com/archives/C07AUDAJV)

We'll provide for you:
* solution to deploy your application in kubernetes (argoCD)
* https endpoint for the (public) access of your application 
* monitoring possibilities (prometheus/grafana)

## Developer Documentation
Check out the [Developer Documentation](devstart.md) to get started. There's everything documented for [adorsys](adorsys.com) developers.

### Prerequisites
Bevor you start, you need to have the following Tooling ready:
* Compiled application in a dockerimage
* Kubernetes manifests to deploy with helm or kustomize
* A Gitlab or Github Repo to these kubernetes manifests

We can help you with a CI solution but here we'll only document the deployment process.
