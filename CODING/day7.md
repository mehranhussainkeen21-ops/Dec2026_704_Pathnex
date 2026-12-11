Day 07 Automating Cloud infrastructurewith Terrafororm & Ansible
Ansible - SetupNginx with Cloud Config
- name: Setup Nginx with Custom Config
host:all
become : yes
tasks:
 -name: install nginx 
yum:
name:nginx
state: present
- name: copy custom nginx.config
copy:
scr: nginx.config
dest: /etc/nginx/nginx.config
service:
name: ngin
state: started
enabled: yes
Terraform - Provision EC2 with IAM Role
resource: "aws_iam_role" "ec2_role" {
name                      ="pathnex_ec2_role"
assume_role_policy        = jsonecode ({
version                   "2012-10-17"
statement                 = [
{
action                    ="sts:assumerole"
effect                    = "allow"
principal                 = {
service                   = "ec2.amazonaws.com"
        }
      },
    }
  }
}

resource "aws_instance" "pathnex_ec2" {
ami                       = "ami-01234abcd1234abcd1234"
instance_type             = "t2.medium"
iam_instance_profile      = aws_iam_role.rc2_role.name
tags                      = {
name                      = "pathnex-EC2"
  }
}
 Kubernites - ConfigMap and Secret Management
apiVersion: v1
kind: ConfigMap
metadata:
name: pathnex-config
data:
app.properties:
key-value

---
apiVersion: v1
kind: Secret
metadata:
name: pathnex-secret
type: opaquedata:
password: cGf012GGasjh0$$#=
Shell Script - Archive Logs #!/bin/bash
tar -czf /var/log/archived_logs.tar.gz /var/log/*.log


Docker Java Application
# JavaScript
Class Hello {
Public Static void main (Starting[] args) {
System .out.println("Hello Pathnex");
  }
}

# docker File
FrOM openjdk: 17
WORKDIR /opt/pathnex/java-app
COPY Hello.java /opt/pathnex/java-app/
Run javac /opt/pathnex/java-app", "Hello"]
