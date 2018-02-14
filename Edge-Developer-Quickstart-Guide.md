# Edge Developer Quickstart Guide

This Developer Quickstart Guide provides a simplified description of the process for developing, testing and deploying user-developed code in the Edge environment.
The [Edge Developer Guide](https://github.com/open-horizon/examples/wiki/Edge-Developer-Guide) is a more detailed description of the Edge environment and the concerns that an Edge developer has to be aware of.

Please note there is a concise [Quick Start Guide](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide) available, that can be used to get a workload up and running very quickly without having to develop any code.

Additional information is available, and questions may be asked, in our forum, at:
* [https://discourse.bluehorizon.network/](https://discourse.bluehorizon.network/)

The Edge is based upon the open source Horizon project:
* [https://github.com/open-horizon](https://github.com/open-horizon)

There are therefore several references to Horizon, and the "hzn" Linux shell command in this document.

Edge simplifies and secures the global deployment and maintenance of software on IoT edge machines.
This document will guide you through the process of building, testing, and deploying IoT edge software, using Watson IoT to securely deploy and then fully manage the software on your IoT edge machines all over the world.
IoT software maintenance in Edge with Watson IoT becomes fully automatic (zero-touch for your edge nodes), highly secure and easy to centrally control.

## Overview

This guide is intended for developers who want to experience the Edge software development process with Watson IoT Platform, using a simple example.
In this guide you will learn how to create Horizon microservices and workloads, how to test them and ultimately how to integrate them with the Watson IoT Platform.

As you progress through this guide, you will first build a simple microservice that extracts CPU usage information from the underlying machine.
Then you will build a workload that samples CPU usage information from the microservice, computes an average and then publishes the average to Waton IoT Platform.
Along the way, you will be exposed to many concepts and capabilities that are documented in complete detail in the [Edge Developer Guide](https://github.com/open-horizon/examples/wiki/Edge-Developer-Guide).

## Before you begin

1. You should run through the [Quick Start Guide](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide) before attempting this process because the "Quick Start Guide" will introduce you to some of the fundamental aspects of the Edge with Watson IoT Platform, and later steps in this guide will build on what you configured.

1. If you have already followed the [Quick Start Guide](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide) you can skip this step.
Otherwise, configure the apt manager by adding the bluehorizon repo to /etc/apt/sources.list.d:
```bash
wget -qO - http://pkg.bluehorizon.network/bluehorizon.network-public.key | apt-key add -
aptrepo=updates
# aptrepo=testing    # or use this for the latest, development version
cat <<EOF > /etc/apt/sources.list.d/bluehorizon.list
deb [arch=$(dpkg --print-architecture)] http://pkg.bluehorizon.network/linux/ubuntu xenial-$aptrepo main
deb-src [arch=$(dpkg --print-architecture)] http://pkg.bluehorizon.network/linux/ubuntu xenial-$aptrepo main
EOF
```
1. Install the tools you will need. Make sure the Horizon CLI is version 2.x.y:
```bash
sudo apt update && sudo apt install -y horizon-cli mosquitto-clients make git jq curl wget
```

1. You will also need to ensure that you set the same environment variables that you set in the [Quick Start Guide](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide).
In addition, set the following environment variable for use in this guide:
```
export HZN_EXCHANGE_URL="https://$HZN_ORG_ID.internetofthings.ibmcloud.com/api/v0002/edgenode/"
```

1. To expedite the development process, some of the files you need are available in the open source openhorizon examples project:
```bash
cd ~
https://github.com/open-horizon/examples.git
```

## Create a microservice project

We will start the microservice project by creating a docker container and implementation that will respond to an HTTP request with CPU usage information.
The microservice implementation is a very simple bourne shell script.
On your development machine, create a project directory:
```bash
mkdir -p ~/hzn/ms/cpu
cd ~/hzn/ms/cpu
```

Next, create a docker container that exposes an HTTP API for obtaining CPU usage information.
You would:
* Author a Dockerfile to hold the container definition, for example ~/hzn/ms/cpu/Dockerfile.
* Author a shell script that will run when the container starts, for example ~/hzn/ms/cpu/start.sh.
* Author the shell script that runs when the TCP listener gets a message, for example ~/hzn/ms/cpu/service.sh.
* Author a Makefile that will build and test this container on your development machine, for example ~/hzn/ms/cpu/Makefile.
The makefile is kept as simple as possible for the purposes of illustration.
Later in this guide, you will see how to create something more complex.

To accelerate development, use these prebuilt files:
```bash
cp ~/examples/edge/devguide/cpu/* .
```

The Makefile is setup to build the container, start it and run a simple test to ensure that it works.
1. Make the microservice container and run it locally:
```
make
```
1. Verify that the container was built and started successfully by looking for the output of the curl test at the end of the console output:
```
    curl -s http://localhost:8347/v1/cpu | jq .
    {
      "cpu": 1.34
    }
```
1. Stop the running container:
```
make stop
```

Now that the microservice container implementation is working correctly, we will introduce the Horizon project metadata in order to make this project testable in the Horizon test environment and to make it deployable to an Edge node.
The Horizon CLI contains a set of sub-commands within `hzn dev` that are useful for working with project metadata data.
This guide will introduce them as the project is developed.

### Create microservice project metadata
Create the microservice project metadata.
This command will create the skeletal metadata files you will need to configure, test and eventually deploy the microservice.
```
hzn dev microservice new
```

The `hzn dev microservice verify` command can be used to learn which parts of your Horizon metadata need to be adjusted so that the project becomes testable in the Horizon test environment.
This guide will walk you through the updates you need to make to get an example running.
You can use this command to verify your changes as you proceed.

You will notice that a new directory called `horizon` has been created in your project and it holds several files and one directory.
The `horizon` directory is the default directory for project metadata.
The default can be overridden by using the -d flag.
* `microservice.definition.json` - This file holds the Horizon definition of the microservice, the container it runs, the user inputs that have to be configured, etc.
* `userinput.json` - This file holds configuration data that describes how the microservice's Horizon attributes should be configured and values for user inputs.
Think of this file as the inputs needed to configure the microservice for a test.
* `horizon/dependencies` - This directory holds metadata describing other projects that this project depends on.
There are none for this project.


### Update microservice project metadata
Update the Horizon metadata files based on our project.
Use an editor of your choice to modify the `microservice.definition.json` file:
1. Update the value of `specRef` with a URL that is unique to your organization, for example: `http://my.company.com/microservices/cpu`.
This URL will be used by other parts of the Edge system to refer to this microservice.
2. Update the value of `version` with a version number that complies with the [OSGI Version standard](https://www.osgi.org/wp-content/uploads/SemanticVersioning.pdf), e.g. 0.0.1 as your first version.
3. Update `userInput` with any configuration variables that the microservice will need.
These are variables that the Edge node configuration can (or must) set in order for the service to work correctly.
In this case, there are none so you can remove the skeletal array element.
3. Update `workloads` with the service and docker metadata that comprises the microservice implementation.
 * In this case, change the empty service name inside the services map to a meaningful service name, e.g. "cpu".
This name is the network domain name used by workload containers to access remoteable APIs offered by this microservice, so you will
need to use this same name when the workload implementation invokes the microservice.
```
    "deployment": {
        "services": {
            "cpu": {
```
 * Also change the value of `image` to the docker image name (with tag) of the container that we built previously.
You can get the image name from the `docker images` command.
 * Set any environment variables in the `environment` array. These are variables and values that you want Horizon to pass into the container when it is started.
The Edge node configuration cannot override these variables.
In this case, there are none so you can set the environment field to an empty array.

Your `microservice.definition.json` should look something like the following.
Please note that `<your_org>` will have the value of the HZN_ORG_ID environment variable:
```
    {
        "org": "<your_org>",
        "label": "",
        "description": "",
        "public": false,
        "specRef": "http://my.company.com/microservices/cpu",
        "version": "0.0.1",
        "arch": "amd64",
        "sharable": "multiple",
        "downloadUrl": "not used yet",
        "matchHardware": {},
        "userInput": [],
        "workloads": [
            {
                "deployment": {
                    "services": {
                        "cpu": {
                            "image": "cpu_microservice:0.0.1",
                            "privileged": false,
                            "environment": []
                        }
                    }
                },
                "deployment_signature": "",
                "torrent": ""
            }
        ]
    }
```

Use an editor of your choice to modify the `userinput.json` file.
As mentioned earlier, the purpose of this file is to configure the microservice as it might be configured on an Edge node, enabling you to test your microservice in a simulated Horizon test environment.
In order to do this, update the `userinput.json` file with the Edge node configuration that you would like to use:
1. Update the `global` section with Horizon attributes. See the [Attribute Documentation](https://github.com/open-horizon/anax/blob/master/doc/attributes.md) for a description of supported Horizon attributes.
In this case, there aren't any so you can remove the skeletal array element.
1. Update the `url` in the `microservices` section with the same value you set on `specRef` in the `microservice.definition.json` file.
The `microservices` section tells the test simulator which microservice to run.
In this case, we have only 1 microservice in our project.
1. Update the `variables` in the `microservices` section with values for user input variables that are defined in the `microservice.definition.json` file.
In this case, there are none, so you can remove the skeletal variable setting.
1. The `versionRange` indicates which version of the microservice to run.
By default, the value is set to all versions so it will always execute the microservice in this project.

Your `userinput.json` file should look something like this:
```
    {
        "global": [],
        "microservices": [
            {
                "org": "<your_org>",
                "url": "http://my.company.com/microservices/cpu",
                "versionRange": "[0.0.0,INFINITY)",
                "variables": {}
            }
        ]
    }
```

### Verify microservice project metadata
Now that you have defined and configured the Horizon microservice, verify that the project has no errors in it.
```
hzn dev microservice verify
```

If the verify sub-command finds any inconsistencies or errors it will report the file and the location within the file were the error was detected.

### Test the microservice project
Test your microservice in the Horizon test environment.
The test environment closely simulates the Edge node environment in which your microservice will run when deployed to an Edge node.
```
hzn dev microservice start
```
After a few seconds, the microservice will be started.
The `docker ps` command will display the running container.
Notice that the microservice docker instance names are derived from the microservice definition's `specRef` URL, `version`, a unique UUID, and the service name.

The microservice is attached to a docker network: `docker network ls`.
The network has nearly the same name as the microservice container instance (minus the service name).
Also note that the running container exposes no host network ports.
Microservices on a Horizon Edge node, run in a sandboxed environment where network access is restricted only to workloads that require the microservice.
This means that when running in a Horizon test environment, by default, the host cannot access the microservice container's network endpoints.
That is, `make check` fails.
This is the desired and expected behavior.

Finally, use
```
docker inspect <instance_name> | jq ".[0].Config.Env"
```
to inspect the environment variables that have been passed into the container implementation.
The variables prefixed with "HZN" are provided by the Horizon Edge node platform.
A microservice container implementation can exploit these environment variables.
See the [Environment Variable Documentation](https://github.com/open-horizon/anax/blob/master/doc/managed_workloads.md) for a complete description of Horizon Edge node environment variables.

The microservice container test environment can be stopped:
```
hzn dev microservice stop
```

## Create a workload project

Workloads use microservices to gain access to data on the Edge node.
Let's develop a minimal workload and explore more complex usages of the `hzn dev` sub-commands.

On your development machine, create a project directory:
```bash
mkdir -p ~/hzn/workload/cpu2wiotp
cd ~/hzn/workload/cpu2wiotp
```

Next, create a docker container that computes averages for a set of CPU usage samples.
You would:
* Author a Dockerfile to hold the container definition, for exmaple ~/hzn/workload/cpu2wiotp/Dockerfile.
* Author a shell script to implement the workload logic, for exmaple ~/hzn/workload/cpu2wiotp/workload.sh.
* Author a makefile to build and test the workload as a standalone container, for example ~/hzn/workload/cpu2wiotp/Makefile.
The makefile is kept as simple as possible for the purposes of illustration.
Later in this guide, you will see how to create something more complex.

To accelerate development, use these prebuilt files:
```bash
cp ~/examples/edge/devguide/cpu2wiotp/* .
```

The Makefile is setup to build the container, start it and run a simple test to ensure that it works.
1. Make the workload container and run it locally:
```
make
```
1. Verify that the container was built and started successfully by looking at the docker logs output at the bottom of the console:
```
avg: {"cpu":1.20000000000000000000}
```
1. Stop the running container:
```
make stop
```

Now that the workload container implementation is working correctly, we will introduce the Horizon project metadata in order to make this project testable in the Horizon test environment and to make it deployable to an Edge node.

### Create workload project metadata

Create the workload project metadata.
This command will create the skeletal metadata files you will need to configure, test and eventually deploy the workload.
```
hzn dev workload new
```

The `hzn dev workload verify` command can be used to learn which parts of your Horizon metadata need to be adjusted so that the project becomes testable in the Horizon test environment.
This guide will walk you through the updates you need to make to get the example running.
You can use this command to verify your changes as you proceed.

You will notice that a new directory called `horizon` has been created in your project and it holds several files and a directory.
* `workload.definition.json` - This file holds the Horizon definition of the workload, the container it runs, the user inputs that have to be configured, etc.
* `userinput.json` - This file holds configuration data that describes how the workload's Horizon attributes should be configured and values for user inputs.
Think of this file as the inputs needed to configure the workload for a test.
* `horizon/dependencies` - This directory holds metadata describing other projects that this project depends on.
We will add a dependency later in this guide.

### Update workload project metadata

Update the Horizon metadata files based on our project.
Use an editor of your choice to modify the `workload.definition.json` file:
1. Update the value of `workloadUrl` with a URL that is unique to your organization, for example: `http://my.company.com/workloads/cpu2wiotp`.
This URL will be used by other parts of the Edge system to refer to this workload.
1. Update the value of `version` with a version number that complies with the [OSGI Version standard](https://www.osgi.org/wp-content/uploads/SemanticVersioning.pdf), e.g. 0.0.1 as your first version.
1. Update `userInput` with any configuration variables that the workload will need.
These are variables that the Edge node configuration can set (or must set if no default is provided) in order for the workload logic to work correctly.
In this case, there are 5 variables that condition the logic of the workload.
Define these variables within the `userInput` section of the `workload.definition.json` file:
 * `SAMPLE_SIZE` - the number of samples to include in the average. Set the type to "int" and the default to "6".
 * `SAMPLE_INTERVAL` - the delay between samples. Set the type to "int" and the default to "5".
 * `MOCK` - used to provide mock samples. Set the type to "boolean" and the default to "false".
 * `PUBLISH` - used to control whether or not the CPU average is publish to Watson IoT Platform. Set the type to "boolean" and set the defauilt to "true".
 * `VERBOSE` - used to provide detailed logging of the workload logic. Set the type to "string" and the default to "0".
1. Update `workloads` with the service and docker metadata that comprises the workload implementation.
 * In this case, change the empty service name inside the services map to a meaningful service name, e.g. "cpu2wiotp".
 * Also change the value of `image` to the docker image name (with tag) of the container that we built previously.
 * Set any environment variables in the `environment` array.
These are variables and values that you want Horizon to pass into the container when it is started, but that the Edge node configuration cannot override.
In this case, there are no environment variables that need to be set so you can set the environment field to an empty array.

Your `workload.definition.json` should look something like this.
Please note that `<your_org>` will have the value of the HZN_ORG_ID environment variable:
```
    {
        "org": "<your_org>",
        "label": "",
        "description": "",
        "public": false,
        "workloadUrl": "http://my.company.com/workloads/cpu2wiotp",
        "version": "0.0.1",
        "arch": "amd64",
        "downloadUrl": "not used yet",
        "apiSpec": [],
        "userInput": [
            {
                "name": "SAMPLE_SIZE",
                "label": "the number of samples before calculating the average",
                "type": "int",
                "defaultValue": "10"
            },
            {
                "name": "SAMPLE_INTERVAL",
                "label": "the number of seconds between samples",
                "type": "int",
                "defaultValue": "5"
            },
            {
                "name": "MOCK",
                "label": "mock the CPU sampling",
                "type": "boolean",
                "defaultValue": "false"
            },
            {
                "name": "PUBLISH",
                "label": "publish the CPU samples to WIoTP",
                "type": "boolean",
                "defaultValue": "true"
            },
            {
                "name": "VERBOSE",
                "label": "log everything that happens",
                "type": "string",
                "defaultValue": "0"
            }
        ],
        "workloads": [
            {
                "deployment": {
                    "services": {
                        "cpu2wiotp": {
                            "environment": [],
                            "image": "cpu2wiotp_workload:0.0.1",
                            "privileged": false
                        }
                    }
                },
                "deployment_signature": "",
                "torrent": ""
            }
        ]
    }
```

Use an editor of your choice to modify the `userinput.json` file.
As mentioned earlier, the purpose of this file is to configure the workload as it might be configured on an Edge node, enabling you to test your workload in a simulated Horizon test environment.
In order to do this, update the `userinput.json` file with the Edge node configuration that you would like to use:
1. Update the `global` section with Horizon attributes. See the [Attribute Documentation](https://github.com/open-horizon/anax/blob/master/doc/attributes.md) for a description of supported Horizon attributes.
In this case, there aren't any so you can remove the skeletal array element.
1. Update the `url` in the `workloads` section with the same value you set on `workloadUrl` in the `workload.definition.json` file.
The `workloads` section tells the test simulator which workload to run.
In this case, we have only 1 workload in our project.
1. Update the `variables` in the `workloads` section with values for user input variables that are defined in the `workload.definition.json` file.
In this case, there are five.
Even though these variables have default values, we need to override them with values suitable for testing, because the defaults are not what we want at this stage of the project.
1. The `versionRange` indicates which version of the workload to run.
By default, the value is set to all versions so it will always execute the workload in this project.

Your `userinput.json` file should look something like this:
```
    {
        "global": [],
        "microservices": [],
        "workloads": [
            {
                "org": "<your_org>",
                "url": "http://my.company.com/workloads/cpu2wiotp",
                "versionRange": "[0.0.0,INFINITY)",
                "variables": {
                    "SAMPLE_SIZE": 5,
                    "SAMPLE_INTERVAL": 2,
                    "MOCK": true,
                    "PUBLISH": false,
                    "VERBOSE": "1"
                }
            }
        ]
    }
```

### Verify workload project metadata

Now that you have defined and configured the Horizon workload, verify that the project has no errors in it.
```
hzn dev workload verify
```

If the verify sub-command finds any inconsistencies or errors it will report the file and the location within the file were the error was detected.

### Test the workload project

Test your workload in the Horizon test environment.
The test environment closely simulates the Edge node environment in which your workload will run when deployed to an Edge node.
```
hzn dev workload start
```
After a few seconds, the workload will be started.
The `docker ps` command will display the running container.
Notice that the workload docker instance names are derived from the hexadecimal agreement id and the service name.
An agreement id is simply a hexadecimal encoded very large number that uniquely identifies the agreement.
When your workload runs as a result of an agreement between it and an agbot, an agreement id will be assigned and it will appear similarly to how you see it now.

The workload is attached to a docker network: `docker network ls`.
The network has nearly the same name as the workload container instance (minus the service name).

Finally, use
```
docker inspect <instance_name> | jq '.[0].Config.Env'
```
to inspect the environment variables that have been passed into the container implementation.
The variables defined by the workload are shown.
Variables prefixed with "HZN" are provided by the Horizon Edge node platform.
A workload container implementation can exploit the "HZN" environment variables.
See the [Environment Variable Documentation](https://github.com/open-horizon/anax/blob/master/doc/managed_workloads.md) for a complete description of Horizon Edge node variables.

The workload container test environment can be stopped:
```
hzn dev workload stop
```

## Add a workload dependency

So far, the workload is executing with mocked CPU usage data, not very interesting.
Now let's update the workload project, introduing the CPU usage microservice as a dependency.
We are going to use the local microservice project we created earlier as the source of the dependency.
Notice that the -p flag in the following command points to the default `horizon` directory where the microservice project's metadata resides.
```bash
hzn dev dependency fetch -p ~/hzn/ms/cpu/horizon
```

The addition of the new dependency has updated several pieces of metadata in your workload project.
Notice that:
* `horizon/dependencies` now contains a copy of the dependency's microservice definition.
* the dependency was added to the `apiSpec` array in the `workload.definition.json` file.
This array holds references to microservice dependencies.
* the `userinput.json` file was updated to include the new dependency for the test environment.

In general, if the Horizon metadata of a dependent project changes, the dependency must be recreated with the `hzn dev dependency` command used above.

Remember that the workload is currently configured to mock the CPU usage microservice.
Obviously we don't want to do that any longer since the real service is available to the workload project.
Remove the "MOCK" variable from the `userinput.json` file so that the default value of "false" will be used.
```
    "variables": {
        "PUBLISH": false,
        "SAMPLE_INTERVAL": 2,
        "SAMPLE_SIZE": 5,
        "VERBOSE": "1"
    }
```

Now start the workload again, and this time both the microservice and the workload will be started.
```
hzn dev workload start
```

After a few seconds, the log output from the workload container can be found in syslog.
Notice that the workload is now picking up real CPU usage samples from the microservice and computing an average.

This is accomplished without any open ports on the host because the workload container has joined the docker network of the microservice.
This is how the containers will be configured when running on an Edge node.

The workload container and the microservice container test environment can be stopped:
```
hzn dev workload stop
```

Let's review what has been accomplished so far:
* A microservice project has been authored which produces a standalone container that can be independently tested.
* A workload project has been authored which produces a standalone container that can be independently tested.
* The workload project has also been extended to depend on the microservice project such that both projects can be run in the Horizon test environment, and tested together.

## Publish Data to Watson IoT Platform

**THIS SECTION OF THE GUIDE IS UNDER CONSTRUCTION. PLEASE DO NOT PROCEED FURTHER UNLESS YOU ARE SURE YOU KNOW WHAT YOU ARE DOING**

In the [Quick Start Guide](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide), you created a Watson IoT Platform instance.
The last part of this guide shows you how to publish the CPU usage average to your Watson IoT Platform.

If you followed the [Quick Start Guide](https://github.com/open-horizon/examples/wiki/Edge-Quick-Start-Developer-Guide), AND you are working on the same machine, then you can skip some steps and proceed to "Configure HTTPS authentication".

* Get root shell:
```bash
sudo -s
```
* Install the WIoTP agent and configure it.
```bash
apt update && apt install -y horizon-wiotp
```
* Generate a WIoTP Edge config file:
```bash
cp /etc/wiotp-edge/edge.conf.template /etc/wiotp-edge/edge.conf
sed -i.bak "/EC.CloudDisableCertCheck.*/c\EC.CloudDisableCertCheck true" /etc/wiotp-edge/edge.conf
rm /etc/wiotp-edge/edge.conf.bak
```
* Create an X509 certificate that allows the workload to publish messages to the local WIoTP MQTT Broker (part of the core WIoTP microservice):
```
wiotp_create_certificate -p $WIOTP_GW_TOKEN -cn 'edge-connector'
```
* Exit your root shell:
```bash
exit
```
* Configure HTTPS authentication in the global section of the `userinputs.json` file (so that the WIoTP containers can be fetched and loaded):
```
    {
        "type": "HTTPSBasicAuthAttributes",
        "sensor_urls": [
            "https://us.internetofthings.ibmcloud.com/api/v0002/horizon-image/common"
        ],
        "publishable": false,
        "host_only": true,
        "variables": {
        "username": "$HZN_ORG_ID/$HZN_DEVICE_ID",
        "password": "$WIOTP_GW_TOKEN"
        }
    }
```
* Add the Wation IoT Platform core IoT microservice as a dependency of your workload project.
```
hzn dev dependency fetch -s https://internetofthings.ibmcloud.com/wiotp-edge/microservices/edge-core-iot-microservice --ver 1.0.11 -o IBM -a amd64 -k /etc/horizon/trust/publicWIoTPEdgeComponentsKey.pem
```
* The command above added a section to the `userinputs.json` file under `microservices` for the edge-core-iot-microservice.
Fill in the variable values like this (substitute for the env vars):
```
    "variables": {
        "WIOTP_CLIENT_ID": "g:$HZN_ORG_ID:$WIOTP_GW_TYPE:$WIOTP_GW_ID",
        "WIOTP_DEVICE_AUTH_TOKEN": "$WIOTP_GW_TOKEN",
        "WIOTP_DOMAIN": "$HZN_ORG_ID.messaging.internetofthings.ibmcloud.com",
        "WIOTP_LOCAL_BROKER_PORT": "2883"
    }
```
* Update `userinputs.json` under the `workload` section to enable the workload to publish the CPU average (turn on PUBLISH and set the auth token, doing env var substitution):
```
    "variables": {
        "PUBLISH": true,
        "SAMPLE_INTERVAL": 2,
        "SAMPLE_SIZE": 5,
        "VERBOSE": "1",
        "WIOTP_DEVICE_AUTH_TOKEN": "$WIOTP_GW_TOKEN"
    }
```
* Update `workload.definition.json` with a new user input variable that enables messages to be published:
```
    {
        "name": "WIOTP_DEVICE_AUTH_TOKEN",
        "label": "auth token to publish messages",
        "type": "string",
        "defaultValue": ""
    }
```
* Update `workload.definition.json` with new deployment environment variables:
```
    "environment": [
        "WIOTP_EDGE_MQTT_IP=edge-connector",
        "WIOTP_DOMAIN=internetofthings.ibmcloud.com",
        "WIOTP_PEM_FILE=/var/wiotp-edge/persist/dc/ca/ca.pem"
    ],
```
* Update `workload.definition.json` with a file binding to get access to the WIoTP MQTT Broker certificate.
Add a new field called `binds` under `workloads.deployment.services.cpu2wiotp`.
It is a peer to the `environment` field:
```
    "binds": [
        "/var/wiotp-edge:/var/wiotp-edge"
    ],
```
* Start the workload and look for the CPU messages in your Watson IoT Platform instance:
```bash
hzn dev workload start
```

I've noticed that sometimes the first publish fails, ignore this message and allow the workload to continue running:
```
Connection Refused: not authorised.
```


* Stop the workload:
```bash
hzn dev workload stop
```
* Deploy the workload
```bash
hzn dev workload deploy
```
* Configure a node to run the workload using the userinput.json file.

## Expand to the project to multiple hardware architectures

The project metadata is hard wired to your WIoTP configuration and to the hardware architecture of our development machine.
The final step in this guide is to enchance the project to make the metadata more reusable across different users and different hardware architectures.
Accomplishing this is simple, if you simply capture this variability in environment variables and parameterize the metadata files with those environment variables.
Using a tool like `envsubst` is ideal for this task.
Simply condition the parameterized metadata files using `envsubst` before invoking the `hzn dev` commands.
Add a few new recipes to your `Makefile` and you can automate the entire process.
See the [Horizon examples project](https://github.com/open-horizon/examples) for an example of how to do this.
**Work in the examples project is still needed to achieve this.**
