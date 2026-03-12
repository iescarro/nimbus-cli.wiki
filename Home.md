# 🌩️ Nimbus CLI

A lightweight command-line tool to manage user accounts and domain directories on a Linux server.

## ✨ Features
* Secure SSH tunneling for encrypted database transfers
* Multi-environment support with YAML configuration
* Cross-platform (Linux/macOS/Windows WSL)
* Simple commands for complex operations

## 🚀 Quick Start

### Initialize Configuration

```bash
nimbus init
```

Creates `nimbus.yaml` template in current directory.


## ⚙️ Configuration

Example `nimbus.yaml`:


```yaml
environments:
  app1:
    host: your-host.com
    ssh:
      port: 22
      user: your-ssh-user
      ssh_key: ~/.ssh/id_rsa
    databases:
      your-db:
        user: your-db-user
        password: your-db-password
        name: your-db-name
  app2:
    host: your-host2.com
    ssh:
      port: 22
      user: your-ssh-user
      ssh_key: ~/.ssh/id_rsa
    databases:
      your-db:
        user: your-db-user
        password: your-db-password
        name: your-db-name

```

## 💻 Commands

### Database Migration

```bash
nimbus db:migrate from_app:from_db to_app:to_db

nimbus db:backup
nimbus db:restore
```

### Process Flow:

* Establishes SSH connection to source
* Creates compressed database dump
* Securely transfers to destination
* Restores with schema validation

### Other Commands

```bash
nimbus --version            # Check CLI version
```