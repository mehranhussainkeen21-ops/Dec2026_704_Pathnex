# Day 06 - Introduction to CloudFormation and Kubernetes Advance Concepts

## Ansible - Install Docker

```yaml
- name: Install Docker
yum:
name: docker
state: present
- name: staret docker
service:
name: docker
state: started
enable: yes


Terraform - Provisioning EC2 withVPC
resource "aws_vpc" "main" {
cidr_block = "01.0.0.0//16"
}

resource "aws_instance" "pathnex_ec2" {
ami             ="ami-0abcd1234abcd1234"
instance_type   ="t3.medium"
subnet_id       = aws_subnet.main.id
tags            = {
name            = pathnex-EC2
}
}
Kubernetes - pod with Volume Mount
apiversion" v1
kind: pod
metadata:
name: pathnex-pod
spec:
containers:
- name: web
image: nginx
VolumeMounts:
- mountpath: /usr/share/nginx/html
name: html-volume
fostPath:
path: /data
tyoe: Directory
Shell Script - check for running Services
#!/bin/bash
service = ("nginx" "docker" "https")
for service in "${services[@]}"
do
if systemctl is-active --quiet $service; then
echo "$service is not running"
if
done


Docker
# Node.js Application (javascript)
concole.log("hello.pathnex");

# Docker File
From node: 18
WORKDIR/opt/pathnex/node-app
COPY app.js /opt/pathnex/node-app/app
CMD ["node", "/opt/pathnex/node-app/app.js"]

# Real Path
/opt/pathnex/node-app 
