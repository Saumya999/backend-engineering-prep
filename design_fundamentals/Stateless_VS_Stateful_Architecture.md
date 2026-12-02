Topic 02: Stateless vs Stateful Architecture
Difficulty: Medium–Hard
Experience Level: 8–12 Years
Suggested Time: 45–60 minutes
Problem Statement
You are designing the backend architecture for a video streaming platform similar to Netflix.

Initially, your Spring Boot application runs as a single instance and handles user authentication, video playback requests, watch progress, and user preferences.

As the platform grows, the following traffic is observed:
- Registered users: 20 million.
- Daily Active Users (DAU): 5 million.
- Peak concurrent users: 800,000.
- Peak API traffic: 25,000 requests/second.
- Average session duration: 45 minutes.
- Application instances: 10.
- Technology stack: Java, Spring Boot, PostgreSQL and Redis.
  The application currently maintains user session information in application memory.

The infrastructure team introduces horizontal scaling, and requests are now distributed across multiple application instances.

1. Problems to Investigate
   1. What happens when a user's first request reaches Instance A but the subsequent request reaches Instance B?
   2. How will the application identify the user across multiple instances?
   3. What happens to active sessions when an application instance crashes?
   4. Should session information be maintained inside the application or externally?
   5. How should long-running video playback sessions be managed?
   6. Should every request require a database lookup to identify the user's session?
   7. How do you handle session expiration and concurrent logins across multiple devices?
   8. How would you design the architecture to support millions of concurrent users?

2. Bottlenecks to Identify
   - Application memory consumption.
   - Session replication overhead.
   - Session synchronization between instances.
   - Uneven traffic distribution.
   - Session loss during instance failures.
   - Database load caused by session validation.
   - Network latency from external session storage.
   - Concurrent session updates and race conditions.

3. Real-world Examples
   Consider the following systems:
   - Netflix: User authentication and playback sessions.
   - Amazon: Shopping cart and user sessions.
   - YouTube: Video playback and user preferences.
   - Uber: Driver availability and ride lifecycle.
   - WhatsApp: User presence and connection management.

4. Trade-offs to Evaluate
   - Stateful vs stateless application architecture.
   - Sticky sessions vs distributed session management.
   - In-memory sessions vs Redis-based sessions.
   - JWT vs server-side session authentication.
   - Session replication vs externalized session storage.
   - Availability vs consistency.
   - Stateless application instances vs stateful services.

5. Numerical Considerations
   Use the following assumptions:

   | Metric | Value |
   |---|---|
   | Registered users | 20 million |
   | Daily active users | 5 million |
   | Peak concurrent users | 800,000 |
   | Peak API traffic | 25,000 RPS |
   | Average session duration | 45 minutes |
   | Application instances | 10 |
   | Average session metadata size | 2 KB |

Calculate or investigate:
   1. Total memory required if all 800,000 active sessions are stored in application memory.
   2. Memory requirements when session data is replicated across 10 instances.
   3. Redis memory requirements for 800,000 sessions.
   4. Additional network traffic caused by external session lookups.
   5. Impact of one application instance failing.
   6. Session management overhead at 25,000 RPS.

### Expected Engineering Decisions
By the end of this problem, you should be able to justify:
  - Whether application instances should be stateless.
  - Where session state should reside.
  - How authentication should work across multiple instances.
  - How to handle session expiration and invalidation.
  - How to support multiple devices per user.
  - How to maintain availability during application failures.
    Objective: Design an architecture that supports horizontal scaling without losing user session continuity or introducing unnecessary infrastructure bottlenecks.