# Edge Developer Guide

## PLEASE NOTE: This document is under development.  Please use the Quick Start linked below as your primary source for commands to use and operational sequence.  Feel free to use this document for greater understanding, diagrams and explanations that are not present in the Quick Start, but the Quick Start is the definitive guide to the operational procedures and command syntax you need to use.

This Developer Guide provides a technically detailed description of the process for developing. testing and deploying user-developed code in the Edge environment.

Please note that a more concise "Quick Start Developer Guide" is available here:
* [https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide)

Additional information is available, and questions may be asked, in our forum, at:
* [https://discourse.bluehorizon.network/](https://discourse.bluehorizon.network/)

The Edge is based upon the open source Horizon project:
* [https://github.com/open-horizon](https://github.com/open-horizon)

There are therefore several references to Horizon, and the "hzn" Linux shell command in this document.

Edge simplifies and secures the global deployment and maintenance of software on IoT edge machines.  This document will guide you through the process of building IoT edge software into one or more appropriate Docker images, then configuring Edge with Watson IoT to securely deploy and then fully manage the software on your IoT edge machines all over the world.  IoT software maintenance in Edge with Watson IoT becomes fully automatic (zero-touch for your edge nodes), highly secure and easy to centrally control.

## Overview
In order to have Edge with Watson IoT manage your edge machines you need to:

* Appropriately configure your organization in the Watson IoT Platform in the IBM cloud,
* Develop your code in Docker containers with nearly complete freedom:
  * Use any recent Linux distribution,
  * Use any programming language and libraries,
* Push your container images to a Docker registry, cryptographically sign them, and publish them to the Horizon Exchange,
* Configure the Horizon package on your edge machines, and register each one specifying its Gateway Type (i.e., the software deployment Pattern it should run),

The Watson IoT Agbots will then discover the Edge Agents running on your Edge Nodes and collaborate with them to manage the secure global deployment of your code (and configuration) to all of your Edge Nodes.  You will never again need to directly interact with your edge machines.  All future changes to your Edge Node software, will be handled fully automatically through Edge with the Watson IoT Platform.
Once your Edge Nodes are connected to Watson IoT Platform, you can stream data to a wide variety of IBM Services (e.g., to permanently record your data, to perform various analytics, or to trigger rules you have set up to take actions when certain data is received or other events occur).
The figure below illustrates the steps to deploy software onto Edge Nodes using Edge with Watson IoT Platform.  The dimmed portion on the right shows the steps for code updates.

[[/images/IBM_Edge_Steps.png|Edge Steps]]
Figure 1: Steps for Edge Software Management in Edge with Watson IoT Platform 

The remainder of this document will cover each of the above steps in more detail with a focus on conveying an understanding of how things work beneath the covers, and how to validate progress and diagnose the system state at each step. 

Let’s look at these steps in detail now…

## Configuring Your Organization in Watson IoT Platform 

In this section you will:

* Obtain an IBM Cloud account
* Provision an Organization in Watson IoT Platform,
* Define a Gateway Type as a logical representation of one of the varieties of Edge Node you want to manage with the Edge system
* Define a Gateway ID, which is a logical representation of one instance of a particular Gateway Type -- i.e., a logical representation for one physical Edge Node
* Optionally you may wish to consider defining a Schema for any data you may be sending from your edge machines to Watson IoT Platform (this will enable a wide variety of IBM Watson, IBM Cloud and third party tools to be easily plugged in to your data stream -- this is described later in this document).

Begin by registering for an IBM Cloud account by following the instructions, here:
	[https://www.ibm.com/cloud/get-started](https://www.ibm.com/cloud/get-started)

Next, use your IBM Cloud credentials to create a Watson IoT Platform service instance for your organization, here:
	[https://console.bluemix.net/dashboard/apps/](https://console.bluemix.net/dashboard/apps/)

On that page, you need to first select "Internet of Things" from the panel on the left, then select the "Internet of Things Platform" item in the panel that appears on the right.  These items are highlighted with green ovals in the figure below:

[[/images/Provisioning_WIoTP.png|Provisioning WIoTP]]
Figure 2: Provisioning a Service Instance in the Watson IoT Platform

On the Internet of Things Platform page that is presented next, select a pricing plan at the bottom of the page, and modify any of the fields you wish to change at the top of the page, then tap the “Create” button at the bottom right of the page.

Then the “Manage” page for your Internet of Things service instance will appear.  Click the “Launch” button and the dashboard page for your service will appear.  The prefix of the URI for your dashboard page contains the 6-character Organization ID that was created for this service instance.  Whenever you are logged in and visiting your organization’s dashboard you will also see your Organization ID at the top right of the page below your account name.  You can also see it on the Settings page.

[[/images/OrgID.png|Org ID]]
Figure 3: Finding your Organization ID.

Note that you will require your Organization ID later in the process, so please note it now.
Since the Edge features in the Watson IoT Platform (i.e., “Edge Capabilities”) are a technology preview, you will need to turn on two switches on the Settings page in your dashboard.  The first of these is the “Experimental Features” switch as shown in the figure below:

[[/images/Experimental_Features.png|Experimental Features]]
Figure 4: Experimental Features Switch

The other switch, which enables “Edge Capabilities” feature is somewhat hidden.  To access it, scroll to the bottom of the Settings page, and tap the small gear icon at the bottom right, as shown in the figure below:

[[/images/Hidden_Settings.png|Hidden Settings]]
Figure 5: Hidden Settings

Scroll down the list that is presented and turn on “Edge Preview Mode” switch as shown in the figure below:

[[/images/Edge_Capabilities.png|Edge Capabilities]]
Figure 6: Enabling “Edge Capabilities” (by turning on “Edge Preview Mode”)

Now define a Watson IoT Gateway Type to introduce your variety of IoT edge machine to the Watson IoT Platform:

* Tap Devices in the left menu to load the Browse Devices panel
* Tap Device Type in the top menu of that panel to load the Device Types panel
* Tap the “+ Add Device Type” button near the top right of that panel
* Tap Gateway to move the highlight box from Device to Gateway
* When you select Gateway, an Edge Capabilities toggle switch will appear
* (If it does not appear, the settings changes you made above did not work.  Please seek help.)
* Turn on the Edge Capabilities toggle
* Enter a name for your Gateway Type, then
* Tap the Next button at the lower right, then
* Tap the Done button at the lower right

Next define a Watson IoT Gateway ID to instantiate the Gateway Type you created in the previous step:

* Tap Devices in the left menu to load the Browse Devices panel
* Tap the “+ Add Device“ button near the top right of that panel
* In the Select Existing Device Type pop-up, select the Gateway Type you made
* Enter an ID for your Gateway, then
* Tap the Next button at the lower right, then
* Tap the Next button at the lower right again, then
* In the Device Security panel, enter an Authentication Token for this Gateway ID, then
* Tap the Next button at the lower right, then
* Review and note for later your Gateway Type, Gateway ID, and Security Token
* (Note: don’t forget your Security Token!  You cannot get it back once this screen is gone.)
* Tap the Done button at the lower right

And finally, create an API key to enable you to perform operations on the Watson IoT Platfrom from remote Edge Nodes using its REST API:

* Tap Apps in the left menu to load the Apps panel
* Tap the “+ Generate API Key“ button near the top right of that panel
* In the panel that appears, select “Standard Application” under “Select API Role(s)” (as shown in the figure below)
* Record the API Key name, and its Authentication Token
* (Note: don’t forget to record the Authentication token!  You cannot get it back once this screen is gone.)
* Optionally, specify an expiry date for your API Key (but realize the Edge software will stop working on your Edge Node if your API key expires)
* Tap the “Generate” button to complete the process and create your API Key

[[/images/API_Key.png|API Key]]
Figure 7: Generating an API Key and associated Authentication Token

Optionally you may also wish to provide a data schema for communication with your machine Type.  Having a schema defined here can enable IBM and third party data services to be attached to the data streaming from your devices (e.g., to add persistence, monitor for and respond to noteworthy events, perform sophisticated analytics, etc.).  You can do this by tapping “Devices” in the left menu, then tapping “Manage Schemas” in the top menu in the page that appears.

For more detailed information on working with the Watson IoT Platform web pages, please see: [Getting started with Watson IoT Platform](https://console.bluemix.net/docs/services/IoT/index.html#gettingstartedtemplate).

To troubleshoot issues on the Watson IoT Platform, please see the [Watson IoT Platform Troubleshooting Guide](https://console.bluemix.net/docs/services/IoT/ts_index.html#ts).

To contact Watson IoT Platform support, please see the [Watson IoT Platform Support Contacts](https://console.bluemix.net/docs/services/IoT/contact.html#gettinghelp) page.

To monitor current system status for Watson IoT Platform services, please see the [Watson IoT Platform Service Status](https://console.bluemix.net/docs/services/IoT/service_status.html#service_status) page.

## Developing Your IoT Edge Software for Horizon

Edge with Watson IoT supports Docker containers for IoT edge software deployment.  Typically development should occur on an edge machine of the type that will be deployed.

Docker containers were selected for development because they are highly flexible.  Developers are able to code in almost any programming language or combination of languages as long as their code can be packaged as a Docker container.  To support smaller IoT edge machines and in general for speed of deployment and update, it is best if your IoT edge software is compiled (e.g., from Go, C++ or C), and packaged using a small Linux base distribution (e.g., BusyBox, Alpine, or another “lite” distro).  Note however that interpreted languages, with large language support systems and full size linux distros, are also supported as long as your IoT edge machines are able to run them.

This section of the guide covers the creation and packaging of an example simple IoT edge program for Edge with Watson IoT.  First, let’s look at the example code, to see how it will receive initial configuration and credentials, and how it will communicate back to the cloud.  Then we’ll look at packaging this code into a Docker container

### An Example Program

This example Horizon program illustrates how your IoT edge software will:

* Receive configuration from the process environment (e.g., Watson IoT configuration and credentials)
* Optionally collect data from a local hardware device on the IoT edge machine (e.g., from one or more local Microservice processes which may be provided by IBM or another vendor, or you may write your own), and
* Optionally publish that data to the Watson IoT Platform in the IBM Cloud or subscribe to an MQTT broker to receive instructions from the Watson IoT Platform
  
You can find the example Microservice and the example Workload that uses it, here:
	[https://github.com/open-horizon/examples](https://github.com/open-horizon/examples)

Clone this repository using HTTPS and explore the files to see the Horizon example code.  The “edge/services/cpu_percent” subdirectory contains a simple example Horizon Microservice that is used by the example Workload you will find in the “edge/wiotp/cpu2wiotp” subdirectory.  Both programs are very short scripts (less than 100 lines each) written in the Bourne shell language (the simpler predecessor of Bash).

Note that this example code can be run directly in a host shell on your edge machine (if you manually set the required environment variables).  However, appropriate (very small) Dockerfiles are also provided for both ARM (32 bit and 64 bit) hardware and x86 hardware to enable this example code to be run in Docker containers (as is ultimately required for every Horizon Microservice and Workload).  A typical development workflow for Horizon Microservice and Workload containers is to begin by developing and validating your code locally in a host shell without containers, then when ready, packaging the code into containers and manually deploying and testing the containers locally, then re-validating them on a controlled set of nodes deployed through Edge with Watson IoT Platform, then finally deploying everything globally.  This typical development workflow is illustrated in the figure below:

[[/images/Typical_Workflow.png|Typical Workflow]]
Figure 8: Development Workflow in Edge with Watson IoT

### Microservices and Workloads

The main program in the example described above is called a Horizon Workload, and it uses a local Horizon Microservice.  The Microservice in this example provides a locally accessible HTTP REST API, delivering host CPU load data in a JSON payload when called by the Workload.  Horizon Microservices and Workloads are each made up of 1 or more Docker containers.  They may be built upon any base Docker container and may be developed with the programming language and support systems of your choice.  Both Microservices and Workloads run constrained with respect to CPU, GPU, memory, and network access within a Docker container sandbox.

How are Microservices and Workloads different?  Unlike Workloads, Microservices are permitted to run in Docker “privileged” mode on the IoT edge machines, and to directly communicate with hardware attached to the IoT edge machines. They should be written in a reusable way, because they are typically used by multiple workloads.  Normally Microservices do not communicate outside of the edge machine where they run.  In contrast, Workloads are prevented from performing privileged OS operations and from directly accessing any hardware.  Workloads are further constrained to enable access only to those Microservices that were specified as dependencies in the associated Workload Definition File (described later in this section) by using a Docker private network to enclose them.  The figure below illustrates the constraints on Microservices and Workloads.

[[/images/MS_WL_IoT_Core.png|Microservices Workloads and IoT Core]]
Figure 9: Microservices, Workloads, and the IoT Core in Edge with Watson IoT Platform

Horizon may offer both IBM and third party Microservices.  The catalog of available Microservices may be viewed here:
	[https://staging.bluehorizon.network/microservices/index](https://staging.bluehorizon.network/microservices/index)

In addition, IoT edge software developers may create their own Microservices (in the same manner as they would create a Workload).  Microservice deployment is handled slightly differently than Workload deployment because Microservices typically require more permissions to run correctly.  Deployment details are discussed later in this document.

### Containerizing the Example Programs

The example Microservice and Workload described above are both written in the Bourne shell language, so they require very little language support, but they do require some other support software to be installed.  The simple Dockerfiles provided can be used to package this program for either x86 or ARM hosts together with a small Linux distro (alpine) and MQTT client software (which is used to communicate with Watson IoT Platform).
Makefiles are also provided for the example Workload and the example Microservice.  To build the example code you just need to containerize the Microservice, and containerize the Workload, using the "docker build ..." command.  To run the example, you will begin by starting up the Microservice, then verifying that its REST service is operating correctly.  Then you will prepare your Watson IoT Platform credentials in the shell environment, start up the Workload.  Finally, you will be able to to tho the Watson IoT Platform to confirm that your workload is sending its data there.  A step-by-step walkthrough of this process is provided below.

### Building and Running the Example Program

Begin by cloning the example repository:

```
$ git clone https://github.com/open-horizon/examples.git
```

To build and run the example code outside of Horizon, you will first need to manually start the prerequisite Microservice (if “make” is not provided in your distribution you will need to install it):

```
$ cd examples/edge/services/cpu_percent
$ make
```

The above commands will build the Microservice docker container.  Now verify that the Microservice's REST API is working correctly by running it, and quickly checking its service:

```
$ make run
$ make check
```

The last command above will invoke the microservice’s REST API and display the results.  Note that the “check” target requires the commonly available “curl” and “jq” utilities (if these are not provided in your distribution you will want to install them).  This “make check” test can also be done from within the “workload” directory.  Running “make check” should produce output similar to this:

```
curl -s localhost:8347/v1/cpu | jq
{
  "cpu": 4.96
}
```

This "curl" command simply connects to host port 8347, and requests (using an HTTP GET request) the URI “/v1/cpu” which returns a simple JSON structure containing the current CPU load percentage of the local host.  You may wish to examine the very small “service.sh” program that provides this REST service and the even smaller start.sh that forks off an instance of service.sh each time it receives a connection on its service port.

Normally Microservices will not expose their REST APIs on a host port, but instead will make their services only available to other containers on the same docker (virtual, private) network.  The Horizon agent will construct a network to share access to your Microservice only with those Workload containers that have explicitly stated their dependency on this Microservice.  However, for initial development it is convenient to publish the Microservice container service ports to the host, and you can see this being done in the code for the "make run" target in the Makefile.  Note however that this same make target also creates a docker network for the Microservice and Workload to share, to better approximate the runtime environment they will use in production.  As you will see below, even during the development process the Workload will never use the host port to access the Microservice.  Instead, its "make run" command will connect it to that docker network so it can access the Microservice using the network name it was given by its "make run" command (the "--net-alias=" argument to "docker run"). 

Now let’s move on to set up and run the example Workload code that sends data to Watson IoT Platform.
Begin by setting up the environment variables (containing your Watson IoT Platform credentials) that the workload will require.  Normally these variables will be set by the local Horizon Agent when it starts your workload container, but for development you will need to set these manually.  This workload requires these environment variables to be set appropriately:

```
WIOTP_ORG_ID
WIOTP_API_KEY
WIOTP_API_TOKEN
WIOTP_DEVICE_TYPE
WIOTP_DEVICE_ID
WIOTP_GW_TOKEN
```

You also need to derive another environment variable, using the values you set above (i.e., enter this line without editing it):

```
export HZN_DEVICE_ID="g@${WIOTP_DEVICE_TYPE}@$WIOTP_DEVICE_ID"
```

Of course, you must have previously defined the specified WIOTP_API_KEY (and its WIOTP_API_TOKEN), the WIOTP_DEVICE_TYPE, and its WIOTP_DEVICE_ID instance (and its WIOTP_GW_TOKEN) in Watson IoT Platform, as shown at the top of this document.  Note however that code could be written to use the Watson IoT Platform REST APIs to create these things programmatically, but this example code does not do that.

Once these environment variables are appropriately configured, go into the workload source directory and type “make” to build the workload Docker container:

```
$ cd examples/edge/wiotp/cpu2wiotp
$ make
```

Once the workload container has built, you can run it with "make run":

```
$ make run
```

A moment later you should see this Workload container appear in the "docker ps" output, together with your Microservice container.  Both containers should stay up and running.  If they stop running, something is wrong and you will need to debug this before you go further.  E.g., are the environment variables listed above set correctly?

You can also explore the other make targets in the two Makefiles.  For example, the "make dev" target is useful to run the container as an interactive shell, where you can manually start the "workload.sh" and directly see its stdout and stderr output.  Use caution in editing files inside the container (e.g., making code changes) because when the container is run these files are copied into the container's file system.  To work around this, you can mount the source directory using the volume argument to docker run (see docker documentation for details -- this is outside the scope of this document).

Once both of the example containers are up and stable, you should be able to go to your organization’s page in the Watson IoT Platform, under the Devices tab in the left menu, select this specific Device ID to open its status panel, and then observe connections being made by your edge machine (under the "Logs" tab in this panel), and watch the actual data it is sending being received (under the "Recent Events" tab in this panel) as shown in the figure below.  You can use the other tabs to explore the other information available for your device.

[[/images/Data_Received.png|Data Being Received]]
Figure 10: Observing data flowing from the Edge Node to the Watson IoT Platform

The steps above have shown how to build Microservice and Workload containers for Horizon and test them by manually running them in a Docker virtual private network on your edge machine.  When you are satisfied that this is all running as expected, you can proceed to make your containers available to Horizon for deployment as shown in the next sections.  In order to do that, you will need to push your Microservice and Workload containers to a docker registry, cryptographically sign those container image versions, and publish information about both of them into the Horizon Exchange so Edge will be able to deploy them to all of your registered Edge Nodes

If you are comfortable making your containers publicly available, then you could push them up to the Docker Hub public registry, under your user name in the Docker Hub.  For example, to build the example Microservice for the Docker Hub, and publish it, you could follow these steps:

```
docker login --username=yourname
docker build -t yourname/cpu:1.3.0 -f ./Dockerfile.arm .
docker push yourname/cpu:1.3.0
```

Once your containers are pushed to a Docker registry, it's time to cryptographically sign them, and publish them to the Exchange.

### Preparing to Deploy the Microservice and Workload Docker Images

Docker images that are deployed via Horizon must be cryptographically signed before being uploaded to the Horizon image server. The software deployment Pattern that tells Horizon what containers should be run on which Edge Nodes references the signatures of these docker images, such that whenever the Horizon Agent on any Edge Node downloads the container images, it can verify that it has not been tampered with before it is run.  Similarly, the configuration data embedded in the Deployment Pattern for your Microservices and Workloads must be signed to also safeguard that from tampering.
Detailed information about your microservices, workloads, and associated deployment policies is stored in 3 definition files in Horizon:

1. A Microservice definition file for each microservice, which provides metadata like the docker image names, versions, architecture, and signatures. This will be stored in the Horizon Exchange. (The actual Docker container images will be stored on the Horizon image server.)
1. A Workload definition file for each workload, which provides metadata like the docker image names, versions, architecture, and signatures. It also specifies the set of microservices the workload containers depend upon.  This definition will be stored in the Horizon Exchange. (Again, the actual Docker container images will be stored on the Horizon image server.)
1. A Deployment Pattern file which identifies the complete set of software that is to be run on any edge machine registered for this pattern.  It specifies the set of workloads to be deployed together onto each edge machine, together with any configuration details and and version policies for that software.  This definition will also be stored in the Horizon Exchange.  In the Watson IoT Platform version of Horizon, a core-iot pattern is always used and your workloads are inserted into that pattern instead of creating a pattern of your own.

The 3 files described above link to each other virtually as shown in the figure below.  Notice that the pattern definition file references one or more workload definition files, and each workload definition file references one or more microservice definition files (shown with blue arrows in the diagram).  In turn, the microservice and workload definition files each reference their entries in the docker container registry (shown with purple arrows in the diagram).  Together all of this information forms an edge software Deployment Pattern in Edge with Watson IoT Platform:

[[/images/Linked_Definitions.png|Linked Definitions]]
Figure 11: Microservice, Workload and Pattern files together create a Deployment Pattern. 

Let's take a detailed look at how to create and sign each of these three definition files, beginning at the lowest level with the definition file for a microservice:

### Microservice Definition File

The example code provides a template for Microservice definition file (in the required JSON format) in “examples/edge/services/cpu_percent/horizon/cpu-template.json“.  This example is used to create the deployment for the example CPU percentage REST microservice used in the [https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide).  This deployment configures a "single" shareable instance of the service, allowing all workloads to use it simultaneously; it performs nothing privileged, requires no hardware device access (matchHardware), and needs no userInput during device registration so its definition here is quite simple.  It specifies the specRef URL, version and architecture (arch) to uniquely identify the microservice, and states where its container image(s) may be found for downloading (the public Docker Hub in this case).  The deployment fields in the workloads list specifies Docker registry details for the required container images -- just one in this example -- and any special docker run command line options it requires (see https://github.com/open-horizon/anax/blob/master/doc/deployment_string.md for more details on how to use the deployment string).  This definition file also provides a human-readable label and description for the microservice.

Note that the cryptographic deployment_signature and "torrent" details are empty.  These will be filled-in during the process of signing and deploying the microservice using the "hzn publish microservice" command (see an example of its use in the Quick Start Dev Guide: [https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide)).

Now let's take a look at the analogous definition file for workloads...

### Workload Definition File

The example code also provides a template for a minimal workload definition file (in the required JSON format) in “examples/edge/wiotp/cpu2wiotp/horizon/cpu2wiotp-template.json“.  This example workload definition file is a little more complicated than the microservice definition.  Since it reads from the example CPU percentage microservice, and sends that data onward to the Watson IoT Platform this container needs to indicate its dependency on the CPU microservice, and it must be configured with Watson IoT Platform credentials to enable it to communicate outward.

The workload definition file specifies the software images required to perform the Workload function, any dependencies that code has on Microservices, and any configuration variables that it requires in its process environment at startup.  It specifies a workloadUrl, version and architecture (arch) to uniquely identify the workload, and states where the Workload's container image(s) may be found for downloading (the deployment fields in the workloads list specify Docker registry details for these images).  The workload definition file also provides a human-readable label and description for the workload.

The prerequisite microservices this workload uses are specified in the apiSpec list.  In this example the workload is dependent only upon the CPU microservice, so its specRef, version and arch (as specified in the microservice definition file above) are stated here to uniquely identify that specific microservice dependency.
The userInput section specifies adjustable process environment variable names (and optionally a defaultValue) that may be configured individually for each IoT edge machine registered to run it.  These adjustable values must be provided at the IoT edge machine when it registers itself with Horizon (unless a non-empty default value was provided).  The environment section of the deployment string may also hard-code other environment variable names and values (these will necessarily be the same for all machines using this Workload definition file).  The Pattern file described later in this document may provide another set of hard-coded environment variable values, and it may also override some or all of the hard-coded values in the Workload definition.  The Pattern Definition File section of this document, below, has a diagram that shows how all of these various environment variable configurations come together to establish an appropriate process environment for each of your Docker containers. 

Note that this example is just a simple workload definition file, for the example code described earlier in this document.  Much more complex requirements can be handled by adding more data to the definition file.
 
While the Microservice and Workload definition files define software images and specify their runtime dependencies, the Pattern definition file ties one or more groups of them together into a complete Deployment Pattern that can be securely and automatically deployed onto all registered devices of the specified type.  

Let's take a look now at how to create a pattern definition file for the example code...

### Pattern Definition File

The example code also provides a template for a minimal workload insertion segment to be used with a pattern definition file (in the required JSON format) in “examples/edge/wiotp/cpu2wiotp/horizon/pattern/insert-cpu2wiotp-template.json“.  This example enables the example workload to be inserted into the base core-iot pattern and provides configuration arguments it requires.

The Pattern file primarily identifies the set of unique workload definitions (each defined by the triple of: workloadUrl, version and arch) that will be run for this pattern and any configuration variables that are common to all Edge Nodes where this pattern is deployed.  Since each Workload definition identified its Microservice dependencies, the microservice information is not restated here.

Like the Workload definition file, this insertion into the Pattern file also allows you to specify hard-coded environment variable values that will be the same for all machines registered to run this Deployment Pattern (in the example template, they are: WIOTP_DOMAIN, WIOTP_EDGE_MQTT_IP, and VERBOSE).  In the [Quick Start Dev Guide](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide) these values are updated from your environment variables appropriate for your situation.

The hard-coded variable values in this file, and the hard-coded values in the Workload definition file, and the values set at the IoT edge machine at registration time (for those adjustable variables specified in the userInput section in the Workload definition file) will be used to pass appropriate Watson IoT Platform details down to each of your running Workload containers on the IoT edge machines.

The figure below shows all of the ways you can configure the process environment variables for a Horizon Microservice or Workload using these 3 different definition files:

[[/images/Variable_Sources.png|Variable Sources]]
Figure 12: How Microservice, Workload and Pattern files contribute to the process environment.

Before you continue to the next step you must prepare your Microservice definition, Workload definition and Pattern definition files ready (perhaps using the templates provided with the example code, and populating them with your environment variables using envsubst as is done in the [Quick Start Dev Guide](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide)).  Once they are ready, you will need to get these files cryptographically signed and deployed by Horizon, as described in the next section.

### Signing and Publishing

Edge with Watson IoT Platform requires any Docker container images destined for edge nodes to be cryptographically signed.  Developers may self-sign their images by following the steps in this section.

#### Creating a Self-Signed Certificate To Use With Horizon

Begin by creating an appropriate asymmetric cryptographic key pair, e.g.:

`hzn key create ‘Your Company’ 'your.email@yourcompany.com' -i`

The generated key pair (named, ...-private.key, and ...-public.pem) will be saved in the current working directory.  Retain and secure these files!  Note that the trailing -i in the hzn key create command above causes the generated public key to also be automatically imported into the local Horizon Agent so it can verify any container images you sign with the private key.  In fact, your public key must be installed on every one of your edge nodes so their Horizon Agents can verify your software images before they are installed.

Follow the Quickstart Dev Guide to sign and publish your Microservice and Workload:

* [Sign and publish your Microservice](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide#microservices-optional)
* [Sign and publish your Workload](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide#workload-required)

And finally,

* [Insert your workload into the core-iot Pattern](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide#set-up-the-deployment-pattern-for-your-code)

### Horizon AgBots will now Manage the Edge Nodes assigned to this Pattern

In order to manage all of the machines identified to run a particular Deployment Pattern, Horizon AgBots will be provisioned and configured by the Watson IoT Platform for that Deployment Pattern.  Once provisioned, the AgBots will continuously search for new machines of your defined Type and will add them to your managed set.  For all members of this set, the AgBot will securely manage the software on the machine to bring it into compliance with your ever-changing software policies for the Type.  This zero-touch Edge Node management will involve:

* Delivering one or more Docker containers to the machines,
* Validating the signatures of these containers,
* Configuring and launching any prerequisite Microservices (in a constrained sandbox enabling appropriate hardware and OS services access with appropriate configuration and credentials in their environment), then
* Configuring and running the Workload containers (in a constrained sandbox enabling access to the appropriate Microservices, and with appropriate configuration and credentials in its environment),
* Ongoing monitoring of the Workload or Microservice for compliance, and
* Fully automated software updates whenever new workloads are signed, published and inserted.

Now that you have created, tested, pushed, signed and published your Microservice and Workload definitions, and associated AgBot Pattern, and the AGBots have come to life, all you need to do now is install the Horizon software on some Edge Nodes, and assign this deployment pattern to them.  Once that is done, you won't need to touch these Edge Nodes again.

The set Horizon AgBots in the Watson IoT Platform for your deployment Pattern will begin polling the Horizon Exchange to discover any Edge Nodes that register themselves for your Deployment Pattern.  Whenever such a machine is discovered, an AgBot will reach out to the Horizon Agent running on that node and propose an agreement to collaborate.  If the Horizon Agent accepts that agreement then the AgBot and the Agent will cooperate to manage your Deployment Pattern on that machine.

Now let’s set up one or more edge machines with the Horizon software, and register them for this Deployment Pattern, so you can see your edge software jump into action on these edge machines.

## Configuring Your IoT Machines for Management by Horizon

In order for your IoT edge machines to be managed by Edge with Watson IoT, you must first install the Horizon+WIoTP software on them, then register the machine with the Horizon Exchange.

### Installing the Horizon+WIoTP Software on Your  Edge Machine

* Install a recent Debian Linux variant on your Edge Node (e.g., ubuntu 16.04, which is used for the instructions below)
* Open a Linux shell on your Edge Node (e.g., on the console, or over ssh)
* Configure the *apt* manager by adding the bluehorizon repo to /etc/apt/sources.list.d:
```
wget -qO - http://pkg.bluehorizon.network/bluehorizon.network-public.key | apt-key add -
aptrepo=updates
# aptrepo=testing    # or use this for the latest, development version
cat <<EOF > /etc/apt/sources.list.d/bluehorizon.list
deb [arch=$(dpkg --print-architecture)] http://pkg.bluehorizon.network/linux/ubuntu xenial-$aptrepo main
deb-src [arch=$(dpkg --print-architecture)] http://pkg.bluehorizon.network/linux/ubuntu xenial-$aptrepo main
EOF
```
* Also add the docker apt repo to ensure you are using a sufficiently recent docker version:
```
wget -qO- https://download.docker.com/linux/ubuntu/gpg| apt-key add - && add-apt-repository "deb [arch=$(dpkg --print-architecture)] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```
* Install the horizon packages (and optionally the mosquitto-clients package for testing):
```
apt update && apt install -y horizon-wiotp mosquitto-clients curl gettext
```
* Make sure the horizon package version is "2.13.15" or later.  Check the output of the previous command, or use dpkg to check this:
```
dpkg -l horizon
```
* Verify that Horizon has had time to come up and is "active" by running this command:
```
systemctl status horizon.service
```
The output of that command should contain a line similar to this one:
```
     Active: active (running) since Thu 2017-07-06 13:35:54 UTC; 36min ago
```
* If the horizon service is not active, or the version number is less than 2.13.15, please seek help before continuing.

### Configuring Individual Logging For Each Workload

Normally all of the logging your workload code does is sent to syslog.  During development especially it is useful to configure logging such that each workload's logs go into a separate file.  You may (optionally) run the commands below to accomplish this:

```
# Forward workload logs to our standard spots
cat <<'EOF' > /etc/rsyslog.d/10-horizon-docker.conf
$template DynamicWorkloadFile,"/var/log/workload/%syslogtag:R,ERE,1,DFLT:.*workload-([^\[]+)--end%.log"

:syslogtag, startswith, "workload-" -?DynamicWorkloadFile
& stop
:syslogtag, startswith, "docker/" -/var/log/docker_containers.log
& stop
:syslogtag, startswith, "docker" -/var/log/docker.log
& stop
EOF
service rsyslog restart
```

Now that the Horizon software is installed, and configured, you now need to assign your the software deployment Pattern you created (containing your workload) onto this Edge Node.  That involves installing your public key, and registering the node with the Horizon Exchange.

### Installing Your Public Key For Software Verification

During the software development process you created a key pair to self-sign your software images.  Now the public key from that pair must be installed in the Horizon Agent on your IoT edge machines so it can verify your software images before they are installed.  If you did your development on this machine, and followed the instructions here, it is already installed in the Horizon Agent.  However, for all other Edge Nodes where you want this pattern to run, you will need to manually install your public key.

Assuming you have your public key file (in pem format) in the current directory and it is named public.pem, you can use this command to install it:

```
	key import --public-key-file=public.pem
```

You may install any number of public keys into the Horizon Agent in this way.  They will permit the Horizon Agent to verify any software images signed with the corresponding private keys and allow them to be installed on this IoT edge machine.

Now let's register your development machine to run this pattern...

### Registering Your development machine as an Horizon+WIoTP Edge Node with this Pattern

In order to register your development machine as an Edge Node with Horizon with your new software deployment Pattern, you need to provide some information to the Horizon Exchange.  The Horizon Exchange facilitates discovery across the Horizon system, and enables private and secure peer-to-peer messaging between any two participants in the system.  Note that even the Horizon Exchange is unable to eavesdrop on the content of these messages.  The figure below illustrates the role of the Horizon Exchange:

[[/images/Exchange.png|Horizon Exchange]]
Figure 13: The Horizon Exchange enables discovery and secure private messaging 

The wiotp_agent_setup program registers your node with the Horizon Exchange and configures the local Horizon Agent on your Edge Node for the deployment pattern you assign.  This includes providing values for configuration variables that are unique to this node.  The program requires your organization, your device type and your device ID to uniquely identify this specific Edge Node to the Horizon Exchange.  It also requires the device token credentials for this node.  Before running wiotp_agent_setup you need to collect these credentials and prepare the environment variable input values.

Take a look at the template for environment variable input, in "/etc/wiotp-edge/hznEdgeCoreIoTInput.json.template".  The [Quick Start Dev Guide](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide) populates this file with the shell environment variable values you set.  Prepare this file appropriately, then run wiotp_agent_setup, e.g.:

```
wiotp_agent_setup --org $WIOTP_ORG_ID --deviceType $WIOTP_GW_TYPE --deviceId $WIOTP_GW_ID --deviceToken "$WIOTP_GW_TOKEN" -cn $WIOTP_EDGE_MQTT_IP --cloudDisableCertCheck true
```

This program will execute the following steps:

* Configure the WIoTP Edge Core IoT Workload
* Generate edge-mqttbroker certificates
* Register the node with the Horizon Exchange
* Configure the Horizon Agent for the deployment pattern to this node (e.g., provide your input values)

In the output of the above command, note the IP address of your machine, as shown below the heading, “Generating Edge internal certificates”.  You can use this IP address to test the iot-core software in the section that follows.

If the above program is successful, you should soon be able to query the local Horizon Agent and see that it has been "configured":

```
hzn node list
```

Within a few seconds you will typically see in the "configstate" field, you should see a "state" field with the value "configured".  If it is not immediately set, wait a moment and try again.

Soon the AgBots should discover your node and begin trying to engage in agreements.  You can interrogate the local Horizon Agent for this information using the command below:

```
hzn agreement list
```

If you have gone through the example code in the [Quick Start Dev Guide](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide) you should soon see 2 agreements listed.  One will be for the core-iot system, and the other will be for the example code, "cpu2wiotp".

After agreements have been finalized, you should soon see containers being installed and run by docker.  You can check which containers are running, with:
```
	docker ps
```

Optionally, you may view the log output of the containers in syslog:
```
	cat /var/log/syslog
```

Note that after your IoT edge machine has been registered with Horizon you will never again need to go directly to this machine to configure anything, or manage software on the machine.  It and all other machines registered for the same Deployment Pattern around the globe will be fully managed by the edge system with Watson IoT.  Whenever the Deployment Pattern is changed, all of those edge machines will rapidly be brought into compliance with the new pattern (e.g., to run new software containers containing new versions of your software). 

## Verifying that your Edge Nodes are sending data to the Watson IoT Platform

At this point you can return to the Watson IoT Platform web page for your organization to see the data being streamed from your Edge Nodes.  We have done this step previously when you manually ran the container in the host shell environment, but now they are being run by the Horizon Agent.

As before, Tap Devices in the menu on the left, then select your device ID from the list, and then the "Recent Events" tab in the panel that appears for your device.

# Configuring more Edge Nodes to run your Pattern

The process above had you register your development machine as a Horizon Edge Node, with an "empty" pattern containing only the Watson IoT Platform's "core-iot" containers.  Then after developing the example code, and inserting it into this pattern, you had to re-register your Edge Node to pick up the modified pattern.  This is not the typical workflow for Edge Node deployment.  This workflow was used here to help you more completely understand what is going on, and so that you could verify the various software components in isolation as much as possible as you went through the process.

[[/images/Other_Nodes.png|Typical Workflow Edge Node Setup]]
Figure 14.  The typical workflow for setting up Edge Nodes (other than your development machine).

The more typical workflow for running your software deployment Pattern on other nodes is detailed below.  You can use this workflow on other Edge Nodes after you have done all the development work and after your deployment Pattern and all of its associated Microservices and Workloads have been appropriately pushed, signed and published.  This workflow is much simpler and involves only these steps on each Edge Node:

1. Installing the debian-based Linux operating system of your choice
1. Installing the Horizon packages
1. Importing your public key (so the Horizon Agent can verify everything you have signed) using "hzn key import ..."
1. Setting up the input json file appropriately with any individualized configuration for your deployment Pattern for this specific Edge Node (i.e., the /etc/wiotp-edge/hznEdgeCoreIoTInput.json.template file)
1. Registering the Edge Node and assigning this Pattern the "wiotp_agent_setup" program
1. And, for now (but this step will soon be unnecessary) enabling your device to communicate with the local MQTT broker, using "wiotp_gwrlac_grp_add_device".

# Software Upgrade

When you wish to deploy new versions of your software to all of your Edge Nodes the process is simple and brief.
Of course, you will need to edit, build, and test your updated code as you did above, and ultimately tag and "docker push ..." these new container images (with updated versions) to docker hub.  When that is ready, the only Horizon steps you need to do are:

* Edit the corresponding definition json files to reflect the new container tags, then involke the corresponding "hzn ... publish" command(s).  E.g.:

```
hzn exchange microservice publish ...
hzn exchange workload publish ...
```

* Then you will need to update the workload version, and if needed, new values for the existing configuration variables in the json input file for workload insertion.  Then update the pattern (and create a new signature for it) with the "insertworkload" command:

```
hzn exchange insertworkload ...
```

This simple 2-step process for software update is illustrated in the figure below:

[[/images/Software_Update.png|Software Update Process]]
Figure 15.  The software update process with Edge and the Watson IoT Platform

After publishing your containers and re-doing "insertworkload", everything is automatic. The AgBots will detect the code version changes in your software deployment Pattern and they will tell all of the Horizon agents on all of your Edge Nodes that are registered to that Gateway type and Pattern to update their code. The Horizon agents on the Edge Nodes will then pull the updated container images, verify their updated signatures, install, configure and run them.

**Please notice that there is no need to visit any of the Edge Nodes to do this software update.**

# Troubleshooting

When things go wrong, please try our [Troublshooting Guide](https://github.com/open-horizon/examples/wiki/Troubleshooting).

There you will find information on:
* using the hzn command (this command also has built-in online help: try "hzn --help" or "hzn <subcommand> --help" to see more)
* directly using the various HTTP REST APIs provided by Watson IoT Platform, the Horizon Exchange and the Horizon Agent (API documentation links are provided in the troubleshooting guide)
, with documentation for the REST APIs of the Horizon Exchange and the Horizon Agent (you can run hzn commands with "-v" in the meantime to see which REST APIs it uses, and their results)
* using docker commands to diagnose common issues (you can also Google for help on Docker too, of course)

# More information we intend to add here...

* Watson IoT Platform Services
  * configuring persistence (keep all data *forever* if you want)
  * data analytics options
  * setting up rules to run on the edge or in the cloud, triggering actions on events

