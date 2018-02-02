# Troubleshooting

This troubleshooting guide describes the main components of the Edge system, and how to interrogate them to determine the state of the system.  Many interfaces are provided that expose state information.  Some of this information is available through graphical web interfaces, but most of it is available through HTTP REST APIs.  On the edge nodes a Linux shell command line tool, "hzn" is available primarily as a wrapper to simplify access to these REST interfaces.

In addition to providing graphical web interface and REST APIs, the Watson IoT Platform widely uses MQTT messaging.  Often you can troubleshoot issues by manually connecting to the Watson IoT MQTT brokers on the edge node or in the cloud to subscribe, and to publish test messages.  The widely used "mosquitto-clients" package provides command line tools "mosquitto_sub" and "mosquitto_pub" that simplify manually subscribing and publishing (respectively).  Note that "mosquitto" is spelled with 2 letters "t" in all of these cases.

On the edge node you may also need to troubleshoot host issues, the underlying Horizon software, docker issues, and the code running in your containers.  If it becomes necessary to troubleshoot docker issues, docker tools and interfaces will be used, and they are covered superficially here.  There already exists a plethora of easily searchable information from other sources on how to troubleshoot docker.

The figure below shows the interfaces provided to expose state, and the recommended tools for accessing these interfaces.

[[/images/Visibility.png|Visibility Interfaces]]
Figure 1: Some of the interfaces available for exposing the state of the system. 
Note that on Edge Nodes that have Horizon installed, the `hzn` command is probably the most useful tool you will have for debugging issues with the local Horizon Agent and the Horizon Exchange in the cloud.  Mostly the "hzn" command is a wrapper for the HTTP REST APIs provided, to simplify access to the information.  On nodes where the Horizon packages are not supported or not installed, you can directly use the HTTP REST APIs instead (e.g., using "curl" or other CLI utilities, or by writing a program in a language that supports REST queries well).  Similarly, the Watson IoT Platform provides a wide array of graphical web pages to make access convenient for human users, but there is also an HTTP REST API you can use directly.

The complete documentation for the Horizon Exchange's REST API is here:

 * [https://exchange.bluehorizon.network/api/api](https://exchange.bluehorizon.network/api/api)

The documentation for the Horizon Agent REST API is here:

 * [https://github.com/open-horizon/anax/blob/master/doc/api.md](https://github.com/open-horizon/anax/blob/master/doc/api.md)

The documentation for the Watson IoT Platform REST API is here:

 * [https://console.bluemix.net/docs/services/IoT/devices/api.html#api](https://console.bluemix.net/docs/services/IoT/devices/api.html#api)

The remainder of this document will ask questions about the state of your system.  You will find a brief discussion about why the answer to each question is relevant, and then a detailed guide showing you how to determine the answer within your system.

The questions are grouped into two sections, could troubleshooting, and edge troubleshooting.  The nature of debugging in each of these environments is quite different since you have complete access to, and control over, your edge node.  The figure below shows some of the questions that are useful to answer on each side when trying to troubleshoot problems.

[[/images/Troubleshooting.png|Troubleshooting Questions]]
Figure 2: Questions the developer can use to diagnose problems in the system. 


## Cloud Troubleshooting

* **Is your IBM Cloud User account setup correctly?**

Of course you need an IBM Cloud account to do anything in the IBM Watson IoT Platform.  You can verify your IBM Cloud credentials by logging in here: [https://console.bluemix.net/](https://console.bluemix.net/)

Note that although the IBM cloud provides a free tier of access, there are limits in that tier.  If you exahaust what is available in the free tier you will need to transition to a paid account and provide payment details.

* **Have you successfully provisioned a Watson IoT Platform service instance?**

A Watson IoT Platform servcie instance must be provisioned in order to enable the cloud side MQTT broker for your organization, and Horizon agbots for yourEdge Node deployment patterns.  If you have not already done so, you can provision a servcie instance, here:

 * [https://console.bluemix.net/dashboard/apps/](https://console.bluemix.net/dashboard/apps/)

If you already have a Watson IoT Platform organization service instance configured, you should be able to access it using a URL of the form shown below (replacing "ORGID"  with your 6-character organization ID):

 * [https://ORGID.internetofthings.ibmcloud.com/dashboard](https://ORGID.internetofthings.ibmcloud.com/dashboard)

* **Do you have appropriate access to your organization within the Watson IoT Platform?**

As noted under the previous question, once you login you should be able to access your organization using a URL of the form below (replacing "ORGID" with your 6-character organization ID).

 * [https://ORGID.internetofthings.ibmcloud.com/dashboard](https://ORGID.internetofthings.ibmcloud.com/dashboard)

That should take you to your organization's dashboard page.  There you can select "Members" in the left menu panel and see a list of all of the people with access to your organization, and the "roles" they have been assigned.  If you tap the "Roles" tab at the top of the panel presented, you can view all of the permissions granted to each role.  If you or another member does not have the permissions they require, someone with the Administrator role can modify their access role.

* **Have you correctly configured Device, Gateway, and App (i.e., API Key) credentials in the Watson IoT Platform?**

The [Developer Guide](https://github.com/open-horizon/examples/wiki/Edge-Developer-Guide) contains a detailed walkthrough showing how to enable the experimental edge capabailities switches (2 of them) and define various types, instances and tokens for access.  Although the tokens cannot be viewed in the Watson IoT Platform graphical web pages after they have been set, everythign else can be checked using the menus on the left of your organization's dashboard page.

Tap "Devices" in the left menu panel to see the device instances you have created (Devices and Gateways) and their types.  Tap "Apps" in the left panel to view your API Keys.

You can also verify your Device, Gateway, and App credentials using MQTT.  This is shown in the next question below.

* **Are you able to subscribe and publish to your organization's MQTT instance in Watson IoT Platform?**

Subscribing and publishing to the Watson IoT Platform MQTT instance for your organization is a good way to verify that your credentials are correct and that your service instance is running in the cloud.

An easy way to do this is to install the "mosquitto-clients package, e.g.:

```
sudo apt-get instaol -y mosquitto-clients
```

After installing that package you should be able to subscribe using a command similar to the one shown below (but with your credentials replacing the environment variable references shown here:

```
mosquitto_sub -v -h $WIOTP_ORG_ID.messaging$WIOTP_TEST_ENV.internetofthings.ibmcloud.com -p 8883 -i "a:$WIOTP_ORG_ID:myappid" -u "$WIOTP_API_KEY" -P "$WIOTP_API_TOKEN" --capath /etc/ssl/certs -t iot-2/type/$WIOTP_GW_TYPE/id/$WIOTP_GW_ID/evt/status/fmt/json
```

That subscribe command should block indefinitiely, waiting for publications and showing them whenever they are receieved.

In another shell you could then publish to the cloud with a cammand similar to the folowing:

```
mosquitto_pub -h $WIOTP_ORG_ID.messaging$WIOTP_TEST_ENV.internetofthings.ibmcloud.com -p 8883 -i "g:$WIOTP_ORG_ID:$WIOTP_GW_TYPE:$WIOTP_GW_ID" -u "use-token-auth" -P "$WIOTP_GW_TOKEN" --capath /etc/ssl/certs -t iot-2/type/$WIOTP_GW_TYPE/id/$WIOTP_GW_ID/evt/status/fmt/json -m '{"message": "Hello, world."}'
```

When you do that you should soon thereafter see the "Hello, world." message in the shell where you are subscribed.

You should also be ible to see messages arriving in the Watson IoT Platform grphicl web pages, as detailed in the next question below.

* **Is your edge node's data being received in the Watson IoT Platform?**

You should be able to go to your organizations dashboard URL, tap on Devices, then select your device or gateway, and tap the "Recent Events" tab, and there you will be able to observe message as they are received becuase these web pages subscribe to the same topic used in the previous question.

So just like in the question above, use the "mosquitto_pub" command to send something and you should see it appear on the web page:

```
mosquitto_pub -h $WIOTP_ORG_ID.messaging$WIOTP_TEST_ENV.internetofthings.ibmcloud.com -p 8883 -i "g:$WIOTP_ORG_ID:$WIOTP_GW_TYPE:$WIOTP_GW_ID" -u "use-token-auth" -P "$WIOTP_GW_TOKEN" --capath /etc/ssl/certs -t iot-2/type/$WIOTP_GW_TYPE/id/$WIOTP_GW_ID/evt/status/fmt/json -m '{"message": "Hello, world."}'
```

* **Were your containers successfully pushed to your docker registry?**

Your normal development process will be to build and tag your container images, then login to Docker Hub, and push them.  It is a good idea to then go to Docker Hub to verify that your container images are in Docker Hub and named and versioned as you intended.

To verify your container image names and versions, go to [https://hub.docker.com/](https://hub.docker.com/), then login to your user account and review your "Repositories".

* **Did you successfully publish your containers to the Horizon Exchange?**

The Horizon Exchange is the central warehouse for metadata about your published code for your Edge Nodes.  If you have not signed and published your code to the Horizon Exchange then it cannot be pulled down to your edge nodes, verified, and run.  So it is useful to verify that your microservice container and workload container publications were successful.

If you have a Horizon edge node where you have already run "wiotp_agent_setup", you can do this with the following "hzn" command (providing your own values for the environment variables of course):

```
hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" microservice list -o $WIOTP_ORG_ID
```

If you don't have Horizon installed and therefore cannot use the "hzn" command, you can instead use the REST API directly.  For example, a "curl" comand with the following form will retrieve the list of microservices published to the exchange for your organization (be sure to set the appropriate environment variable values first):

```
curl -sS -w "%{http_code}" -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" https://$WIOTP_ORG_ID.internetofthings.ibmcloud.com/api/v0002/edge/orgs/0ayswk/microservices | jq .
```

Similarly, the command below will retrieve the list of your published workloads:

```
curl -sS -w "%{http_code}" -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" https://$WIOTP_ORG_ID.internetofthings.ibmcloud.com/api/v0002/edge/orgs/0ayswk/microservices | jq .
```

* **Are you able to use your public key to verify the signatures of the containers you published?**

If you have a Horizon edge node where you have already run "wiotp_agent_setup", you can verify that your microservice deployment signatures are valid with an "hzn" command of the following format (providing your own values for the environment variables of course):

```
hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" microservice verify -o $WIOTP_ORG_ID -k $PUBLIC_KEY_FILE internetofthings.ibmcloud.com-microservices-${MICROSERVICE_NAME}_${MICROSERVICE_VERSION}_${MICROSERVICE_ARCHITECTURE}

```

Similarly, the command below can be used to validate your workload deployments:

```
hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" workload verify -o $WIOTP_ORG_ID -k $PUBLIC_KEY_FILE internetofthings.ibmcloud.com-microservices-${WORKLOAD_NAME}_${WORKLOAD_VERSION}_${WORKLOAD_ARCHITECTURE}
```

* **Is the deployment information for your containers correct (e.g., docker run arguments that provide access to hardware device paths)?**

If you have a Horizon edge node where you have already run "wiotp_agent_setup", you can get your containers' deployment information by pulling their listings from the Horizon Exchange with an "hzn" command of the following form (providing your own values for the environment variables of course).  In the output that results from these commands, check the "deployment" field.

For microservices:

```
 hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" microservice list -o $WIOTP_ORG_ID internetofthings.ibmcloud.com-microservices-${MICROSERVICE_NAME}_${MICROSERVICE_VERSION}_${MICROSERVICE_ARCHITECTURE} | jq .

```

For workloads:

```
 hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" workload list -o $WIOTP_ORG_ID internetofthings.ibmcloud.com-microservices-${WORKLOAD_NAME}_${WORKLOAD_VERSION}_${WORKLOAD_ARCHITECTURE} | jq .

```

Similarly you can get this information directly from the exchange using somthing like this:

```
curl -sS -w "%{http_code}" -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" https://$WIOTP_ORG_ID.internetofthings.ibmcloud.com/api/v0002/edge/orgs/$WIOTP_ORG_ID/patterns/$WIOTP_GW_TYPE | jq .
```

* **Does the deployment Pattern you published contain all of the expected workloads and versions?**

If you have a Horizon edge node where you have already run "wiotp_agent_setup", you can get your containers' deployment pattern details by pulling its listing from the Horizon Exchange with an "hzn" command of the following form (providing your own values for the environment variables of course):

```
hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" pattern list -o $WIOTP_ORG_ID $WIOTP_GW_TYPE | jq .

```

Similarly you can get this information directly from the exchange using somthing like this:

```
curl -sS -w "%{http_code}" -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" https://$WIOTP_ORG_ID.internetofthings.ibmcloud.com/api/v0002/edge/orgs/$WIOTP_ORG_ID/patterns/$WIOTP_GW_TYPE | jq .
```

## Edge Troubleshooting

* **Does the edge node have connectivity to external network resources?**

* **Are the currently released versions of the Horizon packages installed?**

* **Is the Horizon Agent currently up and running (active)?**

* **Is the edge node configured to interact with the correct Horizon exchange instance (internal users only)?**

* **Is the edge node registered with the Horizon Exchange, and "configured" for the appropriate Pattern?**

* **Which Horizon agreements are currently active?  Have any agreements been cancelled?**

* **Are the expected Watson IoT Platfrom "core-iot" container versions running?**

* **Are the expected user- defined container versions running?**

* **Are the expected containers stable or are they "cycling" (e.g., failing and being restarted by the Horizon Agent)**

* **Are the containers docker-networked as expected (e.g., to enable access to required microservices)?**

* **Within the context of your container (e.g., using "docker exec ...") are your dependency containers (i.e., required microservices) reachable?**

* **Are you able to manually subscribe/publish to the Watson IoT Platform cloud MQTT for your organization, using your Device, Gateway, or App (API Key) credentials?**

* **Are you able to manually subscribe/publish to the local Watson IoT Platform MQTT broker (running in the core-iot containers on your Edge Node)?**

* **Are your user-defined containers emitting error messages to the log?**



