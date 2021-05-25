This is a simple guide of how one can deploy a Jupyter Server running TensorFlow and TensorBoard inside a Docker container.<p>
Using Docker to deploy TensorFlow with GPU support is preferable to running it directly on the local system in a Conda environment since Docker does not require the CUDA Toolkit to be installed. Also, a Docker image can be easily shared and replicated on different host machines.<br> The only requirements to run TF in a Docker container is to have [**Docker**](https://docs.docker.com/get-docker/) and [**NVidia drivers**](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) installed on the system.

### Instructions
`sudo docker run --runtime=nvidia -it --rm -p 8888:8888 -p 6006:6006 tensorflow/tensorflow:2.4.1-gpu-jupyter`