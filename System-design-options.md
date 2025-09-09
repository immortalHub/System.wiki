### Microservices vs Monolith
Alternatives considered: Monolith and Modular Monolith

Prons. Each service can be deployed and scale seperately Can be developed by multiple seperate teams

Cons. More complexity: Service Discovery، Message Broker - More devOps cost

For a startup/MVP => Monolith (faster development speed, simpler deployment, easier debugging, and the fact that the problems of a microservice architecture (network latency, distributed data, complex orchestration) are unnecessary overhead at this stage.)

For a large-scale system => Microservices (independent scaling of services (e.g., the mapping service needs to scale differently than the payment service), team autonomy, fault isolation, and technology heterogeneity.)

++ Mentioning the **strangler fig pattern** as a strategy for eventually breaking a monolith into microservices when the need arises.

### SQL vs NoSQL
Combination (Polyglot Persistence): Nosql for real-time Sql for data need consistency like payments 
(e.g., using SQL for user auth, a graph database for social networks, and a key-value store for caching).

Alternatives considered: just one 

Cons: complexity

SQL (RDBMS) => if the data is highly relational (e.g., user transactions, financial records), requires complex queries, and strong ACID compliance is critical (e.g., for an e-commerce system like Amazon's checkout process).

NoSQL
Document Store (e.g., MongoDB): For unstructured data (e.g., user profiles, product catalogs).
Wide-Column Store (e.g., Cassandra, DynamoDB): For extreme scale and high write throughput (e.g., Uber's trip data, IoT sensor data).
Key-Value Store (e.g., Redis): For caching sessions, quick lookups, and transient data.


### Communication (sync or async)
Synchronous (e.g., REST/gRPC): Chosen for immediate feedback needs (e.g., a user login request, fetching a user's profile).

Asynchronous (e.g., Message Queues like RabbitMQ/Kafka): Chosen to decouple services, for background processing, and to ensure reliability. Perfect use cases: sending notification emails, processing image uploads, updating multiple services from a single event (e.g., "order placed").

hybrid approach and use the Example of Uber: A user requesting a ride is a synchronous call to find a driver. But the subsequent processes—notifying the driver, updating trip status, processing payment—are all handled asynchronously via events/messages.

### Service-to-Service Communication Protocol - gRPC vs HTTP REST

communication protocol for synchronous service-to-service interactions? The primary candidates are:

gRPC: A high-performance, open-source RPC framework using HTTP/2 and Protocol Buffers.

or

HTTP REST with JSON: The traditional web API standard using HTTP/1.1/2 and JSON for data serialization.

internal service-to-service  => gRPC

API needs to be consumed directly by external clients or web browsers => Http

### Authentication
Oauth2 and JWT token Alternatives considered: simple Api key (unsafe) Session based (server side) not scalable

### Algorithm (Simple vs AI-based)
First simple, next machine learning

### Deployment (On-premises vs Cloud)
Cloud (AWS/GCP/Azure) with Kubernetes Orchestration On-premises: full control but high cost

### Containerized Deployment with Kubernetes
With over 100+ microservices, managing deployments, scaling, resilience, and resource allocation manually or with simple scripts is impossible. We need a platform to automate deployment, scaling, and operations of application containers across clusters of hosts.

 All services will be packaged as Docker containers and deployed via Kubernetes.

### API Gateway
Handles Authentication و Rate Limiting 

Alternatives considered: Direct access (no control and security) - BFF for each client: high complexity at start

### Monitoring and Observability
Use Prometheus + Grafana for Metrics و ELK Stack (Elastic, Logstash, Kibana) for Logs. 

Alternatives considered: Simple log on file server or cloud monitoring services (dependant to provider)

### Centralized Structured Logging with ELK Stack
centralized logging infrastructure based on the ELK Stack (Elasticsearch, Logstash, Kibana)

### Service comm. protocols
Grpc for sync comm and kafka for async comm

Alternatives considered: Only rest(more latency ) Only async not good for real time

### Scalability (Horizontal vs Vertical)
Traffic changes occadionally Horizontal Scaling با Kubernetes (Auto-scaling). 

Alternatives considered: vertical (hardware limit)

### Send Notif to users
If Real time notif needed Use Firebase Cloud Messaging (FCM) for Mobile Push 

Alternatives considered: sms( cost ) 

Prons: simple and standard

Cons: dependant to provider

### Api versioning
Because we have diff fronts 

Alternatives considered: no versioning (no backward compatibility)

### Configuration mng.
We have diff env Use centralized config mng 

Alternatives considered: file config(hard to change fast)

### Failover and high availability
If db or important system fails, system shoulnt be down Use Replication و Multi-AZ Deployment.
 
Alternatives considered: One central db without replica: single point of failure

### Payment mng.
Use safe payment gateways 

Alternatives considered: inside process

### Cache mng.
Layers of Caching: Mentioning multiple layers (Client-side CDN, Application Layer (Redis/Memcached), Database-level caching).

Cache Invalidation Strategy: This is the hardest part. Do they mention TTL, write-through, or write-behind caching? A good answer acknowledges the complexity of keeping the cache fresh.

Example: For a Netflix-like service, caching popular videos at the CDN edge is non-negotiable for low latency.

For high freq data like user profile Use redis as distributed cache 

Alternatives considered: no cache( pressure on db) 

Cons: complexity in invalidating

### State Management (Stateful vs. Stateless Services)
application services should be stateless (any server can handle any request). Session state should be externalized to a distributed cache (like Redis).
some services are inherently stateful (e.g., a WebSocket server for a real-time chat feature) and require special session affinity (sticky sessions) strategies, which they should recognize as a compromise to scalability.

example of Decision:
We will adopt a stateless design for all primary application services (e.g., API gateways, feed service, user service). Any user-specific state (e.g., session data, authentication tokens, user preferences) will be externalized to a dedicated, distributed data store. For most ephemeral state, we will use Redis as a shared cache. User data will be persisted in the primary database.

Advantages of stateless
**Horizontal Scalability:** we can add or remove instances behind a load balancer to scale with traffic.

**Resilience and Fault Tolerance:** If an application server fails, no unique state is lost. This eliminates a single point of failure for user sessions.

**Simplified Deployments and Rolling Updates**: Stateless servers can be taken down and brought up without impacting user experience. This simplifies CI/CD pipelines and enables zero-downtime deployments.

Cons.: Every request now requires at least one network call to an external data store (Redis).The entire system now depends on the availability of the state store (Redis).so use  Redis Sentinel or Redis Cluster.



# Media
### CDN and Object Storage for Media
Serving media (images, videos) directly from our application servers is consuming excessive bandwidth, I/O, and CPU, limiting our ability to scale and serve dynamic content efficiently.

upload all user media to a cloud-based object storage service (e.g., AWS S3, Google Cloud Storage, Azure Blob Storage) and serve it to users through a Content Delivery Network (CDN like like CloudFront or Cloudflare). to reduce latency and offload traffic from the origin storage

Prons. Massively improves performance 

Cons. Introduces an external dependency

###  Fanout-on-Write (Pre-computed Feed) over Fanout-on-Read
"Fanout-on-Write" or "Push" model

Fast reads and  Slow, expensive writes

In feed service (Instagram) => When a user creates a post, the system will immediately push the post ID into the pre-computed feed caches of all their followers.

"Fanout-on-Read" model (dynamically fetching the posts from all people a user follows and ranking them on every request) becomes prohibitively slow and expensive for users with many followings.

Fast writes and  Very slow, expensive reads

The Hybrid Approach:
for celebrities with huge followers =>  Pull model 
for users who follow thousands => Push model

push model => NoSQL wide-column store like Cassandra or DynamoDB

pull model => SQL database for the posts and a cache (Redis) for recently accessed feeds

**Pagination and Performance:**
What to look for: Acknowledgment that feeds need to be paginated (e.g., using a cursor-based approach) and that database queries must be efficient (proper indexing on user_id and timestamp).

### Video Encoding (Formats & Bitrates)
Videos are encoded in multiple resolutions/bitrates. The client adapts based on available bandwidth.

Alternatives considered
Single format/bitrate → poor experience on slow or very fast networks.
On-the-fly encoding → high server CPU usage.

generating multiple thumbnails/resolutions for an app like instagram=> A strong answer might propose a serverless function (e.g., AWS Lambda) triggered upon upload to process the image, rather than doing it on the application server.

**Upload Performance:**
Consideration of direct-to-cloud uploads (e.g., signed URLs) from the client to avoid proxying all data through their backend servers, which is inefficient and expensive.

### Multi-Region Deployment Strategy for Netflix
Running all services in a single region (e.g., AWS US-East) creates a single point of failure. Outages, natural disasters, or large-scale network issues in one region would impact the entire service. Additionally, latency for users far from that region would degrade Quality of Experience (QoE).

Services (streaming, recommendation engine, account management, etc.) are deployed in at least three independent AWS regions across continents.

Alternatives Considered
1.	Single-region + CDN edge caching
o	Pros: Cheaper, simpler.
o	Cons: Still catastrophic if main region goes down; latency high for far-away users.
2.	Active-Passive (Disaster Recovery site)
o	Pros: Reduces costs (backup region can be scaled up only during failover).
o	Cons: Longer recovery time (RTO, RPO), not acceptable for Netflix’s 24/7 global availability promise


