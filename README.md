# Домашнее задание к занятию 18.4 "`Работа с roles`" - `Маховский Виктор`

## Подготовка к выполнению

1. * Необязательно. Познакомьтесь с [LightHouse](https://youtu.be/ymlrNlaHzIY?t=929).
2. Создайте два пустых публичных репозитория в любом своём проекте: vector-role и lighthouse-role.
3. Добавьте публичную часть своего ключа к своему профилю на GitHub.

## Основная часть

Ваша цель — разбить ваш playbook на отдельные roles. 

Задача — сделать roles для ClickHouse, Vector и LightHouse и написать playbook для использования этих ролей. 

Ожидаемый результат — существуют три ваших репозитория: два с roles и один с playbook.

**Что нужно сделать**

1. Создайте в старой версии playbook файл `requirements.yml` и заполните его содержимым:

   ```yaml
   ---
     - src: git@github.com:AlexeySetevoi/ansible-clickhouse.git
       scm: git
       version: "1.13"
       name: clickhouse 
   ```

2. При помощи `ansible-galaxy` скачайте себе эту роль.
3. Создайте новый каталог с ролью при помощи `ansible-galaxy role init vector-role`.
4. На основе tasks из старого playbook заполните новую role. Разнесите переменные между `vars` и `default`. 
5. Перенести нужные шаблоны конфигов в `templates`.
6. Опишите в `README.md` обе роли и их параметры. Пример качественной документации ansible role [по ссылке](https://github.com/cloudalchemy/ansible-prometheus).
7. Повторите шаги 3–6 для LightHouse. Помните, что одна роль должна настраивать один продукт.
8. Выложите все roles в репозитории. Проставьте теги, используя семантическую нумерацию. Добавьте roles в `requirements.yml` в playbook.
9. Переработайте playbook на использование roles. Не забудьте про зависимости LightHouse и возможности совмещения `roles` с `tasks`.
10. Выложите playbook в репозиторий.
11. В ответе дайте ссылки на оба репозитория с roles и одну ссылку на репозиторий с playbook.

---

### Как оформить решение задания

Выполненное домашнее задание пришлите в виде ссылки на .md-файл в вашем репозитории.

---

### Ответ:

## Описание

Плейбук для развёртывания стека мониторинга:
1. Clickhouse — база данных для хранения логов
2. Vector — сборщик и парсер логов
```
https://github.com/mbrhard-devops/vector-role
```  
3. Lighthouse — веб-интерфейс для работы с Clickhouse
```
https://github.com/mbrhard-devops/lighthouse-role
```

## Скриншоты

### 1. Успешное выполнение плейбука
Запускаем `ansible-playbook site.yml -v`  
![Ansible-task 4-1](img/HW-18-4-1-1.png)

### 2. ClickHouse — база и таблица созданы
Проваливаемся в VM машину `ssh -i ~/.ssh/id_ed25519 vagrant@192.168.56.22` и проверяем `sudo clickhouse-client -q 'SHOW DATABASES' && sudo clickhouse-client -q 'SHOW TABLES FROM logs'`.  
![Ansible-task 4-2](img/HW-18-4-1-2.png)

### 3. Lighthouse доступен
Запускаем `curl -s http://192.168.56.20`  
![Ansible-task 4-3](img/HW-18-4-1-3.png)

### 4. Vector — конфигурация развёрнута
Запускаем `ssh -i ~/.ssh/id_ed25519 vagrant@192.168.56.21 "ls -la /etc/vector/vector.yml /etc/systemd/system/vector.service && head -5 /etc/vector/vector.yml && sudo systemctl is-enabled vector"`  
![Ansible-task 4-4](img/HW-18-4-1-4.png)

### 5. Репозиторий ДЗ
```
https://github.com/mbrhard-devops/home-18-4
```

---


