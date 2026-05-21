   # Задание 1. Запуск Flask-приложения с volume и маппингом портов
## 1.1 Создаем файл app
  - vim app.py 
## 1.2 Создаем Dockerfile
  - vim Dockerfile
## 1.3 Сборка и запуск контейнера c маппингом портов
  - docker build -t flask-app .
  - docker run -d --name my-flask -p 5001:5000 -v $(pwd)/logs:/logs flask-app
## 1.4 Проверка
  - curl http://localhost:5001

   # Задание 2: Запуск py-http-server через docker-compose
## 1.1 Клонируем репозиторий и переходим в папку
  - git clone https://github.com/AnastasiyaGapochkina01/simple-docker-apps.git
  - cd simple-docker-apps/py-http-server
## 1.2 Создаем docker-compose.yml
  - vim docker-compose.yml
## 1.3 Запускаем и проверяем 
  - docker compose up -d
  - curl http://localhost:8001

   # Задание 3: Запуск cyberpunk-devops через docker-compose
## 1.1 Клонируем и заходим
  - git clone https://github.com/AnastasiyaGapochkina01/cyberpunk-devops.git
  - cd cyberpunk-devops
## 1.2 Создаем файл .env для хранения секретов БД:
  - vim .env
## 1.3 Напишем Dockerfile для backend:
  - vim Dockerfile
## 1.4 Создаем конфигурационный файл Nginx
  - vim default.conf
## 1.5 Запуск и проверка:
  - docker-compose up -d --build
  - curl http://localhost:81

### Доп команды для траблшутинга
 - sudo docker-compose ps
 - sudo docker-compose down -v   # Для того чтобы было видно, что он работает
 - sudo docker compose logs app --tail 20
 - sudo docker stop $(sudo docker ps -aq) 2>/dev/null
 - sudo docker rm $(sudo docker ps -aq) 2>/dev/null
