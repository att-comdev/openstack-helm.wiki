## Requirements

### helm

The entire aic-helm project is obviously helm driven.  All components should work with 2.1.0 or later.  Versions prior to 2.1.0 will have issues with components requiring StatefulSets and Kubernetes 1.5 which is a requirement for Ceph Persistent Volume Claim provisioning.

### baremetal provisioning

The aic-helm project assumes Canonical's MaaS as the foundational bootstrap provider.  We create the MaaS service inside Kubernetes for ease of deployment and upgrades.  This has a few requirements of its own and we continue to refine this service.

### dynamic volume provisioning

At the moment, this is not optional.  We will strive to make a non-pvc path in all charts using an alternative persistent storage approach even if that is simply host directories but that currently, all charts make the assumption that dynamic volume provisioning is supported and target the storage class `general` which is of course configurable.

To support dynamic volume provisioning, the aic-helm project requires Kubernetes 1.5 in order to obtain rbd dynamic volume support.  Although rbd volumes are supported in the stable v1.4 version, dynamic rbd volumes allowing PVCs are only supported in 1.5.0 and beyond.  Note that while you can still use helm-2.0.0 with Kubernetes 1.5, you will not be able to use PetSets.  We strongly recommend you do not try and use aic-helm without using helm 2.1.0 which provides Kubernetes 1.5 support.  See the following helm [issue](https://github.com/kubernetes/helm/issues/1581) for details.

This can be accomplished with a [kubeadm](http://kubernetes.io/docs/getting-started-guides/kubeadm/) based cluster install:

```
kubeadm init --use-kubernetes-version v1.5.0
```

Note that in addition to Kubernetes 1.5.0, you will need to replace the kube-controller-manager container with one that supports the rbd utilities.  We have made a convenient container that you can drop in as a replacement.  It is a ubuntu based container with the ceph tools and the kube-controller-manager binary from the 1.5.0 release available as a [Dockerfile](https://github.com/att-comdev/dockerfiles/tree/master/kube-controller-manager) or a [quay.io image](https://quay.io/repository/attcomdev/kube-controller-manager?tab=tags) you can update in your kubeadm manifest ```/etc/kubernetes/manifests/kube-controller-manager.json``` directly with ```image: quay.io/attcomdev/kube-controller-manager:v1.5.0```

The kubelet should pick up the change and restart the container.

For the kube-controller-manager to be able to talk to the ceph-mon instances, ensure it can resolve ceph-mon.ceph (assuming you install the ceph chart into the ceph namespace).  This is done by ensuring that both the baremetal host running the kubelet process and the kube-controller-manager container have the SkyDNS address and the appropriate search string in /etc/resolv.conf.  This is covered in more detail in the [ceph](ceph/README.md) but a typical resolv.conf would look like this:

```
nameserver 10.32.0.2 ### skydns instance ip
nameserver 8.8.8.8
nameserver 8.8.4.4
search svc.cluster.local
```

Finally, you need to install Sigil to help in the generation of Ceph Secrets. You can do this by running the following command as root:

```
curl -L https://github.com/gliderlabs/sigil/releases/download/v0.4.0/sigil_0.4.0_Linux_x86_64.tgz | tar -zxC /usr/local/bin
```

## QuickStart

You can start aic-helm fairly quickly.  Assuming the above requirements are met, you can install the charts in a layered approach.  Today, the openstack chart is only tied to the mariadb sub-chart.  We will continue to add other OpenStack components into the openstack parent chart as they are validated.

Note that the openstack parent chart should always be used as it does some prepatory work for the openstack namespace for subcharts, such as ensuring ceph secrets are available to all subcharts.

```
# label all known nodes as candidates for pods
kubectl label nodes node-type=storage --all
kubectl label nodes openstack-control-plane=enabled --all

# move into the aic-helm directory
cd aic-helm

# generate secrets (ceph, etc.)
export osd_cluster_network=10.32.0.0/12
export osd_public_network=10.32.0.0/12
cd common/utils/secret-generator
./generate_secrets.sh all `./generate_secrets.sh fsid`
cd ../../..

# now you are ready to build aic-helm
helm serve . &
make

# install
helm install local/chef --namespace=ceph
helm install local/openstack --namespace=openstack
```

## Shared Charts

The following charts are meant to provide libraries, lookup routines, and other common elements to all other charts.  They are not meant to be installed directly.

- common
- bootstrap

## Control Plane Charts

The following charts form the foundation to help establish an OpenStack control plane, including shared storage and bare metal provisioning

- ceph
- maas

These chart form the foundational layers necessary to boostrap an environment and may run in separate namespaces. The intention is to layer them. Each chart contains a README that may have further instructions or requirement for each foundational chart. 

## Infrastructure Charts

- mariadb
- rabbitmq
- memcached

These of course provide the infrastructure elements necessary to run OpenStack

## OpenStack Charts

- keystone
- glance
- nova (WIP)

The OpenStack charts are under development.  They are loosely based on the work SAP is doing in their [openstack-helm](https://github.com/sapcc/openstack-helm) repository, but also borrow from the [stackanetes](https://github.com/stackanetes/stackanetes) project.  Please see the [Design](Design) document for more details but as a fundamental difference we want each OpenStack chart to be independently manageable as its own helm chart installation without requiring an OpenStack parent chart to drive environmental specifics.  Instead, each chart is fed values overrides from an operator provided environmental override values file.