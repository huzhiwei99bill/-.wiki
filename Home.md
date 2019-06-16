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











安装traefik ingress controller 

（1）traefik-deployment.yaml
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: traefik-ingress-controller
  namespace: kube-system
---
kind: Deployment
apiVersion: extensions/v1beta1
metadata:
  name: traefik-ingress-controller
  namespace: kube-system
  labels:
    k8s-app: traefik-ingress-lb
spec:
  replicas: 1
  template:
    metadata:
      labels:
        k8s-app: traefik-ingress-lb
        name: traefik-ingress-lb
    spec:
      nodeSelector:
        traefik: "true"
      serviceAccountName: traefik-ingress-controller
      terminationGracePeriodSeconds: 2
      containers:
      - image: registry.**.cn/library/traefik:1.7.10-alpine
        name: traefik-ingress-lb
        ports:
        - name: http
          containerPort: 80
          hostPort: 80
        - name: https
          containerPort: 443
          hostPort: 443
        - name: admin
          containerPort: 8080
          hostPort: 8080
        volumeMounts:
        - mountPath: "/opt/conf/k8s/ssl"
          name: "ssl"
        - mountPath: "/opt/conf/k8s/conf"
          name: "config"
        securityContext:
          capabilities:
            drop:
            - ALL
            add:
            - NET_BIND_SERVICE
        args:
        - --configFile=/opt/conf/k8s/conf/traefik.toml
        - --api
        - --kubernetes
        - --logLevel=INFO
      volumes:
      - name: ssl
        secret:
          secretName: traefik-cert
      - name: config
        configMap:
          name: traefik-conf
---
kind: Service
apiVersion: v1
metadata:
  name: traefik-ingress-service
  namespace: kube-system
spec:
  selector:
    k8s-app: traefik-ingress-lb
  ports:
    - protocol: TCP
      port: 80
      name: web
    - protocol: TCP
      port: 443
      name: web-https
    - protocol: TCP
      port: 8080
      name: admin

（2）traefik-rbac.yaml
---
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1beta1
metadata:
  name: traefik-ingress-controller
rules:
  - apiGroups:
      - ""
    resources:
      - services
      - endpoints
      - secrets
    verbs:
      - get
      - list
      - watch
  - apiGroups:
      - extensions
    resources:
      - ingresses
    verbs:
      - get
      - list
      - watch
---
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1beta1
metadata:
  name: traefik-ingress-controller
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: traefik-ingress-controller
subjects:
- kind: ServiceAccount
  name: traefik-ingress-controller
  namespace: kube-system

（3）cat traefik.toml
logLevel = "ERROR"
defaultEntryPoints = ["http","https"]
[entryPoints]
  [entryPoints.http]
  address = ":80"
    entryPoint = "https"
  [entryPoints.https]
  address = ":443"
    [entryPoints.https.tls]
      [[DefaultCertificate]]
      certFile = "/opt/conf/k8s/ssl/cloud.pem"
      keyFile = "/opt/conf/k8s/ssl/cloud.key"


rancher配置文件
集群配置信息
addon_job_timeout: 30
authentication: 
  strategy: "x509"
bastion_host: 
  ssh_agent_auth: false
ignore_docker_version: true
# 
#   # 当前仅支持nginx的ingress
#   # 设置`provider: none`从而禁用ingress控制器
#   # 通过node_selector可以指定在某些节点上运行ingress控制器，例如: 
#      provider: nginx
#      node_selector:
#        app: ingress
# 
ingress: 
  provider: "none"
kubernetes_version: "v1.12.3-rancher1-1"
monitoring: 
  provider: "metrics-server"
# 
#   # 如果您在AWS上使用calico
# 
#      network:
#        plugin: calico
#        calico_network_provider:
#          cloud_provider: aws
# 
#   # 指定flannel的网络接口
# 
#      network:
#        plugin: flannel
#        flannel_network_provider:
#          iface: eth1
# 
#   # 指定canal网络插件的flannel网络接口
# 
#      network:
#        plugin: canal
#        canal_network_provider:
#          iface: eth1
# 
network: 
  options: 
    flannel_backend_type: "vxlan"
  plugin: "calico"
# 
#  # 自定义服务参数
#      services:
#        kube_api:
#          service_cluster_ip_range: 10.43.0.0/16
#        kube_controller:
#          cluster_cidr: 10.42.0.0/16
#          service_cluster_ip_range: 10.43.0.0/16
#        kubelet:
#          cluster_domain: cluster.local
#          cluster_dns_server: 10.43.0.10
#          # 扩展变量 
#          extra_args:
#            # 修改节点最大Pod数量
#            max-pods: '250' 
#        etcd:
#          # 修改空间配额为$((4*1024*1024*1024))，默认2G,最大8G
#          extra_args:
#            quota-backend-bytes: '4294967296'
# 
services: 
  etcd: 
    creation: "12h"
    extra_args: 
      election-timeout: "5000"
      heartbeat-interval: "500"
    retention: "72h"
    snapshot: true
  kube-api: 
    extra_args: 
      enable-admission-plugins: "NamespaceLifecycle,LimitRanger,ServiceAccount,DefaultStorageClass,DefaultTolerationSeconds,MutatingAdmissionWebhook,ValidatingAdmissionWebhook,ResourceQuota,PodPreset"
      runtime-config: "rbac.authorization.k8s.io/v1alpha1=true,settings.k8s.io/v1alpha1=true,apiextensions.k8s.io/v1beta1=true"
    pod_security_policy: false
    service_node_port_range: "30000-32767"
  kubelet: 
    fail_swap_on: false
ssh_agent_auth: false

podpreset 配置文件

cat podreset_test1.yaml
apiVersion: settings.k8s.io/v1alpha1
kind: PodPreset
metadata:
  name: base-env-test1
  namespace: test1
spec:
  selector:
    matchLabels:
      role: app
  env:
    - name: MY_NAMESPACE
      value: "test1"
    - name: APOLLO_META
      value: "http://apollo-uat.test.com:8080"
    - name: ENV
      value: "UAT"
    - name: IDC
      value: "cloud-test1"



istio helm安装
helm install install/kubernetes/helm/istio --name istio --namespace istio-system \
--set gateways.istio-ingressgateway.type=NodePort \
--set gateways.istio-egressgateway.type=NodePort \
--set grafana.enabled=true --set ingress.enabled=true \
--set ingress.service.type=NodePort \
--set tracing.enabled=true \
--set servicegraph.enabled=true \
--set grafana.service.type=NodePort