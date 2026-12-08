# OpenSearch

Роль `opensearch` устанавливает OpenSearch и OpenSearch Dashboards из официальных tar-архивов, настраивает их для режима `single-node`, создаёт systemd-сервисы, включает автозапуск и проверяет готовность OpenSearch через REST API.

## Requirements

- Целевая система: Ubuntu 24.04 LTS.
- Ansible Core 2.15 или новее.
- Python 3 на целевой машине и права `become: true`.
- Доступ целевой машины к репозиториям Ubuntu и `artifacts.opensearch.org`.

## Role Variables

Основные пользовательские параметры задаются в `defaults/main.yml`:

| Переменная                          | По умолчанию               | Назначение                                       |
| ----------------------------------- | -------------------------- | ------------------------------------------------ |
| `opensearch_version`                | `3.8.0`                    | Версия OpenSearch                                |
| `opensearch_dashboards_version`     | `{{ opensearch_version }}` | Версия Dashboards; должна совпадать с OpenSearch |
| `opensearch_network_host`           | `127.0.0.1`                | Адрес прослушивания OpenSearch                   |
| `opensearch_http_port`              | `9200`                     | Порт REST API OpenSearch                         |
| `opensearch_dashboards_server_host` | `127.0.0.1`                | Адрес прослушивания Dashboards                   |
| `opensearch_dashboards_server_port` | `5601`                     | HTTP-порт Dashboards                             |
| `opensearch_heap_size`              | `2g`                       | Размер JVM heap                                  |
| `opensearch_data_dir`               | `/var/lib/opensearch`      | Каталог данных                                   |
| `opensearch_log_dir`                | `/var/log/opensearch`      | Каталог журналов                                 |
| `opensearch_vm_max_map_count`       | `262144`                   | Системный параметр `vm.max_map_count`            |
| `opensearch_api_retries`            | `30`                       | Количество попыток проверки API                  |
| `opensearch_api_delay`              | `5`                        | Пауза между попытками, секунд                    |

Остальные параметры загрузки и проверки API также доступны в `defaults/main.yml`. Для конкретного окружения значения можно переопределять через `group_vars`. Например, в `inventory/dev/group_vars/all.yml` адреса прослушивания заданы как `192.168.56.10`, чтобы сервисы были доступны с управляющей машины.

`vars/main.yml` содержит внутренние переменные роли (пути установки, системные пользователи и соответствие архитектур). Их не предполагается переопределять при обычном использовании роли.

## Dependencies

Внешние роли Ansible Galaxy не требуются.

## Example Playbook

```yaml
---
- name: Установка OpenSearch и Dashboards
  hosts: opensearch
  become: true
  roles:
      - role: opensearch
```

## License

MIT

## Author Information

Учебная роль для лабораторной работы по Ansible от Ivan Sakulin (OneTwoZzzPlus)
