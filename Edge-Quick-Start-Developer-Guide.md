# Edge Quick Start Developer Guide

This Developer Guide provides a concise description of the process for developing. testing and deploying user-developed code in the Edge environment by walking through the deployment of some example code.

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
  * click `Create resource`
  * on the left, under the `Platform` category, click `Internet of Things`
  * click `Internet of Things Platform`
  * for now you must select `US South` as the region
  * click Create
* Start your Internet of Things Platform instance:
  * click `Launch` to start the instance
  * Save your 6-character organization name. You can find it as the prefix of the web page's domain name, or at the top right in the ID field.
* Enable the beta Edge features in your IoT Platform instance:
  * on the left, hover over the gear and click `SETTINGS`
  * click `Experimental Features`
  * enable `Activate Experimental Features`
  * scroll all the way to the bottom, click the small gear icon on the far right
  * enable `Edge Preview Mode`
* Create a Gateway Type and instance:
  * on the left, hover over the device icon and click `DEVICES`
  * click the `Device Types` tab
  * click `Add Device Type`
  * click `Gateway`
  * enable `Edge Capabilities` for this gateway type
  * enter a name for your new IoT Gateway Type
  * click `Next` and then click `Done`
  * click the `Browse` tab
  * click `Add Device`
  * select the gateway type you just created (it may be pre-selected)
  * enter a device ID for your edge node device
  * click `Next` and `Next` again
  * enter an authentication token and record it somewhere
  * click `Next` and click `Done`
* Create an API key so that the Edge node can access your Internet of Things Platform instance:
  * on the left, hover over the compass icon and click `APPS`
  * click `Generate API Key`
  * select Standard Application (should be pre-selected)
  * record the API Key and Authentication Token somewhere
  * click Generate
* When finished, you should have the following information recorded:
  * An IBM cloud account name and password
  * Organization ID (6 characters).
  * A Gateway Type name
  * A Gateway instance ID, and its associated authentication token
  * An API Key name, and its associated authentication token

## Prepare Your Edge Node
* Install a recent Debian Linux variant on your Edge Node (e.g., ubuntu 16.04, which is used for the instructions below)
* Open a Linux shell with root privileges on your Edge Node (e.g., on the console, or over ssh)
```
sudo -s
```
* Ensure that you have the current docker version installed (since many distros are set up to run much older docker versions):
```
curl -fsSL get.docker.com | sh
```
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
* Install the horizon packages (and optionally the mosquitto-clients package for testing):
```
apt update && apt install -y horizon-wiotp mosquitto-clients curl wget gettext make
```
* Make sure the horizon package version shown at the bottom of the above step is "2.13.15" or later

For the rest of the guide you will not require root privileges, so you may optionally exit now from the root privileged shell you created above

* The remaining commands shown in this document expect you to have the following set of environment variables set in your Linux shell environment.  Begin by putting this content into a file, then replace the placeholder variable values below with values appropriate for your situation (e.g., look for values containing "my" or for comments on appropriate values below).  Then source this file (e.g., "source myfile"):
```
# These first two are used for internal testing only -- please leave them empty
export WIOTP_TEST_ENV=''
export WIOTP_TEST_ENV2=''

# These values contain the credentials you created earlier in the Watson IoT Platform web GUI
export WIOTP_ORG_ID=myorg
export WIOTP_GW_TYPE=mygwtype
export WIOTP_GW_ID=mygwinstance
export WIOTP_GW_TOKEN='mygwinstancetoken'
export WIOTP_API_KEY='a-myapikeyrandomchars'
export WIOTP_API_TOKEN='myapikeytoken'

# This variable must be set appropriately for your specific Edge Node
export ARCH2=amd64   # or arm for Raspberry Pi, or arm64 for TX2

# Specify the docker registry prefix for "docker pull" commands
# If you are using Docker Hub, this is simply your Docker Hub user name
export DOCKER_HUB_ID=mydockerhubuser

# Freely edit the variables below for software version management as you change the example code
export CPU_VERSION=1.2.2
export CPU2WIOTP_VERSION=1.1.8

# There is no need for you to edit this variable
export HZN_DEVICE_ID="g@${WIOTP_GW_TYPE}@$WIOTP_GW_ID"
```
## Verify Your Gateway Credentials and Access

List your gateway type and instance:
```
hzn wiotp -o $WIOTP_ORG_ID -A "$WIOTP_API_KEY:$WIOTP_API_TOKEN" type list | jq .
hzn wiotp -o $WIOTP_ORG_ID -A "$WIOTP_API_KEY:$WIOTP_API_TOKEN" type list $WIOTP_GW_TYPE | jq .
hzn wiotp -o $WIOTP_ORG_ID -A "$WIOTP_API_KEY:$WIOTP_API_TOKEN" device list $WIOTP_GW_TYPE | jq .
hzn wiotp -o $WIOTP_ORG_ID -A "$WIOTP_API_KEY:$WIOTP_API_TOKEN" device list $WIOTP_GW_TYPE $WIOTP_GW_ID | jq .
``` 

Use the mosquitto-clients package to verify your credentials by opening two Linux shells and subscribing to the IBM Watson IoT Platform MQTT message broker in one shell, and publishing a message to that broker in the other (which you should see in the subscribed shell).
* In the first shell, subscribe:
```
mosquitto_sub -v -h $WIOTP_ORG_ID.messaging$WIOTP_TEST_ENV.internetofthings.ibmcloud.com -p 8883 -i "a:$WIOTP_ORG_ID:myappid" -u "$WIOTP_API_KEY" -P "$WIOTP_API_TOKEN" --capath /etc/ssl/certs -t iot-2/type/$WIOTP_GW_TYPE/id/$WIOTP_GW_ID/evt/status/fmt/json
```
* In the other shell, publish
```
mosquitto_pub -h $WIOTP_ORG_ID.messaging$WIOTP_TEST_ENV.internetofthings.ibmcloud.com -p 8883 -i "g:$WIOTP_ORG_ID:$WIOTP_GW_TYPE:$WIOTP_GW_ID" -u "use-token-auth" -P "$WIOTP_GW_TOKEN" --capath /etc/ssl/certs -t iot-2/type/$WIOTP_GW_TYPE/id/$WIOTP_GW_ID/evt/status/fmt/json -m '{"message": "Hello, world."}'
```
* You should see the "Hello, world." message appear in the output of the first shell

## Register Your Edge Node
Now register your node onto the Edge system and verify that it is connected properly before proceeding to develop and publish your code.
* **If you have run thru this document before** on this machine, do this to clean up:
```
hzn exchange -o $WIOTP_ORG_ID -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" pattern removeworkload $WIOTP_GW_TYPE $WIOTP_ORG_ID https://internetofthings.ibmcloud.com/workloads/cpu2wiotp $ARCH2
sudo cp /etc/wiotp-edge/hznEdgeCoreIoTInput.json.template.orig /etc/wiotp-edge/hznEdgeCoreIoTInput.json.template
hzn unregister -f
```
* Register the node and start the local Watson IoT Platform agent:
```
wiotp_agent_setup --org $WIOTP_ORG_ID --deviceType $WIOTP_GW_TYPE --deviceId $WIOTP_GW_ID --deviceToken "$WIOTP_GW_TOKEN" -cn 'edge-connector' --cloudDisableCertCheck true
```
* Confirm that registration was successful:
```
hzn node list | jq .configstate.state     # should show the state of "configured"
```
After a short while, usually within just a minute or two (but rarely it could take up to 10 minutes) the AgBots in the IBM Cloud will discover your Edge Node and offer to establish a formal agreement to collaborate.  If your Edge Node accepts the offer an agreement will be formed.
* Verify that an agreement was made for the "core-iot workload".  The output should indicate an "agreement_finalized_time" and eventually an "agreement_execution_start_time" should also be populated.
```
hzn agreement list | jq . 
```
* Optionally, list the microservices that are registered on your Edge Node to confirm things are as expected.  Note that the "edge-core-iot-microservice" should be in this list since it is part of the implementation of the Watson IoT Platform agent:
```
hzn service registered | jq .
```
* Eventually the 4 docker containers that comprise the Watson IoT Platform agent should be running.  You can verify this with:
```
docker ps
```
* Note that after an agreement ends it is archived.  You can inspect archived agreements with the command below and see when and why the agreement ended:
```
hzn agreement list -r | jq .  # see agreement_terminated_time, terminated_description
```
* Manually verify that the gateway can send data to the cloud via the local IoT-Core edge connector (first start the mosquitto_sub command from the previous section in another shell):
```
wiotp_gwrlac_grp_add_device $WIOTP_ORG_ID "$WIOTP_API_KEY" "$WIOTP_API_TOKEN" $WIOTP_GW_TYPE $WIOTP_GW_ID $WIOTP_GW_TYPE $WIOTP_GW_ID

mosquitto_pub -h localhost -p 8883 -i "g:$WIOTP_ORG_ID:$WIOTP_GW_TYPE:$WIOTP_GW_ID" -u "use-token-auth" -P "$WIOTP_GW_TOKEN" --cafile /var/wiotp-edge/persist/dc/ca/ca.pem -t iot-2/type/$WIOTP_GW_TYPE/id/$WIOTP_GW_ID/evt/status/fmt/json -m '{"message": "Hello from the edge"}' -d
```

## Develop and Publish Your Code
Begin by building and testing your code in one or more docker containers.  When you are ready, push them to docker hub, or a private docker registry, and publish them to the IBM Exchange.  Note that in order to publish your containers you will need to cryptographically sign them as shown below.
In Edge terminology, your code is a "Workload" that will run on Edge Nodes.  Your Workload may also use and require one or more "Microservices" (perhaps developed by IBM, or coded by you or third parties).  Microservices typically run with elevated privileges so they can access hardware or operating system resources.  For more information, see the [https://github.com/open-horizon/examples/wiki/Edge-Developer-Guide](https://github.com/open-horizon/examples/wiki/Edge-Developer-Guide),
Note that simple example code (<100 lines) for a Microservice that monitors CPU load percentage and makes it available to Workloads through a REST API, and simple example code for a Workload that consumes that Microservice and publishes its data to the Watson IoT Platform is available here:
[https://github.com/open-horizon/examples](https://github.com/open-horizon/examples)
* Build and test your code using docker containers (using any language, any set of libraries, any Linux distro, inside your docker containers).  If you want to use the "example" repo above, and:
```
cd ~
git clone https://github.com/open-horizon/examples.git
cd ~/examples/edge/services/cpu_percent
VERSION=$CPU_VERSION make          # build the CPU microservice
cd ~/examples/edge/wiotp/cpu2wiotp
VERSION=$CPU2WIOTP_VERSION make          # build the example workload
```
* Login, then build, tag and push the example images to your account on docker hub, using the version numbers in the environment.  E.g.:
```
docker login --username=$DOCKER_HUB_ID
docker tag example_ms_${ARCH2}_cpu:$CPU_VERSION $DOCKER_HUB_ID/example_ms_${ARCH2}_cpu:$CPU_VERSION
docker tag example_wl_${ARCH2}_cpu2wiotp:$CPU2WIOTP_VERSION $DOCKER_HUB_ID/example_wl_${ARCH2}_cpu2wiotp:$CPU2WIOTP_VERSION
docker push $DOCKER_HUB_ID/example_ms_${ARCH2}_cpu:$CPU_VERSION
docker push $DOCKER_HUB_ID/example_wl_${ARCH2}_cpu2wiotp:$CPU2WIOTP_VERSION

```
To sign your containers you will need a signing key, and some small JSON files to describe each container:
* Create an asymmetric self-signing key and import it into the local Horizon agent:
```
cd ~
hzn key create 'Your Company Name' 'you@yourcompany.com' -l 2048 --import
hzn key list
export PRIVATE_KEY_FILE=$HOME/xxx-private.key   # set to the key that was created
export PUBLIC_KEY_FILE=$HOME/xxx-public.pem   # set to the key that was created
```
* The above step will create two files in the current directory with names ending in "-private.key" and "-public.pem".  The private key file will be used in the sign-and-publish steps below, and the public key file may be used to verify your containers after signing them.

### Microservices (Optional)
* If you have developed a Microservice, create a json Microservice definition file.  If you pulled the example code, the command below will generate an appropriate file from your environment variables:
```
envsubst < ~/examples/edge/services/cpu_percent/horizon/cpu-template.json > ~/ms_def.json
```
* Publish your Microservice (using your manually edited, or generated, definition file):
```
hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" microservice publish -o $WIOTP_ORG_ID -k $PRIVATE_KEY_FILE -f ~/ms_def.json
```
* Verify that your Microservice was published:
```
hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" microservice list -o $WIOTP_ORG_ID | jq .
```
* Verify the signature of your Microservice:
```
hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" microservice verify -o $WIOTP_ORG_ID -k $PUBLIC_KEY_FILE internetofthings.ibmcloud.com-microservices-cpu_${CPU_VERSION}_${ARCH2}
```
### Workload (Required)
* Create a json Workload definition file.  If you pulled the example code, the command below will generate an appropriate file from your environment variables:
```
envsubst < ~/examples/edge/wiotp/cpu2wiotp/horizon/cpu2wiotp-template.json > ~/wl_def.json
```
* Publish your Workload (using your manually edited, or generated, definition file):
```
hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" workload publish -o $WIOTP_ORG_ID -k $PRIVATE_KEY_FILE -f ~/wl_def.json
```
* Verify that your Workload was published:
```
hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" workload list -o $WIOTP_ORG_ID | jq .
```
Verify the signature of your Workload:
```
hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" workload verify -o $WIOTP_ORG_ID -k $PUBLIC_KEY_FILE internetofthings.ibmcloud.com-workloads-cpu2wiotp_${CPU2WIOTP_VERSION}_${ARCH2}
```
## Set up the Deployment Pattern for Your Code
The Edge system deploys Patterns of code onto WIoTP gateways. The deployment pattern used for a particular gateway is the pattern with the same name as its gateway type.  Here you will update the already existing deployment Pattern for your Gateway Type so that it includes the workload you just built.  That is, you will "insert" your Workload into the Pattern for your Gateway type.
* Create json to add your Workload to the pattern for your Gateway type.  If you pulled the example code, the command below will generate an appropriate file from your environment variables:
```
envsubst < ~/examples/edge/wiotp/cpu2wiotp/horizon/pattern/insert-cpu2wiotp-template.json > ~/pi_def.json
```
* Add your Workload into the Pattern for your Gateway type:
```
hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" pattern insertworkload -o $WIOTP_ORG_ID -k $PRIVATE_KEY_FILE -f ~/pi_def.json $WIOTP_GW_TYPE
```
* Verify that your Workload was inserted into the Pattern for your Gateway type:
```
hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" pattern list -o $WIOTP_ORG_ID $WIOTP_GW_TYPE | jq .
```

## Re-register Your Node With The Updated Pattern
Now that your Workload is part of the deployment Pattern for your Gateway type, you need to unregister your Edge Node, then register it again with this same deployment pattern.  As part of the re-registration, you will give your new Workload the configuration variables if needs from the edge node owner (if any).

* Add to the existing a Pattern input file.  This file is found at, "/etc/wiotp-edge/hznEdgeCoreIoTInput.json.template".  Begin by saving the original somewhere safe in case you need to redo this step.
```
sudo cp /etc/wiotp-edge/hznEdgeCoreIoTInput.json.template /etc/wiotp-edge/hznEdgeCoreIoTInput.json.template.orig
```
* If you pulled the example code, the command below will generate an appropriate Pattern input file from your environment variables:
```
envsubst < ~/examples/edge/wiotp/cpu2wiotp/horizon/pattern/hznEdgeCoreIoTInput.json.template > /etc/wiotp-edge/hznEdgeCoreIoTInput.json.template
```
* Unregister your Edge Node:
```
hzn unregister -f
```
* Re-register your Edge Node with the updated pattern and your edited input file:
```
wiotp_agent_setup --org $WIOTP_ORG_ID --deviceType $WIOTP_GW_TYPE --deviceId $WIOTP_GW_ID --deviceToken "$WIOTP_GW_TOKEN" -cn 'edge-connector' --cloudDisableCertCheck true
```
* Give your gateway access to send MQTT messages via the local IoT-Core edge-connector:
```
wiotp_gwrlac_grp_add_device $WIOTP_ORG_ID "$WIOTP_API_KEY" "$WIOTP_API_TOKEN" $WIOTP_GW_TYPE $WIOTP_GW_ID $WIOTP_GW_TYPE $WIOTP_GW_ID
```
* As done in the previous registration section, verify that agreements are finalized.
* Note that you should see two agreements finalized:
  * One for the core-iot Workload, and
  * One for your Workload that you just added to the Pattern.
* Also verify that all of the expected docker containers are running.
* Note that you should see six containers running if you published the example code:
  * Four containers for the core-iot Workload, and
  * Two containers for the example Workload that sends data from the CPU Microservice to the Watson IoT Platform
* If an agreement doesn't appear for your workload, make sure it is not a problem with the Horizon agent verifying the signature of your workload definition. If it is, you probably didn't import you signing public key to the Horizon agent.
```
grep 'Error verifying deployment signature' /var/log/syslog
```
* At this point you should be able to verify that your Workload is sending to the Watson IoT Platform in one of two ways:
  * Return to the Watson IoT Platform web pages (in Devices, select your Gateway instance, and scroll down to view events), or
  * Use the mosquitto_sub command previously shown in this guide
* **If you are using the example cpu2wiotp workload, you should see small JSON MQTT messages sent to your gateway object in the WIoTP cloud like: `{"cpu":1.49}`**
* If you don't see MQTT messages coming from your edge node, look at the cpu2wiotp log messages for errors:
```
grep '_cpu2wiotp\[' /var/log/syslog
```

## Configuring other nodes to run this deployment Pattern

The process above had you register your development machine as a Horizon Edge Node, with an "empty" pattern containing only the Watson IoT Platform's "core-iot" containers.  Then after developing the example code, and inserting it into this pattern, you had to re-register your Edge Node to pick up the modified pattern.  This is not the typical workflow for Edge Node deployment.  This workflow was used here to help you more completely understand what is going on, and so that you could verify the various software components in isolation as much as possible as you went through the process.

Now let's look at the more typical workflow for setting up your software deployment Pattern on *other* nodes after you have done all the development work and deployment Pattern and all of its associated Microservices and Workloads appropriately pushed, signed and published.  This process is much simpler and involves only these steps on each Edge Node:

1. Installing the debian-based Linux operating system of your choice (as instructed earlier in this document)
1. Installing the Horizon packages (as shown earlier in this document)
1. Importing your public key (so the Horizon Agent can verify everything you have signed), e.g.: ```hzn key import --public-key-file="MyCompany-123456-public.pem"```
1. Setting up the input json file appropriately with any individualized configuration for your deployment Pattern for this specific Edge Node (i.e., the /etc/wiotp-edge/hznEdgeCoreIoTInput.json.template file update, as shown earlier in this document)
1. Registering the Edge Node and assigning this Pattern the "wiotp_agent_setup" program (as shown above)
1. And, for now (but this step will soon be unnecessary) enabling your device to communicate with the local MQTT broker, using "wiotp_gwrlac_grp_add_device" (as shown above).

## Updating Your Workload Code
In order to update your Workload code, you simply edit, build, and test your code, docker push the container image to docker hub, edit the definition json files to reflect the new container tags, and then publish.  After that, everything is automatic.  The AgBots will detect the code change and tell all the agents on all Edge Nodes registered to that Gateway type and Pattern to update their code.  The agents on the Edge Nodes will pull the container images, verify their signatures, install, configure and run them.
Once the files are ready, just two simple steps are required for the developer, on their development machine:
* Sign and publish the updated Workload container:
```
hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" workload publish -o $WIOTP_ORG_ID -k $PRIVATE_KEY_FILE -f ~/wl_def.json
```
* Insert the updated Workload container into the Pattern for this Gateway type:
```
hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_TOKEN" pattern insertworkload -o $WIOTP_ORG_ID -k $PRIVATE_KEY_FILE -f ~/pi_def.json $WIOTP_GW_TYPE
```
* The Horizon agbot (agreement bot) will see the updated pattern and and make a new agreement with your edge node to deploy the updated workload automatically. (No need to re-register.) Only the agreement for your workload will be renegotiated, the IoT-Core workload/microservice will keep running.
* As done in previous sections, login to one of your Edge Nodes to verify that agreements are being finalized, and that the appropriate containers are being run.

## What To Do When Things Go Wrong
A list of known issues is maintained, here:
* [https://github.com/open-horizon/examples/wiki/Known-Issues-With-Edge-and-IoT-Core-Components](https://github.com/open-horizon/examples/wiki/Known-Issues-With-Edge-and-IoT-Core-Components)

You may wish to explore the "hzn" command, a powerful tool for debugging this system:
* Online help is available within hzn:
```
hzn --help
```
* Help is also available for all of the sub commands in hzn, simply add "--help" after any command to get details:
```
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

