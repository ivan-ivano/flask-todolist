# Розгортання Flask-Todolist через Jenkins

Демонстраційний проєкт для варіанта № 21. Вихідний вебзастосунок належить [Christian Rotzoll і співавторам Flask-Todolist](https://github.com/rtzll/flask-todolist). У форку збережено оригінальний файл `LICENSE`. Налаштування CI/CD описано в `Jenkinsfile`, `compose.ci.yaml`, `sonar-project.properties` і `nginx-course.conf`.

## Локальні сервіси

| Сервіс | Адреса або ім’я |
| --- | --- |
| Jenkins | `http://127.0.0.1:8080/job/flask-todolist/` |
| SonarQube | `http://127.0.0.1:9000/dashboard?id=flask-todolist-course21` |
| Flask-Todolist через NGINX | `http://127.0.0.1:8081/` |
| Docker Hub | `ivanoivan/flask-todolist` |

Jenkins читає `Jenkinsfile` із `main` і після першого успішного отримання коду опитує Git приблизно раз на дві хвилини. Для Jenkins потрібен Windows-виконавець із Git, Docker CLI та доступом до Linux-контейнерів Docker Desktop. SonarScanner запускається в мережі `course21-quality`, де SonarQube доступний під іменем `sonarqube`. Секрети зберігаються в Jenkins Credentials.

| Ідентифікатор у Jenkins | Тип і призначення |
| --- | --- |
| `course21-flask-secret` | Secret text, ключ сесій Flask |
| `course21-sonar-token` | Secret text, токен аналізу проєкту SonarQube |
| `course21-dockerhub` | Username with password, обліковий запис Docker Hub і токен з правом читання та запису |

Після тестів Jenkins чекає рішення SonarQube Quality Gate, збирає образ із тегом за Git-комітом і розгортає його. Коли в Jenkins є `course21-dockerhub`, кожна успішно перевірена зміна автоматично публікується в Docker Hub, після чого Jenkins завантажує образ за тегом. До підключення облікових даних працює локальне розгортання. Параметр `PUBLISH_TO_HUB` під час ручного запуску вимагає публікації й зупиняє запуск, якщо дані доступу відсутні. Перевірка після розгортання зіставляє Git-коміт із міткою запущеного контейнера й перевіряє HTTP-відповідь через NGINX.

SQLite працює з файлом `/data/todolist.db` в іменованому томі Docker. Перед стартом вебзастосунку виконується явна міграція через `flask --app todolist db upgrade`, щоб команда та Gunicorn застосовували однакові параметри бази.

## Як перевірити роботу

1. Створити список і відмітити завдання виконаним через сайт на `127.0.0.1:8081`.
2. Запушити видиму зміну в `main` і дочекатися запуску з причиною зміни SCM у Jenkins.
3. Порівняти Git-коміт, версію в журналі Jenkins і вміст сторінки після оновлення. Для публікації додатково перевірити тег образу в Docker Hub.
4. Для сценарію блокування виконати контрольний запуск з навмисно невдалим тестом в окремій навчальній гілці та перевірити, що етап розгортання пропущено.
