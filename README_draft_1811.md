# Multus-CNI

![multus-cni Logo](https://github.com/intel/multus-cni/blob/master/doc/images/Multus.png)

[![Travis CI](https://travis-ci.org/intel/multus-cni.svg?branch=master)](https://travis-ci.org/intel/multus-cni/builds)[![Go Report Card](https://goreportcard.com/badge/github.com/intel/multus-cni)](https://goreportcard.com/report/github.com/intel/multus-cni)

## What is multus-cni?

* Multus-cni is CNI plugin, acts as a Multi plugin in Kubernetes and provides the multiple network interface support in a pod
* This project is a reference implementation for [Kubernetes Network Custom Resource Definition De-facto Standard](https://docs.google.com/document/d/1Ny03h6IDVy_e_vmElOqR7UdTPAG_RNydhVE1Kx54kFQ/edit). For more information refer [Network Plumbing Working Group Agenda](https://docs.google.com/document/d/1oE93V3SgOGWJ4O1zeD1UmpeToa0ZiiO6LqRAmZBPFWM/edit)
* Multus is one of the projects in the [Baremetal Container Experience kit](https://networkbuilders.intel.com/network-technologies/container-experience-kits)

## Multi-Homed pod

This is the example pod with multus. The pod has three interface: eth0, net0 and net1. eth0 connects kubernetes cluster network to connect with kubernetes server/services (e.g. kubernetes api-server, kubelets and so on). net0 and net1 are network attachment and connect to other networks with other CNI networks (e.g. vlan/vxlan/ptp).

![multus-pod-image](https://raw.githubusercontent.com/wiki/intel/multus-cni/images/multus.png)


## Quickstart Guide

Multus may be deployed as a Daemonset, and is provided in this guide along with Flannel. Flannel is deployed as a pod-to-pod network that is used as our "default network". Each network attachment is made in addition to this default network.

Firstly, clone this GitHub repository. We'll apply files to `kubectl` from this repo.

We apply these files as such:

```
$ cat ./images/{multus-daemonset.yml,flannel-daemonset.yml} | kubectl apply -f -
```

Please see [How to use](https://github.com/intel/multus-cni/wiki/how-to-use) for the details.

## How to get?
- Get binaries from [release page](https://github.com/intel/multus-cni/releases)
- Get docker image from [Docker Hub](https://hub.docker.com/r/nfvpe/multus/tags/)
- Build from source
  - See [Development](https://github.com/intel/multus-cni/wiki/development)

## Documentation
- [How to use](https://github.com/intel/multus-cni/wiki/how-to-use)
- [Configuration](https://github.com/intel/multus-cni/wiki/configuration)
- [Development](https://github.com/intel/multus-cni/wiki/development)

## Contacts

For any questions about Multus CNI, please reach out on github issue or feel free to contact the developer @kural in our [Intel-Corp Slack](https://intel-corp.herokuapp.com/)
