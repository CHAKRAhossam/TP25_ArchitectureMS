# TP25 - Apache Kafka Event-Driven Architecture

## 📋 Description

Event-driven microservices using Apache Kafka for asynchronous messaging. Demonstrates producer-consumer pattern with Spring Boot and Kafka integration.

## 🛠️ Technologies

| Technology | Purpose |
|------------|--------|
| Java 17+ | Programming Language |
| Spring Boot 3.x | Application Framework |
| Apache Kafka | Message Broker |
| Spring Kafka | Kafka Integration |
| Docker | Kafka Deployment |

## 📁 Project Structure

```
TP25-Microservices/
├── gateway/               # API Gateway
├── car/                   # Car producer service
│   ├── controllers/
│   ├── services/
│   └── kafka/             # Kafka producer
├── client/                # Client consumer service
├── docker-compose.yml     # Kafka cluster
└── README.md
```

## 🚀 Getting Started

```bash
git clone https://github.com/CHAKRAhossam/TP25_ArchitectureMS.git
cd TP25_ArchitectureMS

# Start Kafka
docker-compose up -d

# Run services
mvn spring-boot:run
```

## 👤 Author

**CHAKRA Hossam**

## 📸 Screenshots
<img width="1611" height="910" alt="image" src="https://github.com/user-attachments/assets/1e6f979a-c79b-4ff9-82e1-807790be976a" />
<img width="1804" height="788" alt="image" src="https://github.com/user-attachments/assets/ad95c33d-512a-40a9-91d0-33edce50356f" />
<img width="1804" height="320" alt="image" src="https://github.com/user-attachments/assets/22d3f4f8-ab88-4f95-985d-5f32e22382a8" />
<img width="1804" height="293" alt="image" src="https://github.com/user-attachments/assets/06c1eeb6-8c43-495c-9d7f-c1e86f83a97e" />
<img width="1804" height="289" alt="image" src="https://github.com/user-attachments/assets/baeea4a3-172d-47f8-bca1-115e7a4746a9" />
