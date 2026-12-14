# Ansible: Opensearch + Dashboards

## Окружение

| Система                       | Характеристики                                                            |
| ----------------------------- | ------------------------------------------------------------------------- |
| **Host (управляющая машина)** | Ubuntu 24.04.5 LTS, Intel Core i5-11400H (6 ядер / 12 потоков), RAM 23 ГБ |
| **Виртуализация**             | Oracle VirtualBox, VM с 4 vCPU, RAM 8 ГБ, диск 30 ГБ                      |
| **VM (целевая машина)**       | Ubuntu 24.04.4 LTS, Python 3.12.3, OpenSSH Server 9.6                     |
| **Ansible**                   | Ansible 14.5.0, ansible-core 2.21.5, Python 3.12.3                        |
| **Сеть**                      | Host-only: `192.168.56.1` (Host) ↔ `192.168.56.10` (VM); SSH — порт 22    |

> [!WARNING]
> Я храню репозитории на расшаренном под две системы диске под NTFS.
> Ansible ругается на world writable directory, поэтому указываем на конфиг принудительно.
>
> ```bash
> export ANSIBLE_CONFIG="$PWD/ansible.cfg"
> ```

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

### Написание роли

Способом установки OpenSearch выбираем [tar.gz](https://docs.opensearch.org/latest/install-and-configure/install-opensearch/tar/), на той же странице был найдена готовая роль для референса. Самые понятные части были реализованы вручную, детали сгенерированы. Основное описание роли в соответствующем [README](./roles/opensearch/README.md).

```txt
roles/opensearch/
├── defaults
│   └── main.yml
├── handlers
│   └── main.yml
├── meta
│   └── main.yml
├── tasks
│   ├── main.yml
│   ├── system.yml
│   ├── opensearch.yml
│   ├── dashboards.yml
│   └── verify.yml
├── templates
│   ├── 99-opensearch.conf.j2
│   ├── jvm-heap.options.j2
│   ├── opensearch.env.j2
│   ├── opensearch-dashboards.service.j2
│   ├── opensearch_dashboards.yml.j2
│   ├── opensearch.service.j2
│   └── opensearch.yml.j2
├── tests
│   ├── inventory
│   └── test.yml
├── vars
│   └── main.yml
└── README.md
```

#### meta - мета-информация по роли

Пишем название роли, описание, автора, теги. В поддерживаемых платформах указываем Ubuntu24.04 (noble), на которой выполнялось тестирование.

```yml
---
galaxy_info:
    role_name: opensearch
    author: Ivan Sakulin (OneTwoZzzPlus)
    description: Install and configure OpenSearch and OpenSearch Dashboards on single-node mode
    license: MIT
    min_ansible_version: "2.15"
    platforms:
        - name: Ubuntu
          versions:
              - noble
    galaxy_tags:
        - opensearch
        - dashboards
        - database
        - search
dependencies: []
```

#### defaults - публичные переменные

На откуп пользователю вынес всё, что меняется от стенда к стенду: версии дистрибутивов и параметры скачивания (чтобы обновляться или ходить через локальное зеркало без правки тасок), сетевые интерфейсы и порты (по умолчанию всё зажато на 127.0.0.1 для безопасности, но легко открывается наружу в инвентаре), лимиты JVM heap и vm.max_map_count под железо конкретной машины, пути для данных и логов (под отдельный диск), а также таймауты и ретраи API-проверки под скорость запуска узла. При этом внутренние пути установки в /opt, системные конфиги и сервисные пользователи оставил в vars/main.yml как инварианты самой роли, чтобы пользователь случайно не сломал связность юнитов и шаблонов.

```yml
---
# Релизы OpenSearch и Dashboards
opensearch_version: "3.8.0"
opensearch_dashboards_version: "{{ opensearch_version }}"
opensearch_download_base_url: "https://artifacts.opensearch.org/releases/bundle"
opensearch_download_timeout: 600

# Параметры узла OpenSearch
opensearch_cluster_name: "opensearch-single-node"
opensearch_node_name: "{{ inventory_hostname }}"
opensearch_network_host: "127.0.0.1"
opensearch_http_port: 9200
opensearch_transport_port: 9300
opensearch_heap_size: "2g"
opensearch_vm_max_map_count: 262144

# Пути к данным и журналам
opensearch_data_dir: "/var/lib/opensearch"
opensearch_log_dir: "/var/log/opensearch"

# Настройки OpenSearch Dashboards
opensearch_dashboards_server_host: "127.0.0.1"
opensearch_dashboards_server_port: 5601
opensearch_dashboards_opensearch_url: "http://{{ opensearch_network_host }}:{{ opensearch_http_port }}"

# Проверка готовности OpenSearch
opensearch_api_url: "http://{{ opensearch_network_host }}:{{ opensearch_http_port }}"
opensearch_api_retries: 30
opensearch_api_delay: 5
opensearch_api_timeout: 5
```

#### vars - приватные переменные

Закрытыми параметрами задаем пути и сервисных пользователей.

```yml
---
_opensearch_arch_map:
    x86_64: x64
    aarch64: arm64

_opensearch_install_parent: "/opt"
_opensearch_current_dir: "/opt/opensearch"
_opensearch_dashboards_current_dir: "/opt/opensearch-dashboards"
_opensearch_config_dir: "/opt/opensearch/config"
_opensearch_dashboards_config_dir: "/etc/opensearch-dashboards"
_opensearch_env_file: "/etc/default/opensearch"
_opensearch_cache_dir: "/var/cache/opensearch-ansible"
_opensearch_service_user: "opensearch"
_opensearch_service_group: "opensearch"
_opensearch_dashboards_user: "opensearch-dashboards"
_opensearch_dashboards_group: "opensearch-dashboards"
```

#### templates

```bash
templates
├── 99-opensearch.conf.j2             # задает vm.max_map_count - лимит отображений памяти (mmap)
├── jvm-heap.options.j2               # задает лимиты размера кучи для JVM
├── opensearch.env.j2                 # задает пути расположения компонентов
├── opensearch-dashboards.service.j2  # unit-файл сервиса dashboards
├── opensearch_dashboards.yml.j2      # конфигурация dashboards
├── opensearch.service.j2             # unit-файл сервиса opensearch
└── opensearch.yml.j2                 # конфигурация opensearch
```

#### handlers

Указываем перезапуски и перечитывание конфигурации.

```yml
---
- name: Перечитывание конфигурации systemd
  ansible.builtin.systemd:
      daemon_reload: true
  when: not ansible_check_mode

- name: Перезапуск OpenSearch
  ansible.builtin.systemd:
      name: opensearch.service
      state: restarted
  when: not ansible_check_mode

- name: Перезапуск OpenSearch Dashboards
  ansible.builtin.systemd:
      name: opensearch-dashboards.service
      state: restarted
  when: not ansible_check_mode
```

#### tasks

Чтобы наглядно было понятна схема установки, превратил последовательность задач в схему.

```mermaid
flowchart LR
  S1["Проверка параметров и подготовка ОС<br/>(system.yml)"] --> S2["Установка и настройка OpenSearch<br/>(opensearch.yml)"]
  S2 --> S3["Проверка готовности OpenSearch через API<br/>(verify.yml)"]
  S3 --> S4["Установка и настройка OpenSearch Dashboards<br/>(dashboards.yml)"]
```

##### `system.yml`

```mermaid
flowchart TD
  T1["Проверка целевой платформы и параметров релиза"] --> T2["Установка системных утилит"]

  subgraph B_USERS["Подготовка системных пользователей"]
    direction LR
    U1["Создание группы OpenSearch"] --> U2["Создание пользователя OpenSearch"]
    U2 --> U3["Создание группы OpenSearch Dashboards"]
    U3 --> U4["Создание пользователя OpenSearch Dashboards"]
  end

  subgraph B_SYSCTL["Настройка vm.max_map_count"]
    direction LR
    M1["Создание постоянной настройки vm.max_map_count"] --> M2["Чтение текущего vm.max_map_count"]
    M2 --> M3["Применение vm.max_map_count без перезагрузки"]
  end

  T2 --> B_USERS
  B_USERS --> B_SYSCTL
  B_SYSCTL --> T3["Создание каталогов данных, журналов, конфигурации и кэша"]
```

##### `opensearch.yml`

```mermaid
flowchart TD
  B_INSTALL["Установка OpenSearch из официального tar-архива"]

  subgraph B_CFG["Конфигурация OpenSearch"]
    direction LR
    C1["Установка переменных окружения OpenSearch"] --> C2["Создание каталога дополнительных JVM-параметров"]
    C2 --> C3["Настройка размера JVM heap"]
    C3 --> C4["Генерация конфигурации OpenSearch"]
    C4 --> C5["Установка systemd unit OpenSearch"]
  end

  B_INSTALL --> B_CFG
  B_CFG --> F1["Применение накопленных изменений OpenSearch до запуска"]
  F1 --> R1["Включение и запуск OpenSearch"]
```

##### `verify.yml`

```mermaid
flowchart LR
  V1["Применение уведомлённых изменений перед проверкой"] --> V2["Ожидание готовности OpenSearch через REST API"]
  V2 --> V3["Проверка версии OpenSearch через API"]
```

##### `dashboards.yml`

```mermaid
flowchart LR
  B_D_INSTALL["Установка OpenSearch Dashboards из официального tar-архива"] --> DC1["Генерация конфигурации OpenSearch Dashboards"]
  DC1 --> DC2["Установка systemd unit OpenSearch Dashboards"]
  DC2 --> DF1["Применение накопленных изменений Dashboards до запуска"]
  DF1 --> DR1["Включение и запуск OpenSearch Dashboards"]
```

### Запуск и проверка

> Далеко не с первого раза роль отработала, но после всех танцев с тасками система заработала.

Запускаем плейбук с одной ролью.

```bash
ansible-playbook playbooks/main.yml
```

При повторных запусках, все `ok`, значит, была получена идемпотентная установка и конфигурация.

```bash
ivan@ivan-asus:/d/projects/infrastructure-as-code/opensearch$ export ANSIBLE_CONFIG="$PWD/ansible.cfg"
ivan@ivan-asus:/d/projects/infrastructure-as-code/opensearch$ ansible-playbook playbooks/main.yml

PLAY [Установка OpenSearch + Dashboards] ****************************************************

TASK [Gathering Facts] **********************************************************************
ok: [vm]

TASK [opensearch : Проверка целевой платформы и параметров релиза] **************************
ok: [vm] => {
    "changed": false,
    "msg": "All assertions passed"
}

TASK [opensearch : Установка системных утилит] **********************************************
ok: [vm]

TASK [opensearch : Создание группы OpenSearch] **********************************************
ok: [vm]

TASK [opensearch : Создание пользователя OpenSearch] ****************************************
ok: [vm]

TASK [opensearch : Создание группы OpenSearch Dashboards] ***********************************
ok: [vm]

TASK [opensearch : Создание пользователя OpenSearch Dashboards] *****************************
ok: [vm]

TASK [opensearch : Создание постоянной настройки vm.max_map_count] **************************
ok: [vm]

TASK [opensearch : Чтение текущего vm.max_map_count] ****************************************
ok: [vm]

TASK [opensearch : Применение vm.max_map_count без перезагрузки] ****************************
skipping: [vm]

TASK [opensearch : Создание каталогов данных, журналов, конфигурации и кэша] ****************
ok: [vm] => (item={'path': '/var/lib/opensearch', 'owner': 'opensearch', 'group': 'opensearch', 'mode': '0750'})
ok: [vm] => (item={'path': '/var/log/opensearch', 'owner': 'opensearch', 'group': 'opensearch', 'mode': '0750'})
ok: [vm] => (item={'path': '/etc/opensearch-dashboards', 'owner': 'root', 'group': 'opensearch-dashboards', 'mode': '0750'})
ok: [vm] => (item={'path': '/var/lib/opensearch-dashboards', 'owner': 'opensearch-dashboards', 'group': 'opensearch-dashboards', 'mode': '0750'})
ok: [vm] => (item={'path': '/var/cache/opensearch-ansible', 'owner': 'root', 'group': 'root', 'mode': '0755'})

TASK [opensearch : Получение сведений о каталоге OpenSearch нужной версии] ******************
ok: [vm]

TASK [opensearch : Получение архива OpenSearch с проверкой SHA512] **************************
skipping: [vm]

TASK [opensearch : Распаковка OpenSearch с владельцем сервисного пользователя] **************
skipping: [vm]

TASK [opensearch : Назначение сервисного пользователя владельцем дистрибутива OpenSearch] ***
ok: [vm]

TASK [opensearch : Создание стабильной ссылки на OpenSearch] ********************************
ok: [vm]

TASK [opensearch : Создание каталога GC-логов OpenSearch] ***********************************
ok: [vm]

TASK [opensearch : Удаление временного архива OpenSearch] ***********************************
ok: [vm]

TASK [opensearch : Установка переменных окружения OpenSearch] *******************************
ok: [vm]

TASK [opensearch : Создание каталога дополнительных JVM-параметров] *************************
ok: [vm]

TASK [opensearch : Настройка размера JVM heap] **********************************************
ok: [vm]

TASK [opensearch : Генерация конфигурации OpenSearch] ***************************************
ok: [vm]

TASK [opensearch : Установка systemd unit OpenSearch] ***************************************
ok: [vm]

TASK [opensearch : Применение накопленных изменений OpenSearch до запуска] ******************

TASK [opensearch : Включение и запуск OpenSearch] *******************************************
ok: [vm]

TASK [opensearch : Применение уведомлённых изменений перед проверкой] ***********************

TASK [opensearch : Ожидание готовности OpenSearch через REST API] ***************************
ok: [vm]

TASK [opensearch : Проверка версии OpenSearch через API] ************************************
ok: [vm] => {
    "changed": false,
    "msg": "All assertions passed"
}

TASK [opensearch : Получение сведений о каталоге Dashboards нужной версии] ******************
ok: [vm]

TASK [opensearch : Получение архива OpenSearch Dashboards] **********************************
skipping: [vm]

TASK [opensearch : Распаковка OpenSearch Dashboards] ****************************************
skipping: [vm]

TASK [opensearch : Назначение прав на файлы Dashboards] *************************************
ok: [vm]

TASK [opensearch : Создание стабильной ссылки на Dashboards] ********************************
ok: [vm]

TASK [opensearch : Проверка наличия Security plugin в OpenSearch Dashboards] ****************
ok: [vm]

TASK [opensearch : Удаление Security plugin из OpenSearch Dashboards] ***********************
skipping: [vm]

TASK [opensearch : Удаление временного архива OpenSearch Dashboards] ************************
ok: [vm]

TASK [opensearch : Генерация конфигурации OpenSearch Dashboards] ****************************
ok: [vm]

TASK [opensearch : Установка systemd unit OpenSearch Dashboards] ****************************
ok: [vm]

TASK [opensearch : Применение накопленных изменений Dashboards до запуска] ******************

TASK [opensearch : Включение и запуск OpenSearch Dashboards] ********************************
ok: [vm]

PLAY RECAP **********************************************************************************
vm                         : ok=31   changed=0    unreachable=0    failed=0    skipped=6    rescued=0    ignored=0
```

Проверяем доступность Opensearch с терминала хоста.

```json
$ curl -X GET "http://vm.local:9200/_cluster/health?pretty"
{
  "cluster_name" : "opensearch-single-node",
  "status" : "green",
  "timed_out" : false,
  "number_of_nodes" : 1,
  "number_of_data_nodes" : 1,
  "discovered_master" : true,
  "discovered_cluster_manager" : true,
  "active_primary_shards" : 5,
  "active_shards" : 5,
  "relocating_shards" : 0,
  "initializing_shards" : 0,
  "unassigned_shards" : 0,
  "delayed_unassigned_shards" : 0,
  "number_of_pending_tasks" : 0,
  "number_of_in_flight_fetch" : 0,
  "task_max_waiting_in_queue_millis" : 0,
  "active_shards_percent_as_number" : 100.0
}
```

Проверяем доступность и в Opensearch Dashboards c браузера хоста.

![os-dashboards](./graphics/os-dashboards.png)

### Вывод

Роль для развёртывания и настройки OpenSearch и OpenSearch Dashboards 3.8 в режиме single-node реализована, проверена на идемпотентность и работоспособность через REST API и веб-интерфейс. Практический опыт работы с Ansible уже был и актуальная документация по самому инструменту и официальные гайды по установке OpenSearch оказались структурированными и понятными - процесс прошёл без лишних сложностей. Работа мне понравилась.

## Лабораторная работа №2 - Тестирование с Molecule

Продолжаем работу по роли opensearch. Расширяем собственную роль настройкой безопасности и покрывает её автоматическими тестами в Molecule.

### Подготовка Security Plugin

#### Создание секретов в Vault

Создаем [`inventory/dev/group_vars/opensearch/vault.yml`](./inventory/dev/group_vars/opensearch/vault.yml).

```yml
---
vault_admin_password: "AdminPassword"
vault_admin_password_hash: "$2y$12$..."
vault_dashboards_password: "DashboardsPassword"
vault_logs_writer_password: "WriterPassword"
vault_logs_reader_password: "ReaderPassword"
vault_cluster_admin_password: "ClusterPassword"
```

Генерируем hash(vault_admin_password).

```bash
htpasswd -bnBC 12 "" 'AdminPassword' | tr -d ':\n';echo
```

Генерируем пароли.

```bash
for user in logs_writer logs_reader cluster_admin; do printf 'vault_%s_password: "%s"\n' "$user" "$(openssl rand -base64 48)"; done
```

Записываем пароль от Vault.

```bash
echo 'vault_pass' > ~/.vault_pass_iac
```

Укажем путь к паролю в [`ansible.cfg`](./ansible.cfg).

```toml
vault_password_file = ~/.vault_pass_iac
```

Шифруем [`inventory/dev/group_vars/opensearch/vault.yml`](./inventory/dev/group_vars/opensearch/vault.yml)

```hash
ansible-vault encrypt inventory/dev/group_vars/opensearch/vault.yml
```

Выносим admin_password для старта в открытые переменные в [`inventory/dev/group_vars/opensearch/vars.yml`](./inventory/dev/group_vars/opensearch/vars.yml).

```yml
---
opensearch_admin_password: "{{ vault_admin_password }}"
opensearch_admin_password_hash: "{{ vault_admin_password_hash }}"
opensearch_logs_writer_password: "{{ vault_logs_writer_password }}"
opensearch_logs_reader_password: "{{ vault_logs_reader_password }}"
opensearch_cluster_admin_password: "{{ vault_cluster_admin_password }}"
opensearch_dashboards_opensearch_password: "{{ vault_dashboards_password }}"
```

#### Объявление переменных для Security

Открытые переменные [`defaults/main.yml`](./roles/opensearch/defaults/main.yml).

```yml
# Настройки OpenSearch Dashboards
opensearch_dashboards_opensearch_url: "{{ opensearch_api_url }}"
opensearch_dashboards_opensearch_user: "kibanaserver"

# Доступ к REST API OpenSearch
opensearch_api_url: "https://{{ opensearch_network_host }}:{{ opensearch_http_port }}"
opensearch_admin_user: "admin"
opensearch_api_validate_certs: true

# Пользователи
opensearch_logs_writer_user: "logs_writer"
opensearch_logs_reader_user: "logs_reader"
opensearch_cluster_admin_user: "cluster_admin"

# Перезаписать существующим пользователям пароли
opensearch_security_force_user_password_update: false
```

Сразу переопределим под самоподписанные сертификаты [`inventory/dev/group_vars/all.yml`](./inventory/dev/group_vars/all.yml).

```yml
# Cертификаты самоподписанные
opensearch_api_validate_certs: false
```

В приватные переменные [`vars/main.yml`](./roles/opensearch/vars/main.yml) вынесем путь хранения и заголовок сертификатов.

```yml
_opensearch_certs_dir: "/opt/opensearch/config/certs"
_opensearch_node_dn: "CN=opensearch-node"
_opensearch_admin_dn: "CN=opensearch-admin"
```

#### Задачи для сертификатов

В [`tasks/certs.yml`](./roles/opensearch/tasks/certs.yml) создаём собственный корневой центр сертификации (CA) и подписываем им сертификат узла.

В [`tasks/main.yml`](./roles/opensearch/tasks/main.yml) подключим его.

```yml
---
- name: Проверка параметров и подготовка ОС
  ansible.builtin.import_tasks: system.yml

- name: Генерация сертификатов
  ansible.builtin.import_tasks: certs.yml

- name: Установка и настройка OpenSearch
  ansible.builtin.import_tasks: opensearch.yml

- name: Проверка готовности OpenSearch через API
  ansible.builtin.import_tasks: verify.yml

- name: Установка и настройка OpenSearch Dashboards
  ansible.builtin.import_tasks: dashboards.yml
```

#### Настроки Security Plugin в конфигурации Opensearch

Заменяем строку `plugins.security.disabled: true` настройками в [`templates/opensearch.yml.j2`](./roles/opensearch/templates/opensearch.yml.j2).

Далее напишем файл конфигурации пользователей Opensearch [`templates/internal_users.yml.j2`](./roles/opensearch/templates/internal_users.yml.j2).

```yml
# {{ ansible_managed }}
---
_meta:
  type: "internalusers"
  config_version: 2

{{ opensearch_admin_user }}:
  hash: {{ opensearch_admin_password_hash | to_json }}
  reserved: true
  backend_roles:
    - "admin"
  description: "Cluster admin for Ansible"

{% if opensearch_dashboards_password_hash is defined %}
{{ opensearch_dashboards_opensearch_user }}:
  hash: {{ opensearch_dashboards_password_hash | to_json }}
  reserved: true
  description: "OpenSearch Dashboards service account"
{% endif %}
```

Добавляем задачу в [`tasks/opensearch.yml`](./roles/opensearch/tasks/opensearch.yml) на установку этого файла конфигурации пользователей.

```yml
- name: Начальные пользователи Security plugin
  ansible.builtin.template:
      src: internal_users.yml.j2
      dest: "{{ _opensearch_config_dir }}/opensearch-security/internal_users.yml"
      owner: "{{ _opensearch_service_user }}"
      group: "{{ _opensearch_service_group }}"
      mode: "0640"
      force: false
  notify: Перезапуск OpenSearch
```

#### Добавляем данные доступа к проверке работоспособности

В [`tasks/verify.yml`](./roles/opensearch/tasks/verify.yml) добавим соответствующие параметры.

```yml
url_username: "{{ opensearch_admin_user }}"
url_password: "{{ opensearch_admin_password }}"
force_basic_auth: true
validate_certs: "{{ opensearch_api_validate_certs }}"
```

#### Поднимаем Security Plugin в Opensearch Dashboards

Дополним установку Dashboard [`tasks/dashboards.yml`](./roles/opensearch/tasks/dashboards.yml), заменим удаление Security Plugin его установкой и добавим установку сертификатов.

Также полностью заменим шаблон конфигурации [`templates/opensearch_dashboards.yml.j2`](./roles/opensearch/templates/opensearch_dashboards.yml.j2).

```yml
# Managed by Ansible. Local changes will be overwritten.

# Настройки веб-сервера Dashboards
server.host: { { opensearch_dashboards_server_host | to_json } }
server.port: { { opensearch_dashboards_server_port } }

# Подключение к OpenSearch
opensearch.hosts:
    - { { opensearch_dashboards_opensearch_url | to_json } }

# Сервисная учётная запись
opensearch.username: { { opensearch_dashboards_opensearch_user | to_json } }
opensearch.password: { { opensearch_dashboards_opensearch_password | to_json } }

# TLS для соединения Dashboards -> OpenSearch
opensearch.ssl.verificationMode: full
opensearch.ssl.certificateAuthorities:
    - { { (_opensearch_dashboards_config_dir ~ '/root-ca.pem') | to_json } }

# Заголовки Security Plugin
opensearch.requestHeadersAllowlist:
    - authorization
    - securitytenant

# Dashboards пока работает через HTTP
opensearch_security.cookie.secure: false
```

Отдельно для сервисных пользователей создадим файл задач [`tasks/security.yml`](./roles/opensearch/tasks/security.yml).

#### Проверка работы Security Plugin REST API

```json
$ curl -k -i https://vm.local:9200 ;echo
HTTP/2 401
www-authenticate: Basic realm="OpenSearch Security"
x-opensearch-version: OpenSearch/3.8.0 (opensearch)
content-type: text/plain; charset=UTF-8
content-length: 12

Unauthorized

$ curl -k -u admin:'AdminPassword' https://vm.local:9200 ;echo
{
  "name" : "vm",
  "cluster_name" : "opensearch-single-node",
  "cluster_uuid" : "nbTwZICUQFquNlKRrxEf1Q",
  "version" : {
    "distribution" : "opensearch",
    "number" : "3.8.0",
    "build_type" : "tar",
    "build_hash" : "e5a3c5691be87af6c12dbe3e158c59c04ee72973",
    "build_date" : "2026-08-01T18:48:00.452816924Z",
    "build_snapshot" : false,
    "lucene_version" : "10.5.0",
    "minimum_wire_compatibility_version" : "2.19.0",
    "minimum_index_compatibility_version" : "2.0.0"
  },
  "tagline" : "The OpenSearch Project: https://opensearch.org/"
}

$ curl -k -u admin:'AdminPassword' https://vm.local:9200/_plugins/_security/authinfo?pretty ;echo
{
  "user" : "User [name=admin, backend_roles=[admin], requestedTenant=null]",
  "user_name" : "admin",
  "user_requested_tenant" : null,
  "remote_address" : "192.168.56.1:56710",
  "backend_roles" : [
    "admin"
  ],
  "custom_attribute_names" : [ ],
  "roles" : [
    "all_access"
  ],
  "tenants" : {
    "global_tenant" : true,
    "admin_tenant" : true,
    "admin" : true
  },
  "principal" : null,
  "peer_certificates" : "0",
  "sso_logout_url" : null
}
```

### Часть 1. Ролевая модель

#### Создание шаблона и data stream logs

Создаем файл задач под ролевую конфигурацию [`tasks/roles.yml`](./roles/opensearch/tasks/roles.yml).

Подключаем его в [`tasks/main.yml`](./roles/opensearch/tasks/main.yml).

```yml
- name: Настройка ролевой модели OpenSearch
  ansible.builtin.import_tasks: security_roles.yml
```

Создаем Index Template `logs-data-stream-template` для data stream `logs`. В шаблоне определяем параметры первичного индекса, количество реплик и тип временного поля `@timestamp`. После применения шаблона создаем data stream `logs`. Проверка объектов выполняется через REST API. Реализуем проверку существования и актуальности шаблона, что обеспечивает идемпотентность задач.

```yml
---
- name: Создание шаблона и data stream "logs"
  block:
      - name: Определение шаблона data stream "logs"
        ansible.builtin.set_fact:
            _opensearch_logs_index_template:
                index_patterns:
                    - "logs"
                data_stream: {}
                priority: 500
                template:
                    settings:
                        number_of_shards: 1
                        number_of_replicas: 0
                    mappings:
                        properties:
                            "@timestamp":
                                type: date
        changed_when: false

      - name: Получение существующего шаблона "logs"
        ansible.builtin.uri:
            url: "{{ opensearch_api_url }}/_index_template/logs-data-stream-template"
            url_username: "{{ opensearch_admin_user }}"
            url_password: "{{ opensearch_admin_password }}"
            force_basic_auth: true
            validate_certs: "{{ opensearch_api_validate_certs }}"
            method: GET
            return_content: true
            status_code: [200, 404]
            timeout: "{{ opensearch_api_timeout }}"
        register: _opensearch_logs_template_current
        changed_when: false
        no_log: true

      - name: Создание шаблона data stream "logs"
        ansible.builtin.uri:
            url: "{{ opensearch_api_url }}/_index_template/logs-data-stream-template"
            url_username: "{{ opensearch_admin_user }}"
            url_password: "{{ opensearch_admin_password }}"
            force_basic_auth: true
            validate_certs: "{{ opensearch_api_validate_certs }}"
            method: PUT
            body_format: json
            body: "{{ _opensearch_logs_index_template }}"
            status_code: 200
            timeout: "{{ opensearch_api_timeout }}"
        when: >-
            _opensearch_logs_template_current.status == 404 or
            (_opensearch_logs_template_current.json.index_templates[0].index_template.index_patterns | default([])) !=
            _opensearch_logs_index_template.index_patterns or
            (_opensearch_logs_template_current.json.index_templates[0].index_template.data_stream | default(none)) !=
            _opensearch_logs_index_template.data_stream or
            (_opensearch_logs_template_current.json.index_templates[0].index_template.priority | default(0)) !=
            _opensearch_logs_index_template.priority or
            (_opensearch_logs_template_current.json.index_templates[0].index_template.template.settings | default({})) !=
            _opensearch_logs_index_template.template.settings or
            (_opensearch_logs_template_current.json.index_templates[0].index_template.template.mappings | default({})) !=
            _opensearch_logs_index_template.template.mappings
        no_log: true

      - name: Проверка существования data stream "logs"
        ansible.builtin.uri:
            url: "{{ opensearch_api_url }}/_data_stream/logs"
            url_username: "{{ opensearch_admin_user }}"
            url_password: "{{ opensearch_admin_password }}"
            force_basic_auth: true
            validate_certs: "{{ opensearch_api_validate_certs }}"
            method: GET
            return_content: true
            status_code: [200, 404]
            timeout: "{{ opensearch_api_timeout }}"
        register: _opensearch_logs_stream_current
        changed_when: false
        no_log: true

      - name: Создание data stream "logs"
        ansible.builtin.uri:
            url: "{{ opensearch_api_url }}/_data_stream/logs"
            url_username: "{{ opensearch_admin_user }}"
            url_password: "{{ opensearch_admin_password }}"
            force_basic_auth: true
            validate_certs: "{{ opensearch_api_validate_certs }}"
            method: PUT
            status_code: 200
            timeout: "{{ opensearch_api_timeout }}"
        when: _opensearch_logs_stream_current.status == 404
        no_log: true
```

#### Создание трёх ролей

Чтобы Ansible не отправлял PUT при каждом запуске без необходимости, сначала получаем существующие роли, затем создаём или обновляем только те, которые отсутствуют или отличаются от заданных.

```yml
- name: Создание ролей
  block:
      - name: Определение ролей Security Plugin
        ansible.builtin.set_fact:
            _opensearch_security_roles:
                # Только добавление документов в Data Stream logs.
                logs_writer:
                    description: "Write-only access to data stream logs"
                    cluster_permissions:
                        - "indices:data/write/bulk*"
                    index_permissions:
                        - index_patterns:
                              - "logs"
                          allowed_actions:
                              - "index"
                              - "indices:admin/resolve/index"
                          dls: ""
                          fls: []
                          masked_fields: []
                    tenant_permissions: []

                # Только чтение индексов и Data Stream с именами logs*.
                logs_reader:
                    description: "Read-only access to logs*"
                    cluster_permissions: []
                    index_permissions:
                        - index_patterns:
                              - "logs*"
                          allowed_actions:
                              - "read"
                          dls: ""
                          fls: []
                          masked_fields: []
                    tenant_permissions: []

                # Мониторинг и изменение только настроек кластера.
                cluster_admin:
                    description: "Cluster monitoring and settings management"
                    cluster_permissions:
                        - "cluster_monitor"
                        - "cluster:admin/settings/update"
                    index_permissions: []
                    tenant_permissions: []
        changed_when: false

      - name: Получение существующих Security-ролей
        ansible.builtin.uri:
            url: "{{ opensearch_api_url }}/_plugins/_security/api/roles/{{ item.key }}"
            url_username: "{{ opensearch_admin_user }}"
            url_password: "{{ opensearch_admin_password }}"
            force_basic_auth: true
            validate_certs: "{{ opensearch_api_validate_certs }}"
            method: GET
            return_content: true
            status_code: [200, 404]
            timeout: "{{ opensearch_api_timeout }}"
        loop: "{{ _opensearch_security_roles | dict2items }}"
        register: _opensearch_security_roles_current
        changed_when: false
        no_log: true

      - name: Создание или обновление Security-ролей
        ansible.builtin.uri:
            url: "{{ opensearch_api_url }}/_plugins/_security/api/roles/{{ item.key }}"
            url_username: "{{ opensearch_admin_user }}"
            url_password: "{{ opensearch_admin_password }}"
            force_basic_auth: true
            validate_certs: "{{ opensearch_api_validate_certs }}"
            method: PUT
            body_format: json
            body: "{{ item.value }}"
            status_code: [200, 201]
            return_content: true
            timeout: "{{ opensearch_api_timeout }}"
        loop: "{{ _opensearch_security_roles | dict2items }}"
        loop_control:
            index_var: _opensearch_security_role_index
        when: >-
            _opensearch_security_roles_current.results[_opensearch_security_role_index].status == 404 or
            (_opensearch_security_roles_current.results[_opensearch_security_role_index].json[item.key].cluster_permissions | default([])) != item.value.cluster_permissions or
            (_opensearch_security_roles_current.results[_opensearch_security_role_index].json[item.key].index_permissions | default([])) != item.value.index_permissions or
            (_opensearch_security_roles_current.results[_opensearch_security_role_index].json[item.key].tenant_permissions | default([])) != item.value.tenant_permissions
        no_log: true
```

#### Создание трёх внутренних пользователей

Пользователей создаём через internalusers API. Security Plugin принимает пароль в поле password, сам вычисляет хеш и хранит хеш, а не исходный пароль. Пароли в Ansible приходят из Vault; задачи скрыты через no_log.

```yml
- name: Создание внутренних пользователей
  vars:
      _opensearch_security_users:
          - username: "{{ opensearch_logs_writer_user }}"
            password: "{{ opensearch_logs_writer_password }}"

          - username: "{{ opensearch_logs_reader_user }}"
            password: "{{ opensearch_logs_reader_password }}"

          - username: "{{ opensearch_cluster_admin_user }}"
            password: "{{ opensearch_cluster_admin_password }}"

  block:
      - name: Проверка существования внутренних пользователей
        ansible.builtin.uri:
            url: "{{ opensearch_api_url }}/_plugins/_security/api/internalusers/{{ item.username }}"
            url_username: "{{ opensearch_admin_user }}"
            url_password: "{{ opensearch_admin_password }}"
            force_basic_auth: true
            validate_certs: "{{ opensearch_api_validate_certs }}"
            method: GET
            return_content: true
            status_code: [200, 404]
            timeout: "{{ opensearch_api_timeout }}"
        loop: "{{ _opensearch_security_users }}"
        register: _opensearch_security_users_current
        changed_when: false
        no_log: true

      - name: Создание отсутствующих пользователей или смена паролей
        ansible.builtin.uri:
            url: "{{ opensearch_api_url }}/_plugins/_security/api/internalusers/{{ item.item.username }}"
            url_username: "{{ opensearch_admin_user }}"
            url_password: "{{ opensearch_admin_password }}"
            force_basic_auth: true
            validate_certs: "{{ opensearch_api_validate_certs }}"
            method: PUT
            body_format: json
            body:
                password: "{{ item.item.password }}"
            status_code: [200, 201]
            return_content: true
            timeout: "{{ opensearch_api_timeout }}"
        loop: "{{ _opensearch_security_users_current.results }}"
        when: >-
            item.status == 404 or
            (opensearch_security_force_user_password_update | bool)
        no_log: true
```

#### Сопоставление пользователей с ролями

Отдельным этапом выполняем role mapping.

```yml
- name: Сопоставление пользователей и ролей
  block:
      - name: Определение сопоставлений пользователей и ролей
        ansible.builtin.set_fact:
            _opensearch_security_role_mappings:
                - role: logs_writer
                  username: "{{ opensearch_logs_writer_user }}"

                - role: logs_reader
                  username: "{{ opensearch_logs_reader_user }}"

                - role: cluster_admin
                  username: "{{ opensearch_cluster_admin_user }}"
        changed_when: false

      - name: Получение существующих role mappings
        ansible.builtin.uri:
            url: "{{ opensearch_api_url }}/_plugins/_security/api/rolesmapping/{{ item.role }}"
            url_username: "{{ opensearch_admin_user }}"
            url_password: "{{ opensearch_admin_password }}"
            force_basic_auth: true
            validate_certs: "{{ opensearch_api_validate_certs }}"
            method: GET
            return_content: true
            status_code: [200, 404]
            timeout: "{{ opensearch_api_timeout }}"
        loop: "{{ _opensearch_security_role_mappings }}"
        register: _opensearch_security_role_mappings_current
        changed_when: false
        no_log: true

      - name: Создание или обновление role mappings
        ansible.builtin.uri:
            url: "{{ opensearch_api_url }}/_plugins/_security/api/rolesmapping/{{ item.item.role }}"
            url_username: "{{ opensearch_admin_user }}"
            url_password: "{{ opensearch_admin_password }}"
            force_basic_auth: true
            validate_certs: "{{ opensearch_api_validate_certs }}"
            method: PUT
            body_format: json
            body:
                users:
                    - "{{ item.item.username }}"
                backend_roles: []
                and_backend_roles: []
                hosts: []
            status_code: [200, 201]
            return_content: true
            timeout: "{{ opensearch_api_timeout }}"
        loop: "{{ _opensearch_security_role_mappings_current.results }}"
        loop_control:
            index_var: _opensearch_security_mapping_index
        when: >-
            _opensearch_security_role_mappings_current.results[_opensearch_security_mapping_index].status == 404 or
            (_opensearch_security_role_mappings_current.results[_opensearch_security_mapping_index].json[item.item.role].users | default([])) != [item.item.username] or
            (_opensearch_security_role_mappings_current.results[_opensearch_security_mapping_index].json[item.item.role].backend_roles | default([])) != [] or
            (_opensearch_security_role_mappings_current.results[_opensearch_security_mapping_index].json[item.item.role].hosts | default([])) != [] or
            (_opensearch_security_role_mappings_current.results[_opensearch_security_mapping_index].json[item.item.role].and_backend_roles | default([])) != []
        no_log: true
```

#### Проверка пользователей и ролей

Проверим маппинг из Dev Tools.

![roles-users](./graphics/roles-users.png)
![roles-mapping](./graphics/roles-mapping.png)

Выполним запросы от лица пользователей.

![roles-check](./graphics/roles-check.png)

Неразрешенные действия не выполняются.

![roles-forbidden](./graphics/roles-forbidden.png)

### Часть 2. Автотесты

#### Настройка Molecule

Тесты будем проводить с помощью Molecule, конфигурацию расположим в [`roles/opensearch/molecule/default/`](./roles/opensearch/molecule/default/), а vm ради чистоты машины на тестах развернем через Vagrant.

```bash
molecule/
└── default/
    ├── Vagrantfile     # описание vm
    ├── molecule.yml    # конфигурация
    ├── inventory.yml   # инвентарь
    ├── create.yml      # плейбук создания vm
    ├── destroy.yml     # плейбук удаления vm
    ├── prepare.yml     # плейбук подготовки vm
    ├── converge.yml    # плейбук запуска роли opensearch
    ├── verify.yml      # запуск автотестов
    └── tasks/
        ├── request.yml
        ├── 00_health.yml
        ├── 01_writer.yml
        ├── 02_reader.yml
        └── 03_cluster_admin.yml
```

Напишем [`Vagrantfile`](./roles/opensearch/molecule/default/Vagrantfile).

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.box_version = "202510.26.0"
  config.vm.box_check_update = false

  config.vm.define "opensearch-molecule", primary: true do |machine|
    machine.vm.hostname = "opensearch-molecule"
    machine.vm.synced_folder ".", "/vagrant", disabled: true

    machine.vm.provider "virtualbox" do |vb|
      vb.memory = 8192
      vb.cpus = 4
      vb.gui = false
    end
  end
end
```

Загрузим box с Ubuntu24.04.

```bash
vagrant box add bento/ubuntu-24.04 \
  --provider=virtualbox \
  --architecture=amd64 \
  --box-version=202510.26.0
```

Настроим конфигурацию [`molecule.yml`](./roles/opensearch/molecule/default/molecule.yml), в ней зададим аналогичные настройки конфигурации Ansible, инфвентарь, исполняемые плейбуки для запуска и тестов, сценарий (порядок выполнения).

```yml
---
---
ansible:
    cfg:
        defaults:
            roles_path: ${MOLECULE_SCENARIO_DIRECTORY}/../../..
            host_key_checking: false
            interpreter_python: auto_silent
            retry_files_enabled: false
            vault_password_file: ${HOME}/.vault_pass_iac
        ssh_connection:
            pipelining: true

    executor:
        args:
            ansible_playbook:
                - --inventory=${MOLECULE_SCENARIO_DIRECTORY}/inventory.yml

    playbooks:
        create: create.yml
        destroy: destroy.yml
        prepare: prepare.yml
        converge: converge.yml
        verify: verify.yml

scenario:
    create_sequence:
        - create
        - prepare

    converge_sequence:
        - create
        - prepare
        - converge

    destroy_sequence:
        - destroy

    test_sequence:
        - destroy
        - syntax
        - create
        - prepare
        - converge
        - idempotence
        # - verify
        - destroy

verifier:
    name: ansible

dependency:
    name: galaxy
    enabled: false
```

Настроим инвентарь [`inventory.yml`](./roles/opensearch/molecule/default/inventory.yml) с динамическим выбором подключения.

```yml
---
all:
    children:
        molecule_opensearch:
            hosts:
                opensearch-molecule:
                    ansible_host: opensearch-molecule
                    ansible_connection: ssh
                    ansible_user: vagrant
                    ansible_ssh_common_args: >-
                        -F {{ (lookup('ansible.builtin.env', 'MOLECULE_EPHEMERAL_DIRECTORY') ~ '/vagrant/ssh_config') | quote }}
            vars:
                opensearch_network_host: "127.0.0.1"
                opensearch_dashboards_server_host: "127.0.0.1"
                opensearch_api_validate_certs: false
```

Реализуем плейбуки:

- [`create.yml`](./roles/opensearch/molecule/default/create.yml) создание временной VM,
- [`prepare.yml`](./roles/opensearch/molecule/default/prepare.yml) подготовка временной VM,
- [`converge.yml`](./roles/opensearch/molecule/default/converge.yml) установка роли opensearch,
- [`destroy.yml`](./roles/opensearch/molecule/default/destroy.yml) удаление временной VM.

> Для запуска перейдем в [`roles/opensearch`](./roles/opensearch/) и снесем тут переменную окружения `unset ANSIBLE_CONFIG`.

```bash
cd roles/opensearch
molecule matrix test  # вывести матрицу действий и плейбуков
molecule syntax       # проверка синтаксиса
molecule create       # создать машину
molecule converge     # запустить роль opensearch
molecule idempotence  # проверяем идемпотентность
molecule destroy      # удалить машину
molecule reset        # сбросить окружение
```

> [!WARNING]
> Во время первого запуска ошибка, некорректное имя, укажем `namespace` в [`meta/main.yml`](./roles/opensearch/meta/main.yml).
>
> Второй запуск выдал варнингов насчет отсутствующих частей: немного изменим [`molecule.yml`](./roles/opensearch/molecule/default/molecule.yml).

![molecule-matrix](./graphics/molecule-matrix.png)

#### Исправление ошибок роли

При установке на чистую машину обнаружилась проблема порядком работы с сертификатами, мы создаем их в поддиректории места установки ещё до установки, оттого установка падает.

Перенесем шаг из начала [`tasks/main.yml`](./roles/opensearch/tasks/main.yml), в момент после установки и до конфигурации в [`tasks/opensearch.yml`](./roles/opensearch/tasks/opensearch.yml).

```yml
- name: Генерация сертификатов
  ansible.builtin.import_tasks: certs.yml
```

Следующая проблема - неидемпотентность установки файла internal_users в [`tasks/opensearch.yml`](./roles/opensearch/tasks/opensearch.yml), исправим, добавив использование переменной с результатом проверки файла.

```yml
- name: Начальные пользователи Security plugin
  ansible.builtin.template:
      src: internal_users.yml.j2
      dest: "{{ _opensearch_config_dir }}/opensearch-security/internal_users.yml"
      owner: "{{ _opensearch_service_user }}"
      group: "{{ _opensearch_service_group }}"
      mode: "0640"
      force: true # вместо false ставим условие ниже
  notify: Перезапуск OpenSearch
  when:
      - not ansible_check_mode
      - not _opensearch_install_dir_stat.stat.exists
  no_log: true
```

После успешного запуска, пробуем idempotence и получаем ошибку из-за таски переназначения сервисного пользователя на сертификатах, указываем везде сервисного пользователя в [`tasks/certs.yml`](./roles/opensearch/tasks/certs.yml).

#### Тестовые сценарии

Описываем тесты в [`verify.yml`](./roles/opensearch/molecule/default/verify.yml), сами задачи располагаем в [`tasks/`](./roles/opensearch/molecule/default/tasks/).

```yml
---
- name: Функциональное тестирование OpenSearch
  hosts: molecule_opensearch
  gather_facts: false
  become: true
  vars_files:
      - "{{ playbook_dir }}/../../../../inventory/dev/group_vars/opensearch/vault.yml"
      - "{{ playbook_dir }}/../../../../inventory/dev/group_vars/opensearch/vars.yml"
  vars:
      test_version: "{{ opensearch_version | default('3.8.0') }}"
      test_url: "{{ opensearch_api_url | default('https://' ~ (opensearch_network_host | default('127.0.0.1')) ~ ':' ~ (opensearch_http_port | default(9200) | string)) }}"
      test_validate_certs: "{{ opensearch_api_validate_certs | default(true) }}"
      test_users:
          admin:
              username: "{{ opensearch_admin_user | default('admin') }}"
              password: "{{ opensearch_admin_password }}"
          writer:
              username: "{{ opensearch_logs_writer_user | default('logs_writer') }}"
              password: "{{ opensearch_logs_writer_password }}"
          reader:
              username: "{{ opensearch_logs_reader_user | default('logs_reader') }}"
              password: "{{ opensearch_logs_reader_password }}"
          cluster:
              username: "{{ opensearch_cluster_admin_user | default('cluster_admin') }}"
              password: "{{ opensearch_cluster_admin_password }}"
      test_logs_index: "logs-molecule-{{ test_id }}"
      test_other_index: "molecule-private-{{ test_id }}"
      test_document:
          "@timestamp": "{{ test_timestamp }}"
          message: "Molecule {{ test_id }}"
          molecule_id: "{{ test_id }}"
  module_defaults:
      ansible.builtin.uri:
          validate_certs: "{{ test_validate_certs }}"
          force_basic_auth: true
          body_format: json
          return_content: true
          follow_redirects: none
          use_netrc: false
          timeout: 15
  tasks:
      - name: Сценарий 0 — проверка установки
        ansible.builtin.import_tasks: tasks/00_health.yml

      - name: Уникальный идентификатор тестового запуска
        ansible.builtin.set_fact:
            test_id: "{{ lookup('ansible.builtin.password', '/dev/null', length=20, chars=['ascii_lowercase', 'digits']) }}"
            test_timestamp: "{{ now(utc=true, fmt='%Y-%m-%dT%H:%M:%SZ') }}"

      - name: Проверка ролевой модели
        block:
            - name: Создание временных индексов
              ansible.builtin.include_tasks: tasks/request.yml
              loop:
                  - "{{ test_logs_index }}"
                  - "{{ test_other_index }}"
              loop_control:
                  loop_var: fixture_index
              vars:
                  request:
                      actor: admin
                      method: PUT
                      path: "/{{ fixture_index }}"
                      expected: 200
                      body:
                          settings:
                              number_of_shards: 1
                              number_of_replicas: 0

            - name: Наполнение закрытого индекса контрольным документом
              ansible.builtin.include_tasks: tasks/request.yml
              vars:
                  request:
                      actor: admin
                      method: PUT
                      path: "/{{ test_other_index }}/_create/{{ test_id }}?refresh=true"
                      expected: 201
                      body: "{{ test_document }}"

            - name: Сценарий 1 — пользователь записи
              ansible.builtin.import_tasks: tasks/01_writer.yml

            - name: Сценарий 2 — пользователь чтения
              ansible.builtin.import_tasks: tasks/02_reader.yml

            - name: Сценарий 3 — администратор кластера
              ansible.builtin.import_tasks: tasks/03_cluster_admin.yml
        always:
            - name: Удаление временных индексов
              ansible.builtin.include_tasks: tasks/request.yml
              loop:
                  - "{{ test_logs_index }}"
                  - "{{ test_other_index }}"
              loop_control:
                  loop_var: fixture_index
              vars:
                  request:
                      actor: admin
                      method: DELETE
                      path: "/{{ fixture_index }}"
                      expected: [200, 404]
```

Сразу сделаем общую задачу `REST {{ request.actor }} — {{ request.method }} {{ request.path }}` в [`tasks/request.yml`](./roles/opensearch/molecule/default/tasks/request.yml) - обертку для http-запросов.

```yml
---
- name: "REST {{ request.actor }} — {{ request.method }} {{ request.path }}"
  ansible.builtin.uri:
      url: "{{ test_url }}{{ request.path }}"
      method: "{{ request.method }}"
      url_username: "{{ test_users[request.actor].username if request.actor != 'anonymous' else omit }}"
      url_password: "{{ test_users[request.actor].password if request.actor != 'anonymous' else omit }}"
      force_basic_auth: "{{ request.actor != 'anonymous' }}"
      body_format: "{{ 'json' if request.body is defined else 'raw' }}"
      body: "{{ request.body | default(omit) }}"
  register: api_result
  failed_when: false
  changed_when: false
  no_log: true

- name: "Проверка HTTP — {{ request.actor }} {{ request.method }} {{ request.path }}"
  ansible.builtin.assert:
      that:
          - api_result.status | default(-1) | int in (request.expected if request.expected is sequence else [request.expected])
      success_msg: "HTTP {{ api_result.status }} — ожидаемый результат"
      fail_msg: >-
          Ожидался HTTP {{ request.expected }},
          получен {{ api_result.status | default(-1) }}.
          Ответ сервера: {{ api_result.content | default('Нет ответа') }}
```

Наконец, запустим полный цикл работы с автотестами.

```bash
molecule test
```

![molecule-test](./graphics/molecule-test.png)

### Выводы

В ходе лабораторной работы расширил существующую Ansible-роль настройкой Security Plugin, реализовал ролевую модель с разграничением прав доступа и организовал хранение секретов с помощью Ansible Vault. Освоил Molecule и Vagrant, настроил автоматическое создание и удаление тестового окружения на базе VirtualBox. Реализовал четыре сценария функционального тестирования, проверяющие работоспособность OpenSearch, а также разрешённые и запрещённые действия пользователей через REST API.

Самым полезным оказалось тестирование на чистой машине: оно позволило обнаружить и исправить ошибки в порядке генерации сертификатов, начальной конфигурации пользователей и идемпотентности роли, которые не проявлялись на ранее настроенной VM.
