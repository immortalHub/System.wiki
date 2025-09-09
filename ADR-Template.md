### Title: ADR #: Short Title Using Title Case
### Status: [Proposed | Accepted | Deprecated | Superseded]
### Date: YYYY-MM-DD
### Context
### What is the issue or problem we are facing that requires a decision? What is the scope of this decision? This section describes the forces at play, such as technological, political, social, or project-specific. This is the problem statement.
### Decision
### What is the change that we have decided to make? Use active voice. For example, "We will use..."
### Consequences
### What becomes easier or more difficult to do because of this change? What are the trade-offs? This is the most critical section. List both positive and negative consequences.
### •	Positive:
### o	Consequence 1
### o	Consequence 2
### •	Negative / Trade-offs:
### o	Consequence 1 (e.g., increased complexity, vendor lock-in, learning curve)
### o	Consequence 2
### Alternatives Considered
### What other options did we consider? This shows that due diligence was performed. Briefly explain why they were rejected.
### •	Alternative 1: Description. Rejected because...
### •	Alternative 2: Description. Rejected because...
### Compliance (Optional)
### How will we ensure this decision is followed? (e.g., linter rules, code reviews, specific CI/CD checks).
### Related Decisions (Optional)
### Links to other ADRs, tickets, or documents that are relevant to this decision.

*****

1.	Create a File: In your project's /doc/adr directory, create a new file. A common convention is to number them sequentially: 0001-use-postgresql-as-database.md, 0002-use-rabbitmq-for-messaging.md.
2.	Start with the Title and Status:
o	Give it a clear, descriptive title.
o	Set the status to Proposed.
3.	Fill in the Context:
o	Describe the situation. Example: "Our current in-memory cache is causing inconsistencies across multiple service instances. We need a distributed caching solution to ensure data consistency and improve performance for frequently accessed product data."
4.	State the Decision:
o	Be clear and unambiguous. Example: "We will use Redis as our distributed caching layer, deployed as a managed service from our cloud provider (AWS ElastiCache)."
5.	List the Consequences:
o	Be honest about the downsides. This is crucial for future readers.
o	Positive: "Provides low-latency data access, ensures cache consistency across all services, offers high availability."
o	Negative: "Introduces a new external dependency, adds operational overhead (though managed service mitigates this), requires team learning."
6.	Detail the Alternatives:
o	Show your work. Example: "Memcached: Also a popular key-value store. Rejected because Redis offers richer data structures and better persistence options, which we might need in the future. Hazelcast: An IMDG. Rejected because it introduces more complexity than we need for a simple caching use case."
7.	Review and Change Status:
o	Socialize the proposed ADR with your team (e.g., via a pull request).
o	Once consensus is reached, change the status to Accepted and merge it.
