# Welcome to the run_kubernetes_with_vmware wiki!

The wiki has instructions for the Hands on exercises that will be conducted during the Workshop. We will be using VMware Kubernetes Engine(VKE) for the labs. VKE already has Kubernetes clusters pre-provisioned for this workshop. You have been assigned to a pre-provisioned cluster in VKE. The clusters will be available 24 hours after the workshop if you need to continue working on them.

## Setup/Configuration

### 1. Register/Login to VKE
* By now you should have an invitation email to login to VMware Kubernetes Engine (VKE), please follow instructions in the email to sign-up as a user for VKE 
* One of the Proctors for the Workshop should have assigned you a Kubernetes Cluster <name> that's already pre-created and assigned to you, please have the cluster name handy.
* If you haven't received the invitation email or do not know the name of the Kubernetes Cluster assigned to you, please reach out to one of the proctors.

### 2. Download VKE CLI
The VKE CLI will help us interact with the platform, fetch us the tokens needed to get authenticated access to the Kubernetes cluster

#### Procedure
1. In a browser, launch the VMware Cloud Services console.
https://console.cloud.vmware.com/
2. Log in to your VMware Cloud services organization.
3. On the VMware Kubernetes Engine tile, click Open.
This takes you to the VKE console.
4. At the bottom of the left navigation pane, click Download CLI.
5. After the download completes, move the vke executable to a common bin directory (for example,
~/bin or %UserProfile%\bin).
*  For Linux or Mac OS X:
`% mkdir ~/bin`
`% cp vke ~/bin`
*  For Windows:
`mkdir %UserProfile%\bin`
`copy vke.exe %UserProfile%\bin`
6. Make sure your bin directory is accessible on your PATH.
 * For Linux or Mac OS X:
`% export PATH=$PATH:/Users/your-user-name/bin`
* For Windows:
`set PATH=%PATH%;%UserProfile%\bin`
7. Make the file executable.
*  For Linux or Mac OS X:
`% chmod +x ~/bin/vke`
 * For Windows:
`attrib +x %UserProfile%\bin\vke.exe`
8. Now change to a different directory and check the version to verify that the CLI is ready to use.
`vke --version`

### 3. Download Kubectl
`Kubectl` is a command line interface for Kubernetes, it lets you interact with the Kubernetes cluster. Once logged in to the cluster Kubectl will be used anytime you want to deploy apps/services/provision storage etc. or need to query the cluster for existing pods/nodes/apsss/services etc. You can also interact with Kubernetes using the kubernetes dashboard if you prefer UI over CLI, the Kubernetes dashboard is available from the VKE console-->Cluster<name>-->Actions-->Open K8's UI

Kubectl is available to download from the VKE Console page, once logged in to the console, 
Click on Smart Clusters-->click on <name of your cluster>-->Actions -->Download kubectl

### 4. Login to VKE via CLI
### 5. Access Kubernetes Cluster via CLI




