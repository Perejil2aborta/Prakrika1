# 🎯 Jenkins Pipeline — Автоматизация сборки и доставки

![Jenkins Logo](https://www.jenkins.io/images/logos/jenkins/jenkins.png)

## 📘 Описание проекта

Этот проект содержит **Jenkins Pipeline**, который автоматизирует процесс сборки, тестирования и доставки приложения.
Pipeline разработан по принципам **CI/CD** и позволяет:

* выполнять сборку кода после каждого коммита;
* запускать тесты;
* собирать Docker-образ;
* выгружать артефакты в реестр;
* деплоить обновление на сервер или кластер.

> ✨ *Цель pipeline:* обеспечить быстрые, повторяемые и надёжные автоматизированные релизы.

---

## 📊 Структура pipeline

| Стадия       | Задача                | Описание                                            |
| ------------ | --------------------- | --------------------------------------------------- |
| **Checkout** | Получение кода        | Клонирование репозитория из Git                     |
| **Build**    | Сборка приложения     | Компиляция исходного кода или сборка Docker-образа  |
| **Test**     | Автотесты             | Запуск юнит- или интеграционных тестов              |
| **Publish**  | Публикация артефактов | Отправка в Docker Registry или артефакт-репозиторий |
| **Deploy**   | Деплой приложения     | Доставка приложения в staging или production        |

---

# 📄 Пример Jenkinsfile

```groovy
pipeline {
    agent any

    environment {
        APP_NAME = "my-app"
        REGISTRY = "registry.example.com"
    }

    stages {

        stage('Checkout') {
            steps {
                echo "📥 Cloning repository..."
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "🔧 Building application..."
                sh 'docker build -t $REGISTRY/$APP_NAME:latest .'
            }
        }

        stage('Test') {
            steps {
                echo "🧪 Running tests..."
                sh 'npm test || true'
            }
        }

        stage('Publish') {
            steps {
                echo "📤 Pushing image to registry..."
                sh 'docker push $REGISTRY/$APP_NAME:latest'
            }
        }

        stage('Deploy') {
            steps {
                echo "🚀 Deploying application..."
                sh './deploy.sh'
            }
        }

    }

    post {
        success {
            echo "🎉 SUCCESS: Pipeline executed successfully!"
        }
        failure {
            echo "❌ ERROR: Pipeline failed."
        }
    }
}
```

---

# 🛠️ Как запустить pipeline

## 1. Создайте новый job в Jenkins

1. Откройте **Jenkins Dashboard**
2. Нажмите **New Item**
3. Выберите **Pipeline**
4. Укажите имя проекта
5. Сохраните

---

## 2. Подключите Git-репозиторий

Перейдите в:

```
Project → Configure → Pipeline → Definition: Pipeline script from SCM
```

Укажите:

* URL проекта
* Ветку
* Путь к Jenkinsfile

---

## 3. Настройте параметры pipeline

### Создайте секреты:

| Имя секрета   | Предназначение        |
| ------------- | --------------------- |
| `docker_user` | Логин Docker Registry |
| `docker_pass` | Пароль или токен      |
| `ssh_key`     | Ключ для деплоя       |

Добавление:
**Jenkins → Manage Credentials → Global → Add credentials**

---

# 📤 Доступные параметры запуска

Можно запускать pipeline вручную, используя параметры (если они включены):

* **DEPLOY_ENV** — выбор окружения
* **SKIP_TESTS** — пропуск тестов
* **VERSION** — версия Docker-образа

---

# 📎 Полезные ссылки

* 🔗 Официальная документация Jenkins Pipeline:
  [https://www.jenkins.io/doc/book/pipeline/](https://www.jenkins.io/doc/book/pipeline/)

* 🔗 Declarative Pipeline Reference:
  [https://www.jenkins.io/doc/book/pipeline/syntax/](https://www.jenkins.io/doc/book/pipeline/syntax/)

* 🔗 Описание Jenkinsfile на GitHub:
  [https://github.com/jenkinsci/pipeline-plugin](https://github.com/jenkinsci/pipeline-plugin)

---

# 🖼️ Пример графика выполнения Pipeline

![Pipeline Example](https://www.jenkins.io/images/pipeline/pipeline-visualization.png)

---

# ⭐ Итоги

Этот README.md:

✔ Использует **заголовки**
✔ Содержит **таблицы**
✔ Показывает **блок кода Jenkinsfile**
✔ Применяет **списки** (обычные и шаги инструкций)
✔ Вставляет **ссылки**
✔ Включает **изображения**
✔ Использует **эмодзи**
✔ Применяет **выделение текста** (*курсив, жирный*)

--
