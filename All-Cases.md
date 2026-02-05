# All 16 Detective Cases

## 🟢 Junior Level

### Case #4: The Ghost Users Problem
**Category:** Caching  
**Synopsis:** Friend lists show offline users as online  
**Key Concepts:** Presence systems, heartbeats, TTL, graceful vs ungraceful disconnects

### Case #8: The Vanishing Achievements
**Category:** Caching  
**Synopsis:** Players earn achievements but they disappear after restart  
**Key Concepts:** Cache key construction, variable naming, multi-user cache bugs

### Case #11: The Phantom Friend Requests
**Category:** Database  
**Synopsis:** Users see their own profile in friend suggestions  
**Key Concepts:** SQL self-referential queries, WHERE clause design, CHECK constraints

### Case #14: The Invisible API
**Category:** Networking  
**Synopsis:** API works everywhere except iOS apps  
**Key Concepts:** SSL certificate chains, iOS App Transport Security, intermediate certificates

---

## 🔵 Mid Level

### Case #1: The Database Disappearing Act
**Category:** Database  
**Synopsis:** Users vanish mid-session, but the database seems fine  
**Key Concepts:** Connection pooling, resource leaks, try/finally patterns

### Case #3: The Memory Explosion Mystery
**Category:** Caching  
**Synopsis:** Redis memory grows without bound, then crashes  
**Key Concepts:** Redis Streams, XTRIM, unbounded data structures, cleanup strategies

### Case #7: The Silent Authentication Crisis
**Category:** Auth  
**Synopsis:** Random users can't login, but only from certain locations  
**Key Concepts:** CDN edge caching, certificate deployment, geographic distribution

### Case #9: The Weekend Warriors Crisis
**Category:** Caching  
**Synopsis:** Performance tanks every weekend, fine on weekdays  
**Key Concepts:** Cache warming, TTL alignment, scheduled jobs

### Case #10: The Mysterious Slow Logins
**Category:** Database  
**Synopsis:** Login takes 30 seconds but only for some users  
**Key Concepts:** SQL LIKE wildcards, underscore as wildcard, full table scans

### Case #13: The Database Inconsistency
**Category:** Database  
**Synopsis:** Transaction committed but data shows old values  
**Key Concepts:** Read-after-write consistency, replica lag, async replication

---

## 🟡 Senior Level

### Case #2: The Black Friday Disaster
**Category:** Distributed  
**Synopsis:** Flash sale notifications crash the entire platform  
**Key Concepts:** Fan-out amplification, message queue backpressure, flow control

### Case #5: The Infinite Loop Incident
**Category:** Auth  
**Synopsis:** Users keep getting logged out and back in endlessly  
**Key Concepts:** Multi-device token management, race conditions, refresh token rotation

### Case #12: The Midnight Data Swap
**Category:** Distributed  
**Synopsis:** Users see each other's data during cluster rebalancing  
**Key Concepts:** Redis Cluster slots, MOVED redirections, local caching dangers

### Case #15: The Vanishing Multiplayer Matches
**Category:** Networking  
**Synopsis:** Players randomly disconnect from matches after 10-15 minutes  
**Key Concepts:** UDP NAT traversal, connection timeouts, keepalive mechanisms

---

## 🔴 Principal Level

### Case #6: The Mysterious Memory Leak
**Category:** Memory  
**Synopsis:** Memory usage climbs steadily but no leak in application code  
**Key Concepts:** Native memory vs heap, libvips/sharp caching, thread pool sizing, memory fragmentation

### Case #16: The Invisible Traffic Spike
**Category:** Distributed  
**Synopsis:** Servers overloaded but traffic graphs show normal  
**Key Concepts:** GeoDNS misconfiguration, cross-region traffic loops, service discovery
