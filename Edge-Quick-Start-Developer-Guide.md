# Edge Quick Start Developer Guide

This Quick Start Guide provides a concise description of the process for getting an Edge Node up and running by walking through the deployment of some example Workload code.

Please note that a more technically detailed "Developer Guide" is available here:
* [https://github.com/open-horizon/examples/wiki/Edge-Developer-Guide](https://github.com/open-horizon/examples/wiki/Edge-Developer-Guide)

Additional information is available, and questions may be asked, in our forum, at:
* [https://discourse.bluehorizon.network/](https://discourse.bluehorizon.network/)

The Edge is based upon the open source Horizon project:
* [https://github.com/open-horizon](https://github.com/open-horizon)

There are therefore several references to Horizon, and the "hzn" Linux shell command in this document.

Let's get started...

## Setup Your Organization in the Watson IoT Platform
* Visit the IBM Watson IoT Platform pages and create an IBM cloud account and sign in
  * [https://console.bluemix.net/](https://console.bluemix.net/)
* Provision a Watson Internet of Things instance
  * click "Create resource"
  * on the left, under the Platform Category, click "Internet of Things"
  * click "Internet of Things Platform"
  * for now you must select "US South" as the region
  * click Create
* Start your Internet of Things Platform instance:
  * click Launch to start the instance
  * Save your 6-character organization name. You can find it as the prefix of the web page's domain name, or at the top right in the ID field.
* Enable the beta Edge features in your IoT Platform instance:
  * on the left, hover over the gear and click Settings
  * click "Experimental Features"
  * activate the Experimental Features by clicking the slider
  * scroll to the bottom, click the small gear icon on the far right
  * click the "Edge Preview Mode" slider
* Create a Gateway Type and instance:
  * hover over the device icon and click Devices
  * click the "Device Types" tab
  * click Add Device Type
  * click Gateway
  * click "Edge Capabilities" slider
  * enter a name for your new IoT Gateway Type and save it somewhere
  * click next and then click done
  * click the Browse tab
  * click Add Device
  * select the Gateway Type you just created
  * enter a device ID for your Edge node device and save it somewhere
  * click next and next again
  * enter an authentication token and save it somewhere
  * click next and click done
* Create an API key so that the Edge node can access your Internet of Things Platform instance:
  * hover over the compass icon and select Apps
  * click "Generate API Key"
  * select Standard Application
  * save the API Key and Authentication Token somewhere
  * click Generate
* When finished, you should have the following information recorded:
  * An IBM cloud account name and password
  * Organization ID (6 characters). You can find it as the prefix of the web page's domain name, or at top right in the ID field.
  * A Gateway Type name
  * A Gateway instance ID, and its associated authentication token
  * An API Key name, and its associated authentication token

## Prepare Your Edge Node
* Install a recent Debian Linux variant on your Edge Node (e.g., ubuntu 16.04, which is used for the instructions below)
* Open a Linux shell with root privileges on your Edge Node (e.g., on the console, or over ssh)
```bash
sudo -s
```
* Ensure that you have the current docker version installed (since many distros are set up to run much older docker versions):
```bash
curl -fsSL get.docker.com | sh
```
* Configure the *apt* manager by adding the bluehorizon repo to /etc/apt/sources.list.d:
```bash
wget -qO - http://pkg.bluehorizon.network/bluehorizon.network-public.key | apt-key add -
aptrepo=updates
# aptrepo=testing    # or use this for the latest, development version
cat <<EOF > /etc/apt/sources.list.d/bluehorizon.list
deb [arch=$(dpkg --print-architecture)] http://pkg.bluehorizon.network/linux/ubuntu xenial-$aptrepo main
deb-src [arch=$(dpkg --print-architecture)] http://pkg.bluehorizon.network/linux/ubuntu xenial-$aptrepo main
EOF
```
* Install the horizon packages (and optionally the mosquitto-clients package for testing):
```bash
apt update && apt install -y horizon-wiotp mosquitto-clients curl wget gettext make git
```
* Make sure the horizon package version shown at the bottom of the above step is "2.15.2" or later

For the rest of the guide you will not require root privileges, so you may optionally exit now from the root privileged shell you created above

* The remaining commands shown in this document expect you to have the following set of environment variables set in your Linux shell environment.  Begin by putting this content into a file, then replace the placeholder variable values below with values appropriate for your situation (e.g., look for values containing "my" or for comments on appropriate values below).  Then source this file (e.g., "source myfile"):

```bash
# These values contain the credentials you created earlier in the Watson IoT Platform web GUI
export WIOTP_ORG_ID=myorg
export WIOTP_GW_TYPE=mygwtype
export WIOTP_GW_ID=mygwinstance
export WIOTP_GW_TOKEN='mygwinstancetoken'
export WIOTP_API_KEY='a-myapikeyrandomchars'
export WIOTP_API_TOKEN='myapikeytoken'

# There is no need for you to edit these variables
export HZN_ORG_ID="$WIOTP_ORG_ID"
export HZN_EXCHANGE_API_AUTH="$WIOTP_API_KEY:$WIOTP_API_TOKEN"
export HZN_EXCHANGE_USER_AUTH="$HZN_EXCHANGE_API_AUTH"

# This variable must be set appropriately for your specific Edge Node
export ARCH2=amd64   # or arm for Raspberry Pi, or arm64 for TX2

# There is no need for you to edit this variable
export HZN_DEVICE_ID="g@${WIOTP_GW_TYPE}@$WIOTP_GW_ID"
```

## Verify Your Gateway Credentials and Access

List your gateway type and instance:
```bash
hzn wiotp device list $WIOTP_GW_TYPE $WIOTP_GW_ID | jq .
```

Use the mosquitto-clients package to verify your credentials by opening two Linux shells and subscribing to the IBM Watson IoT Platform MQTT message broker in one shell, and publishing a message to that broker in the other (which you should see in the subscribed shell).
* In the first shell, subscribe:
```bash
mosquitto_sub -v -h $WIOTP_ORG_ID.messaging.internetofthings.ibmcloud.com -p 8883 -i "a:$WIOTP_ORG_ID:myappid" -u "$WIOTP_API_KEY" -P "$WIOTP_API_TOKEN" --capath /etc/ssl/certs -t iot-2/type/$WIOTP_GW_TYPE/id/$WIOTP_GW_ID/evt/status/fmt/json
```
* In the other shell, set the same environment variables you set above, and then publish a message:
```bash
mosquitto_pub -h $WIOTP_ORG_ID.messaging.internetofthings.ibmcloud.com -p 8883 -i "g:$WIOTP_ORG_ID:$WIOTP_GW_TYPE:$WIOTP_GW_ID" -u "use-token-auth" -P "$WIOTP_GW_TOKEN" --capath /etc/ssl/certs -t iot-2/type/$WIOTP_GW_TYPE/id/$WIOTP_GW_ID/evt/status/fmt/json -m '{"message": "Hello, world."}'
```
You should see the "Hello, world." message appear in the output of the first shell

## Augment the Edge Node Deployment Pattern

This quick start process will add an example workload to your Edge node in order to provide an end to end demonstration of the platform.
The example workload gathers CPU usage statistics from your Edge node and publishes those statistics to your Watson IoT Platform.
Therefore, the following steps add the CPU usage workload and its required microservice to your Watson IoT Platform.

* Clone the openhorizon examples project which contains files that you will need during the following steps:
```bash
cd ~
git clone https://github.com/open-horizon/examples.git
```
* Temporarily set the Horizon Exchange URL
```bash
export HZN_EXCHANGE_URL="https://$WIOTP_ORG_ID.internetofthings.ibmcloud.com/api/v0002/edgenode/"
```
* Add the "cpu" microservice to your platform:
```bash
hzn exchange microservice publish -o $WIOTP_ORG_ID -f ~/examples/edge/services/cpu_percent/quickstart/cpu-template-$ARCH2.json
```
* Verify that the "cpu" microservice was added to your platform:
```bash
hzn exchange microservice list | jq .
```

* Configure the CPU usage workload definition file using your environment variables:
```bash
envsubst < ~/examples/edge/wiotp/cpu2wiotp/quickstart/cpu2wiotp-template-$ARCH2.json > ~/cpu2wiotp-definition.json
```
* Add the "cpu2wiotp" workload to your platform:
```bash
hzn exchange workload publish -o $WIOTP_ORG_ID -f ~/cpu2wiotp-definition.json
```
* Verify that the "cpu2wiotp" workload was added to your platform:
```bash
hzn exchange workload list | jq .
```

The Edge system deploys Patterns of code onto WIoTP Edge Node gateways.
The deployment Pattern used for a particular gateway has the same name as its Gateway Type.
Here you will update the deployment Pattern for your Gateway Type so that it includes the prebuilt example CPU Usage Workload that we just added to your platform.
That is, you will "insert" this Workload into the Pattern for your Gateway Type so that the Workload will be deployed onto your Edge Node.

* Configure the json file using your environment variables:
```bash
envsubst < ~/examples/edge/wiotp/cpu2wiotp/quickstart/pattern/insert-cpu2wiotp-template.json > ~/insert-cpu2wiotp.json
```
* Add the CPU usage Workload to the Pattern for your Gateway Type:
```bash
hzn exchange pattern insertworkload -o $WIOTP_ORG_ID -f ~/insert-cpu2wiotp.json $WIOTP_GW_TYPE
```
* Verify that the CPU usage Workload was inserted into the Pattern for your Gateway Type:
```bash
hzn exchange pattern list -o $WIOTP_ORG_ID $WIOTP_GW_TYPE | jq .
```

## Configure the local Watson IoT Platform agent

The following steps augment the default Edge node configuration in order to include the example CPU usage workload.
* Unset the Horizon Exchange URL
```bash
unset HZN_EXCHANGE_URL
```
* Augment the registration input file with your environment variables and then replace the default registration input file.
```bash
envsubst < ~/examples/edge/wiotp/cpu2wiotp/quickstart/hznEdgeCoreIoTInput.json.template > /etc/wiotp-edge/hznEdgeCoreIoTInput.json.template
```

The following steps configure the Watson IoT Platform agent that is running on your Edge Node:
* Configure the local Watson IoT Platform agent:
```bash
wiotp_agent_setup --org $WIOTP_ORG_ID --deviceType $WIOTP_GW_TYPE --deviceId $WIOTP_GW_ID --deviceToken "$WIOTP_GW_TOKEN" -cn 'edge-connector' --cloudDisableCertCheck true
```
* Confirm that configuration was successful:
```bash
hzn node list | jq .configstate.state     # should show the state of "configured"
```
* Give your gateway access to send MQTT messages via the local IoT-Core edge-connector:
```bash
wiotp_gwrlac_grp_add_device $WIOTP_ORG_ID "$WIOTP_API_KEY" "$WIOTP_API_TOKEN" $WIOTP_GW_TYPE $WIOTP_GW_ID $WIOTP_GW_TYPE $WIOTP_GW_ID
```

## Verify that workloads are starting
After a short while, usually within just a minute or two (but rarely it could take up to 10 minutes) the AgBots in the IBM Cloud will discover your Edge Node and offer to establish a formal agreement to collaborate.  If your Edge Node accepts the offer an agreement will be formed.
* Verify that 2 agreements were made for the "core-iot workload" and the CPU usage example "cpu2wiotp".  Each agreement in the output should indicate an "agreement_finalized_time" and eventually an "agreement_execution_start_time".
```bash
hzn agreement list | jq . 
```
* Optionally, list the microservices that are registered on your Edge Node to confirm that the software deployment is correct.
The "edge-core-iot-microservice" should be in this list since it is part of the implementation of the Watson IoT Platform agent.
Also the "cpu" microservice should be in the list since it is required by the CPU usage Workload.
```bash
hzn service registered | jq .
```
* Also verify that all of the expected docker containers are running. You should see six containers running:
  * Four containers for the core-iot Workload, and
  * Two containers for the example "cpu2wiotp" Workload that sends data from the CPU Microservice to the Watson IoT Platform
```
docker ps
```
* If an agreement doesn't appear for either of the workloads, make sure it is not a problem with the Horizon agent verifying the Workload signature.
```bash
grep 'Error verifying deployment signature' /var/log/syslog
```
* Note that after an agreement ends it is archived.  You can inspect archived agreements with the command below and see when and why the agreement ended:
```bash
hzn agreement list -r | jq .  # see agreement_terminated_time, terminated_description
```

## Observe the CPU usage workload running
* Within a few minutes after all the docker containers are started, you should be able to verify that your Workload is sending data to the Watson IoT Platform in one of two ways:
  * Return to the Watson IoT Platform web pages (in Devices, select your Gateway instance, and scroll down to view events). You should see small JSON MQTT messages sent to your gateway object in the WIoTP cloud like: `{"cpu":1.49}`
  * Or, use the mosquitto_sub command previously shown in this guide
To subscribe to the CPU usage messages, make sure you run this command in a shell that has set the environment variables mentioned earlier in this guide:
```bash
mosquitto_sub -v -h $WIOTP_ORG_ID.messaging.internetofthings.ibmcloud.com -p 8883 -i "a:$WIOTP_ORG_ID:myappid" -u "$WIOTP_API_KEY" -P "$WIOTP_API_TOKEN" --capath /etc/ssl/certs -t iot-2/type/$WIOTP_GW_TYPE/id/$WIOTP_GW_ID/evt/status/fmt/json
```
You should see the "Hello, world." message appear in the output of the shell.

* If you don't see MQTT messages coming from your Edge node, look at the CPU usage Workload log messages for errors:
```bash
grep '_cpu2wiotp\[' /var/log/syslog
```

## Developing your own Workloads and Microservices
See the [Edge Developer Guide](Edge-Developer-Guide) for instructions on how to develop, test and deploy your own workloads and microservices.

## What To Do When Things Go Wrong
A list of known issues is maintained, here:
* [https://github.com/open-horizon/examples/wiki/Known-Issues-With-Edge-and-IoT-Core-Components](https://github.com/open-horizon/examples/wiki/Known-Issues-With-Edge-and-IoT-Core-Components)

You may wish to explore the "hzn" command, a powerful tool for debugging this system:
* Online help is available within hzn:
```bash
hzn --help
```
* Help is also available for all of the sub commands in hzn, simply add "--help" after any command to get details:
```bash
hzn exchange pattern insertworkload --help
```
Docker commands are also useful for observing the operation of the system on edge nodes.  You can use the "docker ps" command to find the identifiers of the running containers then use "docker inspect" to get detailed information, such as the docker virtual private networks their virtual interfaces are connected to, their IP addresses on those networks, etc.
* E.g.:
```
docker ps
docker inspect ...
```
The Edge system code relies heavily on REST APIs and as a consequence, the popular Linux "curl" command can also be a powerful tool for debugging.  In fact most of the functionality of the hzn command is implemented by invoking REST APIs from the Horizon Exchange in the cloud, or the local Horizon Agent on the Edge Node.  Often you can run an hzn command with the "-v" (verbose) argument to see the REST API methods being used behind the scenes for the command, and their results.  You can then use this information to directly interact with the APIs using curl:
* Example "verbose" output from hzn:
```
[verbose] GET http://localhost/status
[verbose] HTTP code: 200
[verbose] GET https://...ibmcloud.com/api/v0002/edge/orgs/.../patterns
[verbose] HTTP code: 403
```
You are encouraged to join the discussion on the Horizon forum at the link below where you may find answers to frequently asked questions, and ask questions of your own:
* [http://discourse.bluehorizon.network/](http://discourse.bluehorizon.network/)

