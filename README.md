# Person Detection API with RabbitMQ

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Ultralytics YOLO](https://img.shields.io/badge/YOLO11-Ultralytics-00FFFF?logo=yolo&logoColor=black)](https://docs.ultralytics.com/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Message%20Broker-FF6600?logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](.github/workflows/ci-actions.yml)

FastAPI service for person detection using **YOLO11** (`yolo11n.pt`), supporting both synchronous counting and asynchronous processing via **RabbitMQ** queues and database task tracking.

## Architecture & Flow

```text
                    ┌──────────────────────────┐
                    │   FastAPI (main.py)      │
                    └────┬──────────┬──────┬───┘
         sync / count    │          │      │  poll status
                         ▼          │      ▼
             analyze_image.py       │   database.py
             (YOLO11 sync)          │   (get_task)
                                    │
       enqueue (URL / path / file)  │
                                    ▼
                        producer.py / queue_1000_images.py
                                    │
                                    ▼
                         RabbitMQ  ◄── docker-compose.yml
                                    │
                                    ▼
                             consumer.py
                                    │
                                    ▼
                     analyze_image.py + database.py

