# Person Detection with RabbitMQ

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Ultralytics YOLO](https://img.shields.io/badge/YOLO11-Ultralytics-00FFFF?logo=yolo&logoColor=black)](https://docs.ultralytics.com/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Message%20Broker-FF6600?logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](.github/workflows/ci-actions.yml)

A Python person-detection pipeline powered by **YOLO11** (`yolo11n.pt`), **RabbitMQ** task queues, and database persistence.

## Architecture & Flow

```mermaid
flowchart TD
    A["example.jpg / batch"] --> B["producer.py / queue_1000_images.py<br/>(publish jobs)"]
    B --> C

    subgraph Broker["Message Broker"]
        direction LR
        C["RabbitMQ"]
        DC["docker-compose.yml"]
        DC -. "runs" .-> C
    end

    C --> D["consumer.py<br/>(consume jobs)"]
    D --> E["analyze_image.py / get_number_of_people.py<br/>(YOLO11)"]
    D --> F["database.py<br/>(persist results)"]
```
