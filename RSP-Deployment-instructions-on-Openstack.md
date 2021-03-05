
## Create Openstack  & Kubernetes Cluster

In Openstack, create 1 admin node, 1 master node & N worker nodes, using Openstack UI or a CLI like Magnum

<br/>

_Please note: Security groups for opening ports not included in these instructions, but Kubernetes expect certain ports open for Master & Worker nodes_

_Todo: include security group info here_



<br/>
For creating the Kuberenetes Cluster we use Rancher:

https://rancher.com/

Follow instructions in file below from line #23 to #102:

https://github.com/stvoutsin/lsp-uk/blob/master/notes/20200416-LSP-Openstack-Edinburgh.txt

Rancher will provide the Docker run commands that will have to be run on each node, so those should not be copy/pasted from notes

<br/>

## Clone Rubin Deploy Scripts 
(We are using our fork for this)

`   git clone https://github.com/stvoutsin/lsp-deploy`
    
   `pushd lsp-deploy/installer`

For the official Rubin rsp-deploy scripts use: https://github.com/lsst-sqre/phalanx instead.

<br/>

## Create Dashboard for K8s  (Optional)

`kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0-beta6/aio/deploy/recommended.yaml`

<br/>

## Setup tiller account  (Optional)

`kubectl -n kube-system create serviceaccount tiller`

`kubectl create clusterrolebinding tiller   --clusterrole=cluster-admin   --serviceaccount=kube-system:tiller`

<br/>

## Get tiller token. (Optional)
We can use this to login to the dashboard 
Look for the entry for the "tiller" account

`kubectl -n kube-system describe secret`

<br/>

Access Kubernetes Dashboard page

RANCHER_IP - _Rancher IP address_
<br/>
CLUSTER_ID - _Cluster ID_
<br/>
`https://${RANCHER_IP:?}/k8s/clusters/${CLUSTER_ID}/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/overview?namespace=default`


<br/>

## Create Storage Class
<pre>
cat > "storageclass.yml" << EOF
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: standard
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: kubernetes.io/cinder
parameters:
  availability: nova
EOF

</pre>

`kubectl create -f storageclass.yml`


<br/>

## Generate Secrets (Optional)

`python3 generate_secrets.py`


**[[global] .docker/config.json] (file containing docker credentials to pull images):**
_Use a Docker configuration file for this._
_Format can look somethings like this:_

<pre>
	{
		"auths": {
		        "hub.docker.com": {
		                "username" : "",
		                "password" : "",
		                "auth": ""
		        }
		}
	}
</pre>

**[TAP google_creds.json] (file containing google service account credentials):**
_Create an empty file, and pass the path to it here_


**[TAP slack_webhook_url] (slack webhook url for querymonkey):**
_Leave empty_


**[mobu ALERT_HOOK] (Slack webhook for reporting mobu alerts.  Or use None for no alerting.):**
_None_

**[gafaelfawr authentication provider] (Auth provider ('cilogon' or 'github')):**
_github_


**[gafaelfawr github-client-secret] (GitHub client secret):**
_Create a key in the Organization OAuth settings page and use this_


**Use certificate file? (y/n):**
_n_


**[cert-manager aws-secret-access-key] (AWS secret access key for zone for DNS cert solver.):**
_AKIAQSJOS2SFLUEVXZDB_

<br/>

### Manually edit secrets as follows:

This is a temporary workaround to solve issues with random generated passwords for Firefly (Portal)


**Create secret for Portal**

`cat > "secrets/portal" << EOF` <br/>
`{"redis-password": "MYPASS", "ADMIN_PASSWORD" : "MYPASS" }` <br/>
`EOF` <br/>



**Add lab_repo_password in nublado**

nano secrets/nublado..

`  ... ,  "lab_repo_password" : "DOCKER_HUB_PASS"}`


<br/>

## Push Secrets (Optional)

`export VAULT_TOKEN=`
<br/>
`export VAULT_ADDR='https://vault.lsst.codes' `
<br/>
`export VAULT_ENV=roe`

Replace roe with your env

`./push_secrets.sh $VAULT_ENV`


<br/>

## Edit Installer manually (Optional)

We have to do this because the git command --show-current fails on our system

In the install.sh script:

Change this:

`GIT_BRANCH=${GITHUB_HEAD_REF:-`git branch --show-current`}`

To:

`GIT_BRANCH=${GITHUB_HEAD_REF:-`git name-rev --name-only HEAD`}`


<br/>

## Run Installer 

`./install.sh ${VAULT_ENV:?} ${VAULT_TOKEN:?}`

<br/>

**Access Landing page**
For the roe dev env: https://rspdev.ddns.net/


**Access Argo-CD**
For the roe dev env: https://rspdev.ddns.net/argo-cd

