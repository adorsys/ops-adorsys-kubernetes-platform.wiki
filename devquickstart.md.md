# Quickstart to kaaas
This documentation is just a quick step-by-step guide without any further explanation.

## Gitlab
1. Move your containerimage to our gitlab registry
* [Example for gitlab](https://git.adorsys.de/adorsys/devops/kubermatic-hello-world/-/blob/main/.gitlab-ci.yml)
* [Example for github](https://github.com/adorsys/ops-kaaas-helloworld/blob/main/.github/workflows/build.yml)

2. Add the technical user to your repo.  
  [Follow the :wrench: icons](https://github.com/adorsys/ops-kubernetes-as-an-adorsys-service/wiki/devstart.md#gitops-with-gitlab)

3. Make sure you are using the `imagePullSecrets` with name `gitlab`:
```yaml
...
imagePullSecrets:
- name: gitlab
...
```

4. Create a PR in this repo, adapting eg. this commit:  
* [adding a new showroom project](https://github.com/adorsys/ops-kubernetes-as-an-adorsys-service/commit/bc37384b4aabc92cc906c0ed53b3612fa840ebf4)