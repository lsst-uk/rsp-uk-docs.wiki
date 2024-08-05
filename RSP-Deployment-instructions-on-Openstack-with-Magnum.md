# Deploy the RSP on Openstack

Assumptions:
 - We are running on an (admin) node with Docker installed
 - The floating IP that our configuration uses as the LoadBalancer is available (192.41.122.16 for our production service)

_Phalanx configuration for latest version used for the RSP:UK can be found here:_

_https://github.com/lsst-uk/phalanx_

## Setup your clouds configuration file 
_user@admin-node_

Placed under ${HOME:?}/clouds-iris.yaml or elsewhere (but note that the ansibler container path below should then change)


## Fetch your openrc.sh file from Openstack
_user@admin-node_

Placed under ${HOME:?}/RSP-openrc.sh or elsewhere (but note that the ansibler container path below should then change)

## Deploy a K8s cluster (Magnum/Heat method)

### Run the ansibler container (Includes openstack client)
_user@admin-node_

`clientname=ansibler-iris`

    sudo docker run \
        --rm \
        --tty \
        --interactive \
        --name     "${clientname:?}" \
        --hostname "${clientname:?}" \
        --volume "${HOME:?}/clouds-iris.yaml:/etc/openstack/clouds.yaml:ro,z" \
        --volume "${HOME:?}/RSP-openrc.sh:/etc/openstack/RSP-openrc.sh:ro,z" \
        ghcr.io/wfau/atolmis/ansible-client:2022.07.25 \
        bash


### Run the OpenRC to load Openstack credentials
_root@ansibler-iris_

    source /etc/openstack/RSP-openrc.sh 
 
### Clone Phalanx installer
_root@ansibler-iris_

    git clone https://github.com/stvoutsin/phlx-installer


### Optional / One-time step: Create Template
_root@ansibler-iris_

If you haven't already, optionally create template ..

    pushd phlx-installer/scripts/openstack/
  
        ./create-magnum-template.sh stv-template-large
    
    popd

		              
The template we've setup and are using has the following attributes:

	> Master Flavor ID: qserv-utility
	> Volume Driver:  cinder
	> Image ID: fedora-coreos-35.20211203.3.0
	> Network Driver: calico
	> boot_volume_size: 50


### Create Cluster with Openstack Client / Magnum

Note: You may need to modify the parameters in create_cluster.sh (i.e. keypair, template name, number of worker nodes)

_root@ansibler-iris_

    pushd phlx-installer/scripts/openstack/
    
        ./create-magnum-cluster.sh stv-rsp-prod-blue stv-amphora-nova
    
    popd


_Wait until the cluster has been created_

### Open ports 80, 443, 8443, 6379
_root@ansibler-iris_

    pushd phlx-installer/scripts/openstack/
   
        ./open-ports.sh stv-rsp-prod-blue
    
    popd
 
_Note: We need to ensure that the IP address that we will point the Load Balancer to is open_

_i.e. see: https://github.com/lsst-uk/phalanx/blob/upgrade/roe-env-202304/applications/ingress-nginx/values-roe.yaml_

### Copy the kube config for the cluster

       openstack coe cluster config ${cluster-name}

This will create a copy under this directory, named config. Grab a copy of that

_Exit the Ansibler container_

exit

## Deploy a K8s cluster (Magnum/CAPI method)

### Install clients
_user@admin-node_

    sudo snap install openstackclients
    sudo snap install kubectl --classic

### Create K8s cluster
_user@admin-node_

    openstack coe cluster template show -f yaml kubernetes-1-29-jammy
    openstack coe cluster create --cluster-template kubernetes-1-29-jammy --master-count 1 --node-count 2 --keypair ${keypair} ${cluster-name}

### Copy the kube config for the cluster
_user@admin-node_

    openstack coe cluster config ${cluster-name}

### Open ports 80, 443, 8443, 6379

Not sure whether this step is required. If so the commands are:

    openstack security group rule create --ingress --protocol tcp --dst-port 80:80 --remote-ip 0.0.0.0/0 ${secgroup-controlplane}
    openstack security group rule create --ingress --protocol tcp --dst-port 443:443 --remote-ip 0.0.0.0/0 ${secgroup-controlplane}
    openstack security group rule create --ingress --protocol tcp --dst-port 8443:8443 --remote-ip 0.0.0.0/0 ${secgroup-controlplane}
    openstack security group rule create --ingress --protocol tcp --dst-port 6379:6379 --remote-ip 0.0.0.0/0 ${secgroup-controlplane}
    openstack security group rule create --ingress --protocol tcp --dst-port 80:80 --remote-ip 0.0.0.0/0 ${secgroup-worker}
    openstack security group rule create --ingress --protocol tcp --dst-port 443:443 --remote-ip 0.0.0.0/0 ${secgroup-worker}
    openstack security group rule create --ingress --protocol tcp --dst-port 8443:8443 --remote-ip 0.0.0.0/0 ${secgroup-worker}
    openstack security group rule create --ingress --protocol tcp --dst-port 6379:6479 --remote-ip 0.0.0.0/0 ${secgroup-worker}

***

## Setup & run the phlx installer. 

First make sure we have exited the ansibler-container.
After clone the phlx-installer on the admin node

_user@admin-node_

    git clone https://github.com/lsst-uk/phlx-installer


## Copy the kube config from the previous step

_user@admin-node_

	> Copy into: phlx-installer/kube/config


## Build installer

_user@admin-node_

    sudo docker build phlx-installer/ --tag installer


## Create ENVIRONMENT vars for the required deployment params:

_user@admin-node_

	export VAULT_ROLE_ID=
	export VAULT_SECRET_ID=
	export VAULT_ADDR=
	export REPO=
	export BRANCH=
	export ENVIRONMENT=
	export CUR_DIRECTORY=/home/ubuntu # Or whichever directory you have cloned to


## Run Docker install for the RSP:
_user@admin-node_

	 sudo docker run   \
	   -it  \
	   --hostname installer  \
	   --env REPO=${REPO:?}  \
	   --env VAULT_ADDR=${VAULT_ADDR:?}  \
	   --env VAULT_SECRET_ID=${VAULT_SECRET_ID:?}  \
	   --env VAULT_ROLE_ID=${VAULT_ROLE_ID:?}  \
	   --env BRANCH=${BRANCH:?}  \
	   --env ENVIRONMENT=${ENVIRONMENT:?}     \
	   --volume ${CUR_DIRECTORY:?}"/phlx-installer/certs:/etc/kubernetes/certs"  \
	   --volume ${CUR_DIRECTORY:?}"/phlx-installer/kube/config:/root/.kube/config" \
	   --volume ${CUR_DIRECTORY:?}"/phlx-installer/scripts/install.sh:/root/install.sh"  \
	   --volume ${CUR_DIRECTORY:?}"/phlx-installer/scripts/helper.sh:/root/helper.sh" \
	   installer

## Setup Amphora LoadBalancer Healthchecker

_The load balancer pool can be found in the horizon dashboard, or using the openstack client_

Navigate to the dynamically created load balancer (named something like: [kube_service_065a6815-cea1-42c9-b825-bee91c6b3591_ingress-nginx_ingress-nginx-controller).

Change pool TCP_443_pool, create Health Monitor:

* Delay: 5
* Timeout: 5
* Max Retries: 3
* Max Retries Down: 3
* HTTP Method: GET
* URL Path: /
* Expected Codes: 400 

Change pool TCP_80_pool, create Health Monitor:

* Delay: 5
* Timeout: 5
* Max Retries: 3
* Max Retries Down: 3
* HTTP Method: GET
* URL Path: /
* Expected Codes: 404 

## _Installation Completed_

