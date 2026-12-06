# Ansible and Docker Basics

## 1. Ansible Task – Install Nginx on Pathnex Server

```yaml
# Install Nginx on Pathnex Server

- name: Install nginx on pathnex server
  hosts: all
  become: yes
  tasks:
    - name: install nginx
      yum:
        name: nginx
        state: present
```

## 2. Docker – Installation and First Container

### Check Docker Version

```bash
docker --version
```

### Run First Container

```bash
docker run ubuntu echo "Hello pathnex"
```

## 3. Dockerfile

```dockerfile
FROM ubuntu:22.04
CMD ["echo", "Hello pathnex"]
```