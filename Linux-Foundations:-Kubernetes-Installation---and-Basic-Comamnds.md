### Restarting kubernetes after resetting host OS 
After Ubuntu Reboot:
1. sudo swapoff -a 
2. sudo systemctl status kubelet
    * should be able to repeat this until the service comes alive after runnign swapoff -a
3. kubectl get pods -A
* sudo systemctl start kubelet
* troubleshooting:
    * sudo journalctl -u kubelet -f 
    * sudo systemctl status kubelet
    * are you running kubectl from root user? 
        * should be as normal user - otherwise you get 192.168.1.8:8080 connection refused
        * should have $HOME/.kube/config file on this normal user to interact with kubectl
* reset MASTER node (start from scratch)
    * sudo kubeadm reset
    * swapoff -a 
    * modprobe overlay
    * modprobe br_netfilter
    * cat << EOF | tee /etc/sysctl.d/kubernetes.conf
        * net.bridge.bridge-nf-call-ip6tables = 1
        * net.bridge.bridge-nf-call-iptables = 1
        * net.ipv4.ip_forward = 1
        * EOF
    * kube init —config=kubeadm-config.yaml —upload-certs | tee kubeadm-init.out
    * provision access to non-root user:
        * logout of root user
        * as tanium user:
            * mkdir -p $HOME/.kube
            * sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
            * sudo chown $(id -u):$(id -g) $HOME/.kube/config
            * less .kube/config
            * kubectl get pods -A
    * Cilium Network Plugin which allow us to use network policies later:
        * kubectl apply -f /home/tanium/LFS258/SOLUTIONS/s_03/cilium-cni.yaml
        * Pod Network (10.10.0.0/16) and service network (192.168.1.0/24) should not overlap or you’d get an error
            * pod network is defined in /root/kubeadm-config.yaml and /home/tanium/LFS258/SOLUTIONS/s_03/cilium-cni.yaml
* reset WORKER node (from scratch)
    * sudo kubeadm reset
    * swapoff -a
    * modprobe overlay
    * modprobe br_netfilter
    * cat << EOF | tee /etc/sysctl.d/kubernetes.conf
        * net.bridge.bridge-nf-call-ip6tables = 1
        * net.bridge.bridge-nf-call-iptables = 1
        * net.ipv4.ip_forward = 1
        * EOF
    * sysctl —system
        * verify /etc/sysctl.d/kubernets.conf is applied
    * generate a new kubeadm join token:
        * on the master node:
            * sudo kubeadm token create --print-join-command
    * kubeadm join k8scp:6443 --token kcu55w.7jso85i0e2dsn05y etcetcetc



### kubectl basic commands
* kubectl get node
* kubectl describe node <nodeName>
* kubectl describe node 
    * describes all nodes
* kubectl taint nodes --all [node-role.kubernetes.io/control-plane-](http://node-role.kubernetes.io/control-plane-)
    * untaint nodes to allow non-infrastructure pods 
* kubectl -n kube-system delete pod <podName> 
    * delete pods 
* kubectl get events
    * first column shows age of the message
* kubectl get deployments 
    * get deployment status
* kubectl get deployment <deploymentName> -o yaml
    * get deployment in yaml

### Deploying and managing applicaiton 
deploy nginx webserver:
* kubectl create deployment nginx —image=nginx
* kubectl get deployment nginx -o yaml > first.yaml
* kubectl delete deployment nginx 
* kubectl create -f first.yaml
modify deployment:
* modify first.yaml
    * add containerPort: 80
        * protocol: TCP
* kubectl replace -f first.yaml —force
expose deployment:
* kubectl expose deployment/<deploymentName>
verifying deployment:
* kubectl get svc <deploymentName>
    * the clusterIP address will be used as the external ip address to the service 
* kubectl get ep <deploymentName>
    * get IP addresses of pods 
deployment info:
* kubectl get deploy, pod
* kubectl describe pod <deploymentPodName>
    * find out which node the pod is running on
    * ssh into that node, should be able to interface with deployment from that node 
* kubectl get pod -o wide
* kubectl delete pod <podName> 

execute pod commands:
* kubectl get pods
* kubectl exec <podName> —printenv | grep KUBERNETES

exposing pod externally:
* kubectl delete svc nginx 
* kubectl expose deployment nginx —type LoadBalancer
* curl <ipAddressOfWorkerNode> :<portFromPreviousCommand>

deleting deployments:
* kubectl delete deployments <deploymentName>
* kubectl delete svc <deploymentName>