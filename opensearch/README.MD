# Ansible: Opensearch + Dashboards

## Окружение

| Система                       | Характеристики                                                            |
| ----------------------------- | ------------------------------------------------------------------------- |
| **Host (управляющая машина)** | Ubuntu 24.04.5 LTS, Intel Core i5-11400H (6 ядер / 12 потоков), RAM 23 ГБ |
| **Виртуализация**             | Oracle VirtualBox, VM с 4 vCPU, RAM 8 ГБ, диск 30 ГБ                      |
| **VM (целевая машина)**       | Ubuntu 24.04.4 LTS, Python 3.12.3, OpenSSH Server 9.6                     |
| **Ansible**                   | Ansible 14.5.0, ansible-core 2.21.5, Python 3.12.3                        |
| **Сеть**                      | Host-only: `192.168.56.1` (Host) ↔ `192.168.56.10` (VM); SSH — порт 22    |

## Лабораторная работа №1 - Ansible

### Подготовка машины

- Устанавливаем vm Ubuntu24.04,
- создаем пользователя `worker`,
- отключаем ввод пароля `worker` в `/etc/sudoers.d`,
- поднимаем сетевой интерфейс без DHCP,
- назначаем статическую адресацию на vm `192.168.56.10`,
- ставим `openssh-server`,
- на хосте пишем в `/etc/hosts` строку `192.168.56.10 vm.local`,
- пингуем `ping -c 4 vm.local`,
- отправляем ключи на vm `ssh-copy-id worker@vm.local`,
- проверяем подключение `ssh worker@vm.local "hostnamectl"`.

![neofetch-vm-ubuntu](./graphics/neofetch-vm-ubuntu.png)

### Подготовка Ansible

Пишем простенькую конфигурацию [`ansible.cfg`](./ansible.cfg).
Задаем пути к ролям, хостам и питону по умолчанию, выключаем проверку хоста.
Включаем pipelining, чтобы обойти стороной проблемы с requiretty и ускориться.

```toml
[defaults]
inventory = inventory/dev/hosts.ini
roles_path = roles
host_key_checking = False
interpreter_python = auto_silent

[ssh_connection]
pipelining = True
```

Создаем dev инвентарь c хостами [`inventory/dev/hosts.ini`](./inventory/dev/hosts.ini).

```toml
[opensearch]
vm ansible_host=192.168.56.10 ansible_user=worker
```

Добавляем в dev инвентарь пустой файл с групповыми переменными [`inventory/group_vars/all.yml`](./inventory/group_vars/all.yml).

Создаем плейбук просто для запуска роли [`playbooks/main.yml`](./playbooks/main.yml).

```yml
---
- name: Установка OpenSearch + Dashboards
  hosts: opensearch
  become: true

  roles:
      - opensearch
```

Инициализируем пустую роль

```bash
ansible-galaxy init roles/opensearch
```

Проверяем работоспособность окружения.

```bash
ansible opensearch -m ping
ansible-playbook playbooks/main.yml --check --diff
```

![ansible-ping-vm](./graphics/ansible-ping-vm.png)

> [!WARNING]
> Я храню репозитории на расшаренном под две системы диске под NTFS. Ansible ругается на world writable directory.
> Указываем на конфиг принудительно `export ANSIBLE_CONFIG="$PWD/ansible.cfg"`.

### Написание роли
