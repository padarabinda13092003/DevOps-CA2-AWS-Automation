\# Automated Web Server Deployment and Continuous Monitoring on AWS



A DevOps project demonstrating automated AWS infrastructure provisioning, web-server configuration, application deployment, and continuous HTTP monitoring using Terraform, Ansible, and Nagios.



\## Project Overview



This project automates the deployment and monitoring of an Apache web server on Amazon Web Services (AWS).



Terraform provisions the cloud infrastructure, Ansible configures the web server and deploys the webpage, and Nagios monitors the availability of the HTTP service.



The implementation uses two AWS EC2 instances running Ubuntu 24.04.



\## Technologies Used



| Technology | Purpose |

|---|---|

| AWS EC2 | Cloud infrastructure |

| Terraform | Infrastructure as Code |

| Ansible | Configuration management and deployment |

| Nagios Core | Server and service monitoring |

| Apache | Web hosting |

| Ubuntu 24.04 | Operating system |

| SSH | Secure remote access |

| PowerShell | Local project management |



\## System Architecture



The project consists of two EC2 instances:



\*\*1. Controller Server\*\*

\- Ubuntu 24.04

\- Ansible

\- Nagios Core



\*\*2. Web Server\*\*

\- Ubuntu 24.04

\- Apache HTTP Server

\- Deployed HTML webpage



Terraform provisions both instances. Ansible connects to the web server through SSH and configures Apache. Nagios monitors the HTTP service on port 80.



\## Project Workflow



1\. Terraform provisions the AWS infrastructure.

2\. The controller server manages the web server using Ansible.

3\. Ansible installs and starts Apache.

4\. Ansible deploys the custom webpage.

5\. Nagios monitors the web server's HTTP service.

6\. Apache is stopped to simulate a failure.

7\. Nagios detects the failure and reports CRITICAL.

8\. Apache is restarted, and Nagios detects recovery.



\## Project Structure



```text

DevOps-CA2-Project/

│

├── terraform/

│   ├── main.tf

│   └── .terraform.lock.hcl

│

├── ansible/

│   ├── inventory.ini

│   └── deploy.yml

│

├── nagios/

│   └── webserver.cfg

│

├── screenshots/

│

├── README.md

└── .gitignore

```



\## Implementation



\### 1. Infrastructure Provisioning with Terraform



Terraform creates two AWS EC2 instances using Ubuntu 24.04 and the `t3.micro` instance type.



Commands:



```bash

terraform init

terraform validate

terraform plan

terraform apply

terraform output

```



\### 2. Web Server Configuration with Ansible



Ansible updates the package cache, installs Apache, starts the service, enables it at boot, and deploys the webpage.



Command:



```bash

ansible-playbook -i inventory.ini deploy.yml

```



\### 3. Nagios Monitoring



Nagios monitors the web server and its HTTP service.



The monitoring configuration checks TCP port 80 and the HTTP response.



Configuration validation:



```bash

sudo nagios4 -v /etc/nagios4/nagios.cfg

```



Restart Nagios:



```bash

sudo systemctl restart nagios4

```



Monitoring dashboard:



```text

http://CONTROLLER\_PUBLIC\_IP/nagios4/cgi-bin/status.cgi

```



Replace `CONTROLLER\_PUBLIC\_IP` with the controller instance's public IP address.



\## Testing and Validation



The following tests were performed:



| Test | Expected Result | Observed Result |

|---|---|---|

| Terraform provisioning | EC2 instances created | Successful |

| Ansible deployment | Apache installed and started | Successful |

| Website accessibility | Webpage loads | Successful |

| Nagios monitoring | HTTP OK | Successful |

| Apache stopped | HTTP CRITICAL | Successful |

| Apache restarted | HTTP OK | Successful |



\### Failure Detection



Apache was stopped to simulate a website failure.



```bash

ssh ubuntu@WEB\_SERVER\_PUBLIC\_IP "sudo systemctl stop apache2"

```



Nagios detected that the HTTP service was unavailable and reported CRITICAL.



\### Service Recovery



Apache was restarted:



```bash

ssh ubuntu@WEB\_SERVER\_PUBLIC\_IP "sudo systemctl start apache2"

```



Nagios detected that the HTTP service was responding again and reported OK.



\## Screenshots



Implementation screenshots will be added to the `screenshots/` directory.



Planned evidence:



\- AWS EC2 instances

\- Terraform provisioning

\- Ansible playbook execution

\- Deployed Apache webpage

\- Nagios HTTP OK status

\- Nagios HTTP CRITICAL status

\- Nagios recovery status



\## Benefits



\- Automated infrastructure provisioning.

\- Repeatable server configuration.

\- Reduced manual deployment effort.

\- Continuous HTTP service monitoring.

\- Detection of website failures.

\- Practical implementation of DevOps tools.



\## Future Enhancements



\- Jenkins CI/CD integration.

\- HTTPS using SSL/TLS.

\- Email alerts for service failures.

\- CPU, memory, and disk monitoring.

\- Automated service recovery.

\- Support for multiple web servers.



\## Security Notes



Never upload AWS credentials, private SSH keys, passwords, `.env` files, or Terraform state files to GitHub.



The `.gitignore` file excludes sensitive and unnecessary files.



\## Author



\*\*Padarabinda Tripathy\*\*



B.Tech Computer Science and Engineering  

Lovely Professional University, Punjab



\## Project Title



Automated Web Server Deployment and Continuous Monitoring on AWS using Terraform, Ansible and Nagios.

