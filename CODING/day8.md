Day 08 Introduction to Docker and CI/CD Pipelines
Ansible - Install Docker Compose
- na,e: Install Docker Compose
host: all
become: yes
tasks:
- name: Install Dependencies
yum:
name: "python3-pip"
state: present
-name: Install Docker Compose
pip:
name: docker-compose
Terraform - EC2 with Security Group and EBS Volume
resource "aws_security_group" "allow_ssh_http" {
name                  ="allow_ssh_http"
description           = "allow ssh and HTTP access"
ingress {
from_port             = 22
to_port               = 22
protocol              = "tcp"
cidr_blocks           = ["0.0.0.0/0"]
}

ingress {
from_poart            = 80
to_poart              = 80
protocol              = "tcp"
cidr_blocks           = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "pathnex_ec2" {
ami                   = "ami-oabcd1234abcd1234abcd"
instance_type         = "t2.medium"
security_group        = [aws_security_group.allow_ssh_http.name]

ebs_block_device {
device_name           = "/dev/sdh"
volume_size           = 30
  }
}
Kubernetes -service with NodePort
apiversion: v1
kind: service
metadata:
name: pathnex-service
spec:
type: NodePort
selector:
app: pathnex-app
ports:
- protocol: TCP
port: 80
nodepoart: 30007
Jenkinsfile-Docker Build and Push
pipeline {
agent any
stage {
stage ('Build Docker Image') {
steps {
script {
dicker.build ('pathnex-app')
    }
  }
}
stage ('push Docker Image') {
steps {
script {
docker.withRegistry('https://docker.io', 'docker-credentials') {
docker.image('pathnex-app').push('latest')

          }
        }
      }
    }
  }
}
Gitlab CI/CD - build & push Docker Image
stage:
- build
- push

build:
stage: build
script:
- docker build -t pathnex-app .

push:
stage: push
script:
- docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD"
- docker push pathnex-app

Docker
# Alpine Linux
From alpine: latesh 
WORKDIR /opt/pathnex/alpine-app
CMD ["echo"' "hello pathnex"]
