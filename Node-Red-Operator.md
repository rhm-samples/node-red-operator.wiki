## Quick Start Setup

* This guide will walk you through the quick setup process, including the steps to install the operator from Red Hat Marketplace.
* This guide includes concise instructions that help you get going through the Node-RED installation process to running a sample application using Node-RED Operator.

***
### Contents
* Quick Start Setup
* Step 1: Prerequisites
* Step 2: Operator installation from Red Hat Marketplace
* Step 3: Verification of operator installation
* Step 4: Application installation
* Step 5: Hello World Example

***

## Step 1: Prerequisites
• Basic Understanding of OpenShift and command line knowledge.

## Step 2: Operator installation from Red Hat Marketplace

Before you get started with installing the Operator, see [Red Hat Marketplace Docs](https://marketplace.redhat.com/en-us/documentation/clusters) for information on registering your cluster and creating a namespace.

### Quick Installation Steps

1. Login to OpenShift console.
2. Create a namespace with name **nodered**.
3. In this namespace, create the following Secret:

```
kind: Secret
apiVersion: v1
metadata:
  name: node-red-entitlement
  namespace: nodered  
data:
  entitlementkey: TWpVbEc5TUhIcjhWNWJRcUVOVzF5dHVNMGRKaER5QXF3U1VGU1lIdHZwRTE=
type: Opaque
```
> Note: This secret is shared with QA for testing only and is not intended for distribution to the customers.

4. On the main menu, click **OperatorHub > All Items**.

[[https://github.com/rhm-samples/node-red-operator/tree/master/_images/operator_install_1.png]]

![Operator Installation](https://github.com/rhm-samples/node-red-operator/blob/master/_images/operator_install_1.png)

