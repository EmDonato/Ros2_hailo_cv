# Hailo computer vision workspace

**Experimental.** This repository prepares a container for developing
computer vision on a Raspberry Pi with a Hailo accelerator. It sits outside
the central Open-PiRobot manager. The current Python package defines no
inference executable, image subscription or detection topic.

## What is here

| Part | Current role |
| --- | --- |
| [Dockerfile](Dockerfile) | ROS 2 Humble on Ubuntu Jammy, HailoRT 4.20.0 build and Python bindings |
| [Compose](compose.yaml) | ARM64 by default, Cyclone DDS, `/dev/hailo0` and a development shell |
| [Python package](computer_vision/) | Package skeleton with entry points declared in [setup.py](setup.py) |
| Host `config/` and `data/` | Read-only configuration at `/ws/config` and writable files at `/data` |

## Inspect the workspace

From the module root, validate the Compose model without starting hardware.

```bash
docker compose config --quiet
ls -l /dev/hailo0
```

The device check requires a host with a working accelerator driver.
A valid Compose model alone says nothing about the HailoRT installation.

## What remains before first inference

The Dockerfile copies `config/` from the build context. Create that directory
in a fresh clone. The ROS build stage currently copies only the Python
subdirectory, leaving the package metadata outside the workspace. The image
command names `hailo_perception/perception.launch.py`, which this checkout
does not supply. Compose overrides that command with `bash`.

Before integrating with the Jazzy robot, package the node and launch file,
select a model compatible with the attached accelerator, and define the
image topic, encoding and output message. Verify those contracts against
a recorded frame before connecting a live camera.

[Open-PiRobot](https://github.com/EmDonato/Open-PiRobot) · [System architecture](https://github.com/EmDonato/Open-PiRobot/blob/main/docs/architecture.md)
