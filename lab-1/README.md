# Лабораторная работа №1

## Ansible

Цель: Разработайте Ansible-роль для установки и настройки Opensearch и Opensearch Dashboards 3.8 в режиме single-node на удаленной Linux-машине. Роль должна обеспечивать установку выбранной версии, настройку системы и сервиса, запуск и автоматическое применение изменений конфигурации.

### Первый этап. Код.

Для выполнения работы использовались две машины: управляющая с установленным Linux Mint и Ansible, а также удалённая управляемая машина с Ubuntu Server 24.04 LTS. Установка Ansible и проверка доступа ведомой машины прошли гладко и без ошибок. С помощью ansible-galaxy был сформирован каркас будущей роли Opensearch, файлы которого изменялись при разработке.

Написание кода проблем не вызвало. Проблемы появились при запуске, но об этом дальше.

На рисунках 1-2 представлены проверка SSH-подключения к удалённой машине и проверка возможности выполнения команд Ansible с повышением привилегий.

![Рисунок 1 - Проверка](./images/img-1.png)
![Рисунок 2 - Проверка](./images/img-2.png)

Роль была создана из шаблонных частей:
- tasks - установка зависимостей, подключение репозиториев, установка OpenSearch и Dashboards, настройка и проверка служб
- defaults - пользовательские параметры с заданными значениями по умолчанию
- vars - внутренние переменные, необходимые для подключения официальных репозиториев
- templates - шаблоны Jinja2 для формирования конфигурационных файлов
- handlers - обработчики изменений конфигурации, выполняющие перезапуск соответствующих служб
- files - конфигурация systemd для увеличения времени запуска OpenSearch
- meta - метаданные роли

Основные параметры вынесены в defaults и позволяют изменять настройки без редактирования задач и шаблонов. По умолчанию используются OpenSearch и Dashboards версии 3.8.0, имя кластера opensearch-lab, REST API на порту 9200 и веб-интерфейс на порту 5601. Сам веб-интерфейс принимает подключения на всех сетевых интерфейсах для доступа с управляющей машины. Для проверки готовности API предусмотрено до 120 попыток с интервалом 5 секунд.

### Второй этап. Запуск.

Для проверки и запуска использовалось всего 2 команды:
```bash
ansible opensearch -m ansible.builtin.ping
ansible-playbook site.yaml -K
```
Первая проверяет доступ к ведомой машине, а вторая запускает саму автоматизациюЮ прописанную в плейбуке site.yaml, где ansible уже сам читает где брать хостов (inventory) и что с ними делать (roles)

При запуске наиболее частыми были ошибки:
- ошибки в написании и настройке отдельных задач
- неправильные переменные окружения, которые ломали задачи
- потеря интернет доступа к ведомому
- Добавление пароля по требованию OpenSearch; изменение пароля, ибо прошлый слабый; удаление пароля, ведь от этого можно вообще избавиться

Для самой виртуальной машины также пришлось увеличить допустимое время запуска OpenSearch через дополнительную конфигурацию systemd.

Многократно отлаживая файлы наконец-то был совершён успешный запуск без ошибок. Ниже представлен укороченный терминальный вывод успешного запуска.

```text
PLAY [Install and configure OpenSearch] 

TASK [Gathering Facts] 
ok: [opensearch1]

TASK [opensearch : Check supported operating system] 
ok: [opensearch1] => {
    "changed": false,
    "msg": "All assertions passed"
}

TASK [opensearch : Install system dependencies] 
ok: [opensearch1]

TASK [opensearch : Add OpenSearch repository] 
ok: [opensearch1]

TASK [opensearch : Add OpenSearch Dashboards repository] 
ok: [opensearch1]

TASK [opensearch : Update APT cache] 
skipping: [opensearch1]

TASK [opensearch : Install OpenSearch and OpenSearch Dashboards] 
ok: [opensearch1]

TASK [opensearch : Create OpenSearch systemd override directory]
ok: [opensearch1]

TASK [opensearch : Configure OpenSearch startup timeout]
ok: [opensearch1]

TASK [opensearch : Remove OpenSearch Dashboards security plugin]
changed: [opensearch1]

TASK [opensearch : Configure OpenSearch]
changed: [opensearch1]

TASK [opensearch : Apply pending OpenSearch configuration changes]

RUNNING HANDLER [opensearch : Restart OpenSearch]
changed: [opensearch1]

RUNNING HANDLER [opensearch : Restart OpenSearch Dashboards]
changed: [opensearch1]

TASK [opensearch : Enable and start OpenSearch]
changed: [opensearch1]

TASK [opensearch : Wait for OpenSearch API]
ok: [opensearch1]

TASK [opensearch : Validate OpenSearch cluster health]
ok: [opensearch1] => {
    "changed": false,
    "msg": "All assertions passed"
}

TASK [opensearch : Configure OpenSearch Dashboards]
changed: [opensearch1]

TASK [opensearch : Apply pending Dashboards configuration changes]

RUNNING HANDLER [opensearch : Restart OpenSearch Dashboards]
changed: [opensearch1]

TASK [opensearch : Enable and start OpenSearch Dashboards]
changed: [opensearch1]

TASK [opensearch : Wait for OpenSearch Dashboards]
ok: [opensearch1]

TASK [opensearch : Display OpenSearch cluster information]
ok: [opensearch1] => {
    "msg": [
        "Cluster: opensearch-lab",
        "Status: green",
        "Nodes: 1",
        "Data nodes: 1"
    ]
}

PLAY RECAP
opensearch1: ok=20   changed=8    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0   
```

### Третий этап. Проверка.

После успешного выполнения роли на удалённой машине были проверены состояния OpenSearch и OpenSearch Dashboards. Обе службы находились в активном состоянии. Основная проверка OpenSearch (`curl http://127.0.0.1:9200/_cluster/health?pretty`) показала:
```json
{
  "cluster_name" : "opensearch-lab",
  "status" : "green",
  "timed_out" : false,
  "number_of_nodes" : 1,
  "number_of_data_nodes" : 1,
  "discovered_master" : true,
  "discovered_cluster_manager" : true,
  "active_primary_shards" : 4,
  "active_shards" : 4,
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

Показательным результатом работы стал доступ к сайту по порту 5601 с ведущей машины, представленный на рисунке 3.

![Рисунок 3 - Проверка](./images/img-3.png)

### Четвёртый этап. Полученные знания.

Благодаря данной работе был получен опыт работы с Ansible, благодаря которому в дальнейшем (в пет проекте умного дома скорее всего и в профессиональной деятельности NetDevOps) будет проще работать. Дополнительным бонусом был почищен ведомый ноутбук, ибо ВМ на нём просто не запускалась из-за мусора на диске от прошлых ВМ.