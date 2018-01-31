# Troubleshooting

This troubleshooting guide describes the main components of the Edge system, and how to interrogate them to determine the state of the system.  Many interfaces are provided that expose state information.  Some of this information is available through graphical web interfaces, but most of it is available through HTTP REST APIs.  On the edge nodes a Linux shell command line tool, "hzn" is available primarily as a wrapper to simplify access to these REST interfaces.

In addition to providing graphical web interface and REST APIs, the Watson IoT Platform widely uses MQTT messaging.  Often you can troubleshoot issues by manually connecting to the Watson IoT MQTT brokers on the edge node or in the cloud to subscribe, and to publish test messages.  The widely used "mosquitto-clients" package provides command line tools "mosquitto_sub" and "mosquitto_pub" that simplify manually subscribing and publishing (respectively).  Note that "mosquitto" is spelled with 2 letters "t" in all of these cases.

On the edge node you may also need to troubleshoot host issues, the underlying Horizon software, docker issues, and the code running in your containers.  If it becomes necessary to troubleshoot docker issues, docker tools and interfaces will be used, and they are covered superficially here.  There already exists a plethora of easily searchable information from other sources on how to troubleshoot docker.

The figure below shows the interfaces provided to expose state, and the recommended tools for accessing these interfaces.

[[/images/Visibility.png|Visibility Interfaces]]
Figure 1: Some of the interfaces available for exposing the state of the system. 

The remainder of this document will ask questions about the state of your system.  You will find a brief discussion about why the answer to each question is relevant, and then a detailed guide showing you how to determine the answer within your system.

The questions are grouped into two sections, could troubleshooting, and edge troubleshooting.  The nature of debugging in each of these environments is quite different since you have complete access to, and control over, your edge node.  The figure below shows some of the questions that are useful to answer on each side when trying to troubleshoot problems.

[[/images/Troubleshooting.png|Troubleshooting Questions]]
Figure 2: Questions the developer can use to diagnose problems in the system. 


## Cloud Troubleshooting

* Is your IBM Cloud User account setup correctly?

* Have you successfully provisioned a Watson IoT Platform service instance?

* Do you have appropriate access to your organization within the Watson IoT Platform?

* Have you correctly configured Device, Gateway, and App (i.e., API Key) credentials in the Watson IoT Platform?

* Are you able to subscribe and publish to your organization's MQTT instance in Watson IoT Platform?

* Is your edge node's data being received in the Watson IoT Platform?

* Were your containers successfully pushed to your docker registry?

* Did you successfully publish your containers to the Horizon Exchange?

* Are you able to use your public key to verify the signatures of the containers you published?

* Is the deployment information for your containers correct (e.g., docker run arguments that provide access to hardware devcie paths)?

* Does the deployment Pattern you published contain all of the expected workloads and versions?

## Edge Troubleshooting

* Does the edge node have connectivity to external network resources?

* Are the currently released versions of the Horizon packages installed?

* Is the Horizon Agent currently up and running (active)?

* Is the edge node configured to interact with the correct Horizon exchange instance (internal users only)?

* Is the edge node registered with the Horizon Exchange, and "configured" for the appropriate Pattern?

* Which Horizon agreements are currently active?  Have any agreements been cancelled?

* Are the expected Watson IoT Platfrom "core-iot" container versions running?

* Are the expected user- defined container versions running?

* Are the expected containers stable or are they "cycling" (e.g., failing and being restarted by the Horizon Agent)

* Are the containers docker-networked as expected (e.g., to enable access to required microservices)?

* Within the context of your container (e.g., using "docker exec ...") are your dependency containers (i.e., required microservices) reachable?

* Are you able to manually subscribe/publish to the Watson IoT Platform cloud MQTT for your organization, using your Device, Gateway, or App (API Key) credentials?

* Are you able to manually subscribe/publish to the local Watson IoT Platform MQTT broker (running in the core-iot containers on your Edge Node)?

* Are your user-defined containers emitting error messages to the log?


