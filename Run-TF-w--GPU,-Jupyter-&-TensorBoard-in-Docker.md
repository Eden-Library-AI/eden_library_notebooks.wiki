This is a simple guide of how one can deploy a Jupyter Server running TensorFlow and TensorBoard inside a Docker container.<p>
Using Docker to deploy TensorFlow with GPU support is preferable to running it directly on the local system in a Conda environment since Docker does not require the CUDA Toolkit to be installed. Furthermore, a Docker image can be easily shared and replicated on different host machines.<br> The only requirements to run TF in a Docker container is to have [**Docker**](https://docs.docker.com/get-docker/) and [**NVidia drivers**](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) installed on the system.

### Instructions
#### Docker Cleanup (Optional)
If you have any previous TensorFlow containers running, you may need to stop them before proceeding.<br>Substitute `XXX` with the 3 first characters of the running container's ID.
```
sudo docker container ls -a
sudo docker container stop XXX
sudo docker system prune
```

#### Run TensorFlow Container
To run the TF container paste the following command in a terminal.
```
sudo docker run --runtime=nvidia -it --rm -p 8888:8888 -p 6006:6006 tensorflow/tensorflow:2.4.1-gpu-jupyter
```
The above container is run from the [official TensorFlow Docker image](https://hub.docker.com/r/tensorflow/tensorflow) pulled from [TensorFlow's Docker Hub](https://hub.docker.com/u/tensorflow).