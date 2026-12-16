Day 12 - Scalimg Applications and Automation
Ansible - Setup Autoscaling Group (asg)
- name: Setup Auto Scaling Group
host: all
become: yes
tasks:
- name: Create Launch Configurations
ec2_asg:
name: pathnex-asg
region: us-east-1
launch_Configuration_name: pathnex-launch-config
min_size: 1
max_size: 3
desired_capacity: 2
vpc_zone_identifier: subnet-12345678
Terraform -create a a Load Balancer with EC2 Instance
resource "aws_lb" "pathnex_lb" {
name = "pathnex-lb"
internal = false
load_balancer_type = "application"
security_group = [aws_security_group.alloow_ssh_http.id]
subnet = [aws_subnet.public.id]
}

resources "aws_instance" "pathnex_ec2" {
    ami = "ami-0abcd1234abcd1234"
    instance_type = "t2.micro"
    security_groups = [aws_security_group.allow_ssh_http.name]
    tags = {
        name = "Pathnex-EC2"
    }
}
Kubernetes - Horizontal pod Autoscaler (HPA) with Load Balancer
apiVersion: app/v1
kind: DEployment
matadata:
replicas: 2
matchLabels:
app: pathnex-web-app
template:
metadata:
labels:
app: pathnex-web-app
spec:
containers:
- name: web
image: nginx
ports:
- containerport: 80
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
name: pathnex-web-app-hpa
spec:
ScaleTargetRef:
apiVersion: app/v1
kind: Deployment
name: pathnex-web-app
minReplicas: 1
maxReplicas: 5
targetCPUUtilizationPercentage: 80
Jenkinfile - Impliment Parallel Stage
pipeline {
    agent any
    stages {
stage('Build&Test') {
    parallel {
        stage ('Build'){
            steps {
                echo 'building project...'
            }
        }
        stage ('Test') {
            steps {
                echo 'running tests...'
            }
        }
    }
}
stage('Deploy') {
    steps {
        echo 'Deploying Project...'

    }
}
    }
}
GitLab CI/CD - Parallel Jobs for Build & Test
stages:
- build
- test
- deploy

build:
stage: build
script:
- docker build -t pathnex-web-app .

test:
stage: test
script:
- docker run pathnex-web-app npm test

deploy:
stage: deploy
script:
- kubectl apply -f kubernetes/deployment.yaml


Docker
# Docker Volumes
FROM ubuntu
VOLUME ["/opy/pathnex/data"]
CDM ["sleep, "1000""]

# Real Path
/opt/pathnex/data

# Bash command
docker volume create pathnex-volume