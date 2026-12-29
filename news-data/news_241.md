AWS published a test of remote GPU rendering for Android Cuttlefish on December 28. In the setup described on the AWS for Industries blog, Cuttlefish runs on a bare-metal Graviton instance and sends graphics work to a separate EC2 instance with an NVIDIA GPU. The two hosts run in the same VPC and Availability Zone, and a GPU host can serve several virtual devices.

AWS tested a stock Android 15 image with one display. Scrolling through Settings produced about 57 to 58 frames per second with software rendering and 59 to 60 with the remote GPU. The 3DMark Sling Shot benchmark finished on the remote NVIDIA T4 and failed to finish with software rendering. AWS makes rGPU 2.1.0 available as Debian packages and as components for Virtual Engineering Workbench. Its guide uses Ubuntu 24.04 on both hosts and Cuttlefish 1.57.0 or later.

For an Android CI fleet, start by separating ordinary UI checks from tests that render 3D scenes. Keep the CPU-rendered jobs as a baseline, then increase the number of concurrent devices in the GPU-backed group and measure time per test suite and peak GPU memory use. A stock image with one display gives a starting point. An infotainment image that drives multiple displays needs its own capacity test.

https://aws.amazon.com/blogs/industries/scale-gpu-accelerated-android-virtual-devices-on-aws-with-remote-gpu/
