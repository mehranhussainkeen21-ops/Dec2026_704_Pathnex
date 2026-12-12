Day 09 - Docker Integration with Jenkin & Gitlab
 Ansible - Setup Docker Container for Nginx
- name: setup Docker Container for Nginx
hosts: all
become: yes
tasks:
    - name: pull Nginx image
      docker_image:
        name: nginx
        source: pull
    - name: run Nginx Container
      docker_container:
      name: nginx_container
      image:nginx
      state: startes
      publishes_port:
         - "8080:80"
  Terraform - EC2 With Autoscaling Group
 resource "aws_launch_configuration" "example" {
    name = "example-config"
    image_id = "ami-0abcd1234abcd1234"
    instance_type = "t3-medium"
  }

    resource "aws_autoscaling_group" "example" {
       desired_capacity     = 2
       max_size             = 3
       min_size             = 1
       vpc_zone_identifier  =["subnet-12345678"]
       launch_configuration = aws_launch_configuration.example.id
     }
  Kubernetes - Horizontal Pod Autoscaling (HPA)
apiversion : app/v1
kind: Deployment
metadata:
  name: pathnex-deployment
spec:
  replicas: 1
  selector:
     matchlabels:
        app: pathnex-app
    spec:
    container:
     - name: nginx
       image: nginx
       ports:
     - containerport: 80

   ```

    apiversion: autoscaling/v2
    kind: horizontalpodautoscaler
    metadata:
      name: pathnex-hpa
     spec:
        scaleTargetRef:
          apiVersion: apps/v1
          kind: Deployment
          name: pathnex-deployment
          minReplicas: 1
          maxReplicas: 10
          targetCPUUtilizationPercentage: 50
   Jenkinfile - Deploy to Kubernetes
  pipeline {
     agent any
        stages {
           stage ('Deploy to Kubernetes') {
               steps {
                  script {
                     sh 'kubectl apply -f deployment.yaml'
                    }
                 }
            }
        }
   }
     Gitlab CI/CD - Deploy to Kubernetes
  stages:
     - deploy:

   deploy:
   stage: deploy
   script:
       - kubectl apply -f kubernetes/deployment.yaml


   Docker 
   # Environment Variables
   FROM ubuntu:22.04
   ENV INSTITUTE=pathnex
   ENV COURSE=Devops
   CMD echo "$INSTITUTE - $COURSE"
