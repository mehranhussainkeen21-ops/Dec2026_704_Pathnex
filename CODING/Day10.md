  # Day 10 - Aadvanced Kubernetes, Jenkins, and Gitlab CI
  ##  Ansible - Create Docker Container For Multiple Application

  ``` yaml
   - name: Setup Docker Container for Multiple Apps
     hosts: all
     Become: yes
     tasks:
         - name: Pull Web App Image
           docker_image:
           name: my-web-app
           source: pull
         - name: pull Database App Image
           docker_image:
           name: my-database-app
           source: pull

         - name: run web app container
           Docker_container:
           name: web-app
           image: my-web-app
           state: started
           published_port:
             - "8080:80"

         - name: Run Database Container
           Docker_container:
           name: database-app
           image: my-database-app
           state: started
           published_ports:
              - "3306:3306"
    Terraform -VPC with Private and Public Subnet
resource "aws_vpc" "main" {
   cidr_block = "10.0.0.0/16"
  }

   resource "aws_subnet" "public" {
      vpc_id               = aws_vpc.main.id
      cidr_block           = "10.0.1.0/24"
      availability_zone    = "us-east-1a"
      map_public_id_on_launch =true
    }

     resource "aws_subnet" "private" {
       vpc_id               =aws_vpc.main.id
       cidr_block           = "10.0.2.0/24"
       availablity_zone     = "us-east-1b"
     }
    Kubernetes - Deploying Statefulset
 apiVersion: apps/v1
 kind: StatefulSet
 metadata:
    name: "Pathnex-db"
  spec:
    serviceName: "pathnex-db"
    replicas: 3
    selector:
       matchLabels:
         app: Pathnex-db
      template:
         metadata:
            labels:
              app: pathnex-db
          spec:
            container:
                - name: db
                  image: mysql:5.7
                  VolumeMounts:
                     - mountpath: var/lib/mysql
                       name: mysql-storage
                 VolumeClaimTemplates:
                      - metadata:
                          name: mysql-storage
                        spec:
                           accessMode: ["readwriteonce"]
                           resources:
                            requests:
                               storage: 1Gi
   Jenkinsfile - Build and Deploy to Kubernetes
pipeline {
   agent any
   environment {
        IMAGE_NAME    = 'pathnex-web-app'
   }
   stages {
      stage('Build Docker Image' {
         steps {
            script {
                  docker.build ("${env.IMAGE_name}"
                }
             }
         }
         stage ('push Docker Image')) {
           steps {
             script {
                 docker.withRegistry('http://docker.io',  'docker-credentials') {
                    docker.image("${env.image_NAME}").push ('latest')
                  }
              }
          }
     }
     stage('Deploy to Kubernetes') {
       steps {
         script {
            sh 'kubectl apply -f deployment,yaml'
           }
         }
       }
     }
   }
   Gitlab CI/CD -Build, push, and Deploy
 stages:
   - build
   - push
   - deploy

 build:
   stage: build
   script:
      - docker build -t pathnex-web-app .

 push:
   stage:
   script:
     - docker login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD"
     - docker psh pathnex-web-app

 deploy:
   stage: deploy
   script:
      - kubectl apply -f Kubernetes/deployment.yaml


 Docker
# Working Directory and Copy
FROM ubuntu:22.04
WORKDIR /opt/pathnex/devops-project
COPY . /opt/pathnex/devops-project/
CMD ["ls", "-l", "/opt/pathnex/devops-project"]

# Real Path 
/opt/pathnex/devops-project
