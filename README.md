# Домашнее задание к занятию 3 «Использование Ansible» Кошелев Дмитрий

# Подготовка к выполнению
Подготовьте в Yandex Cloud три хоста: для clickhouse, для vector и для lighthouse.
Репозиторий LightHouse находится по ссылке.
#Основная часть
Допишите playbook: нужно сделать ещё один play, который устанавливает и настраивает LightHouse.
При создании tasks рекомендую использовать модули: get_url, template, yum, apt.
Tasks должны: скачать статику LightHouse, установить Nginx или любой другой веб-сервер, настроить его конфиг для открытия LightHouse, запустить веб-сервер.
Подготовьте свой inventory-файл prod.yml.
Запустите ansible-lint site.yml и исправьте ошибки, если они есть.
Попробуйте запустить playbook на этом окружении с флагом --check.
Запустите playbook на prod.yml окружении с флагом --diff. Убедитесь, что изменения на системе произведены.
Повторно запустите playbook с флагом --diff и убедитесь, что playbook идемпотентен.
Подготовьте README.md-файл по своему playbook. В нём должно быть описано: что делает playbook, какие у него есть параметры и теги.
Готовый playbook выложите в свой репозиторий, поставьте тег 08-ansible-03-yandex на фиксирующий коммит, в ответ предоставьте ссылку на него.

### РЕШЕНИЕ:
# Ansible project: LightHouse

## Что делает playbook
Устанавливает и настраивает LightHouse на хосте `lighthouse-01`:
- устанавливает пакеты `nginx` и `unzip`;
- скачивает архив статики LightHouse с GitHub;
- распаковывает статику в `/var/www/lighthouse`;
- разворачивает конфиг nginx из шаблона `templates/lighthouse_nginx.conf.j2`;
- включает сайт в nginx, удаляет дефолтный сайт;
- запускает и включает сервис nginx.

## Параметры (vars в play)
- `lighthouse_archive_url` — URL архива со статикой (по умолчанию `https://github.com/VKCOM/lighthouse/archive/refs/heads/master.tar.gz`);
- `lighthouse_root` — каталог для статики (`/var/www/lighthouse`);
- `nginx_conf_path` — путь к конфигу nginx (`/etc/nginx/sites-available/lighthouse.conf`).

## Теги
Теги не используются, playbook запускается целиком.

## Запуск
```bash
ansible-playbook -i inventory/prod.yml site.yml --diff
```

![Задание 1](./img/1.png);
![Задание 1](./img/2.png);
![Задание 1](./img/3.png);