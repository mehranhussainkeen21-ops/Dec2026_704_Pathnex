Day 04 - Basic CI/CD Concept with Jenkins & Github


Jenkinfiles - Basic CI pipeline
pipeline {
agent any
stage {
stage ('Build') {
steps {
ech'Building Project'
   }
 }
stage ('test') {
  steps {
echo 'running test'
   }
 }
stage('deploy') {
    steps {
echo 'Deploying application'
        }
      }
    }
  }


Github CI/CD basic Pipeline
stages:
- build 
- test
- deploy

build:
sage: build
script:
- echo "Running tests"

deploy:
stage: deploy
script:
- echo "Deploying application"


Ansible - Install and Configure Nginx
- name: Install and configure Nginx
hosts: all
becpme: yes
tasks:
-name: install nginx
yum:
name: nginx
state: presemt
-name: configure nginx
templete:
scr: nginx.conf.j2
dest: /etc/nginx/ngimx.conf
-name : start nginx service
service:
name: nginx
state: started
enable: yes


Terraform - ec2 with security group 
resource "aws_security_group" "example" {
name           ="example_security_group"
description    ="allow ssh and http"
ingress {
from_poart     =22
to_poart       =22
protocol       ="tcp"
cidr_blocks    =["0.0.0.0/0"]
}

ingress {
from_port      =80
to_port        =80
protocol       ="tcp"
cidr_block     = ["0.0.0.0/0"]
}

egress {
from_poart     =0
to_poart       =0
protocol       ="-1"
cidr_blocks    = ["0.0.0.0/0"]
    }
  } 

Docker 
# Apache Container
FROM ubuntu:22.04
RUN apt update && apt install apachw2 -y
run echo "Hello Pathnex" > ?var/www/html/index.html
CMD ["apachectl", "-D", "FOREGROUND"]

# Bash Real Path /var/www/html
