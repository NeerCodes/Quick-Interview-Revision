# Computer Networks - Complete Topic Guide

## Overview
This guide covers each included subtopic with its explanation, design/use cases, pitfalls, interview questions and practice prompts. Individual files are in this folder.

## Contents

- [OSI and TCP IP Models](Computer_Networks/OSI%20%26%20TCP-IP-models.md)

- [IP Addressing and Subnets](Computer_Networks/IP-Addressing%20%26%20Subnets.md)

- [TCP and UDP](Computer_Networks/TCP%20%26%20UDP.md)

- [DNS](Computer_Networks/DNS.md)

- [HTTP and HTTPS](Computer_Networks/HTTP%20%26%20HTTPS.md)

- [Routing NAT and Firewalls](Computer_Networks/Routing-Nat%20%26%20Firewalls.md)

- [TLS and Certificates](Computer_Networks/TLS%20%26%20Certificates.md)


## Detailed study notes


---

# OSI and TCP IP Models

> Topic: Computer Networks | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Layered models separate physical transfer, routing, transport and applications.

## Subtopics and how they work
Encapsulate payloads with headers as traffic descends the stack; peers interpret relevant headers.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Debugging whether a failure is DNS, network reachability, port or application.

## Benefits, limitations and common mistakes
OSI is a reference model, not the exact Internet implementation.

### Diagnostic approach
1. Verify local configuration, name resolution and target address.
2. Check reachability/route, then transport port, then application response.
3. Compare observed headers, errors and timing with expected behavior.

## Interview questions with answers
**Q1. Which layer handles IP routing?**

**Answer:** Network layer in OSI; Internet layer in TCP/IP.

**Q2. Explain osi and tcp ip models to a junior engineer.**

**Answer:** Start with its purpose: Layered models separate physical transfer, routing, transport and applications. Then describe its operation: Encapsulate payloads with headers as traffic descends the stack; peers interpret relevant headers.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Debugging whether a failure is DNS, network reachability, port or application. Important challenge: OSI is a reference model, not the exact Internet implementation.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Trace a browser request through layers.

## Quick revision
- **Core:** Layered models separate physical transfer, routing, transport and applications.
- **Mechanism:** Encapsulate payloads with headers as traffic descends the stack; peers interpret relevant headers.
- **Use when:** Debugging whether a failure is DNS, network reachability, port or application.
- **Watch out:** OSI is a reference model, not the exact Internet implementation.

## Further reading
- https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works
- https://developer.mozilla.org/en-US/docs/Web/HTTP


---

# IP Addressing and Subnets

> Topic: Computer Networks | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
IP addresses identify logical interfaces; subnet prefixes locate networks.

## Subtopics and how they work
Apply a subnet mask to determine network membership; routers forward between subnets.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
VPC planning, LAN segmentation and CIDR allocation.

## Benefits, limitations and common mistakes
Do not confuse private addresses with automatic security or with public reachability.

### Diagnostic approach
1. Verify local configuration, name resolution and target address.
2. Check reachability/route, then transport port, then application response.
3. Compare observed headers, errors and timing with expected behavior.

## Interview questions with answers
**Q1. What does /24 mean in IPv4?**

**Answer:** 24 prefix bits identify the network and 8 host bits remain.

**Q2. Explain ip addressing and subnets to a junior engineer.**

**Answer:** Start with its purpose: IP addresses identify logical interfaces; subnet prefixes locate networks. Then describe its operation: Apply a subnet mask to determine network membership; routers forward between subnets.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: VPC planning, LAN segmentation and CIDR allocation. Important challenge: Do not confuse private addresses with automatic security or with public reachability.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Calculate network range for 192.168.10.0/26.

## Quick revision
- **Core:** IP addresses identify logical interfaces; subnet prefixes locate networks.
- **Mechanism:** Apply a subnet mask to determine network membership; routers forward between subnets.
- **Use when:** VPC planning, LAN segmentation and CIDR allocation.
- **Watch out:** Do not confuse private addresses with automatic security or with public reachability.

## Further reading
- https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works
- https://developer.mozilla.org/en-US/docs/Web/HTTP


---

# TCP and UDP

> Topic: Computer Networks | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
TCP offers ordered reliable byte streams; UDP offers datagrams with minimal transport guarantees.

## Subtopics and how they work
TCP establishes a connection, acknowledges data and controls congestion; UDP applications manage needed guarantees.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
TCP for many APIs and databases; UDP for real-time media and DNS queries.

## Benefits, limitations and common mistakes
TCP is a byte stream, not a message-preserving protocol; UDP delivery is not assured.

### Diagnostic approach
1. Verify local configuration, name resolution and target address.
2. Check reachability/route, then transport port, then application response.
3. Compare observed headers, errors and timing with expected behavior.

## Interview questions with answers
**Q1. Does TCP preserve message boundaries?**

**Answer:** No. Applications frame messages using lengths, delimiters or higher-level protocols.

**Q2. Explain tcp and udp to a junior engineer.**

**Answer:** Start with its purpose: TCP offers ordered reliable byte streams; UDP offers datagrams with minimal transport guarantees. Then describe its operation: TCP establishes a connection, acknowledges data and controls congestion; UDP applications manage needed guarantees.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: TCP for many APIs and databases; UDP for real-time media and DNS queries. Important challenge: TCP is a byte stream, not a message-preserving protocol; UDP delivery is not assured.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Compare file transfer with real-time voice.

## Quick revision
- **Core:** TCP offers ordered reliable byte streams; UDP offers datagrams with minimal transport guarantees.
- **Mechanism:** TCP establishes a connection, acknowledges data and controls congestion; UDP applications manage needed guarantees.
- **Use when:** TCP for many APIs and databases; UDP for real-time media and DNS queries.
- **Watch out:** TCP is a byte stream, not a message-preserving protocol; UDP delivery is not assured.

## Further reading
- https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works
- https://developer.mozilla.org/en-US/docs/Web/HTTP


---

# DNS

> Topic: Computer Networks | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
DNS maps domain names to records such as A, AAAA, CNAME and MX.

## Subtopics and how they work
Resolvers check caches and query authoritative sources when needed; TTL influences how long answers may be cached.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Website routing, mail delivery and service discovery.

## Benefits, limitations and common mistakes
DNS propagation is influenced by caching; DNS does not itself establish an HTTP connection.

### Diagnostic approach
1. Verify local configuration, name resolution and target address.
2. Check reachability/route, then transport port, then application response.
3. Compare observed headers, errors and timing with expected behavior.

## Interview questions with answers
**Q1. Recursive vs authoritative DNS?**

**Answer:** Recursive resolvers seek answers for clients; authoritative servers provide answers for their zones.

**Q2. Explain dns to a junior engineer.**

**Answer:** Start with its purpose: DNS maps domain names to records such as A, AAAA, CNAME and MX. Then describe its operation: Resolvers check caches and query authoritative sources when needed; TTL influences how long answers may be cached.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Website routing, mail delivery and service discovery. Important challenge: DNS propagation is influenced by caching; DNS does not itself establish an HTTP connection.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Use dig or nslookup to inspect records.

## Quick revision
- **Core:** DNS maps domain names to records such as A, AAAA, CNAME and MX.
- **Mechanism:** Resolvers check caches and query authoritative sources when needed; TTL influences how long answers may be cached.
- **Use when:** Website routing, mail delivery and service discovery.
- **Watch out:** DNS propagation is influenced by caching; DNS does not itself establish an HTTP connection.

## Further reading
- https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works
- https://developer.mozilla.org/en-US/docs/Web/HTTP


---

# HTTP and HTTPS

> Topic: Computer Networks | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
HTTP defines request and response semantics; HTTPS protects HTTP traffic using TLS.

## Subtopics and how they work
Clients send methods, paths, headers and bodies; servers return statuses, headers and representations.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
REST APIs, browser navigation, caching and authentication flows.

## Benefits, limitations and common mistakes
GET should be safe; never transmit secrets in URLs; TLS does not fix application authorization.

### Diagnostic approach
1. Verify local configuration, name resolution and target address.
2. Check reachability/route, then transport port, then application response.
3. Compare observed headers, errors and timing with expected behavior.

## Interview questions with answers
**Q1. Difference between 401 and 403?**

**Answer:** 401 means valid authentication is needed; 403 means the server refuses the operation.

**Q2. Explain http and https to a junior engineer.**

**Answer:** Start with its purpose: HTTP defines request and response semantics; HTTPS protects HTTP traffic using TLS. Then describe its operation: Clients send methods, paths, headers and bodies; servers return statuses, headers and representations.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: REST APIs, browser navigation, caching and authentication flows. Important challenge: GET should be safe; never transmit secrets in URLs; TLS does not fix application authorization.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Inspect an HTTP transaction with curl -i.

## Quick revision
- **Core:** HTTP defines request and response semantics; HTTPS protects HTTP traffic using TLS.
- **Mechanism:** Clients send methods, paths, headers and bodies; servers return statuses, headers and representations.
- **Use when:** REST APIs, browser navigation, caching and authentication flows.
- **Watch out:** GET should be safe; never transmit secrets in URLs; TLS does not fix application authorization.

## Further reading
- https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works
- https://developer.mozilla.org/en-US/docs/Web/HTTP


---

# Routing NAT and Firewalls

> Topic: Computer Networks | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Routing chooses next hops; NAT rewrites address information; firewalls enforce traffic policy.

## Subtopics and how they work
Routers consult route tables; network devices may filter by addresses, ports and connection state.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Home networks, cloud egress, segmentation and perimeter controls.

## Benefits, limitations and common mistakes
NAT is not a substitute for firewall policy; asymmetric routes can affect connectivity.

### Diagnostic approach
1. Verify local configuration, name resolution and target address.
2. Check reachability/route, then transport port, then application response.
3. Compare observed headers, errors and timing with expected behavior.

## Interview questions with answers
**Q1. Router versus switch?**

**Answer:** A router forwards between IP networks; an Ethernet switch forwards frames in a LAN by MAC address.

**Q2. Explain routing nat and firewalls to a junior engineer.**

**Answer:** Start with its purpose: Routing chooses next hops; NAT rewrites address information; firewalls enforce traffic policy. Then describe its operation: Routers consult route tables; network devices may filter by addresses, ports and connection state.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Home networks, cloud egress, segmentation and perimeter controls. Important challenge: NAT is not a substitute for firewall policy; asymmetric routes can affect connectivity.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Diagnose a blocked outbound connection.

## Quick revision
- **Core:** Routing chooses next hops; NAT rewrites address information; firewalls enforce traffic policy.
- **Mechanism:** Routers consult route tables; network devices may filter by addresses, ports and connection state.
- **Use when:** Home networks, cloud egress, segmentation and perimeter controls.
- **Watch out:** NAT is not a substitute for firewall policy; asymmetric routes can affect connectivity.

## Further reading
- https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works
- https://developer.mozilla.org/en-US/docs/Web/HTTP


---

# TLS and Certificates

> Topic: Computer Networks | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
TLS authenticates endpoints and protects data in transit with negotiated cryptography.

## Subtopics and how they work
A client validates certificate chain and hostname, then securely negotiates traffic keys.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Secure web, API calls, service-to-service encryption.

## Benefits, limitations and common mistakes
Encryption does not establish business-level identity or permission; expired certificates can break connections.

### Diagnostic approach
1. Verify local configuration, name resolution and target address.
2. Check reachability/route, then transport port, then application response.
3. Compare observed headers, errors and timing with expected behavior.

## Interview questions with answers
**Q1. What does a certificate prove?**

**Answer:** Given successful validation, it binds a public key to an asserted identity such as hostname.

**Q2. Explain tls and certificates to a junior engineer.**

**Answer:** Start with its purpose: TLS authenticates endpoints and protects data in transit with negotiated cryptography. Then describe its operation: A client validates certificate chain and hostname, then securely negotiates traffic keys.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Secure web, API calls, service-to-service encryption. Important challenge: Encryption does not establish business-level identity or permission; expired certificates can break connections.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Inspect an HTTPS hostname and certificate expiry.

## Quick revision
- **Core:** TLS authenticates endpoints and protects data in transit with negotiated cryptography.
- **Mechanism:** A client validates certificate chain and hostname, then securely negotiates traffic keys.
- **Use when:** Secure web, API calls, service-to-service encryption.
- **Watch out:** Encryption does not establish business-level identity or permission; expired certificates can break connections.

## Further reading
- https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works
- https://developer.mozilla.org/en-US/docs/Web/HTTP
