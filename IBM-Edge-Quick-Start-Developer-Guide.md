# IBM Edge Quick Start Developer Guide
This shows the end-to-end steps (with very little explanation) of how to deploy some example user-developed code in the IBM Edge environment, and use its store-and-forward mqtt broker. If you run into difficulties with any of these steps, please consult the [IBM Edge Developer Guide](http://google.com), or ask for help in the IBM Edge forum at [https://discourse.bluehorizon.network/](https://discourse.bluehorizon.network/) .
Note that the IBM Edge is based upon the open source Horizon project ([https://github.com/open-horizon](https://github.com/open-horizon)) which explains the references to Horizon, and the "hzn" Linux shell command that you will find in few places below.
## Setup Your Organization in the Watson IoT Platform
* Visit the IBM Watson IoT Platform pages and create an IBM cloud account and sign in
* Provision an Internet of Things instance (Organization), save its 6-character name
* Under the Devices in the left menu:
* * Create a new "Gateway" device type, with "Edge Capabilities" turned on
* * Create a new instance (id) of this Gateway type, be sure to save its token
* Under Apps in the left menu:
* * Create an "API Key" with "Standard Application" access, save its token
* When finished, you should have the following information recorded:
* * An IBM cloud account name and password
* * Organization ID (6 characters, URL prefix and also always at top right)
* * A Gateway Type name
* * A Gateway instance ID, and its associated token
* * An API Key name, and its associated token
## Prepare Your Edge Node
* Open a Linux shell on your Edge Node (e.g., on the console, or over ssh)
* Add the bluehorizon apt repo to /etc/apt/sources.list.d:
```
wget -qO - http://pkg.bluehorizon.network/bluehorizon.network-public.key | apt-key add -
cat <<EOF > /etc/apt/sources.list.d/bluehorizon.list
deb [arch=$(dpkg --print-architecture)] http://pkg.bluehorizon.network/linux/ubuntu xenial-updates main
deb-src [arch=$(dpkg --print-architecture)] http://pkg.bluehorizon.network/linux/ubuntu xenial-updates main
EOF
```
* Add the docker apt repo to ensure you are using a recent docker version:
```
wget -qO- https://download.docker.com/linux/ubuntu/gpg| apt-key add - && add-apt-repository "deb [arch=$(dpkg --print-architecture)] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```
* Install the horizon packages (and optionally the mosquitto-clients package for testing):
```
apt update && apt install horizon-wiotp mosquitto-clients
```
* NOTE: you will need to define the shell environment variables shown below (replacing the "my" strings with your own values) in any shells you use to run the commands in this doc.  It is recommended you save these commands in a file you can run in your shells.  Here is a file for bash shells, where you will use "." to run it (e.g., ". file"):
```
export WIOTP_ORG_ID=myorg
export WIOTP_GW_TYPE=mygwtype
export WIOTP_GW_ID=mygwinstance
export WIOTP_GW_TOKEN='mygwinstancetoken'
export WIOTP_API_KEY='a-myapikeyrandomchars'
export WIOTP_API_AUTH_TOKEN='myapikeyauthtoken'
export WIOTP_EDGE_MQTT_IP=<LAN-address-of-your-edge-node>
export WIOTP_PEM_FILE=~/messaging.pem
copts='-sS -w %{http_code}'
contentJson='Content-Type:application/json'
export HZN_DEVICE_ID="g@${WIOTP_GW_TYPE}@$WIOTP_GW_ID"
export HORIZON_EXCHANGE_URL_BASE="https://$WIOTP_ORG_ID$WIOTP_TEST_ENV.internetofthings.ibmcloud.com/api/v0002/edgenode"
```
## Verify Your Gateway Credentials
Optionally you can use the mosquitto-clients package to verify your credentials by opening two Linux shells and subscribing to the IBM Watson IoT Platform MQTT message broker in one shell, and publishing a message to that broker in the other (which you should see in the subscribed shell).
* In order to communicate with the Watson IoT Platform MQTT broker, you will need to download the security certificate chain from IBM:
```
wget -O ~/messaging.pem https://raw.githubusercontent.com/ibm-watson-iot/iot-python/master/src/ibmiotf/messaging.pem
```
Then in the first shell, subscribe:
```
mosquitto_sub -v -h $WIOTP_ORG_ID.messaging$WIOTP_TEST_ENV.internetofthings.ibmcloud.com -p 8883 -i "a:$WIOTP_ORG_ID:myappid" -u "$WIOTP_API_KEY" -P "$WIOTP_API_AUTH_TOKEN" --cafile $WIOTP_PEM_FILE -t iot-2/type/$WIOTP_GW_TYPE/id/$WIOTP_GW_ID/evt/status/fmt/json
```
* In the other shell, publish
```
mosquitto_pub -h $WIOTP_ORG_ID.messaging$WIOTP_TEST_ENV.internetofthings.ibmcloud.com -p 8883 -i "g:$WIOTP_ORG_ID:$WIOTP_GW_TYPE:$WIOTP_GW_ID" -u "use-token-auth" -P "$WIOTP_GW_TOKEN" --cafile $WIOTP_PEM_FILE -t iot-2/type/$WIOTP_GW_TYPE/id/$WIOTP_GW_ID/evt/status/fmt/json -m '{"message": "Hello, world."}' -d
```
* You should see the "Hello, world." message appear in the output of the first shell
## Register Your Edge Node
Now register your node onto the IBM Edge and verify that it is connected properly before proceeding to develop and publish your code.
* Register the node and start the local Watson IoT Platform agent:
```
wiotp_agent_setup --org $WIOTP_ORG_ID --deviceType $WIOTP_GW_TYPE --deviceId $WIOTP_GW_ID --deviceToken $WIOTP_GW_TOKEN --testEnv ${WIOTP_TEST_ENV#.} --region uk --cloudDisableCertCheck true -cn $WIOTP_EDGE_MQTT_IP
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
* Optionally, list the microservices that are configured on your Edge Node to confirm things are as expected.  Note that the "edge-core-iot-microservice" should be in this list since it is part of the implementation of the Watson IoT Platform agent:
```
curl -sS http://localhost/microservice/policy | jq .
```
* Eventually the 4 docker containers that comprise the Watson IoT Platform agent should be running.  You can verify this with:
```
docker ps
```
* Note that after an agreement ends it is archived.  You can inspect archived agreements with the command below and see when and why the agreement ended:
```
hzn agreement list -r | jq .  # see agreement_terminated_time, terminated_description
```
## Develop and Publish Your Code
Begin by building and testing your code in one or more docker containers.  When you are ready, push them to docker hub, or a private docker registry, and publish them to the IBM Exchange.  Note that in order to publish your containers you will need to cryptographically sign them as shown below.
In IBM Edge terminology, your code is a "Workload" that will run on Edge Nodes.  Your Workload may also use and require one or more "Microservices" (perhaps developed by IBM, or coded by you or third parties).  Microservices typically run with elevated privileges so they can access hardware or operating system resources.  For more information, see the [IBM Edge Developer Guide](http://google.com),
Note that simple example code (<100 lines) for a Microservice that monitors CPU load percentage and makes it available to Workloads through a REST API, and simple example code for a Workload that consumes that Microservice and publishes its data to the Watson IoT Platform is available here:
[https://github.com/open-horizon/examples](https://github.com/open-horizon/examples)
* Develop and test your code using docker containers (using any language, any set of libraries, any Linux distro, inside your docker containers)
```
docker network create
docker build -t
docker run
```
* Ultimately you need to build, tag and push your images to docker hub, e.g.:
```
docker build -t
docker login -u
docker push
```
To sign your containers you will need a signing key, and some small JSON files to describe each container:
* Create an asymmetric self-signing key and import it into the local Horizon agent:
```
hzn key create 'Your Company Name' 'you@yourcompany.com' -i
```
* The above step will create two files in the current directory with names ending in "-private.key" and "-public.pem".  The private key file will be used in the sign-and-publish steps below, and the public key file may be used to verify your containers after signing them. 
### Microservices (Optional)
* If you have developed a Microservice, create json for a Microservice definition similar to the following (likely you will want to change versions and the docker "image:tag" string in workloads->deployment->image):
```
{
  "label": "CPU for x86_64",
  "description": "Provides a REST API to query the CPU load",
  "public": true,
  "specRef": "https://internetofthings.ibmcloud.com/microservices/cpu",
  "version": "5.5.5",
  "arch": "amd64",
  "sharable": "single",
  "downloadUrl": "not used yet",
  "matchHardware": {},
  "userInput": [],
  "workloads": [
    {
      "deployment": "{\"services\":{\"cpu\":{\"image\":\"yourrepo/example_ms_x86_cpu:5.5.5\"}}}",
      "deployment_signature": "",
      "torrent": "{\"url\":\"\",\"signature\":\"\"}"
    }
  ]
}
```
* Publish your Microservice:
```
USING_API_KEY=1 hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_AUTH_TOKEN" microservice publish -o $WIOTP_ORG_ID -k ./*-private.key -f my_microservice_definition.json
```
* Verify that your Microservice was published:
```
USING_API_KEY=1 hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_AUTH_TOKEN" microservice list -o $WIOTP_ORG_ID | jq .
```
* Verify the signature of your Microservice:
```
USING_API_KEY=1 hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_AUTH_TOKEN" microservice verify -o $WIOTP_ORG_ID -k ./*-private.key internetofthings.ibmcloud.com-microservices-cpu_5.5.5_amd64
```
### Workload (Required)
* Create json for your Workload similar to the following (you will need to edit this for your "org", and other things to match what you used in previous steps).  Note that the "apiSpec" section is where you identify any Microservices used by your Workload:
```
{
  "label": "Cpu2wiotp for x86_64",
  "description": "Sample Horizon workload that repeatedly reads the CPU load and sends it to WIoTP",
  "public": true,
  "workloadUrl": "https://internetofthings.ibmcloud.com/workloads/cpu2wiotp",
  "version": "5.5.5",
  "arch": "amd64",
  "downloadUrl": "not used yet",
  "apiSpec": [
    {
      "specRef": "https://internetofthings.ibmcloud.com/microservices/cpu",
      "org": "xxxxxx",
      "version": "[0.0.0,INFINITY)",
      "arch": "amd64"
    }
  ],
  "userInput": [
    {
      "name": "WIOTP_CLASS_ID",
      "label": "'d' if it is a device or 'g' if it is a gateway. A value of '-' means get it from HZN_DEVICE_ID.",
      "type": "string",
      "defaultValue": "-"
    },
    {
      "name": "WIOTP_DEVICE_TYPE",
      "label": "The device or gateway type that you created in the WIoTP UI. A value of '-' means get it from HZN_DEVICE_ID.",
      "type": "string",
      "defaultValue": "-"
    },
    {
      "name": "WIOTP_DEVICE_ID",
      "label": "The device or gateway id that you created in the WIoTP UI. A value of '-' means get it from HZN_DEVICE_ID.",
      "type": "string",
      "defaultValue": "-"
    },
    {
      "name": "WIOTP_DEVICE_AUTH_TOKEN",
      "label": "The token you gave to the device or gateway you created in the WIoTP UI",
      "type": "string"
    }
  ],
  "workloads": [
    {
      "deployment": "{\"services\":{\"cpu2wiotp\":{\"image\":\"yourrepo/example_wl_x86_cpu2wiotp:5.5.5\",\"binds\":[\"/var/wiotp-edge:/var/wiotp-edge\"],\"environment\":[\"WIOTP_DOMAIN=internetofthings.ibmcloud.com\",\"WIOTP_EDGE_MQTT_IP=localhost\",\"WIOTP_PEM_FILE=/var/wiotp-edge/persist/dc/ca/ca.pem\"]}}}",
      "deployment_signature": "",
      "torrent": "{\"url\":\"\",\"signature\":\"\"}"
    }
  ]
}
```
* Publish your Workload:
```
USING_API_KEY=1 hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_AUTH_TOKEN" workload publish -o $WIOTP_ORG_ID -k ./*-private.key -f my_workload_definition.json
```
* Verify that your Workload was published:
```
USING_API_KEY=1 hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_AUTH_TOKEN" workload list -o $WIOTP_ORG_ID | jq .
```
Verify the signature of your Workload:
```
USING_API_KEY=1 hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_AUTH_TOKEN" workload verify -o $WIOTP_ORG_ID -k ./*-private.key internetofthings.ibmcloud.com-workloads-cpu2wiotp_5.5.5_amd64
```
## Set up the Deployment Pattern for Your Code
The IBM Edge deploys Patterns of code onto devices of the same Gateway type.  Here you will update the already existing deployment Pattern for your Gateway Type so that it includes the workload you just built.  That is, you will "insert" your Workload into the Pattern for your Gateway type.
* Create json to add your Workload to the pattern for your Gateway type.  This json should be similar to the following (you will need to edit some of this to reflect the values you used in previous steps):
```
    {
      "workloadUrl": "https://internetofthings.ibmcloud.com/workloads/cpu2wiotp",
      "workloadOrgid": "xxxxxx",
      "workloadArch": "amd64",
      "workloadVersions": [
        {
          "version": "5.5.5",
          "deployment_overrides": "{\"services\":{\"cpu2wiotp\":{\"environment\":[\"WIOTP_DOMAIN=internetofthings.ibmcloud.com\",\"WIOTP_EDGE_MQTT_IP=192.168.1.2\",\"VERBOSE=1\"]}}}",
          "deployment_overrides_signature": "",
          "priority": {},
          "upgradePolicy": {}
        }
      ],
      "dataVerification": {},
      "nodeHealth": {
        "missing_heartbeat_interval": 600,
        "check_agreement_status": 120
      }
    }
```
* Add your Workload into the Pattern for your Gateway type:
```
USING_API_KEY=1 hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_AUTH_TOKEN" pattern insertworkload -o $WIOTP_ORG_ID -k ./*-private.key -f my_pattern_insert_definition.json $WIOTP_GW_TYPE
```
* Verify that your Workload was inserted into the Pattern for your Gateway type:
```
USING_API_KEY=1 hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_AUTH_TOKEN" pattern list -o $WIOTP_ORG_ID $WIOTP_GW_TYPE | jq .
```
## Re-register Your Node With The Updated Pattern
Now that your Workload is part of the deployment Pattern for your Gateway type, you need to unregister your Edge Node, then register it again with this same deployment pattern.  This is to protect the security of the Edge Nodes.  Any new Edge Nodes of the Gateway type would only have to register once, but since your first Edge Node was registered with the Pattern before this Workload was added, it must be re-registered to this new Pattern that just happens to have the same name.  Also, at registration time is when Workload configuration variables are given values.  The example Workload requires 4 of them to be set:
```
    WIOTP_CLASS_ID
    WIOTP_DEVICE_TYPE
    WIOTP_DEVICE_ID
    WIOTP_DEVICE_AUTH_TOKEN
```
* Begin by editing the Pattern input file for your Gateway Type.  This file is found at, "/etc/wiotp-edge/hznEdgeCoreIoTInput.json.template".  Be sure to save the original somewhere safe in case you need to redo this step.
```
cp /etc/wiotp-edge/hznEdgeCoreIoTInput.json.template ./json.template.orig
vi /etc/wiotp-edge/hznEdgeCoreIoTInput.json.template
```
* The input file for the example Workload should look similar to this:
```
{
    "global": [
        {
            "type": "HTTPSBasicAuthAttributes",
            "sensor_urls": [],
            "publishable": false,
            "host_only": true,
            "variables": {
               "username": "",
               "password": ""
            }
        }
    ],
    "microservices": [
        {
            "org": "IBM",
            "url": "https://internetofthings.ibmcloud.com/wiotp-edge/microservices/edge-core-iot-microservice",
            "versionRange": "[0.0.0,INFINITY)",
            "variables": {
            }
        }
    ],
    "workloads": [
        {
            "org": "tfyfr6",
            "url": "https://internetofthings.ibmcloud.com/workloads/cpu2wiotp",
            "versionRange": "[0.0.0,INFINITY)",
            "variables": {
                "WIOTP_CLASS_ID": "d",
                "WIOTP_DEVICE_TYPE": "mygwtype",
                "WIOTP_DEVICE_ID": "mygwinstance",
                "WIOTP_DEVICE_AUTH_TOKEN": "mygwinstancetoken"
            }
        }
    ]
}
```
* Unregister your Edge Node:
```
hzn unregister -f
```
* Re-register your Edge Node with the updated pattern and your edited input file:
```
wiotp_agent_setup --org $WIOTP_ORG_ID --deviceType $WIOTP_GW_TYPE --deviceId $WIOTP_GW_ID --deviceToken $WIOTP_GW_TOKEN --testEnv ${WIOTP_TEST_ENV#.} --region uk --cloudDisableCertCheck true -cn $WIOTP_EDGE_MQTT_IP
```
* As done in the previous registration section, verify that agreements are finalized.
* Note that you should see two agreements finalized:
* * One for the core-iot Workload, and
* * One for your Workload that you just added to the Pattern.
* Also verify that all of the expected docker containers are running.
* Note that you should see six containers running if you published the example code:
* * Four containers for the core-iot Workload, and
* * Two containers for the example Workload that sends data from the CPU Microservice to the Watson IoT Platform
* At this point you should be able to verify that your Workload is sending to the Watson IoT Platform in one of two ways:
* * Return to the Watson IoT Platform web pages (in Devices, select your Gateway instance, and scroll down to view events), or
* * Use the mosquitto_sub command previously shown in this guide

## Updating Your Workload Code
In order to update your Workload code, you simply edit, build, and test your code, docker push the container image to docker hub, edit the definition json files to reflect the new container tags, and then publish.  After that, everything is automatic.  The AgBots will detect the code change and tell all the agents on all Edge Nodes registered to that Gateway type and Pattern to update their code.  The agents on the Edge Nodes will pull the container images, verify their signatures, install, configure and run them.
Once the files are ready, just two simple steps are required for the developer, on their development machine:
* Sign and publish the updated Workload container:
```
USING_API_KEY=1 hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_AUTH_TOKEN" workload publish -o $WIOTP_ORG_ID -k ./*-private.key -f my_workload_definition.json
```
* Insert the updated Workload container into the Pattern for this Gateway type:
```
USING_API_KEY=1 hzn exchange -u "$WIOTP_API_KEY:$WIOTP_API_AUTH_TOKEN" pattern insertworkload -o $WIOTP_ORG_ID -k ./*-private.key -f my_pattern_insert_definition.json $WIOTP_GW_TYPE
```
As done in previous sections, you may wish to login to one or more of your Edge Nodes to verify that agreements are being finalized, and that the appropriate containers are being run.

## What To Do When Things Go Wrong
A list of known issues is maintained, here:
* [https://github.com/open-horizon/examples/wiki/Known-Issues-With-IBM-Edge-and-IoT-Core-Components](https://github.com/open-horizon/examples/wiki/Known-Issues-With-IBM-Edge-and-IoT-Core-Components)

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
The IBM Edge code relies heavily on REST APIs and as a consequence, the popular Linux "curl" command can also be a powerful tool for debugging.  In fact most of the functionality of the hzn command is implemented by invoking REST APIs from the Horizon Exchange in the cloud, or the local Horizon Agent on the Edge Node.  Often you can run an hzn command with the "-v" (verbose) argument to see the REST API methods being used behind the scenes for the command, and their results.  You can then use this information to directly interact with the APIs using curl:
* Example "verbose" output from hzn:
```
[verbose] GET http://localhost/status
[verbose] HTTP code: 200
[verbose] GET https://...ibmcloud.com/api/v0002/edge/orgs/.../patterns
[verbose] HTTP code: 403
```
You are encouraged to join the discussion on the Horizon forum at the link below where you may find answers to frequently asked questions, and ask questions of your own:
* [http://discourse.bluehorizon.network/](http://discourse.bluehorizon.network/)

