Day 03 - Ansible, Terraform & Kubernetes Basics
Ansible -Install Apache and Start Service
- name: Install an Start Apache
host: all
become: yes
tasks:
- name: Install apache
yum:
name:https
state: present

- name: start apache
service:
name: hppps
state: startes
enable: yes

Terraform EC2 Instancd (t3.medium)
provider "aws" {
region = "us-east-01"
}

resource "aws_instance" "pathnexec2" {
ami                ="ami-0abcd1234abcd1234"
instance_type      = "t3.medium"
 }
}
Kubernetes - Create a REplicaset with 3 Replicas
apiversion: app/v1
kind: replicaset
metadata:
name: pathnex-replicaset
spec:
replicas: 3
selector:
matchlabels:
labels:
app: pathnex-app
template:
metadata:
labels:
app: pathnex-app
spec:
containers:
- name: app
image: nginx
ports:
- containerPort: 80
Shell Script - User Info
#!/bin/bash
echo "current user: $(whoami)"
echo "current user groups: $(groups)"


Docker 
# Docker files for Nginx Web Server
FROM NGINX :latest
COPY index.html /usr/share/nginx/html/index.html

# HTML
<h1>HELLO Pathnex</h1>

#Bash
# Real Path
/user/share/nginx/html

#Bash
docker build -t pathnex.nginx .
docker run -d -p 80:80 pathnex.nginx
