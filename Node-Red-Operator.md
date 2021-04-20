## Quick Start Setup

This guide will walk you through the quick setup process, including the steps to install the operator from Red Hat Marketplace. This guide includes concise instructions that help you get going through the Node-RED installation process to running a sample application using Node-RED Operator.

***
#### Contents
* **[Step 1. Prerequisites](#step-1-prerequisites)**
* **[Step 2. Operator installation from Red Hat Marketplace](#step-2-operator-installation-from-red-hat-marketplace)**
* **[Step 3. Verification of operator installation](#step-3-verification-of-operator-installation)**
* **[Step 4. Application installation](#step-4-application-installation)**
* **[Step 5. Hello World example](#step-5-hellow-world-example)**
***

## Step 1. Prerequisites
• Basic Understanding of OpenShift and command line knowledge.

## Step 2. Operator Installation from Red Hat Marketplace

Before you get started with installing the Operator, see [Red Hat Marketplace Docs](https://marketplace.redhat.com/en-us/documentation/clusters) for information on registering your cluster and creating a namespace.

### Quick Steps

1. Login to OpenShift console.
2. Create a namespace with name **`nodered`**.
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

![Operator Installation](https://github.com/rhm-samples/node-red-operator/blob/master/_images/operator_install_1.png)

5. Type _node-red_ in the search box and click on the **`Node-RED Operator (Marketplace)`** tile. This will open a new window showing the basic Operator details as below.

![Operator Install Details](https://github.com/rhm-samples/node-red-operator/blob/master/_images/operator_install_2.png)

6. Click the **Install** button. This will redirect you to new window for Operator Installation.

![Operator Install Details](https://github.com/rhm-samples/node-red-operator/blob/master/_images/operator_install_3.png)

7. Choose the below options:
   1. Update Channel is selected as _**alpha**_ by default.
   2. Click the radio button next to the namespace in the cluster where you want to install the Operator. Here, you will select **_node-red_** from the list of installed namespaces.
   3. On the Approval Strategy section, select **_Automatic_**. The approval strategy corresponds to how you want to process operator upgrades.

8. Click **Install**. It may take several minutes for installation to complete.

## Step 3. Verification of Operator Installation

1. To check if your Operator has been successfully installed, go to Installed Operators.
   You should see Node-RED Operator in the list, upon successful installation.

![Operator Verification](https://github.com/rhm-samples/node-red-operator/blob/master/_images/Opr_verify1.png)

2. Verify status for Operator is Succeeded.
3. Click the Operator name to open details.

## Step 4. Application Installation

To get started,
1. Select `<Node-RED>` from the list of Provided APIs.

