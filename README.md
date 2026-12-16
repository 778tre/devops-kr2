# Контрольная работа № 2 · Вариант 1

Веб-приложение на Flask считает обращения к главной странице и сохраняет счётчик в Redis. Исходный шаблон взят из [репозитория курса](https://gitverse.ru/dgimatdinov/kr2-template). Файл с паролем исключён из опубликованной истории.

Готовая конфигурация находится в ветке [kr2/variant-1](https://github.com/778tre/devops-kr2/tree/kr2/variant-1). Изменения можно проверить в [запросе на слияние № 1](https://github.com/778tre/devops-kr2/pull/1).

## Запуск на Ubuntu

Понадобятся Docker Engine с Compose, Nginx и OpenSSL. В корне проекта создайте локальный пароль только при первом запуске.

```bash
umask 077
test -e .env || printf 'REDIS_PASSWORD=%s\n' "$(openssl rand -hex 32)" > .env
docker compose up -d --build --wait
docker compose ps
curl -fsS http://127.0.0.1:8001/health
```

Контейнер приложения слушает порт 8001. На сервере порт привязан только к локальному адресу. Redis доступен по имени redis внутри сети backend. Том redis_data сохраняется после команды `docker compose down`. Флаг `-v` удалит том и счётчик.

## Настройка HTTPS

Создайте сертификат с именем api.devops.local и установите конфигурацию Nginx на отдельном учебном сервере. Если ключ уже существует, используйте его вместе с соответствующим сертификатом.

```bash
sudo test -e /etc/ssl/private/kr2.key || sudo openssl req -x509 -nodes -newkey rsa:2048 -days 365 -sha256 -subj '/CN=api.devops.local' -addext 'subjectAltName=DNS:api.devops.local' -keyout /etc/ssl/private/kr2.key -out /etc/ssl/certs/kr2.crt
sudo chmod 600 /etc/ssl/private/kr2.key
sudo install -m 644 deploy/nginx/kr2.conf /etc/nginx/sites-available/kr2
sudo ln -s /etc/nginx/sites-available/kr2 /etc/nginx/sites-enabled/kr2
sudo nginx -t && sudo systemctl reload nginx
```

Скопируйте на клиент только открытый сертификат kr2.crt. Укажите адрес ВМ в переменной VM_IP.

```bash
curl --resolve "api.devops.local:443:$VM_IP" --cacert kr2.crt https://api.devops.local/
curl --resolve "api.devops.local:443:$VM_IP" --cacert kr2.crt https://api.devops.local/whoami
```

Главная страница возвращает имя контейнера и число посещений. Путь /whoami показывает протокол, адрес клиента и имя сайта, переданные Nginx.
