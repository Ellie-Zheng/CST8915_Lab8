# CST8915 Lab 8 - CST8915 Full-stack Cloud-native Development: Deploying and Managing the Algonquin Pet Store (On Steroids)

- **Student Name**: Ellie Zheng
- **Student ID**: 041078727
- **Course**: CST8915 Full-stack Cloud-native Development
- **Semester**: Fall 2026

---

## Demo Video

🎥 [Watch Demo Video](https://youtu.be/aIUK0Aogyu8)

---

## Task 1: Build and Deploy My Docker Images

I first deployed the Pet Store on AKS using the course images. I then built and pushed my own Lab 8 images to Docker Hub under `elliezhengdev` and updated both Kubernetes manifests. I verified that all eight application services were running with my `:lab8` images. MongoDB and RabbitMQ continued to use their original images.

- [aps-all-in-one-Task1.yaml](./aps-all-in-one-Task1.yaml) configures the six application services, MongoDB, and RabbitMQ.
- [admin-tasks.yaml](./admin-tasks.yaml) configures Virtual Customer and Virtual Worker with my images.

## Task 2: Azure Managed Services

### Replace MongoDB with Azure Cosmos DB for MongoDB

In the lab, I used db.orders.find() to view the orders stored in MongoDB. Each order included a list of items and an order status. Azure Cosmos DB for MongoDB could store those same records in a database managed by Azure. It supports MongoDB drivers, so the Makeline Service could still work with the orders in a familiar way. The main benefit for this lab is that replacing a Pod would no longer affect the stored orders, and Azure would handle database infrastructure, patching, and backups. [Microsoft Learn: Azure Cosmos DB for MongoDB](https://learn.microsoft.com/en-us/azure/documentdb/documentdb-protocol-mongodb)

### Replace RabbitMQ with Azure Service Bus

Azure Service Bus could replace RabbitMQ by holding orders in a queue until the Makeline Service is ready to process them. From the simulator logs, I saw that the virtual customer submitted an order every 18 seconds, while the virtual worker processed one every 72 seconds. This helped me understand why the store needs a queue to hold orders while they wait to be processed. With Service Bus, those waiting orders would be stored outside the cluster, and I would no longer need to maintain a RabbitMQ Pod or its storage. [Microsoft Learn: Azure Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview)
