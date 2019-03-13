Welcome to the - wiki!
一、软件版本
1、Docker version 17.03.2-ce
2、linux内核 3.10.0-862.el7.x86_64
3、rancher 2.1.4
4、K8S 
5、trafik
6、coredns
7、harbor

二、运维脚本

1、服务器清理脚本
[root@test43 ~]# cat clear_rancher.sh 
#!/bin/bash

#删除所有容器
sudo docker rm -f $(sudo docker ps -qa)

#删除/var/etcd目录
sudo rm -rf /var/lib/etcd

#删除kubernetes配置目录
sudo rm -rf /etc/kubernetes

sudo rm -rf /opt/cni
sudo rm -rf /etc/cni
sudo rm -rf /var/lib/cni
sudo rm -rf /var/lib/calico
sudo rm -rf /var/run/calico
sudo rm -rf /root/.kube/*
sudo rm -rf /var/log/containers
sudo rm -rf /var/log/pods
sudo rm -rf /var/lib/kubelet

#删除/var/lib/kubelet/目录，删除前先卸载
for m in $(sudo tac /proc/mounts | sudo awk '{print $2}'|sudo grep /var/lib/kubelet);do
 sudo umount $m||true
done
sudo rm -rf /var/lib/kubelet/

#删除/var/lib/rancher/目录，删除前先卸载
for m in $(sudo tac /proc/mounts | sudo awk '{print $2}'|sudo grep /var/lib/rancher);do
 sudo umount $m||true
done
sudo rm -rf /var/lib/rancher/

#删除/run/kubernetes/ 目录
sudo rm -rf /run/kubernetes/

#删除所有的数据卷
sudo docker volume rm $(sudo docker volume ls -q)

#再次显示所有的容器和数据卷，确保没有残留
sudo docker ps -a
sudo docker volume ls

#systemctl restart firewalld

#firewall-cmd --add-service=ssh --permanent
#firewall-cmd --add-service=dhcpv6-client --permanent
#firewall-cmd --add-service=http --permanent
#firewall-cmd --add-service=https --permanent

#firewall-cmd --add-port=179/tcp --permanent
#firewall-cmd --add-port=9502/tcp --permanent
#firewall-cmd --add-port=10248-10256/tcp --permanent
#firewall-cmd --add-port=30000-32767/tcp --permanent
#firewall-cmd --add-port=8472/udp --permanent

#firewall-cmd --reload
#firewall-cmd --list-all
#sh ./reset-iptables.sh
#systemctl restart docker

