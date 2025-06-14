# Installing microk8 on RPi 5

Running MicroK8s on some ARM hardware may run into difficulties because cgroups
(required!) are not enabled by default. This can be remedied on the Rasberry Pi
by editing the boot parameters:

`sudo vi /boot/firmware/cmdline.txt`

Note: In some Raspberry Pi Linux distributions the boot parameters are in /boot/firmware/nobtcmd.txt.

And adding the following:

`cgroup_enable=memory cgroup_memory=1`

## Kernel modules
For Ubuntu 21.10+ it is necessary to install extra kernel modules:
`sudo apt install linux-modules-extra-raspi`

##Installation
Installation is then via the snap as usual:

`
sudo apt install snapd -y
sudo snap install microk8s --classic --channel=1.30
`


Then restart MicroK8s:
`sudo microk8s stop; sudo microk8s start`

Grant full access to the MicroK8s package to your normal user with the usermod command.
`sudo usermod -a -G microk8s $USER`

Run the mkdir command to create a new directory for your MicroK8s packages and use chmod to let your main user access this directory.

`mkdir -p ~/.kube
chmod 0700 ~/.kube
`

Use the su command to refresh the permissions.
`su - $USER`

## Deploying the MicroK8s Dashboard
While you can manage your Kubernetes server with just terminal commands, MicroK8s supports a dashboard extension to help you access your containers inside a convenient web UI. To set it up,
`microk8s start`

Run the following command to enable the MicroK8s dashboard.
`microk8s enable dashboard`

Use the proxy argument to make the dashboard accessible.
`microk8s dashboard-proxy`

Open your favourite browser and type the IP address of your Raspberry Pi followed by a colon (:) and the port number 10443. Use the auto-generated Token from the terminal to gain access to the dashboard.

## Configuring Docker for the Kubernetes environment
With the Docker Hub possessing a plethora of container images, you can set up the Docker package to grab images for the Raspberry Pi Kubernetes cluster.

Launch a Duplicate Session to execute the rest of the commands.

Download the docker.io package from the apt repository.

`sudo apt install docker.io -y`

Since you’re working inside a new terminal instance, run the usermod to grant your user access to the Docker packages before using su to refresh the permissions.

`sudo usermod -aG docker ${USER}
su - ${USER}
`

Grab your favorite jaymarine container images using the docker pull command:

`docker pull image_name`

Enable the MicroK8s registry with this command:

`microk8s enable registry:size=20Gi`

Next, you’ll have to enable insecure registries inside the daemon.json config file.

`sudo nano /etc/docker/daemon.json`

Add the following code into the file before tapping Ctrl+X, Y, and Enter to save the changes.

`
{
"insecure-registries" : ["localhost:32000"]
}
`
Restart Docker to apply the changes.

`sudo systemctl restart docker`

Tag the Docker image and push it to the MicroK8s registry.

`docker tag image_name localhost:32000/image_name
docker push localhost:32000/image_name
`

If the push command fails, you try enabling the registry once again using this command:

`microk8s enable registry`

Deploy a container for the Docker image using the create deployment command:

`microk8s kubectl create deployment container_name --image=image_name`

You can execute the get pods command to check the status of your containers.

`microk8s kubectl get pods`



## Creating a cluster for Kubernetes

So far, you’ve only set up Kubernetes on your Raspberry Pi and have yet to build a cluster for the container orchestration platform. If you’re planning to use the current SBC as the master node, you’ll need to repeat the entire procedure on every other Raspberry Pi board. Once you’ve set everything up, here’s how you can add the other SBCs as extra nodes for your Kubernetes environment:

Switch to your master Raspberry Pi node and run this command:
`microk8s add-node`

(Optional) For a high-availability cluster, you can enable the ha-cluster extension before adding the other nodes:

`microk8s enable ha-cluster`

Execute the join command followed by the parameters given by the master node on each SBC:

`microk8s join IP_address_of_master_node:25000/random_string1/random_string2`

You can confirm whether the connection was successful using the get nodes keyword.

`microk8s kubectl get nodes`

With that, your Kubernetes cluster is fully operational, and you’re free to tinker with containers to your heart’s content inside the Dashboard. While a full-fledged K8s cluster may seem rather overkill for a simple self-hosting workstation, it’s a great way to manage the finer aspects of your [containers](https://www.xda-developers.com/raspberry-pi-projects-you-can-run-in-docker/). Plus, it can grant some invaluable hands-on experience that will come in handy on your DevOps and sysadmin journey.


