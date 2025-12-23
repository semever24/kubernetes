1) sudo apt update && sudo apt upgrade -y
sudo hostnamectl set-hostname master
sudo hostnamectl set-hostname worker1
sudo hostnamectl set-hostname worker2
exec bash

2) sudo vi /etc/hosts
<private-ip>  master
<private-ip>  worker1
<private-ip>  worker2

3) sudo apt update
sudo apt install net-tools

4) Node setup
		1) use ITD setup file
		2) Install kubectl- https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/
			Install docker- https://docs.docker.com/engine/install/ubuntu/	
		3) In master and worker node,
				open port for below items:
						TCP 179 (BGP)
						UDP 4789 (VXLAN, if enabled)
						TCP 6443 (Kube API Server)						
							In your Security Group, open inbound rules:
								Protocol: TCP
								Port: 6443
								Source: worker node IPs or CIDR (e.g., 0.0.0.0/0 for testing only)
					    UDP 53 — DNS
								Purpose: Domain Name System (resolving domain names to IP addresses).
								Port: UDP 53 (also TCP 53 in some cases).
								Common Use: Used by kube-dns or CoreDNS inside Kubernetes for service discovery.
						TCP 10250 (Kubelet), open port for worker nodes only
								In worker nodes, use only the CIDR(s) used by the Kubernetes control plane nodes — not a wide range like 0.0.0.0/0. To know your control plane CIDR range use command "kubectl get nodes -o wide" and check for INTERNAL-IP (Ex: 172.31.34.223/32)

5) # To run cluster_setup_using_kubeadm_new.sh
sudo chmod +x cluster_setup_using_kubeadm_new.sh

# To create Master node
bash cluster_setup_using_kubeadm_new.sh master

# To create Worker node
bash cluster_setup_using_kubeadm_new.sh worker

6) sudo kubeadm join 172.31.41.89:6443 --token 81i83e.3lgdn45fcikwzx39 \
        --discovery-token-ca-cert-hash sha256:328100188c6931976c57e861e4b77d6ec8afbb96a7d071d33cd2c1e754d66ff1

7) In master node, run the command
		export KUBECONFIG=/etc/kubernetes/admin.conf  (paste in notepad and try the command)
		copy the same configuration in worker nodes in path (~/.kube/config)
				mkdir -p ~/.kube
				sudo chmod 600 ~/.kube/config
				sudo chown $(id -u):$(id -g) ~/.kube/config
	Install Pod Network -> install Calico in Master and Worker nodes (check for latest version in google or chatGPT)
        sudo kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.2/manifests/calico.yaml
