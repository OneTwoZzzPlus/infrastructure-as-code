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
