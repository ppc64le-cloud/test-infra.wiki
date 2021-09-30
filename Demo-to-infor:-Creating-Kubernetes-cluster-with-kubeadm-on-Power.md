# Step 1: Prepare Kubernetes Servers(create vm’s and update o/s)
* Create 3 VMs on PowerVS (16GB Ram, 4 vCPUs) with centos-84
* Login to all servers and update the OS.
```
sudo yum -y update && sudo systemctl reboot
```

# Step 2: Install kubelet, kubeadm and kubectl
* Add Kubernetes repository for CentOS to all servers.
```
sudo tee /etc/yum.repos.d/kubernetes.repo<<EOF
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-ppc64le
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
EOF
```
* Install the required packages
> `sudo yum -y install epel-release vim git curl wget kubelet kubeadm kubectl --disableexcludes=Kubernetes`
* Confirm installation by checking the version of kubectl
> `$ kubectl version --client`
# Step 3: Disable SELinux and Swap
* If you have SELinux in enforcing mode, turn it off or use Permissive mode.
```
sudo setenforce 0
sudo sed -i 's/^SELINUX=.*/SELINUX=permissive/g' /etc/selinux/config
```
* Turn off swap.
```
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
sudo swapoff -a
```
* Configure sysctl
```
sudo modprobe overlay
sudo modprobe br_netfilter
sudo tee /etc/sysctl.d/kubernetes.conf<<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl –system
```
# Step 4: Install Container runtime (Docker, ContainerD)
### Installing Docker runtime
* Install packages
```
sudo yum install -y yum-utils device-mapper-persistent-data lvm2
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum update -y && yum install docker-ce docker-ce-cli containerd.io
```
* Create required directories
```
sudo mkdir /etc/docker
sudo mkdir -p /etc/systemd/system/docker.service.d
```
* Create daemon json config file
```
sudo tee /etc/docker/daemon.json <<EOF
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "storage-driver": "overlay2",
  "storage-opts": [
    "overlay2.override_kernel_check=true"
  ]
}
EOF
```
* Start and enable Services
```
sudo systemctl daemon-reload 
sudo systemctl restart docker
sudo systemctl enable docker
```

# Step 5: Configure Firewall
* Master Server ports:
```
sudo firewall-cmd --add-port={6443,2379-2380,10250,10251,10252,5473,179,5473}/tcp --permanent
sudo firewall-cmd --add-port={4789,8285,8472}/udp --permanent
sudo firewall-cmd --reload
```
* Worker Node ports:
```
sudo firewall-cmd --add-port={10250,30000-32767,5473,179,5473}/tcp --permanent
sudo firewall-cmd --add-port={4789,8285,8472}/udp --permanent
sudo firewall-cmd --reload
```

# Step 6: Initialize your control-plane node
* Login to the server to be used as master and make sure that the br_netfilter module is loaded:
```
$ lsmod | grep br_netfilter
br_netfilter           22256  0 
bridge                151336  2 br_netfilter,ebtable_broute
```
* Enable kubelet service.
```
sudo systemctl enable kubelet
```
* Set cluster endpoint DNS name or add record to /etc/hosts file.
```
sudo vim /etc/hosts
172.29.20.5 k8s-cluster.demoforinfor.com
```
* Create cluster
```
sudo kubeadm init \
  --pod-network-cidr=192.168.0.0/16 \
  --control-plane-endpoint=k8s-cluster.demoforinfor.com
```
* Configure kubectl
```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

# Step 7: Install network plugin (Calico)
`kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml`
* Confirm that all the pods are running
`kubectl get pods --all-namespaces`
* Confirm master node is ready
`kubectl get nodes -o wide`

# Step 8: Add worker nodes
* If endpoint address is not in DNS, add record to /etc/hosts.
```
sudo vim /etc/hosts
172.29.20.5 k8s-cluster.demoforinfor.com
```
* The join command that was given is used to add a worker node to the cluster. Below is the example:
```
kubeadm join k8s-cluster.computingforgeeks.com:6443 \
  --token zoy8cq.6v349sx9ass8dzyj \
  --discovery-token-ca-cert-hash sha256:14a6e33ca8dc9998f984150bc8780ddf0c3ff9cf6a3848f49825e53ef1374e24
```
# Step 9: Deploy application on cluster
# Step 10: Install Kubernetes Dashboard (Optional)
