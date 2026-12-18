# Designing WhatsApp — High-Level Design (HLD)

An educational system design walkthrough for a WhatsApp-like messaging platform.

## 1. Problem scope and requirements

### Functional requirements

- One-to-one messaging.
- Group messaging.
- Online and offline message delivery.
- Message states: sent, delivered, and read.
- Message history retrieval.
- Media sharing through images, videos, and documents.
- Basic online presence and typing indicators.

### Out of scope for this version

- Voice and video calls.
- Payments.
- Stories/status updates.
- Advanced search and recommendation features.

### Non-functional requirements

- **Availability:** users should be able to send and receive messages despite individual service failures.
- **Low latency:** online messages should be delivered quickly.
- **Scalability:** support a large number of concurrent connections and message writes.
- **Durability:** acknowledged messages should not be lost.
- **Reliability:** retries and recovery should handle transient failures.
- **Security and privacy:** protect user data and support end-to-end encryption.

### Illustrative capacity estimate

Assume 100 million daily active users and 40 messages per user per day:

- Messages/day = 100M × 40 = 4 billion.
- Average throughput ≈ 4B / 86,400 ≈ 46,296 messages/second.
- With a peak factor of 3, peak throughput ≈ 138,888 messages/second.
- At an illustrative 1 KB per message, raw message payload is approximately 4 TB/day, before indexes, metadata, replication, and media.

These are interview assumptions, not measured WhatsApp traffic figures.

## 2. High-level architecture

### Components

- **Client:** mobile or web application.
- **Load balancer:** distributes incoming connections and requests.
- **API gateway:** authentication, request routing, and common policies.
- **Authentication service:** validates users and sessions.
- **WebSocket gateway:** maintains persistent connections for real-time communication.
- **Chat service:** validates conversations, authorizes participants, and coordinates message processing.
- **Message queue (for example, Kafka):** decouples message acceptance from downstream processing.
- **Message database:** durable message history and pending delivery state.
- **User/conversation database:** user profiles and conversation membership.
- **Redis:** ephemeral presence and connection-to-gateway mapping.
- **Notification service:** sends push notifications to devices that are not actively connected.
- **Object storage:** stores media blobs; messages store references and metadata.

### Logical architecture

```mermaid
flowchart TD
    C[Mobile / Web Clients] --> LB[Load Balancer]
    LB --> API[API Gateway]
    LB <--> WS[WebSocket Gateways]
    API --> AUTH[Authentication Service]
    API --> CHAT[Chat Service]
    WS <--> CHAT
    CHAT --> REDIS[(Redis: Presence / Routing)]
    CHAT --> MQ[Message Queue]
    MQ --> STORE[(Message Database)]
    MQ --> DELIVERY[Delivery Workers]
    DELIVERY --> REDIS
    DELIVERY --> WS
    DELIVERY --> PUSH[Push Notification Service]
    CHAT --> OBJ[(Object Storage)]
```

This is a logical view. A production deployment may split or combine services differently.

### Communication protocols

| Use case | Protocol / mechanism |
|---|---|
| Login, profile, conversation history | HTTPS with REST APIs |
| Real-time messaging and presence events | WebSocket |
| Asynchronous processing | Message queue / event stream |
| Background device notification | Push notification provider |
| Media upload/download | HTTPS to object storage, often using signed URLs |

### Example API surface

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/login` | Authenticate a user |
| GET | `/users/{userId}` | Retrieve user profile |
| POST | `/chats` | Create a conversation or group |
| GET | `/chats/{chatId}/messages` | Retrieve message history |
| POST | `/messages` | Submit a message |
| PATCH | `/messages/{messageId}/status` | Update a message receipt state |
| POST | `/media/upload` | Initiate a media upload |

Example message payload:

```json
{
  "messageId": "msg-unique-id",
  "chatId": "chat-123",
  "senderId": "user-101",
  "type": "TEXT",
  "ciphertext": "encrypted-message-payload",
  "clientTimestamp": "2026-12-18T10:00:00Z"
}
```

The server should validate membership and permissions rather than trusting client-supplied sender identity or chat membership.

## 3. Deep dive

### Message send and delivery flow

1. Sender submits a message over an authenticated WebSocket connection.
2. Chat service validates the sender's access to the conversation.
3. The service assigns or validates a unique message identifier and conversation sequence.
4. The message is durably persisted, directly or through a carefully designed queue-and-storage workflow.
5. Delivery workers determine the recipient devices and their active gateway connections.
6. Online devices receive the message and return acknowledgements.
7. Offline messages remain available for delivery after the recipient reconnects.
8. If a recipient is offline for an extended period, a push notification may alert the device.

**Important reliability note:** do not acknowledge durable acceptance to the sender before the system has safely persisted the message. Queue/database coordination, retries, and idempotency must be designed to avoid losing or duplicating messages.

### Offline message delivery

Use a store-and-forward model:

- Persist the message and its delivery state.
- Keep it pending for devices that are offline.
- On reconnect, authenticate the device and fetch or stream pending messages.
- Mark delivery only after the receiving device acknowledges receipt.
- Use retries and deduplication so reconnects do not create duplicate visible messages.

### Conceptual data model

**Users**

| Column | Purpose |
|---|---|
| user_id (PK) | Unique user identifier |
| phone_or_login | Login identity, protected appropriately |
| display_name | User-visible name |
| created_at | Account creation time |

**Chats**

| Column | Purpose |
|---|---|
| chat_id (PK) | Conversation identifier |
| chat_type | DIRECT or GROUP |
| created_at | Creation timestamp |

**ChatMembers**

| Column | Purpose |
|---|---|
| chat_id | Conversation identifier |
| user_id | Member identifier |
| role | Member/admin role |
| joined_at | Membership start time |

**Messages**

| Column | Purpose |
|---|---|
| message_id (PK) | Globally unique message identifier |
| chat_id | Conversation identifier / partition key candidate |
| sequence_number | Per-chat ordering value |
| sender_id | Sender identifier |
| ciphertext_or_payload | Encrypted content or payload |
| message_type | TEXT, IMAGE, VIDEO, etc. |
| created_at | Server acceptance timestamp |

A production model also needs device-level delivery/read receipts, media references, edit/delete state, retention policies, and indexes designed around actual query patterns.

### One-to-one and group messaging

- **One-to-one:** route the message to the recipient's active devices, or retain it for later delivery.
- **Small and medium groups:** fan-out-on-write can create per-recipient delivery work at send time, making reads and delivery straightforward.
- **Very large groups:** fan-out-on-write can create substantial write amplification. Fan-out-on-read or a hybrid strategy can reduce write work but makes reads and delivery coordination more complex.

### Message ordering and acknowledgements

- Use unique message IDs for idempotency and deduplication.
- Use a per-conversation sequence number when strict conversation ordering is required.
- Ensure queue partitioning and processing preserve the required order for a conversation.
- Distinguish server acceptance, device delivery, and user read receipts.

A simple conceptual lifecycle is:

`PENDING → SENT/ACCEPTED → DELIVERED → READ`

The exact state model should distinguish server-side acceptance from recipient-device acknowledgements.

### End-to-end encryption

- Sender devices encrypt message content before it reaches the service.
- Servers route and store ciphertext rather than plaintext message bodies.
- Recipient devices decrypt content locally using securely managed keys.
- Group conversations require a secure group-key distribution and rotation strategy.

Encryption does not remove the need to protect metadata, authenticate devices, manage keys, and secure backups.

### Media sharing

1. Client requests an upload authorization.
2. Service returns a short-lived upload URL or equivalent authorization.
3. Client uploads encrypted media to object storage.
4. A message contains the media identifier, metadata, and encrypted key material as appropriate.
5. Recipient fetches the media through an authorized path and decrypts it locally.

A CDN can accelerate eligible media delivery, but access control and encryption requirements must remain intact.

## 4. Scalability and reliability

### Horizontal scaling

- Run multiple stateless API and chat-service instances behind load balancers.
- Scale WebSocket gateways horizontally while accounting for long-lived connections.
- Maintain a shared, short-lived mapping from user/device to gateway in Redis or an equivalent store.
- Reconnect clients and rebuild connection state when a gateway fails.

### Redis

Useful for ephemeral and frequently changing data:

- Online presence with TTLs.
- User/device-to-gateway routing.
- Short-lived session or rate-limit counters.
- Cached conversation metadata.

Redis should not be the only durable source of truth for messages or membership.

### Kafka / message queue

- Partition events by conversation ID when per-conversation ordering is required.
- Scale consumers through partitions and consumer groups.
- Use retries and dead-letter handling for repeatedly failing events.
- Make consumers idempotent because retries can result in repeated processing.
- Monitor consumer lag and partition skew.

### Database replication and sharding

- Replicas can serve suitable read workloads and improve availability.
- Replication lag means reads from replicas may be stale.
- Shard message data by a key such as `hash(chat_id)`.
- Monitor hot partitions; very active conversations may need special handling.
- Select partition keys based on access patterns and ordering requirements.

### CDN and object storage

Store large media objects outside the primary message database. Use authorized, time-limited access and encryption-aware delivery. CDN caching must not expose private media.

### Rate limiting

Apply limits by user, device, IP, and operation as appropriate. Token Bucket is a useful option when short bursts should be allowed while average request rates remain bounded.

### Fault tolerance

- Retry transient failures with exponential backoff and jitter.
- Use idempotency keys to prevent duplicate message creation.
- Replicate durable data and test recovery procedures.
- Use health checks and failover for service instances and data stores.
- Monitor delivery latency, failed deliveries, queue lag, reconnect rates, and storage health.
- Deploy across availability zones where practical.

## 5. Trade-offs and architecture review

| Decision | Benefit | Trade-off |
|---|---|---|
| WebSocket for real-time chat | Persistent, bidirectional communication | Connection lifecycle and gateway scaling are more complex |
| Kafka for asynchronous work | Decoupling, buffering, replay, and consumer scaling | Ordering, retries, and duplicate processing need careful design |
| Redis for presence | Fast access to ephemeral state | State can expire or be lost; it is not durable truth |
| Sharding by chat ID | Distributes message storage and writes | Hot chats and cross-shard queries are challenging |
| Fan-out-on-write | Fast recipient reads/delivery | High write amplification for large groups |
| Fan-out-on-read | Less write work at send time | More work and latency when reading |
| End-to-end encryption | Service cannot read message content | Key management, multi-device support, and recovery become harder |

### Potential bottlenecks and mitigations

| Bottleneck | Possible mitigation |
|---|---|
| Too many concurrent WebSocket connections | Add gateways, connection-aware load balancing, and reconnect backoff |
| Hot conversation partition | Detect skew and use a specialized strategy for very active groups |
| Queue consumer lag | Scale consumers, tune partitions, and optimize slow handlers |
| Database write pressure | Batch where safe, partition data, and optimize indexes |
| Large media traffic | Object storage, CDN, and upload/download authorization |
| Duplicate delivery after retries | Idempotent consumers and message IDs |
| Presence inconsistency | TTLs, heartbeats, and reconciliation after reconnect |

## Interview summary

I would begin by clarifying scope and estimating traffic. Then I would present the client, API gateway, WebSocket gateway, chat service, queue, durable message store, Redis presence layer, notification service, and object storage. I would deep-dive into message persistence, offline delivery, ordering, acknowledgements, and group fan-out. Finally, I would explain sharding, replication, queue partitioning, caching, rate limiting, fault tolerance, and the trade-offs behind each decision.

## Further improvements

- Multi-device synchronization and per-device receipts.
- Message edit/delete and retention policies.
- Stronger abuse prevention and spam controls.
- Multi-region routing and disaster recovery.
- Detailed capacity planning for connection counts, queue partitions, and storage growth.
- Formal consistency guarantees for message acceptance, ordering, and read receipts.

---

**Disclaimer:** This is a conceptual interview design for a WhatsApp-like system. Technology choices such as Kafka, Redis, and the database options are illustrative alternatives, not assertions about WhatsApp's actual internal implementation.
