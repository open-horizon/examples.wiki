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


[[/images/Provisioning_WIoTP.png|IBM Edge Steps]]
Figure 2: Provisioning a Service Instance in the Watson IoT Platform

And more to come soon....