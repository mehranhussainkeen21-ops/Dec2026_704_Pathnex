# Day 05 - Advance CI/CD and Infrastructure Provisioning

## Jenkinfiles - With Git Integration and Testing

```groovy
pipeline {
agent any
stages {
stage ('Clone Repository') {
steps {
git 'http://github.com/pathnex/sample-repo.git'
}
}
stage ('Build') {
steps {
echo 'building project from git repository'
}
}
stage ('test') {
steps {
echo 'running unit tests'
}
}
Stage('Deoloy') {
steps {
echo "Deploying application"
        }
      }
    }
  }
Gitlab CI/CD -With Docker Build
Stqges:
-build
-push
-deploy

build:
stage: build
script:
- docker built -t pathnex-app .
push:
stage: push
script:
Docker push pathnex-app

deploy:
stage: deploy
script:
- kubectl apply -f kubernetes/deployment.yaml
 Ansible - Create User and Set Permissions
-name: crate a new user
host: all
become: yes
tasks:
- name: create user
user:
name: pathnex
state : present
shell: /bin/bash
- name: set permission for the user
file:
path: /home/pathnex
owner: pathnex
group: pathnex
mode: '0755'
Terraform -EC2 with Tags and Volume
resource "aws_instance" "PathnexEC2" {
ami                = "ami-0abcd1234abcd1234"
instance_type = "t2medium"

tags = {
Name = "pathnex-server"
}

ebs_block_device {
device_name = "/dev/sdh"
volume_size  = 50
    }
  }


Docker 
# Python Application 
print ("hello pathnex")

Docker File
FROM python:3.11
WORKDIR /opt/pathnex/python-app
COPY app.py /opt/pathnex/python-app/
CMD ["python", "/opt/pathnex/python-app/app.py"]

# Real Path
/opt/pathnex/python-app
