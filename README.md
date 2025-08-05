# RabbitMQ Basic Implementation

A simple Node.js implementation demonstrating basic RabbitMQ message queuing with producer and consumer patterns.

## 📋 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)

## 🎯 Overview

This project provides a basic implementation of RabbitMQ message broker using Node.js. It includes:

- **Producer**: Sends messages to a queue
- **Consumer**: Receives and processes messages from the queue
- **Durable queues**: Ensures messages persist even if RabbitMQ restarts

## 🔧 Prerequisites

Before running this project, ensure you have:

- **Node.js** (v14 or higher)
- **npm** (Node Package Manager)
- **RabbitMQ Server** running locally on port 5672

### Installing RabbitMQ

- **Windows**: Download from [RabbitMQ official website](https://www.rabbitmq.com/download.html)
- **macOS**: `brew install rabbitmq`
- **Linux**: `sudo apt-get install rabbitmq-server`

## 🚀 Installation

1. Clone or download this project
2. Navigate to the project directory
3. Install dependencies:

```bash
npm install
```

## 📁 Project Structure

```
rabbitmq-basic/
├── producer.js      # Message producer
├── consumer.js      # Message consumer
├── package.json     # Project dependencies
└── README.md        # This file
```

## 🚀 Usage

### 1. Start RabbitMQ Server

Make sure RabbitMQ is running:

```bash
# On Windows
rabbitmq-server start

# On macOS/Linux
sudo systemctl start rabbitmq-server
```

### 2. Run Consumer First

Open a terminal and run the consumer:

```bash
node consumer.js
```

The consumer will start listening for messages on the 'dicoding' queue.

### 3. Run Producer

Open another terminal and run the producer:

```bash
node producer.js
```

The producer will send a message to the queue.

### 4. Expected Output

**Consumer terminal:**

```
Pesan diterima: Selamat belajar message broker!
```

**Producer terminal:**

```
Pesan "Selamat belajar message broker!" telah dikirim ke antrian "dicoding"
```

## 🔍 How It Works

### Producer Flow

1. Connects to RabbitMQ server at `amqp://localhost`
2. Creates a channel for communication
3. Asserts (creates if not exists) a durable queue named 'dicoding'
4. Sends a message to the queue
5. Closes the connection after sending

### Consumer Flow

1. Connects to RabbitMQ server at `amqp://localhost`
2. Creates a channel for communication
3. Asserts the same durable queue 'dicoding'
4. Starts consuming messages from the queue
5. Processes each message as it arrives

## ⚙️ Configuration

### Connection String

Default connection: `amqp://localhost`

- **Host**: localhost (default)
- **Port**: 5672 (default)
- **Username**: guest (default)
- **Password**: guest (default)

### Queue Configuration

- **Queue Name**: `dicoding`
- **Durable**: true (messages survive broker restart)
- **No Ack**: true (auto-acknowledgment)

## 🛠️ Customization

### Change Queue Name

Edit both `producer.js` and `consumer.js`:

```javascript
const queue = "your-queue-name";
```

### Send Different Messages

In `producer.js`, modify the message:

```javascript
const message = "Your custom message here";
```

### Add Message Processing Logic

In `consumer.js`, enhance the consume callback:

```javascript
channel.consume(
  queue,
  (message) => {
    const content = message.content.toString();
    console.log(`Processing: ${content}`);
    // Add your processing logic here
  },
  {
    noAck: true,
  }
);
```

## 🐛 Troubleshooting

### Connection Issues

- **Error**: `ECONNREFUSED`
  - Solution: Ensure RabbitMQ server is running
  - Check: `rabbitmqctl status`

### Port Already in Use

- **Error**: Port 5672 is already in use
  - Solution: Kill existing RabbitMQ process or change port

### Permission Denied

- **Error**: Access refused for user 'guest'
  - Solution: Check RabbitMQ user permissions or create new user

### Module Not Found

- **Error**: `Cannot find module 'amqplib'`
  - Solution: Run `npm install` to install dependencies

## 📊 Monitoring

### RabbitMQ Management UI

Access the web interface at: `http://localhost:15672`

- **Username**: guest
- **Password**: guest

### Useful Commands

```bash
# Check RabbitMQ status
rabbitmqctl status

# List queues
rabbitmqctl list_queues

# List connections
rabbitmqctl list_connections
```

## 🎯 Next Steps

1. **Multiple Consumers**: Scale processing with multiple consumer instances
2. **Message Types**: Implement different message types and routing
3. **Error Handling**: Add proper error handling and retry mechanisms
4. **Persistence**: Store processed messages in a database
5. **Web Interface**: Create a web UI to send messages and view status
6. **Docker**: Containerize the application for easy deployment

## 📚 Learning Resources

- [RabbitMQ Tutorials](https://www.rabbitmq.com/getstarted.html)
- [amqplib Documentation](https://www.squaremobius.net/amqp.node/)
- [Message Queue Patterns](https://www.enterpriseintegrationpatterns.com/patterns/messaging/toc.html)

## 🤝 Contributing

Feel free to submit issues and pull requests to improve this basic implementation!

## 📄 License

This project is open source and available under the [ISC License](LICENSE).
