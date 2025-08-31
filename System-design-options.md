
### Microservices vs Monolith
**Alternatives considered:**
Monolith and Modular Monolith

**Prons**
Each service can be deployed and scale seperatly
Can be developed by multiple seperate teams
**Cons**
More complexity: Service Discovery، Message Broker
More devops cost

### SQL vs NoSQL
Combination (Polyglot Persistence)
Nosql for real-time
Sql for data need consistency like payments
Alt: just one
- complexity

### Communication (sync or async)
Sync for realtime like matching
Sync http or grpc
Async for events and notif

### Authentication
Oauth2 and jwt token 
Alt: simple api key (unsafe)
Session based (server side) not scalable

### Algorithm (Simple vs AI-based)
First simple, next machine learning

### Deployment (On-premises vs Cloud)
 Cloud (AWS/GCP/Azure) with Kubernetes  Orchestration
On-premises: full control but high cost

### API Gateway
Handles Authentication و Rate Limiting
Alt:
Direct access (no control and security)
BFF for each client: high complexity at start

### Monitoring and Observability
Use Prometheus + Grafana for Metrics و
 ELK Stack (Elastic, Logstash, Kibana) for Logs.
Alt:
Simple log on file server or cloud monitoring services (dependant to provider)

### Service comm. protocols
Grpc for sync comm and kafka for async comm
Alt:
Only rest(more latency )
Only async not good for real time

### Scalability (Horizontal vs Vertical)
Traffic changes occadionally
Horizontal Scaling با Kubernetes (Auto-scaling).
Alt: vertical (hardware limit)

### Send Notif to users
If Real time notif needed 
Use   Firebase Cloud Messaging (FCM) for Mobile Push
Alt: sms( cost )
Prons: simple and standard
Cons: dependant to provider

### Api versioning
Because we have diff fronts
Alt: no versioning (no backward compatibility)

### Configuration mng.
We have diff env
Use centralized config mng
Alt: file config( hard to change fast)

### Failover and high availability
If db or important system fails, system shoulnt be down
 Use Replication و Multi-AZ Deployment.
Alternatives 
One central db without replica: single point of failure

### Payment mng.
Use safe payment gateways
Alt: inside process

### Cache mng.
For high freq data like user profile
Use redis as distributed cache
Alt: no cache( pressure on db)
- complexity in invalidating




