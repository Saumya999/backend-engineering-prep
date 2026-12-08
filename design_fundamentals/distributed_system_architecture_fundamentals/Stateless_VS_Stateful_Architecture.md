
# Topic 02: Stateless vs Stateful Architecture

**Difficulty:** Medium–Hard  
**Experience Level:** 8–12 Years  
**Suggested Time:** 60–90 minutes  
**Technology Stack:** Java, Spring Boot, PostgreSQL, Redis, Load Balancer

---

# 1. Understanding the Problem

We are designing the backend architecture of a video streaming platform similar to Netflix.

Initially, the application runs as a single Spring Boot instance. It handles:

- User authentication and authorization.
- Video playback requests.
- Watch progress.
- User preferences.
- User session management.

As the platform grows, the infrastructure team introduces horizontal scaling to handle increased traffic.

However, the application currently stores user session information in application memory.

This introduces a fundamental distributed systems problem:

**How can multiple independent application instances identify and maintain continuity for the same user without depending on their local memory?**

## 1.1 Given System Specifications

| Metric | Value |
|---|---:|
| Registered users | 20 million |
| Daily Active Users (DAU) | 5 million |
| Peak concurrent users | 800,000 |
| Peak API traffic | 25,000 RPS |
| Average session duration | 45 minutes |
| Application instances | 10 |
| Session metadata size | 2 KB |
| Database | PostgreSQL |
| Cache | Redis |

## 1.2 Initial Architecture

Initially, the application runs on a single instance.

```text
                  Users
                    |
                    |
                    v
          +-------------------+
          |   Load Balancer   |
          +-------------------+
                    |
                    v
          +-------------------+
          | Spring Boot App   |
          |                   |
          |  Authentication   |
          |  Session Manager  |
          |  Video APIs       |
          |  User Preferences |
          +-------------------+
                    |
                    v
          +-------------------+
          |    PostgreSQL     |
          +-------------------+
```

The application maintains session information in its local memory.

For example:

```java
Map<String, UserSession> sessions = new ConcurrentHashMap<>();
```

A session might contain:

```java
public class UserSession {

    private String sessionId;

    private Long userId;

    private String deviceId;

    private Instant createdAt;

    private Instant lastAccessedAt;

    private String accessToken;

}
```

When a user logs in:

1. The application validates the credentials.
2. It generates a session ID.
3. It stores the session in local application memory.
4. It sends the session ID to the client.
5. Subsequent requests carry the session ID.

This works perfectly when there is only one application instance.

But the architecture starts breaking when we introduce horizontal scaling.

---

# 2. Stateful Architecture

## 2.1 What is a Stateful Application?

A stateful application maintains user-specific information inside its own memory or local storage between requests.

The application depends on previously stored information to process subsequent requests.

For example:

- User authentication session.
- Shopping cart.
- Temporary workflow information.
- User preferences.
- Current transaction context.

Consider the following scenario.

A user logs into the streaming platform.

The request reaches Instance A.

Instance A creates a session and stores it in its local memory.

```text
                    User
                      |
                      |
                      v
               +-------------+
               |    Login    |
               +-------------+
                      |
                      v
             +------------------+
             |   Instance A     |
             |                  |
             | Session Created  |
             |                  |
             | Memory:          |
             |                  |
             | session_101      |
             | user_5001        |
             +------------------+
```

Now the session exists only inside Instance A.

## 2.2 What happens when the next request reaches Instance B?

After login, the user requests video playback.

The load balancer distributes the request to Instance B.

```text
                       User
                         |
                 Login Request
                         |
                         v
                +----------------+
                | Load Balancer  |
                +----------------+
                         |
                         v
                +----------------+
                |  Instance A    |
                |                |
                | Session: 101   |
                | User: 5001     |
                +----------------+

                 Playback Request
                         |
                         v
                +----------------+
                | Load Balancer  |
                +----------------+
                         |
                         v
                +----------------+
                |  Instance B    |
                |                |
                | Session: 101   |
                |                |
                | NOT FOUND      |
                +----------------+
```

Instance B does not have access to Instance A's memory.

Consequently:

- Authentication may fail.
- The user may be redirected to login.
- The playback request may return HTTP 401.
- The user may experience an unexpected interruption.

This is the fundamental problem with local in-memory session management in a horizontally scaled architecture.

**Important:** The problem is not that Instance B cannot identify the session ID. It is that Instance B cannot retrieve the session information associated with that ID.

## 2.3 What happens if Instance A crashes?

Consider another scenario.

A user logs in and starts watching a video.

The session is stored in Instance A.

Suddenly, Instance A crashes because of:

- Out-of-memory errors.
- JVM crash.
- Application deployment.
- Infrastructure failure.
- Container termination.

The load balancer redirects subsequent requests to another healthy instance.

However, the session information is lost.

```text
                 User
                   |
                   v
             +-----------+
             | Instance A|
             |           |
             | Session   |
             | 101       |
             +-----------+
                   |
                   X
                CRASHED

                   |
                   v

             +-----------+
             | Instance B|
             |           |
             | Session   |
             | NOT FOUND |
             +-----------+
```

Even though the application is available through other instances, the user's session is unavailable.

This demonstrates an important distinction:

**Application availability does not automatically guarantee session availability.**

## 2.4 Why does stateful architecture become difficult to scale?

There are several reasons.

### A. Application memory dependency

Each application instance maintains its own session information.

This creates a dependency between the user and the application instance that created the session.

### B. Session synchronization

One possible solution is to replicate session information across all application instances.

However, whenever a session changes, the changes may need to propagate to other instances.

For example:

```text
              Instance A
                  |
             Session Update
                  |
          +-------+-------+
          |               |
          v               v
      Instance B      Instance C
          |               |
          v               v
      Update Cache     Update Cache
```

This introduces:

- Network communication.
- Replication overhead.
- Synchronization complexity.
- Potential consistency issues.

### C. Uneven memory utilization

Suppose the load balancer distributes traffic unevenly.

| Instance | Active Sessions |
|---|---:|
| A | 300,000 |
| B | 100,000 |
| C | 80,000 |
| D | 70,000 |
| E | 60,000 |
| F | 50,000 |
| G | 40,000 |
| H | 35,000 |
| I | 35,000 |
| J | 30,000 |
| **Total** | **800,000** |

Instance A has significantly more session data than other instances.

This can cause:

- Higher memory consumption.
- More frequent garbage collection.
- Increased risk of OutOfMemoryError.
- Uneven instance utilization.

### D. Deployment complexity

Suppose we deploy a new version of the application.

If an instance is terminated during deployment, its locally maintained sessions disappear.

We would need additional mechanisms to preserve or migrate those sessions.

---

# 3. Stateless Architecture

## 3.1 What is a Stateless Application?

A stateless application does not depend on information stored in its own local memory from previous requests.

Each request contains sufficient information to identify the user and process the request, or the application retrieves the required state from an external system.

For example, an authenticated API request might contain:

```http
GET /api/v1/videos/12345/play
Authorization: Bearer <access_token>
```

The application validates the token and identifies the user.

It does not matter whether the request reaches Instance A, B, C or any other instance.

All instances follow the same authentication and authorization rules.

## 3.2 Stateless Architecture Diagram

```text
                      Users
                        |
                        v
               +------------------+
               |  Load Balancer   |
               +------------------+
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
    +-----------+ +-----------+ +-----------+
    |Instance A | |Instance B | |Instance C |
    |           | |           | |           |
    | Stateless | | Stateless | | Stateless |
    |           | |           | |           |
    +-----------+ +-----------+ +-----------+
          |             |             |
          +-------------+-------------+
                        |
              +---------+---------+
              |                   |
              v                   v
        +-----------+       +-----------+
        |   Redis   |       |PostgreSQL |
        |           |       |           |
        | Sessions  |       | Users     |
        | Cache     |       | Profiles  |
        +-----------+       +-----------+
```

Here:

- Application instances do not own user sessions.
- Redis can maintain shared session state.
- PostgreSQL maintains durable user information.
- Any healthy application instance can process an authenticated request.

**Important distinction:** Stateless application architecture does not mean the entire system has no state. It means application instances do not depend on their own local state to maintain continuity between requests.

