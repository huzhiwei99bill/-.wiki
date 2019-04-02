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





[root@test23 ~]# cat reset-node-iptables.sh 
#!/bin/sh

#stop firewalld and replace to iptables

removeFirewall(){
        systemctl stop firewalld

        yum -y erase firewalld
        yum -y install iptables-services

        test -f /etc/sysconfig/iptables && rm -rf /etc/sysconfig/iptables

        systemctl start iptables
}

resetIptablesRule(){

        iptables -t nat -F
        iptables -t nat -X

        iptables -F
        iptables -X

        # Accept 127.0.0.1
        iptables -I INPUT -i lo -j ACCEPT

        # Accept ping
        iptables -I INPUT -p icmp -j ACCEPT
         
        # Accept port 22
        iptables -I INPUT -i em1 -p tcp --dport 22 -j ACCEPT
        iptables -I INPUT -i em1 -p tcp --dport 80 -j ACCEPT
        iptables -I INPUT -i em1 -p tcp --dport 179 -j ACCEPT
        iptables -I INPUT -i em1 -p tcp --dport 443 -j ACCEPT
        iptables -I INPUT -i em1 -p tcp --dport 6443 -j ACCEPT
        iptables -I INPUT -i em1 -p tcp --dport 8080 -j ACCEPT
        iptables -I INPUT -i em1 -p tcp --dport 10248:10256 -j ACCEPT
        iptables -I INPUT -i em1 -p tcp --dport 30000:32767 -j ACCEPT

        # Allow full outgoing connection but no incomming stuff
        iptables -I INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

        iptables -I POSTROUTING -s 172.17.0.1/16 ! -o docker0 -j MASQUERADE

        # Allow All data response
        iptables -I OUTPUT -j ACCEPT
        iptables -I FORWARD -j ACCEPT

        iptables -P INPUT DROP

        iptables-save > /etc/sysconfig/iptables
        systemctl restart iptables
        systemctl enable iptables
}

removeFirewall
resetIptablesRule


测试内核模块

#!/bin/bash

mod_name=("br_netfilter" "ip6_udp_tunnel" "ip_set" "ip_set_hash_ip" "ip_set_hash_net" "iptable_filter" "iptable_nat" "iptable_mangle" "iptable_raw" "nf_conntrack_netlink" "nf_conntrack" "nf_conntrack_ipv4" "n
f_defrag_ipv4" "nf_nat" "nf_nat_ipv4" "nf_nat_masquerade_ipv4" "nfnetlink" "udp_tunnel" "VETH" "VXLAN" "x_tables" "xt_addrtype" "xt_conntrack" "xt_comment" "xt_mark" "xt_multiport" "xt_nat" "xt_recent" "xt_se
t" "xt_statistic" "xt_tcpudp")

for var in ${mod_name[@]}
do
  flag=`lsmod | grep $var`
  if [ "$flag" = "" ]; then
   echo "$var is not load, staring load..."
   modprobe $var
  fi
done
