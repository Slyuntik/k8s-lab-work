# Kubernetes Lab: от Pod до Ingress

Лабораторная работа по развёртыванию веб-приложения в локальном кластере Kubernetes (kind).

## Выполненные этапы

1. **Pod** — запуск одного контейнера
2. **Deployment + Service** — три реплики, балансировка нагрузки, rolling update
3. **ConfigMap + Secret** — вынесение конфигурации и секретов
4. **Probes** — liveness и readiness проверки здоровья
5. **Ingress** — публичный вход с маршрутизацией
6. **Отладка** — поиск и исправление ошибок в манифесте
7. **HPA** — автомасштабирование при нагрузке (HorizontalPodAutoscaler)

## Технологии

- Kubernetes (kind)
- Docker
- kubectl
- NGINX Ingress Controller
- metrics-server

## Манифесты

Все манифесты находятся в папке `manifests/`:
- `01-pod.yaml`
- `02-deployment.yaml`
- `02-service.yaml`
- `03-config.yaml`
- `05-ingress.yaml`
- `06-broken.yaml`

## Как запустить

```bash
kind create cluster --name k8s-lab --config kind-config.yaml
kubectl apply -f manifests/
```
