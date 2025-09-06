### Microservices vs Monolith
Alternatives considered: Monolith and Modular Monolith
Prons. Each service can be deployed and scale seperately Can be developed by multiple seperate teams
Cons. More complexity: Service Discovery، Message Broker - More devOps cost

### SQL vs NoSQL
Combination (Polyglot Persistence): Nosql for real-time Sql for data need consistency like payments 
Alternatives considered: just one 
Cons: complexity


### Communication (sync or async)
Sync for real-time like matching Sync http or gRpc Async for events and notif
Authentication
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
For high freq data like user profile Use redis as distributed cache 
Alternatives considered: no cache( pressure on db) 
Cons: complexity in invalidating

###  Fanout-on-Write (Pre-computed Feed) over Fanout-on-Read
"Fanout-on-Write" or "Push" model
Fast reads and  Slow, expensive writes
In feed service (Instagram) => When a user creates a post, the system will immediately push the post ID into the pre-computed feed caches of all their followers.
"Fanout-on-Read" model (dynamically fetching the posts from all people a user follows and ranking them on every request) becomes prohibitively slow and expensive for users with many followings.
Fast writes and  Very slow, expensive reads
The Hybrid Approach:
for celebrities with huge followers =>  Pull model 
for users who follow thousands => Push model

# Media
### CDN and Object Storage for Media
Serving media (images, videos) directly from our application servers is consuming excessive bandwidth, I/O, and CPU, limiting our ability to scale and serve dynamic content efficiently.
upload all user media to a cloud-based object storage service (e.g., AWS S3, Google Cloud Storage, Azure Blob Storage) and serve it to users through a Content Delivery Network (CDN like like CloudFront or Cloudflare). to reduce latency and offload traffic from the origin storage
Prons. Massively improves performance 
Cons. Introduces an external dependency

### Video Encoding (Formats & Bitrates)
Videos are encoded in multiple resolutions/bitrates. The client adapts based on available bandwidth.
Alternatives considered
Single format/bitrate → poor experience on slow or very fast networks.
On-the-fly encoding → high server CPU usage.
generating multiple thumbnails/resolutions for an app like instagram=> A strong answer might propose a serverless function (e.g., AWS Lambda) triggered upon upload to process the image, rather than doing it on the application server.
Upload Performance:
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


