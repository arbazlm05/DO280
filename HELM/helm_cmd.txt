#################
      HELM
#################

# ARTIFACT Link to get the Template of application

Link: https://artifacthub.io/
----------------------------------

# Helm Installation -->>>

Refer the Helm site to download the binaries and install it

Link: https://helm.sh/docs/intro/install/

wget https://get.helm.sh/helm-v4.3.3-linux-amd64.tar.gz
tar -zxvf helm-v4.3.3-linux-amd64.tar.gz
mv linux-amd64/helm /usr/local/bin/helm
helm version
------------------------

# How to list, add, update & delete repo

helm repo list
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm repo remove bitnami

# To search chart from repository, to search specific chart & to check all the version of a chart.

helm search repo
helm search repo bitnami
helm search repo nginx OR helm search repo bitnami/nginx
helm search repo nginx --versions

# How to Install latest, specific and upgrade version of chart from repository.

helm install nginx-app1 bitnami/nginx
helm install nginx-app1 bitnami/nginx --version=25.2.5
helm upgrade nginx-app1 bitnami/nginx --version=25.2.14

# How to uninstall or check the revision history of helm release.

helm uninstall nginx-app1
helm history nginx-app1

# How to show chart and value information of a Helm Chart.

helm show chart bitnami/nginx
helm show chart bitnami/nginx --version=25.2.10

helm show values bitnami/nginx
helm show values bitnami/nginx --version=25.2.10
