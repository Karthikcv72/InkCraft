# InkCraft

> A fault-tolerant real-time collaborative whiteboard powered by the **Raft Consensus Algorithm**.

InkCraft is a distributed collaborative drawing application that ensures all drawing operations remain consistent across multiple replica nodes, even during leader failures. The system uses the **Raft consensus algorithm** for leader election, log replication, and fault tolerance while providing a seamless real-time drawing experience through WebSockets.

---

## Features

- Real-time collaborative whiteboard
- Raft-based distributed consensus
- Automatic leader election
- Log replication across replicas
- Fault-tolerant architecture
- WebSocket-based live synchronization
- Gateway service for client communication
- Dockerized multi-node deployment

---

## Architecture

```
                +----------------+
                |    Frontend    |
                |  HTML + Canvas |
                +--------+-------+
                         |
                    WebSocket/HTTP
                         |
                +--------v--------+
                |    Gateway      |
                | Broadcast Layer |
                +--------+--------+
                         |
         ---------------------------------
         |               |               |
+--------v------+ +------v-------+ +------v-------+
|   Replica 1   | |   Replica 2  | |   Replica 3  |
|   (Leader)    | |  (Follower)  | |  (Follower)  |
+--------+------+ +------+--------+ +------+-------+
         \              |                 /
          \-------------+----------------/
                 Raft Consensus
```

---

## Tech Stack

### Backend
- Python
- aiohttp
- WebSockets
- Raft Consensus Algorithm

### Frontend
- HTML5
- CSS3
- JavaScript
- HTML Canvas

### Infrastructure
- Docker
- Docker Compose

---

## Project Structure

```
InkCraft/
│
├── frontend/
│   ├── index.html
│   └── board.html
│
├── gateway/
│   ├── main.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── replica/
│   ├── main.py
│   ├── raft/
│   │   ├── node.py
│   │   └── __init__.py
│   ├── Dockerfile
│   └── requirements.txt
│
└── docker-compose.yml
```

---

## Raft Implementation

InkCraft implements the core components of the Raft consensus protocol:

- Leader Election
- Heartbeats
- Log Replication
- Majority Commit
- Automatic Failover
- Replica Catch-up

Every drawing stroke is treated as a replicated log entry. A stroke is committed only after receiving acknowledgements from a majority of replicas, ensuring consistency even if a node fails.

---

## Running the Project

### Prerequisites

- Docker
- Docker Compose

---

### Clone the repository

```bash
git clone https://github.com/Karthikcv72/InkCraft.git

cd InkCraft
```

---

### Start the application

```bash
docker compose up --build
```

---

### Open the application

```
http://localhost:9000
```

---

## System Components

### Gateway

- Maintains WebSocket connections
- Detects the current Raft leader
- Broadcasts committed drawing operations
- Synchronizes new clients with drawing history

### Replica Nodes

Each replica:

- Participates in Raft elections
- Maintains a replicated log
- Stores committed drawing operations
- Synchronizes with peer replicas

---

## Fault Tolerance

InkCraft remains operational even if the leader node crashes.

The system automatically:

- Detects leader failure
- Elects a new leader
- Continues accepting drawing operations
- Keeps all replicas synchronized

---

## Future Improvements

- User authentication
- Persistent storage
- Undo/Redo support
- Multiple drawing rooms
- Shape drawing tools
- Image upload support
- Horizontal scaling
- Kubernetes deployment
