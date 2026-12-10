# 100 Days of DevOps (KodeKloud)

<p align="center">
  <img src="assets/cat.gif" width="320" alt="keep climbing">
</p>

Ever since I stepped into software engineering, the one thing I actually knew was how to
write code. Shipping features made me feel productive, but it kept me in one narrow lane.
The further I went, the more I noticed how much lives outside the editor that I'd never
touched: servers, users, permissions, services, networks, deploys. If I want to last in
this field, that gap has to close.

So I'm climbing. 100 days, one task at a time. **Stand up! 🙌**

---

Task, commands, and why each command is there. One file per day, grouped by topic.

This is the record of my own 100 day run, and it is here for anyone who gets stuck on a lab and
does not want to sit through a long video to find the one command they needed. Mine is not the
only answer and sometimes not the best one, so use your own judgement: take what helps and skip
what does not. KodeKloud changes these labs over time, so your task text may not match mine. Read
the `Why` before copying anything, and if it saved you some time, a star would mean a lot. ⭐

Challenge: [KodeKloud Engineer](https://engineer.kodekloud.com/practice)
Shout out: [CloudRider](https://www.youtube.com/@devTorque)'s [100 Days of DevOps](https://www.youtube.com/watch?v=J_80taFBTs0&list=PLxTojPvLKeYdxwCGa63wT6gGY7L6bpHrx) for helping me through the 100 runs

## Progress

`████████████████████████████████████████`  **99 / 100**

| Day | Topic | Notes |
|:---:|:--|:--|
| 01 | Linux user with non-interactive shell | [notes](./01-linux/day-01-user-non-interactive-shell.md) |
| 02 | Temporary user with expiry | [notes](./01-linux/day-02-temporary-user-expiry.md) |
| 03 | Disable root SSH login | [notes](./01-linux/day-03-secure-root-ssh-access.md) |
| 04 | Script execution permissions | [notes](./01-linux/day-04-script-execution-permissions.md) |
| 05 | Install SELinux, disable permanently | [notes](./01-linux/day-05-selinux-installation-and-configuration.md) |
| 06 | Create a cron job | [notes](./01-linux/day-06-create-a-cron-job.md) |
| 07 | Password-less SSH with key pairs | [notes](./01-linux/day-07-linux-ssh-authentication.md) |
| 08 | Install Ansible with pip3 | [notes](./01-linux/day-08-install-ansible.md) |
| 09 | MariaDB will not start | [notes](./01-linux/day-09-mariadb-troubleshooting.md) |
| 10 | Bash script to zip and scp an archive | [notes](./01-linux/day-10-linux-bash-scripts.md) |
| 11 | Install Tomcat, set port, deploy a war | [notes](./01-linux/day-11-install-and-configure-tomcat.md) |
| 12 | Apache unreachable: port conflict and iptables | [notes](./01-linux/day-12-linux-network-services.md) |
| 13 | iptables: block a port except for the LBR | [notes](./01-linux/day-13-iptables-installation-and-configuration.md) |
| 14 | Apache port conflict with sendmail | [notes](./01-linux/day-14-linux-process-troubleshooting.md) |
| 15 | Nginx with a self-signed TLS cert | [notes](./01-linux/day-15-setup-ssl-for-nginx.md) |
| 16 | Nginx load balancer across all app servers | [notes](./01-linux/day-16-install-and-configure-nginx-as-an-lbr.md) |
| 17 | PostgreSQL user, database and grant | [notes](./01-linux/day-17-install-and-configure-postgresql.md) |
| 18 | MariaDB server, database, user and grant | [notes](./01-linux/day-18-install-and-configure-db-server.md) |
| 19 | Apache on a custom port serving two sites | [notes](./01-linux/day-19-install-and-configure-web-application.md) |
| 20 | Nginx and PHP-FPM over a unix socket | [notes](./01-linux/day-20-configure-nginx-php-fpm-unix-socket.md) |
| 21 | Set up a bare Git repository on the storage server | [notes](./02-git/day-21-set-up-git-repository-on-storage-server.md) |
| 22 | Clone a bare repo on the storage server | [notes](./02-git/day-22-clone-git-repository-on-storage-server.md) |
| 23 | Fork a repo in Gitea | [notes](./02-git/day-23-fork-a-git-repository.md) |
| 24 | Create a branch from master | [notes](./02-git/day-24-git-create-branches.md) |
| 25 | Commit on a feature branch and merge it into master | [notes](./02-git/day-25-git-merge-branches.md) |
| 26 | Add a Git remote and push master to it | [notes](./02-git/day-26-git-manage-remotes.md) |
| 27 | Revert a commit with a set message | [notes](./02-git/day-27-git-revert-some-changes.md) |
| 28 | Cherry-pick one commit onto master | [notes](./02-git/day-28-git-cherry-pick.md) |
| 29 | Open, review and merge a PR in Gitea | [notes](./02-git/day-29-manage-git-pull-requests.md) |
| 30 | Hard reset and force push | [notes](./02-git/day-30-git-hard-reset.md) |
| 31 | Restore a stash, commit and push | [notes](./02-git/day-31-git-stash.md) |
| 32 | Rebase a feature branch onto master | [notes](./02-git/day-32-git-rebase.md) |
| 33 | Resolve a rebase conflict and preserve both changes | [notes](./02-git/day-33-resolve-git-merge-conflicts.md) |
| 34 | Create a post-update release-tag hook | [notes](./02-git/day-34-git-hook.md) |
| 35 | Install Docker CE and start Docker | [notes](./03-docker/day-35-install-docker-packages-and-start-docker-service.md) |
| 36 | Run an nginx:alpine container | [notes](./03-docker/day-36-deploy-nginx-container-on-application-server.md) |
| 37 | Copy a file into a container | [notes](./03-docker/day-37-copy-file-to-docker-container.md) |
| 38 | Pull and re-tag a BusyBox image | [notes](./03-docker/day-38-pull-docker-image.md) |
| 39 | Create an image from a running container | [notes](./03-docker/day-39-create-a-docker-image-from-container.md) |
| 40 | Install and configure Apache inside a container | [notes](./03-docker/day-40-docker-exec-operations.md) |
| 41 | Build an Ubuntu Apache image from a Dockerfile | [notes](./03-docker/day-41-write-a-dockerfile.md) |
| 42 | Create a macvlan Docker network | [notes](./03-docker/day-42-create-a-docker-network.md) |
| 43 | Publish an nginx container on host port 8084 | [notes](./03-docker/day-43-docker-ports-mapping.md) |
| 44 | Run an httpd service with Docker Compose | [notes](./03-docker/day-44-write-a-docker-compose-file.md) |
| 45 | Fix Dockerfile build-context paths | [notes](./03-docker/day-45-resolve-dockerfile-issues.md) |
| 46 | Deploy a PHP and MariaDB Compose stack | [notes](./03-docker/day-46-deploy-an-app-on-docker-containers.md) |
| 47 | Build and run a containerized Python app | [notes](./03-docker/day-47-docker-python-app.md) |
| 48 | Create and verify a Kubernetes pod | [notes](./04-kubernetes/day-48-deploy-pods-in-kubernetes-cluster.md) |
| 49 | Deploy and verify an HTTPD application | [notes](./04-kubernetes/day-49-deploy-applications-with-kubernetes-deployments.md) |
| 50 | Set CPU and memory resource requests and limits | [notes](./04-kubernetes/day-50-set-resource-limits-in-kubernetes-pods.md) |
| 51 | Rolling update to a new image | [notes](./04-kubernetes/day-51-execute-rolling-updates-in-kubernetes.md) |
| 52 | Roll back a deployment | [notes](./04-kubernetes/day-52-revert-deployment-to-previous-version.md) |
| 53 | Fix shared volume mounts for Nginx and PHP-FPM | [notes](./04-kubernetes/day-53-resolve-volumemounts-issue-in-kubernetes.md) |
| 54 | Share temporary files between Pod containers | [notes](./04-kubernetes/day-54-kubernetes-shared-volumes.md) |
| 55 | Ship Nginx logs with a native sidecar | [notes](./04-kubernetes/day-55-kubernetes-sidecar-containers.md) |
| 56 | Expose a three-replica Nginx Deployment | [notes](./04-kubernetes/day-56-deploy-nginx-web-server-on-kubernetes-cluster.md) |
| 57 | Print a greeting from Pod environment variables | [notes](./04-kubernetes/day-57-print-environment-variables.md) |
| 58 | Deploy Grafana behind a NodePort | [notes](./04-kubernetes/day-58-deploy-grafana-on-kubernetes-cluster.md) |
| 59 | Troubleshoot a broken deployment | [notes](./04-kubernetes/day-59-troubleshoot-deployment-issues.md) |
| 60 | Serve Nginx from a persistent volume | [notes](./04-kubernetes/day-60-persistent-volumes-in-kubernetes.md) |
| 61 | Prepare shared data with an init container | [notes](./04-kubernetes/day-61-init-containers-in-kubernetes.md) |
| 62 | Mount a generic Secret in a Pod | [notes](./04-kubernetes/day-62-manage-secrets-in-kubernetes.md) |
| 63 | Deploy Iron Gallery with its database | [notes](./04-kubernetes/day-63-deploy-iron-gallery-app-on-kubernetes.md) |
| 64 | Fix a broken python app deployment | [notes](./04-kubernetes/day-64-fix-python-app-deployed-on-kubernetes.md) |
| 65 | Redis deployment with a ConfigMap volume | [notes](./04-kubernetes/day-65-deploy-redis-deployment-on-kubernetes.md) |
| 66 | MySQL with PV, PVC and secrets | [notes](./04-kubernetes/day-66-deploy-mysql-on-kubernetes.md) |
| 67 | Guestbook app: redis tiers and frontend | [notes](./04-kubernetes/day-67-deploy-guest-book-app-on-kubernetes.md) |
| 68 | Install Jenkins and create the admin user | [notes](./05-jenkins/day-68-set-up-jenkins-server.md) |
| 69 | Install the Git and GitLab plugins | [notes](./05-jenkins/day-69-install-jenkins-plugins.md) |
| 70 | Matrix authorization and per-job access | [notes](./05-jenkins/day-70-configure-jenkins-user-access.md) |
| 71 | Parameterised job installing a package over SSH | [notes](./05-jenkins/day-71-configure-jenkins-job-for-package-installation.md) |
| 72 | String and choice parameters in a build | [notes](./05-jenkins/day-72-jenkins-parameterized-builds.md) |
| 73 | Scheduled job copying Apache logs over SSH | [notes](./05-jenkins/day-73-jenkins-scheduled-jobs.md) |
| 74 | Scheduled database dump copied to storage | [notes](./05-jenkins/day-74-jenkins-database-backup-job.md) |
| 75 | Add app servers as SSH build agents | [notes](./05-jenkins/day-75-jenkins-slave-nodes.md) |
| 76 | Per-job matrix permissions with inheritance | [notes](./05-jenkins/day-76-jenkins-project-security.md) |
| 77 | Pipeline job deploying to an inbound agent | [notes](./05-jenkins/day-77-jenkins-deploy-pipeline.md) |
| 78 | Conditional pipeline on a BRANCH parameter | [notes](./05-jenkins/day-78-jenkins-conditional-pipeline.md) |
| 79 | Auto-deploy on push with Poll SCM | [notes](./05-jenkins/day-79-jenkins-deployment-job.md) |
| 80 | Upstream and downstream chained jobs | [notes](./05-jenkins/day-80-jenkins-chained-builds.md) |
| 81 | Two-stage pipeline with a deploy test | [notes](./05-jenkins/day-81-jenkins-multistage-pipeline.md) |
| 82 | Build an ini inventory for one app server | [notes](./06-ansible/day-82-create-ansible-inventory.md) |
| 83 | Fix an inventory and write a first playbook | [notes](./06-ansible/day-83-troubleshoot-and-create-ansible-playbook.md) |
| 84 | Copy a file to all app servers | [notes](./06-ansible/day-84-copy-data-to-app-servers.md) |
| 85 | Create a file with per-host ownership | [notes](./06-ansible/day-85-create-files-on-app-servers.md) |
| 86 | Fix a broken inventory until ping works | [notes](./06-ansible/day-86-ansible-ping-module-usage.md) |
| 87 | Install a package with the yum module | [notes](./06-ansible/day-87-ansible-install-package.md) |
| 88 | httpd plus a managed block in index.html | [notes](./06-ansible/day-88-ansible-blockinfile-module.md) |
| 89 | Install and enable a service | [notes](./06-ansible/day-89-ansible-manage-services.md) |
| 90 | Per-host ACLs from a vars dict | [notes](./06-ansible/day-90-managing-acls-using-ansible.md) |
| 91 | Prepend a line with lineinfile | [notes](./06-ansible/day-91-ansible-lineinfile-module.md) |
| 92 | Jinja2 template inside an httpd role | [notes](./06-ansible/day-92-managing-jinja2-templates.md) |
| 93 | Per-host copies driven by when conditionals | [notes](./06-ansible/day-93-using-ansible-conditionals.md) |
| 94 | Create a VPC with the aws_vpc resource | [notes](./07-terraform/day-94-create-vpc-using-terraform.md) |
| 95 | Security group rules and the default VPC data source | [notes](./07-terraform/day-95-create-security-group-using-terraform.md) |
| 96 | Launch an EC2 instance with a new key pair | [notes](./07-terraform/day-96-create-ec2-instance-using-terraform.md) |
| 97 | An IAM policy document built with jsonencode | [notes](./07-terraform/day-97-create-iam-policy-using-terraform.md) |
| 98 | A private VPC, subnet and EC2 split across variables and outputs | [notes](./07-terraform/day-98-launch-ec2-in-private-vpc-subnet-using-terraform.md) |
| 99 | A DynamoDB table with a scoped read-only IAM role | [notes](./07-terraform/day-99-attach-iam-policy-for-dynamodb-access-using-terraform.md) |

## Roadmap

<details>
<summary><b>Linux</b> &nbsp; days 1 to 20 &nbsp; (20/20)</summary>

- [x] **Day 01** [Linux User Setup with Non-Interactive Shell](./01-linux/day-01-user-non-interactive-shell.md) `2026-09-02`
- [x] **Day 02** [Temporary User Setup with Expiry](./01-linux/day-02-temporary-user-expiry.md) `2026-09-03`
- [x] **Day 03** [Secure Root SSH Access](./01-linux/day-03-secure-root-ssh-access.md) `2026-09-04`
- [x] **Day 04** [Script Execution Permissions](./01-linux/day-04-script-execution-permissions.md) `2026-09-05`
- [x] **Day 05** [SELinux Installation and Configuration](./01-linux/day-05-selinux-installation-and-configuration.md) `2026-09-06`
- [x] **Day 06** [Create a Cron Job](./01-linux/day-06-create-a-cron-job.md) `2026-09-07`
- [x] **Day 07** [Linux SSH Authentication](./01-linux/day-07-linux-ssh-authentication.md) `2026-09-08`
- [x] **Day 08** [Install Ansible](./01-linux/day-08-install-ansible.md) `2026-09-09`
- [x] **Day 09** [MariaDB Troubleshooting](./01-linux/day-09-mariadb-troubleshooting.md) `2026-09-10`
- [x] **Day 10** [Linux Bash Scripts](./01-linux/day-10-linux-bash-scripts.md) `2026-09-11`
- [x] **Day 11** [Install and Configure Tomcat Server](./01-linux/day-11-install-and-configure-tomcat.md) `2026-09-12`
- [x] **Day 12** [Linux Network Services](./01-linux/day-12-linux-network-services.md) `2026-09-13`
- [x] **Day 13** [IPtables Installation and Configuration](./01-linux/day-13-iptables-installation-and-configuration.md) `2026-09-14`
- [x] **Day 14** [Linux Process Troubleshooting](./01-linux/day-14-linux-process-troubleshooting.md) `2026-09-15`
- [x] **Day 15** [Setup SSL for Nginx](./01-linux/day-15-setup-ssl-for-nginx.md) `2026-09-16`
- [x] **Day 16** [Install and Configure Nginx as an LBR](./01-linux/day-16-install-and-configure-nginx-as-an-lbr.md) `2026-09-17`
- [x] **Day 17** [Install and Configure PostgreSQL](./01-linux/day-17-install-and-configure-postgresql.md) `2026-09-18`
- [x] **Day 18** [Install and Configure DB Server](./01-linux/day-18-install-and-configure-db-server.md) `2026-09-20`
- [x] **Day 19** [Install and Configure Web Application](./01-linux/day-19-install-and-configure-web-application.md) `2026-09-20`
- [x] **Day 20** [Configure Nginx + PHP-FPM Using Unix Sock](./01-linux/day-20-configure-nginx-php-fpm-unix-socket.md) `2026-09-21`

</details>

<details>
<summary><b>Git</b> &nbsp; days 21 to 34 &nbsp; (14/14)</summary>

- [x] **Day 21** [Set Up Git Repository on Storage Server](./02-git/day-21-set-up-git-repository-on-storage-server.md) `2026-09-22`
- [x] **Day 22** [Clone Git Repository on Storage Server](./02-git/day-22-clone-git-repository-on-storage-server.md) `2026-09-23`
- [x] **Day 23** [Fork a Git Repository](./02-git/day-23-fork-a-git-repository.md) `2026-09-24`
- [x] **Day 24** [Git Create Branches](./02-git/day-24-git-create-branches.md) `2026-09-25`
- [x] **Day 25** [Git Merge Branches](./02-git/day-25-git-merge-branches.md) `2026-09-26`
- [x] **Day 26** [Git Manage Remotes](./02-git/day-26-git-manage-remotes.md) `2026-09-27`
- [x] **Day 27** [Git Revert Some Changes](./02-git/day-27-git-revert-some-changes.md) `2026-09-28`
- [x] **Day 28** [Git Cherry Pick](./02-git/day-28-git-cherry-pick.md) `2026-09-29`
- [x] **Day 29** [Manage Git Pull Requests](./02-git/day-29-manage-git-pull-requests.md) `2026-09-30`
- [x] **Day 30** [Git Hard Reset](./02-git/day-30-git-hard-reset.md) `2026-10-01`
- [x] **Day 31** [Git Stash](./02-git/day-31-git-stash.md) `2026-10-02`
- [x] **Day 32** [Git Rebase](./02-git/day-32-git-rebase.md) `2026-10-03`
- [x] **Day 33** [Resolve Git Merge Conflicts](./02-git/day-33-resolve-git-merge-conflicts.md) `2026-10-04`
- [x] **Day 34** [Git Hook](./02-git/day-34-git-hook.md) `2026-10-05`

</details>

<details>
<summary><b>Docker</b> &nbsp; days 35 to 47 &nbsp; (13/13)</summary>

- [x] **Day 35** [Install Docker Packages and Start Docker Service](./03-docker/day-35-install-docker-packages-and-start-docker-service.md) `2026-10-06`
- [x] **Day 36** [Deploy Nginx Container on Application Server](./03-docker/day-36-deploy-nginx-container-on-application-server.md) `2026-10-07`
- [x] **Day 37** [Copy File to Docker Container](./03-docker/day-37-copy-file-to-docker-container.md) `2026-10-08`
- [x] **Day 38** [Pull Docker Image](./03-docker/day-38-pull-docker-image.md) `2026-10-09`
- [x] **Day 39** [Create a Docker Image From Container](./03-docker/day-39-create-a-docker-image-from-container.md) `2026-10-10`
- [x] **Day 40** [Docker EXEC Operations](./03-docker/day-40-docker-exec-operations.md) `2026-10-11`
- [x] **Day 41** [Write a Dockerfile](./03-docker/day-41-write-a-dockerfile.md) `2026-10-12`
- [x] **Day 42** [Create a Docker Network](./03-docker/day-42-create-a-docker-network.md) `2026-10-13`
- [x] **Day 43** [Docker Ports Mapping](./03-docker/day-43-docker-ports-mapping.md) `2026-10-14`
- [x] **Day 44** [Write a Docker Compose File](./03-docker/day-44-write-a-docker-compose-file.md) `2026-10-15`
- [x] **Day 45** [Resolve Dockerfile Issues](./03-docker/day-45-resolve-dockerfile-issues.md) `2026-10-16`
- [x] **Day 46** [Deploy an App on Docker Containers](./03-docker/day-46-deploy-an-app-on-docker-containers.md) `2026-10-17`
- [x] **Day 47** [Docker Python App](./03-docker/day-47-docker-python-app.md) `2026-10-18`

</details>

<details>
<summary><b>Kubernetes</b> &nbsp; days 48 to 67 &nbsp; (20/20)</summary>

- [x] **Day 48** [Deploy Pods in Kubernetes Cluster](./04-kubernetes/day-48-deploy-pods-in-kubernetes-cluster.md) `2026-10-19`
- [x] **Day 49** [Deploy Applications with Kubernetes Deployments](./04-kubernetes/day-49-deploy-applications-with-kubernetes-deployments.md) `2026-10-20`
- [x] **Day 50** [Set Resource Limits in Kubernetes Pods](./04-kubernetes/day-50-set-resource-limits-in-kubernetes-pods.md) `2026-10-21`
- [x] **Day 51** [Execute Rolling Updates in Kubernetes](./04-kubernetes/day-51-execute-rolling-updates-in-kubernetes.md) `2026-10-23`
- [x] **Day 52** [Revert Deployment to Previous Version in Kubernetes](./04-kubernetes/day-52-revert-deployment-to-previous-version.md) `2026-10-23`
- [x] **Day 53** [Resolve VolumeMounts Issue in Kubernetes](./04-kubernetes/day-53-resolve-volumemounts-issue-in-kubernetes.md) `2026-10-25`
- [x] **Day 54** [Kubernetes Shared Volumes](./04-kubernetes/day-54-kubernetes-shared-volumes.md) `2026-10-26`
- [x] **Day 55** [Kubernetes Sidecar Containers](./04-kubernetes/day-55-kubernetes-sidecar-containers.md) `2026-10-26`
- [x] **Day 56** [Deploy Nginx Web Server on Kubernetes Cluster](./04-kubernetes/day-56-deploy-nginx-web-server-on-kubernetes-cluster.md) `2026-10-27`
- [x] **Day 57** [Print Environment Variables](./04-kubernetes/day-57-print-environment-variables.md) `2026-10-28`
- [x] **Day 58** [Deploy Grafana on Kubernetes Cluster](./04-kubernetes/day-58-deploy-grafana-on-kubernetes-cluster.md) `2026-10-29`
- [x] **Day 59** [Troubleshoot Deployment Issues in Kubernetes](./04-kubernetes/day-59-troubleshoot-deployment-issues.md) `2026-10-30`
- [x] **Day 60** [Persistent Volumes in Kubernetes](./04-kubernetes/day-60-persistent-volumes-in-kubernetes.md) `2026-11-01`
- [x] **Day 61** [Init Containers in Kubernetes](./04-kubernetes/day-61-init-containers-in-kubernetes.md) `2026-11-01`
- [x] **Day 62** [Manage Secrets in Kubernetes](./04-kubernetes/day-62-manage-secrets-in-kubernetes.md) `2026-11-02`
- [x] **Day 63** [Deploy Iron Gallery App on Kubernetes](./04-kubernetes/day-63-deploy-iron-gallery-app-on-kubernetes.md) `2026-11-03`
- [x] **Day 64** [Fix Python App Deployed on Kubernetes Cluster](./04-kubernetes/day-64-fix-python-app-deployed-on-kubernetes.md) `2026-11-04`
- [x] **Day 65** [Deploy Redis Deployment on Kubernetes](./04-kubernetes/day-65-deploy-redis-deployment-on-kubernetes.md) `2026-11-05`
- [x] **Day 66** [Deploy MySQL on Kubernetes](./04-kubernetes/day-66-deploy-mysql-on-kubernetes.md) `2026-11-08`
- [x] **Day 67** [Deploy Guest Book App on Kubernetes](./04-kubernetes/day-67-deploy-guest-book-app-on-kubernetes.md) `2026-11-09`

</details>

<details>
<summary><b>Jenkins</b> &nbsp; days 68 to 81 &nbsp; (14/14)</summary>

- [x] **Day 68** [Set Up Jenkins Server](./05-jenkins/day-68-set-up-jenkins-server.md) `2026-11-09`
- [x] **Day 69** [Install Jenkins Plugins](./05-jenkins/day-69-install-jenkins-plugins.md) `2026-11-10`
- [x] **Day 70** [Configure Jenkins User Access](./05-jenkins/day-70-configure-jenkins-user-access.md) `2026-11-11`
- [x] **Day 71** [Configure Jenkins Job for Package Installation](./05-jenkins/day-71-configure-jenkins-job-for-package-installation.md) `2026-11-12`
- [x] **Day 72** [Jenkins Parameterized Builds](./05-jenkins/day-72-jenkins-parameterized-builds.md) `2026-11-13`
- [x] **Day 73** [Jenkins Scheduled Jobs](./05-jenkins/day-73-jenkins-scheduled-jobs.md) `2026-11-15`
- [x] **Day 74** [Jenkins Database Backup Job](./05-jenkins/day-74-jenkins-database-backup-job.md) `2026-11-16`
- [x] **Day 75** [Jenkins Slave Nodes](./05-jenkins/day-75-jenkins-slave-nodes.md) `2026-11-16`
- [x] **Day 76** [Jenkins Project Security](./05-jenkins/day-76-jenkins-project-security.md) `2026-11-17`
- [x] **Day 77** [Jenkins Deploy Pipeline](./05-jenkins/day-77-jenkins-deploy-pipeline.md) `2026-11-18`
- [x] **Day 78** [Jenkins Conditional Pipeline](./05-jenkins/day-78-jenkins-conditional-pipeline.md) `2026-11-19`
- [x] **Day 79** [Jenkins Deployment Job](./05-jenkins/day-79-jenkins-deployment-job.md) `2026-11-21`
- [x] **Day 80** [Jenkins Chained Builds](./05-jenkins/day-80-jenkins-chained-builds.md) `2026-11-22`
- [x] **Day 81** [Jenkins Multistage Pipeline](./05-jenkins/day-81-jenkins-multistage-pipeline.md) `2026-11-23`

</details>

<details>
<summary><b>Ansible</b> &nbsp; days 82 to 93 &nbsp; (12/12)</summary>

- [x] **Day 82** [Create Ansible Inventory for App Server Testing](./06-ansible/day-82-create-ansible-inventory.md) `2026-11-23`
- [x] **Day 83** [Troubleshoot and Create Ansible Playbook](./06-ansible/day-83-troubleshoot-and-create-ansible-playbook.md) `2026-11-24`
- [x] **Day 84** [Copy Data to App Servers using Ansible](./06-ansible/day-84-copy-data-to-app-servers.md) `2026-11-25`
- [x] **Day 85** [Create Files on App Servers using Ansible](./06-ansible/day-85-create-files-on-app-servers.md) `2026-11-26`
- [x] **Day 86** [Ansible Ping Module Usage](./06-ansible/day-86-ansible-ping-module-usage.md) `2026-11-27`
- [x] **Day 87** [Ansible Install Package](./06-ansible/day-87-ansible-install-package.md) `2026-11-28`
- [x] **Day 88** [Ansible Blockinfile Module](./06-ansible/day-88-ansible-blockinfile-module.md) `2026-11-29`
- [x] **Day 89** [Ansible Manage Services](./06-ansible/day-89-ansible-manage-services.md) `2026-11-30`
- [x] **Day 90** [Managing ACLs Using Ansible](./06-ansible/day-90-managing-acls-using-ansible.md) `2026-12-01`
- [x] **Day 91** [Ansible Lineinfile Module](./06-ansible/day-91-ansible-lineinfile-module.md) `2026-12-02`
- [x] **Day 92** [Managing Jinja2 Templates Using Ansible](./06-ansible/day-92-managing-jinja2-templates.md) `2026-12-04`
- [x] **Day 93** [Using Ansible Conditionals](./06-ansible/day-93-using-ansible-conditionals.md) `2026-12-04`

</details>

<details>
<summary><b>Terraform / AWS</b> &nbsp; days 94 to 100 &nbsp; (6/7)</summary>

- [x] **Day 94** [Create VPC Using Terraform](./07-terraform/day-94-create-vpc-using-terraform.md) `2026-12-05`
- [x] **Day 95** [Create Security Group Using Terraform](./07-terraform/day-95-create-security-group-using-terraform.md) `2026-12-06`
- [x] **Day 96** [Create EC2 Instance Using Terraform](./07-terraform/day-96-create-ec2-instance-using-terraform.md) `2026-12-07`
- [x] **Day 97** [Create IAM Policy Using Terraform](./07-terraform/day-97-create-iam-policy-using-terraform.md) `2026-12-08`
- [x] **Day 98** [Launch EC2 in Private VPC Subnet Using Terraform](./07-terraform/day-98-launch-ec2-in-private-vpc-subnet-using-terraform.md) `2026-12-09`
- [x] **Day 99** [Attach IAM Policy for DynamoDB Access Using Terraform](./07-terraform/day-99-attach-iam-policy-for-dynamodb-access-using-terraform.md) `2026-12-10`
- [ ] **Day 100** Create and Configure Alarm Using CloudWatch Using Terraform

</details>

## Reusable

```bash
sudo !!              # re-run last command with sudo
sudo -i              # root shell
<cmd> | grep kw      # narrow the output
<cmd> --help         # faster than man
```

## License

[MIT](./LICENSE)
