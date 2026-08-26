# Выполнил работу Овсянников Сергей

## Домашнее задание к занятию «Helm»

### Цель задания
Научиться устанавливать и обновлять приложения в Kubernetes с помощью Helm, а также управлять несколькими версиями приложения в разных окружениях.

---

### Задание 1. Подготовить Helm-чарт для приложения

Создан Helm-чарт `myapp` на основе стандартного шаблона. Упрощена структура чарта: оставлены только Deployment и Service. Образ приложения параметризован через переменные `image.repository` и `image.tag` в файле `values.yaml`, что позволяет гибко менять версию при деплое.

**Структура чарта создана:**
![Helm chart created](screenshots/01-helm-chart-created.png)

**Конфигурация values.yaml:**
![Values yaml configured](screenshots/02-values-yaml-configured.png)

> **Ключевые параметры чарта:**
> ```yaml
> image:
>   repository: nginx
>   tag: "1.25"
>   pullPolicy: IfNotPresent
> replicaCount: 1
> service:
>   type: ClusterIP
>   port: 80
> ```

---

### Задание 2. Запустить две версии в разных неймспейсах

Развёрнуты три релиза приложения с использованием одного чарта, но с разными значениями переменных:
-   `myapp-v1` в namespace `app1` → образ `nginx:1.25`
-   `myapp-v2` в namespace `app1` → образ `nginx:1.26`
-   `myapp-v3` в namespace `app2` → образ `nginx:alpine`

**Деплой трёх версий выполнен:**
![Helm deploy three versions](screenshots/03-helm-deploy-three-versions.png)

**Чарт упакован в архив:**
![Helm chart packaged](screenshots/04-helm-chart-packaged.png)

> **Команды деплоя:**
> ```bash
> helm install myapp-v1 ./myapp --namespace app1 --set image.tag="1.25"
> helm install myapp-v2 ./myapp --namespace app1 --set image.tag="1.26"
> helm install myapp-v3 ./myapp --namespace app2 --set image.repository="nginx" --set image.tag="alpine"
> ```
