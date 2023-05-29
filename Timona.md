# What timona is ?

A command line tool to automate Helm deployments.

In Romanian language "timona" /tiˈmona/ is the ship's wheel.

# What can it do ?

Starting from an yaml configuration file placed in the root of a helm chart you can:
* describe helm releases using a templating language and create an environment for each release which will be used to generate, with the same templating engine, the helm value file,
* test your deployment independent from the kubernetes cluster (_helm template_) or by connecting to the cluster (_dry-run helm install_),
* deploy, delete, get status of releases,
* view differences between config and deployed versions (_helm diff_).

# Requirments
1. helm, https://github.com/helm/helm
2. helm-diff plugin, https://github.com/databus23/helm-diff
3. a command line templating tool which can get the template from stdin, the variables from environment and it can output the result to stdout. It was tested with:
   - esh, https://github.com/jirutka/esh
   - gomplate, https://github.com/hairyhenderson/gomplate
4. python (>3.7)

