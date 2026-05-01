# Ansible


- IT Automation Tool 

## Why do we need to automate 

- Say i have 4 servers and i have to install a software in all of those 4 servers
- So Manuelly i would ssh into each of those servers and install software for each of the servers 

## Core Concepts in Ansible 

**Modules** 

- Modules are small programs that do a task 

**Inventory** 

- To identify on which servers we need to automate the tasks (Run the playbooks)

**Playbook**

- A complete full task that has to run on all servers specified in inventory.ini file  
- A Playbook is a list of plays , where each play is a list of tasks 

## Ansible Setup 

```bash 

pip install ansible

```

**Control Node**

- control node - the machine where ansible is installed and you are running the ansible commands 
- control node can be your local machine or it can be a server 
- Python must be installed on the control node

**Managed Node**

- Managed nodes - the machines that are being managed by ansible where we want automation to happen 
- Python must be installed on the managed nodes as well 

## Ansible Configuration 

- You can specify the hosts in /etc/hosts file or a custom .ini file also works fine anywhere to identify the servers you want to automate tasks on 

## First Playbook 

- Ansible playbooks are just yaml files 

```yaml 

---
- name: First Basic Playbook 
  hosts: localhost 
  tasks:
  - name: Test Connectivity 
    ping:
  - name: Print output
    debug: msg="Alright!!"
```

- Here **localhost** means run on the same machine 
- when we are running this playbook we are pinging the same machine and echoing to terminal 

## Running playbooks 

```bash 

ansible-playbook first-playbook.yml 
# To Run the playbooks 

```

```bash 

ansible-playbook --syntax-check first-playbook.yml
# To check if playbook has any syntax errors before running the playbooks

```

## Playbook To install nginx and start it via service 


```yml 

--- 
- name: Installing nginx and start the service
  hosts: localhost 
  become: yes 
  tasks: 
  - name: Update apt packages 
    apt: 
     update-cache: yes

  - name: Install nginx using apt
    apt: 
      name: nginx 
      state: present 
  
  - name: Start nginx service
    service: 
      name: nginx
      state: started
      enabled: true

```

- Here `become:yes` means run as root previleages like sudo 
- `update-cache` means sudo apt update  

## Check all built in modules in ansible 

https://docs.ansible.com/projects/ansible/latest/collections/ansible/index.html

