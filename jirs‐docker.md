Чтобы развернуть JIRA и PostgreSQL в Docker, необходимо выполнить несколько шагов. Я приведу основные инструкции для развертывания обоих сервисов в Docker с использованием Docker Compose.

Шаг 1: Установите Docker и Docker Compose
Если у вас еще не установлены Docker и Docker Compose, скачайте и установите их с официальных сайтов:

Docker
Docker Compose
`Шаг 2: Подготовьте docker-compose.yml`
Создайте директорию для вашего проекта и внутри нее создайте файл docker-compose.yml, который будет описывать контейнеры для JIRA и PostgreSQL.

yaml
Копировать
`version: '3'`

`services:`
  `postgresql:`
    `image: postgres:13`
    `container_name: jira_postgres`
    `environment:`
      `POSTGRES_USER: jirauser`
      `POSTGRES_PASSWORD: jirapassword`
      `POSTGRES_DB: jiradb`
    `volumes:`
      `- postgres_data:/var/lib/postgresql/data`
    `networks:`
      `- jira_network`
    `restart: always`

  `jira:`
    `image: atlassian/jira-software:latest`
    `container_name: jira`
    `environment:`
      `- JIRA_HOME=/var/atlassian/application-data/jira`
      `- JIRA_DB_TYPE=postgres72`
      `- JIRA_DB_HOST=postgresql`
      `- JIRA_DB_PORT=5432`
      `- JIRA_DB_USER=jirauser`
      `- JIRA_DB_PASSWORD=jirapassword`
      `- JIRA_DB_NAME=jiradb`
    `ports:`
      `- "8080:8080"`
    `depends_on:`
      `- postgresql`
    `networks:`
      `- jira_network`
    `restart: always`

`volumes:`
  `postgres_data:`

`networks:`
  `jira_network:`
    `driver: bridge`
Шаг 3: Настройка контейнеров
В postgresql контейнере будет развернут PostgreSQL, который JIRA будет использовать для хранения данных. В переменных окружения задаются данные для подключения к базе (имя пользователя, пароль и имя базы данных).

В контейнере JIRA будет установлен сервер JIRA, и его конфигурация будет указывать на базу данных PostgreSQL.

Переменные окружения для JIRA:

JIRA_DB_HOST=postgresql — имя контейнера PostgreSQL.
JIRA_DB_USER, JIRA_DB_PASSWORD, JIRA_DB_NAME — параметры для подключения к базе данных.
Шаг 4: Запуск контейнеров
Перейдите в директорию, где находится ваш docker-compose.yml, и выполните команду для запуска сервисов:

bash
Копировать
docker-compose up -d
Эта команда скачает необходимые образы Docker (если они еще не скачаны) и развернет контейнеры для JIRA и PostgreSQL.

Шаг 5: Доступ к JIRA
После того как контейнеры запустятся, вы сможете зайти в JIRA, открыв браузер и перейдя по адресу:

arduino
Копировать
http://localhost:8080
Шаг 6: Завершение настройки JIRA
При первом запуске JIRA предложит пройти через процесс настройки (выбор языка, подключение к базе данных, создание учетной записи администратора и другие шаги). Все необходимые параметры для подключения к базе данных уже прописаны в docker-compose.yml.

После завершения настроек JIRA будет готова к использованию.

Теперь у вас есть работающая система JIRA с базой данных PostgreSQL, развернутая с использованием Docker.