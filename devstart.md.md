# Where to start?

Make sure your container images are available for our new kubernets clusters. We provide you with a solution to pull from public registries (dockerhub/github container registry), as well as a solution to pull from our gitlab registry. (-> [Gitlab CI](#gitlab-ci))


# Gitlab CI
## Container Registry
We don't have an openshift registry anymore, we advise you to use the gitlab registry instead.

## Gitops with Gitlab
To pull the images from your project and to read the kubernetes manifest stored in your git application, we've created a technical user. 
You will have to invite him to your projects (Gitlab -> Project Information -> Members -> invite -> `@tech-adorsys-kubermatic`).

## `.gitlab-ci.yml` Setup
If you need to adapt your buildprocess or setup pipelined "Deployments" have a look at [our sample Project](https://git.adorsys.de/adorsys/devops/kubermatic-hello-world/-/blob/main/.gitlab-ci.yml)

There you'll find information how to push to the gitlab registry, how to run `kustomize` and how to update your kubernetes manifest with your "latest" container image.

# Openshift Resources
We can't provide you with a full featured solution to get migrate of all your openshift objects to vanilla kubernetes.
Here is a small overview what objects are not supported in kubernetes.

If you're using one of the following objects, you will **have to** modify them:
* `Deploymentconfigs` -> [`Deployment`](https://gist.github.com/bmaupin/d5be3ca882345ff92e8336698230dae0)
* `Buildconfigs` -> CI of gitlab or github
* `Routes` -> `Ingress`

# Kubernetes Manifests
Add a folder in your repository where all your `.yaml` manifests reside. There is no Openshift UI anymore with a simple button install, you will have to write/copy manifests.

 