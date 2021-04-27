## Quick Start Setup

This guide will walk you through the quick setup process, including the steps to install the operator from Red Hat Marketplace. This guide includes concise instructions that help you get going through the Node-RED installation process to running a sample application using Node-RED Operator.

***
#### Contents
* **[Step 1. Prerequisites](#step-1-prerequisites)**
* **[Step 2. Operator installation from Red Hat Marketplace](#step-2-operator-installation-from-red-hat-marketplace)**
* **[Step 3. Verification of operator installation](#step-3-verification-of-operator-installation)**
* **[Step 4. Application installation](#step-4-application-installation)**
* **[Step 5. Hello World example](#step-5-hellow-world-example)**
* **[Summary](#summary)**
***

## Step 1. Prerequisites
• Basic Understanding of OpenShift and command line knowledge.

## Step 2. Operator Installation from Red Hat Marketplace

Before you get started with installing the Operator, see [Red Hat Marketplace Docs](https://marketplace.redhat.com/en-us/documentation/clusters) for information on registering your cluster and creating a namespace.

Ready?  Let's begin...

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

![Operator Install Details](https://github.com/rhm-samples/node-red-operator/blob/master/_images/operator_install_3-1.png)

7. Choose the below options:
   1. Update Channel is selected as _**alpha**_ by default.
   2. Click the radio button next to the namespace in the cluster where you want to install the Operator. Here, you will select **_nodered_** from the list of installed namespaces.
   3. On the Approval Strategy section, select **_Automatic_**. The approval strategy corresponds to how you want to process operator upgrades.

8. Click **Install**. It may take several minutes for installation to complete.


## Step 3. Verification of Operator Installation

1. To check if your Operator has been successfully installed, go to _Installed Operators_.
   You should see `Node-RED Operator` in the list, upon successful installation.

![Operator Verification](https://github.com/rhm-samples/node-red-operator/blob/master/_images/Opr_verify1.png)

2. Verify status for Operator is Succeeded.
3. Click the Operator name to open details.


## Step 4. Application Installation

To get started,
1. Select `Node-RED` from the list of Provided APIs.

![Application Installation](https://github.com/rhm-samples/node-red-operator/blob/master/_images/App_install_1.png)

2. On the Operator Details window, click the **Create NodeRed** button. This will open a new window – Create NodeRed.

![Application Installation](https://github.com/rhm-samples/node-red-operator/blob/master/_images/App_install__2create.png)

3. Choose _Configure via YAML View_ option. 

![Application Installation](https://github.com/rhm-samples/node-red-operator/blob/master/_images/App_install__3_yaml.png)

4. Verify the specification details and click **Create** button. Wait for the request to complete.

***
![Point to Remember](https://github.com/rhm-samples/node-red-operator/blob/master/_images/info-icon.jpg) **Remember!** While entering configuration data,
 
1. The following are the required fields:
   1. adminpassword
   2. size
   3. secretkey

2. For **persistentvolume:** field,
   1. If you set `enabled: true`, then all the sub values are mandatory to be declared by the user. 
   2. The simplest deployment without persistent volume enabled, will not be eligible for backup and restore.
   3. If the user wants to avail backup and restore functionality of Node-RED Operator, then he must enable persistent volume during configuration.
   4. This allows the Operator to be configured with a persistent volume in which the flows of Node-RED will be stored and hence there is no data loss.
   5. If **persistentvolume** is enabled , please ensure that the you set **persistentvolume.storageclass** to a type that allows **Shared** access [i.e. a StorageClass with **Access Mode** of type **ReadWriteMany**]. The example reference screenshot shows the StorageClass name from IBM Cloud OpenShift Cluster. This may vary per cluster/per cloud. 

***

5. Select the created instance of NodeRed to view its progress. You can see the status “Installing” on the top.

![Application Installation](https://github.com/rhm-samples/node-red-operator/blob/master/_images/App_install__4_status.png)

6. Once status changes to _Ready_, click the **Node-Red Dashboard URL**.

![Application Installation](https://github.com/rhm-samples/node-red-operator/blob/master/_images/App_install__5_ready.png)

This will take you to the Node-RED Login Window.

7. Enter the credentials: Username `admin` and Password `password`.

![Application Installation](https://github.com/rhm-samples/node-red-operator/blob/master/_images/node-red-login.png)

8. Click the Login button.

> **You’re now ready to access the Node-RED resources and components.**


## Step 5. Hello World Example

While this section covers a very simple example, let’s talk about some core concepts that you need to know first.
* **Messages**: Objects containing data. Messages flow from node to node and form the basic mechanism by which Node-RED operates.
* **Nodes**: Either generate a new message or process an incoming message.
* **Object**: Inside of a node, the message object is called “msg”.
* **Properties**: Values attached to a message. These values are essentially a variable of number/string/Boolean/array/object type.
* **Payload**: A generic message property which the nodes use by default.
* **Flows**: A collection of connected nodes through which the messages pass.

> Next, we will create a sample flow that demonstrates **Inject, Debug, and Function nodes**.

### 1. Access the Editor
While Node-RED is running, you can open the editor in the web browser.

![Hello World Example](https://github.com/rhm-samples/node-red-operator/blob/master/_images/edit-dashboard.png)

### 2. Add an Inject Node
The Inject node allows you to inject your messages into a flow.

1. From the node palette of the Node-RED editor, select an **Inject node** and drag it onto the workspace.
2. Double-click the node to open the “Edit inject node” view.
3. For the Payload field, select **string**.

![Hello World Inject Node](https://github.com/rhm-samples/node-red-operator/blob/master/_images/inject-add-1.png)

4. Enter "Hello World" in the text field.

![Hello World Inject Node](https://github.com/rhm-samples/node-red-operator/blob/master/_images/inject-add-2.png)

5. Click **Done**.

![Hello World Inject Node](https://github.com/rhm-samples/node-red-operator/blob/master/_images/inject-add-3.png)

This will display the text “Hello World” in the workspace.

### 3. Add a Debug Node
The Debug node triggers message display to the Debug console window. 
> By default, it shows the payload of the Inject node’s message, but you can also view the entire message object.

1. From the node palette, select a **Debug node**.
2. Drag it onto the flow, and then place it below to the right-hand side of the Inject node.

![Hello World Debug Node](https://github.com/rhm-samples/node-red-operator/blob/master/_images/debug-add.png)

### 4. Wire the Nodes Together
This connects the Inject node and the Debug node together.
1. Move the mouse cursor over the Inject node’s output port.
2. Left-click and drag the wire over to the Debug node’s input port 

![Hello World Wire the Nodes](https://github.com/rhm-samples/node-red-operator/blob/master/_images/wire-add.png)

> A gray wire should appear showing the connection between Inject node and Debug node. The flow is complete.

#### Flow Information Sidebar

![Flow Information Sidebar](https://github.com/rhm-samples/node-red-operator/blob/master/_images/nodestr.png)

### 5. Deploy and Run
Now that the nodes only exist in the editor, we need to deploy them to the server.

1. Click the Deploy button.

![Deploy](https://github.com/rhm-samples/node-red-operator/blob/master/_images/deploy-app.png)

You will see a pop-up displaying the message “Successfully deployed”.

![Deploy-flow](https://github.com/rhm-samples/node-red-operator/blob/master/_images/deploy_success.png)

2. On the right-hand side of editor window, click the Debug tab.

![Debug-flow](https://github.com/rhm-samples/node-red-operator/blob/master/_images/deploy_msg.png)

3. Click the Inject node’s button (a blue square visible to the left of Inject node). Checking this button will inject the message into the flow.

![Inject-flow](https://github.com/rhm-samples/node-red-operator/blob/master/_images/deploy_inject.png)

You will see pop-up alert message “Successfully Injected: Hello World”.

![Inject-flow](https://github.com/rhm-samples/node-red-operator/blob/master/_images/deploy_inject_s.png)

Meanwhile, you should be able to see “Hello, world!” message in the debug window on the right-hand side.

![Message Hello World](https://github.com/rhm-samples/node-red-operator/blob/master/_images/hellow_msg.png)

### 6. Add a Function Node
The Function node allows you to pass your message through a JavaScript function.

1. Delete the existing wire connecting Inject node and Debug node and insert a **Function node** in between these nodes.

![Function Node](https://github.com/rhm-samples/node-red-operator/blob/master/_images/func_add.png)

2. Double-click on the Function node to bring up the edit dialog. 

![Function Node](https://github.com/rhm-samples/node-red-operator/blob/master/_images/func_detail.png)

3. Enter “Add time to msg” in the Name field.
4. Copy the given code into the function field.

![Function Node](https://github.com/rhm-samples/node-red-operator/blob/master/_images/func_code.png)

5. Click **Done**.

![Function Node](https://github.com/rhm-samples/node-red-operator/blob/master/_images/func_done.png)

6. Click **Deploy**.

7. Click the Inject node’s button.

In the Debug tab, you should see the new output. E.g. Hello World The time is 4:57:44 AM.

![Function Node](https://github.com/rhm-samples/node-red-operator/blob/master/_images/flow_msg.png)

## Summary

This guide is structured according to the stages in the Node-RED Operator installation and deployment process.

Beginning with step by step instructions for installing Node-RED operator Marketplace version to further creating Node-RED instance; it concludes with explanation of a sample flow that demonstrates:
-	How the Inject node can be used to trigger a flow?
-	How the Debug node displays messages in the sidebar?
-	How the Function node can be used to write custom JavaScript to run against messages?
