Welcome to the open-horizon examples wiki. 

This wiki is a central resource for getting started with IBM's edge solution.  You'll find more information at the links below about Edge compute, registration on the Edge system, and custom service development.

## Getting Started

Horizon is an autonomous (zero ops) peer-to-peer (coordinated) edge compute platform that enables delivery of software to the edge in a general purpose, open, secure, multi-workload, multi-tenant fashion.

* [Edge Quick Start Guide](https://www.ibm.com/support/knowledgecenter/SSBS6K_3.2.0/supported_environments/edge_devices/getting_started.html) - for new WIoTP/Horizon **users** that want to use existing edge services
* [Edge Developer Quickstart Guide](https://www.ibm.com/support/knowledgecenter/SSBS6K_3.2.0/supported_environments/edge_devices/developing.html) - for WIoTP/Horizon **developers** that want to create a new edge service and have it deployed by Horizon.
* [Edge Development Concepts and Best Practices](https://www.ibm.com/support/knowledgecenter/SSBS6K_3.2.0/supported_environments/edge_devices/best_practices.html)
* [Edge Frequently Asked Questions](https://www.ibm.com/support/knowledgecenter/SSBS6K_3.2.0/supported_environments/edge_devices/faq.html)

The above guides are based on this example code:
* [Example CPU load percentage Microservice](https://github.com/open-horizon/examples/tree/master/edge/services/cpu_percent)
* [Example Workload to send CPU data to IBM Watson IoT Platform](https://github.com/open-horizon/examples/tree/master/edge/wiotp/cpu2wiotp)

## Deep Learning and AI-related Resources
* **NVIDIA Jetson TX1/2** 
  * [cogwerx-jetson-tx2](https://github.com/open-horizon/cogwerx-jetson-tx2/wiki): open-horizon's Jetson TX2 github repository with code examples, Docker container builds for Yolo, Caffe, OpenCV, NVIDIA DIGITS, TensorRT
  * [face-classification-tx2](https://github.com/open-horizon/cogwerx-face-classification-tx2): a Tensorflow / Keras based CNN model, from [oarriaga's open source codebase](https://github.com/oarriaga/face_classification), packaged in Docker for TX2
  * [self-jetsontx2](https://github.com/open-horizon/self-jetsontx2): IBM Watson-Intu's open-source AI Middleware project, ["Self"](https://github.com/watson-intu/self). A Cognitive Middleware solution for tying together edge and cloud-based services.  Read up on Intu and Embodiment [here](https://ibm.box.com/v/IBMWatson-Intu-Self-Embodiment).

## Microservices & Workloads by Architecture
_Workloads_ typically process data and/or stream data to off-device endpoints such as IBM Watson IoT Platform.  
_Workloads_ leverage microservices at the edge, and are defined to run in Docker container groups.  
_Microservices_ provide access to hardware (cpu, network, camera, microphone) and raw data on the device.  
_Patterns_ define deployment of Workloads and Microservices for one or more architectures.  

| Microservice Name | Workload Name     |  ARMHF (RPi2/3) |  ARM64 / AARCH64 ([TX2](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems-dev-kits-modules/), [C2](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G145457216438))  |  AMD64 (x86_64)  |                                           |
|:------------:|:-----------------:|:---------:|:-------:|:-------:|-------------------------------------------|
| GPS          | GPS    |    X      |    X    |    X    | Location (GPS device, IP-derived, or manual input), streamed to WIoTP via workload  |
| CPU Percent  | CPU2WIoTP         |    X      |    X    |    X    | CPU Load Stats, streamed to WIoTP         |
| Network      | Netspeed2WIoTP    |    X      |    X    |    X    | Network ping/speed test stats, to WIoTP   |
|Weatherstation| PWS2WIoTP         |    X      |         |    X    | Personal Weather Station data stream to Weather Underground and WIoTP                |
| Pi3-Streamer | PI3Streamer2WIoTP |(Pi3 Only) |         |         | MJPG Pi3 Camera LAN stream                |



## Events
**[NVIDIA-IBM Edge Webinar](Events)**

IBM's edge solution was presented as part of NVIDIA's Developer webinar series, demonstrating how to develop and run Edge compute services, including Deep Learning workloads.  

  * [Replay Link](https://devtalk.nvidia.com/default/topic/1028658/announcements/-nvidia-webinar-mdash-develop-and-deploy-deep-learning-services-at-the-edge-with-ibm/)


## Troubleshooting
 * [Edge Troubleshooting Guide](https://github.com/open-horizon/examples/blob/master/edge/doc/Troubleshooting.md)
 * Support Forum: [Discourse](https://discourse.bluehorizon.network/)