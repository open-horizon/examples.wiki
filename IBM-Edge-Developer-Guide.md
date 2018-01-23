# IBM Edge Developer Guide

This Developer Guide provides a technically detailed description of the process for developing. testing and deploying user-developed code in the IBM Edge environment.

Please note that a more concise "Quick Start Developer Guide" is available here:
* [https://github.com/open-horizon/examples/wiki/IBM-Edge-Quick-Start-Developer-Guide](https://github.com/open-horizon/examples/wiki/IBM-Edge-Quick-Start-Developer-Guide)

Additional information is available, and questions may be asked, in our forum, at:
* [https://discourse.bluehorizon.network/](https://discourse.bluehorizon.network/)

The IBM Edge is based upon the open source Horizon project:
* [https://github.com/open-horizon](https://github.com/open-horizon)

There are therefore several references to Horizon, and the "hzn" Linux shell command in this document.







# PLEASE NOTE:  The full version of the dev guide still needs to be (1) updated for the current code, and (2) migrated here from the current Google doc.  You can expect it to arrive here by January 23, 2018.








IBM Edge simplifies and secures the global deployment and maintenance of software on IoT edge machines.  This document will guide you through the process of building IoT edge software into one or more appropriate Docker images, then configuring IBM Edge with Watson IoT to securely deploy and then fully manage the software on your IoT edge machines all over the world.  IoT software maintenance in IBM Edge with Watson IoT becomes fully automatic (zero-touch for your edge nodes), highly secure and easy to centrally control.

## Overview
In order to have IBM Edge with Watson IoT manage your edge machines you need to:

1. Appropriately configure your organization in the Watson IoT Platform in the IBM cloud,
1. Develop your code in Docker containers with nearly complete freedom:
 a. Use any recent Linux distribution,
 a. Use any programming language and libraries,
1. Push your container images to a Docker registry, cryptographically sign them, and publish them to the Horizon Exchange,
1. Configure the Horizon package on your edge machines, and register each one specifying its Gateway Type (i.e., the software deployment Pattern it should run).

The Watson IoT Agbots will then discover the IBM Edge Agents running on your Edge Nodes and collaborate with them to manage the secure global deployment of your code (and configuration) to all of your Edge Nodes.  You will never again need to directly interact with your edge machines.  All future changes to your Edge Node software, will be handled fully automatically through IBM Edge with the Watson IoT Platform.
Once your Edge Nodes are connected to Watson IoT Platform, you can stream data to a wide variety of IBM Services (e.g., to permanently record your data, to perform various analytics, or to trigger rules you have set up to take actions when certain data is received or other events occur).
Figure 1 below illustrates the steps to deploy software onto Edge Nodes using IBM Edge with Watson IoT Platform.  The dimmed portion on the right shows the steps for code updates.

[[/images/IBM_Edge_Steps.png|IBM Edge Steps]]
Figure 1: Steps for Edge Software Management in IBM Edge with Watson IoT Platform 

The remainder of this document will cover each of the above steps in more detail with a focus on conveying an understanding of how things work beneath the covers, and how to validate progress and diagnose the system state at each step. 

Let’s look at these steps in detail now…

## Step 1: Configuring Your Organization in Watson IoT Platform 

In this section you will:

* Obtain an IBM Cloud account
* Provision an Organization in Watson IoT Platform,
* Define a Gateway Type as a logical representation of one of the varieties of Edge Node you want to manage with IBM Edge
* Define a Gateway ID, which is a logical representation of one instance of a particular Gateway Type -- i.e., a logical representation for one physical Edge Node
* Optionally you may wish to consider defining a Schema for any data you may be sending from your edge machines to Watson IoT Platform (this will enable a wide variety of IBM Watson, IBM Cloud and third party tools to be easily plugged in to your data stream -- this is described later, in Step 5).

Begin by registering for an IBM Cloud account by following the instructions, here:
	[https://www.ibm.com/cloud/get-started](https://www.ibm.com/cloud/get-started)
Next, use your IBM Cloud credentials to create a Watson IoT Platform service instance for your organization, here:
	[https://console.bluemix.net/dashboard/apps/](https://console.bluemix.net/dashboard/apps/)
Select your deployment region, organization, etc. and tap the “Create Resource” button, then select “Internet of Things” from the panel on the left of the page that is presented:
Figure 2: Provisioning a Service Instance in the Watson IoT Platform
Then select “Lite” or “IBM” under the “Internet of Things Platform” heading in the panel that appears on the right.  On the Internet of Things Platform page, select region, organization, pricing plan, etc. then tap the “Create” button at the bottom right of the page.  The “Manage” page for your Internet of Things service instance will appear.  Click the “Launch” button and the dashboard page for your service will appear.  The prefix of the URI for your dashboard page contains the 6-character Organization ID that was created for this service instance.  Whenever you are logged in and visiting your organization’s dashboard you will also see your Organization ID at the top right of the page below your account name.  You can also see it on the Settings page.

[[/images/OrgID.png|Org ID]]
Figure 2: Finding your Organization ID.

Note that you will require your Organization ID later in the process, so please note it now.
Since the IBM Edge features in the Watson IoT Platform (i.e., “Edge Capabilities”) are a technology preview, you will need to turn on two switches on the Settings page in your dashboard.  The first of these is the “Experimental Features” switch as shown in the figure below:

[[/images/Experimental_Features.png|Experimental Features]]
Figure 3: Experimental Features Switch

The other switch, which enables “Edge Capabilities” feature is somewhat hidden.  To access it, scroll to the bottom of the Settings page, and tap the small gear icon at the bottom right, as shown in the figure below:

[[/images/Hidden_Settings.png|Hidden Settings]]
Figure 4: Hidden Settings

Scroll down the list that is presented and turn on “Edge Preview Mode” switch as shown in the figure below:

[[/images/Edge_Capabilities.png|Edge Capabilities]]
Figure 5: Enabling “Edge Capabilities” (by turning on “Edge Preview Mode”)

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
* Optionally, specify an expiry date for your API Key (but realize the IBM Edge will stop working on your Edge Node if your API key expires)
* Tap the “Generate” button to complete the process and create your API Key

[[/images/API_Key.png|API Key]]
Figure 7: Generating and API Key and its Authentication Token

Optionally you may also wish to provide a data schema for communication with your machine Type.  Having a schema defined here can enable IBM and third party data services to be attached to the data streaming from your devices in Step 4 (e.g., to add persistence, monitor for and respond to noteworthy events, perform sophisticated analytics, etc.).  You can do this by tapping “Devices” in the left menu, then tapping “Manage Schemas” in the top menu in the page that appears.

For more detailed information on working with the Watson IoT Platform web pages, please see: [Getting started with Watson IoT Platform](https://console.bluemix.net/docs/services/IoT/index.html#gettingstartedtemplate).












[[/images/Provisioning_WIoTP.png|Provisioning WIoTP]]
Figure 99: Provisioning a Service Instance in the Watson IoT Platform

And more to come soon....