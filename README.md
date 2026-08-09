# System Design

**Copyright (c) 2026 Aditya Shirsatrao.** This guide is for personal study only.
Redistribution, republishing, or commercial use is not permitted (see
[LICENSE](LICENSE)).

A comprehensive, complete guide to system design concepts, architecture patterns, and interview preparation for top MNCs and FAANG companies — the complete study vault.

_Based on [Karan Pratap Singh's System Design Course](https://github.com/karanpratapsingh/system-design), extended with advanced building blocks, 38 fully-worked case studies, an AI/ML & modern-systems chapter (recommendation, RAG/LLM, feature store, WebRTC, leaderboard, job scheduler, object storage, ads), a formulas & drills reference, an interview-day cheat-sheet, and 85+ Excalidraw diagrams._

> **Goal**: Master system design fundamentals and ace technical interviews at top tech companies — from basic networking to designing systems at Google/Amazon/Netflix scale, including AI/ML and modern-era interview topics.

> **How to study:** Read in the order below (roadmap), open the matching Excalidraw diagram for each chapter, and finish with the interview-day cheat-sheet.



# Table of contents

- **Getting Started**

  - [What is system design?](#what-is-system-design)

- **Chapter I**

  - [IP](#ip)
  - [OSI Model](#osi-model)
  - [TCP and UDP](#tcp-and-udp)
  - [Domain Name System (DNS)](#domain-name-system-dns)
  - [Load Balancing](#load-balancing)
  - [Clustering](#clustering)
  - [Caching](#caching)
  - [Content Delivery Network (CDN)](#content-delivery-network-cdn)
  - [Proxy](#proxy)
  - [Availability](#availability)
  - [Scalability](#scalability)
  - [Storage](#storage)

- **Chapter II**

  - [Databases and DBMS](#databases-and-dbms)
  - [SQL databases](#sql-databases)
  - [NoSQL databases](#nosql-databases)
  - [SQL vs NoSQL databases](#sql-vs-nosql-databases)
  - [Database Replication](#database-replication)
  - [Indexes](#indexes)
  - [Normalization and Denormalization](#normalization-and-denormalization)
  - [ACID and BASE consistency models](#acid-and-base-consistency-models)
  - [CAP theorem](#cap-theorem)
  - [PACELC Theorem](#pacelc-theorem)
  - [Transactions](#transactions)
  - [Distributed Transactions](#distributed-transactions)
  - [Sharding](#sharding)
  - [Consistent Hashing](#consistent-hashing)
  - [Database Federation](#database-federation)

- **Chapter III**

  - [N-tier architecture](#n-tier-architecture)
  - [Message Brokers](#message-brokers)
  - [Message Queues](#message-queues)
  - [Publish-Subscribe](#publish-subscribe)
  - [Enterprise Service Bus (ESB)](#enterprise-service-bus-esb)
  - [Monoliths and Microservices](#monoliths-and-microservices)
  - [Event-Driven Architecture (EDA)](#event-driven-architecture-eda)
  - [Event Sourcing](#event-sourcing)
  - [Command and Query Responsibility Segregation (CQRS)](#command-and-query-responsibility-segregation-cqrs)
  - [API Gateway](#api-gateway)
  - [REST, GraphQL, gRPC](#rest-graphql-grpc)
  - [Long polling, WebSockets, Server-Sent Events (SSE)](#long-polling-websockets-server-sent-events-sse)

- **Chapter IV**

  - [Geohashing and Quadtrees](#geohashing-and-quadtrees)
  - [Circuit breaker](#circuit-breaker)
  - [Rate Limiting](#rate-limiting)
  - [Service Discovery](#service-discovery)
  - [SLA, SLO, SLI](#sla-slo-sli)
  - [Disaster recovery](#disaster-recovery)
  - [Virtual Machines (VMs) and Containers](#virtual-machines-vms-and-containers)
  - [OAuth 2.0 and OpenID Connect (OIDC)](#oauth-20-and-openid-connect-oidc)
  - [Single Sign-On (SSO)](#single-sign-on-sso)
  - [SSL, TLS, mTLS](#ssl-tls-mtls)

- **Chapter V**

  - [System Design Interviews](#system-design-interviews)
  - [URL Shortener](#url-shortener)
  - [WhatsApp](#whatsapp)
  - [Twitter](#twitter)
  - [Netflix](#netflix)
  - [Uber](#uber)

- **Chapter VI (Advanced Building Blocks)**
  - [Back-of-the-Envelope Estimation](#back-of-the-envelope-estimation)
  - [Unique ID Generation](#unique-id-generation)
  - [Probabilistic Data Structures (Bloom Filters)](#probabilistic-data-structures-bloom-filters)
  - [Distributed Coordination: Consensus, Leader Election, and Distributed Locks](#distributed-coordination-consensus-leader-election-and-distributed-locks)
  - [Data Pipelines: Batch Processing and Stream Processing](#data-pipelines-batch-processing-and-stream-processing)
  - [Reliability Engineering and Failure Handling](#reliability-engineering-and-failure-handling)
  - [Idempotency and Exactly-Once Semantics](#idempotency-and-exactly-once-semantics)
  - [Multi-Region Deployment and Global Infrastructure](#multi-region-deployment-and-global-infrastructure)
- **Chapter VII (Interview Skills & Case Studies)**
  - [How to Answer a System Design Interview (Step-by-Step)](#how-to-answer-a-system-design-interview-step-by-step)
  - [Case Study: Rate Limiter](#case-study-rate-limiter)
  - [Case Study: Key-Value Store (Dynamo)](#case-study-key-value-store-dynamo)
  - [Case Study: Notification System](#case-study-notification-system)
  - [Case Study: Social News Feed](#case-study-social-news-feed)
  - [Case Study: Web Crawler](#case-study-web-crawler)
  - [Case Study: Search Autocomplete](#case-study-search-autocomplete)
  - [Case Study: Distributed File Storage (Dropbox)](#case-study-distributed-file-storage-dropbox)
  - [Case Study: Proximity Service (Yelp)](#case-study-proximity-service-yelp)
  - [Case Study: Ticket Booking System](#case-study-ticket-booking-system)
  - [Case Study: Payment and Checkout System](#case-study-payment-and-checkout-system)
  - [Case Study: Metrics and Monitoring](#case-study-metrics-and-monitoring)
  - [Case Study: Distributed Message Queue](#case-study-distributed-message-queue)
  - [Case Study: Photo App (Instagram)](#case-study-photo-app-instagram)
  - [Case Study: Search Engine](#case-study-search-engine)
  - [Case Study: Distributed Cache](#case-study-distributed-cache)
  - [Case Study: API Gateway](#case-study-api-gateway)
  - [Case Study: Event-Driven Order Pipeline (Outbox + SAGA)](#case-study-event-driven-order-pipeline-outbox-saga)
  - [Case Study: Time-Series Database](#case-study-time-series-database)
  - [Case Study: Real-Time Analytics Dashboard](#case-study-real-time-analytics-dashboard)
  - [Case Study: Collaborative Editor (Google Docs)](#case-study-collaborative-editor-google-docs)
  - [Case Study: Hotel / Room Booking (Airbnb / Booking.com)](#case-study-hotel-room-booking-airbnb-bookingcom)
  - [Case Study: Food Delivery (Ola, Zomato, DoorDash)](#case-study-food-delivery-ola-zomato-doordash)
  - [Case Study: Social Graph Service](#case-study-social-graph-service)
  - [Case Study: Realtime Presence (Who is online now)](#case-study-realtime-presence-who-is-online-now)
  - [Case Study: Live Streaming Chat & Real-Time Polls (Twitch/YouTube)](#case-study-live-streaming-chat-real-time-polls-twitchyoutube)
  - [Case Study: Payment / Digital Wallet & UPI](#case-study-payment-digital-wallet-upi)
  - [Case Study: E-Commerce Platform (Amazon / Shopify-style)](#case-study-e-commerce-platform-amazon-shopify-style)
  - [Case Study: CI / CD Pipeline](#case-study-ci-cd-pipeline)
  - [Case Study: Pastebin (Snippet / Code Sharing)](#case-study-pastebin-snippet-code-sharing)
  - [Case Study: Video Sharing Feed + Stories](#case-study-video-sharing-feed-stories)
- **Chapter VIII (AI/ML & Modern Systems)**
  - [AI/ML Systems Design Foundations](#aiml-systems-design-foundations)
  - [Case Study: Recommendation System (Netflix)](#case-study-recommendation-system-netflix)
  - [Case Study: RAG and LLM System](#case-study-rag-and-llm-system)
  - [Case Study: Feature Store (ML Platform)](#case-study-feature-store-ml-platform)
  - [Case Study: Real-Time Video Conferencing (WebRTC)](#case-study-real-time-video-conferencing-webrtc)
  - [Case Study: Leaderboard and Top-K Ranking (Gaming)](#case-study-leaderboard-and-top-k-ranking-gaming)
  - [Case Study: Distributed Job Scheduler](#case-study-distributed-job-scheduler)
  - [Case Study: Object Storage (S3)](#case-study-object-storage-s3)
  - [Case Study: Ad Serving System](#case-study-ad-serving-system)
- **Chapter IX (Formulas, Deep Dives & Drills)**
  - [System Design Formula Cheat-Sheet](#system-design-formula-cheat-sheet)
  - [Estimation Drills: Fully Worked Practice Problems](#estimation-drills-fully-worked-practice-problems)
  - [Deep Dive: TCP, Congestion, and Flow Control](#deep-dive-tcp-congestion-and-flow-control)
  - [Distributed Tracing and Observability](#distributed-tracing-and-observability)
  - [Failure Handling and Degradation Playbook](#failure-handling-and-degradation-playbook)
  - [Interview Day: The 1-Page Cheat-Sheet](#interview-day-the-1-page-cheat-sheet)
- **Appendix (Practice & Reference)**
  - [Appendix: A Full Mock Interview Run-Through (URL Shortener)](#appendix-a-full-mock-interview-run-through-url-shortener)
  - [Question Bank (Master List)](#question-bank-master-list)
  - [Diagram Index](#diagram-index)


- **Appendix**

  - [Next Steps](#next-steps)
  - [References](#references)

# How to use this course (roadmap)

This README is a complete, self-paced course — my personal study vault, organized for interview prep. There is a recommended order:

| Phase | What | Chapters | Outcome |
|-------|------|----------|---------|
| 1 | Networking & web fundamentals | IP, OSI, TCP/UDP, DNS, Load Balancing, CDN, Proxy | You can describe how a request travels to your server |
| 2 | Databases & storage | Storage, SQL/NoSQL, Replication, Indexes, ACID/BASE, CAP, Transactions, Sharding, Consistent Hashing | You can choose and scale a datastore |
| 3 | Architecture patterns | N-tier, Message Queues/Brokers, Pub/Sub, Microservices, EDA, Event Sourcing, CQRS, API Gateway, REST/GraphQL/gRPC, WS/SSE | You can assemble the moving parts of a distributed system |
| 4 | Production systems | Geohash/Quadtree, Circuit Breaker, Rate Limiting, Service Discovery, SLO/SLI, DR, VMs/Containers, OAuth/SSO/TLS | You can talk reliability, security and scale |
| 5 | Advanced building blocks | Back-of-envelope, Unique IDs, Bloom filters, Consensus/Locks, Pipelines, Reliability, Idempotency, Multi-region | You can reason about the hard parts |
| 6 | Interview skills | System Design Interviews (framework), How-to-Answer, Mock run-through | You can perform the interview dance |
| 7 | Case studies | 5 deep + 15 solved + 8 AI cases | You have pattern memory for every classic question |
| 8 | Master reference | Formula cheat-sheet, worked estimation drills, TCP deep dive, distributed tracing, failure playbook | Numbers + failure handling become second nature |
| 9 | Interview day | The 1-page cheat-sheet | You walk in calm and structured |

**Suggested pace:** 1-2 phases/week; repeat phase 7 twice — once reading, once reproducing on a whiteboard. See the FAANG Interview Guide at the end for study plans.

> Tip: always open the related Excalidraw diagram while reading a chapter (see Diagram Index at the end).

# What is system design?

Before we start this course, let's talk about what even is system design.

System design is the process of defining the architecture, interfaces, and data
for a system that satisfies specific requirements. System design meets the needs
of your business or organization through coherent and efficient systems. It requires
a systematic approach to building and engineering systems. A good system design requires
us to think about everything, from infrastructure all the way down to the data and how it's stored.

## Why is System Design so important?

System design helps us define a solution that meets the business requirements. It is
one of the earliest decisions we can make when building a system. Often it is essential
to think from a high level as these decisions are very difficult to correct later. It
also makes it easier to reason about and manage architectural changes as the system evolves.

# IP

An IP address is a unique address that identifies a device on the internet or a local network. IP stands for _"Internet Protocol"_, which is the set of rules governing the format of data sent via the internet or local network.

In essence, IP addresses are the identifier that allows information to be sent between devices on a network. They contain location information and make devices accessible for communication. The internet needs a way to differentiate between different computers, routers, and websites. IP addresses provide a way of doing so and form an essential part of how the internet works.

## Versions

Now, let's learn about the different versions of IP addresses:

### IPv4

The original Internet Protocol is IPv4 which uses a 32-bit numeric dot-decimal notation that only allows for around 4 billion IP addresses. Initially, it was more than enough but as internet adoption grew, we needed something better.

_Example: `102.22.192.181`_

### IPv6

IPv6 is a new protocol that was introduced in 1998. Deployment commenced in the mid-2000s and since the internet users have grown exponentially, it is still ongoing.

This new protocol uses 128-bit alphanumeric hexadecimal notation. This means that IPv6 can provide about ~340e+36 IP addresses. That's more than enough to meet the growing demand for years to come.

_Example: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`_

## Types

Let's discuss types of IP addresses:

### Public

A public IP address is an address where one primary address is associated with your whole network. In this type of IP address, each of the connected devices has the same IP address.

_Example: IP address provided to your router by the ISP._

### Private

A private IP address is a unique IP number assigned to every device that connects to your internet network, which includes devices like computers, tablets, and smartphones, which are used in your household.

_Example: IP addresses generated by your home router for your devices._

### Static

A static IP address does not change and is one that was manually created, as opposed to having been assigned. These addresses are usually more expensive but are more reliable.

_Example: They are usually used for important things like reliable geo-location services, remote access, server hosting, etc._

### Dynamic

A dynamic IP address changes from time to time and is not always the same. It has been assigned by a [Dynamic Host Configuration Protocol (DHCP)](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol) server. Dynamic IP addresses are the most common type of internet protocol address. They are cheaper to deploy and allow us to reuse IP addresses within a network as needed.

_Example: They are more commonly used for consumer equipment and personal use._

# OSI Model

The OSI Model is a logical and conceptual model that defines network communication used by systems open to interconnection and communication with other systems. The Open System Interconnection (OSI Model) also defines a logical network and effectively describes computer packet transfer by using various layers of protocols.

The OSI Model can be seen as a universal language for computer networking. It's based on the concept of splitting up a communication system into seven abstract layers, each one stacked upon the last.

## Why does the OSI model matter?

The Open System Interconnection (OSI) model has defined the common terminology used in networking discussions and documentation. This allows us to take a very complex communications process apart and evaluate its components.

While this model is not directly implemented in the TCP/IP networks that are most common today, it can still help us do so much more, such as:

- Make troubleshooting easier and help identify threats across the entire stack.
- Encourage hardware manufacturers to create networking products that can communicate with each other over the network.
- Essential for developing a security-first mindset.
- Separate a complex function into simpler components.

## Layers

The seven abstraction layers of the OSI model can be defined as follows, from top to bottom:

![osi-model](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/osi-model/osi-model.png)

### Application

This is the only layer that directly interacts with data from the user. Software applications like web browsers and email clients rely on the application layer to initiate communication. But it should be made clear that client software applications are not part of the application layer, rather the application layer is responsible for the protocols and data manipulation that the software relies on to present meaningful data to the user. Application layer protocols include HTTP as well as SMTP.

### Presentation

The presentation layer is also called the Translation layer. The data from the application layer is extracted here and manipulated as per the required format to transmit over the network. The functions of the presentation layer are translation, encryption/decryption, and compression.

### Session

This is the layer responsible for opening and closing communication between the two devices. The time between when the communication is opened and closed is known as the session. The session layer ensures that the session stays open long enough to transfer all the data being exchanged, and then promptly closes the session in order to avoid wasting resources. The session layer also synchronizes data transfer with checkpoints.

### Transport

The transport layer (also known as layer 4) is responsible for end-to-end communication between the two devices. This includes taking data from the session layer and breaking it up into chunks called segments before sending it to the Network layer (layer 3). It is also responsible for reassembling the segments on the receiving device into data the session layer can consume.

### Network

The network layer is responsible for facilitating data transfer between two different networks. The network layer breaks up segments from the transport layer into smaller units, called packets, on the sender's device, and reassembles these packets on the receiving device. The network layer also finds the best physical path for the data to reach its destination this is known as routing. If the two devices communicating are on the same network, then the network layer is unnecessary.

### Data Link

The data link layer is very similar to the network layer, except the data link layer facilitates data transfer between two devices on the same network. The data link layer takes packets from the network layer and breaks them into smaller pieces called frames.

### Physical

This layer includes the physical equipment involved in the data transfer, such as the cables and switches. This is also the layer where the data gets converted into a bit stream, which is a string of 1s and 0s. The physical layer of both devices must also agree on a signal convention so that the 1s can be distinguished from the 0s on both devices.

# TCP and UDP

## TCP

Transmission Control Protocol (TCP) is connection-oriented, meaning once a connection has been established, data can be transmitted in both directions. TCP has built-in systems to check for errors and to guarantee data will be delivered in the order it was sent, making it the perfect protocol for transferring information like still images, data files, and web pages.

![tcp](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/tcp-and-udp/tcp.png)

But while TCP is instinctively reliable, its feedback mechanisms also result in a larger overhead, translating to greater use of the available bandwidth on the network.

## UDP

User Datagram Protocol (UDP) is a simpler, connectionless internet protocol in which error-checking and recovery services are not required. With UDP, there is no overhead for opening a connection, maintaining a connection, or terminating a connection. Data is continuously sent to the recipient, whether or not they receive it.

![udp](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/tcp-and-udp/udp.png)

It is largely preferred for real-time communications like broadcast or multicast network transmission. We should use UDP over TCP when we need the lowest latency and late data is worse than the loss of data.

## TCP vs UDP

TCP is a connection-oriented protocol, whereas UDP is a connectionless protocol. A key difference between TCP and UDP is speed, as TCP is comparatively slower than UDP. Overall, UDP is a much faster, simpler, and more efficient protocol, however, retransmission of lost data packets is only possible with TCP.

TCP provides ordered delivery of data from user to server (and vice versa), whereas UDP is not dedicated to end-to-end communications, nor does it check the readiness of the receiver.

| Feature             | TCP                                         | UDP                                |
| ------------------- | ------------------------------------------- | ---------------------------------- |
| Connection          | Requires an established connection          | Connectionless protocol            |
| Guaranteed delivery | Can guarantee delivery of data              | Cannot guarantee delivery of data  |
| Re-transmission     | Re-transmission of lost packets is possible | No re-transmission of lost packets |
| Speed               | Slower than UDP                             | Faster than TCP                    |
| Broadcasting        | Does not support broadcasting               | Supports broadcasting              |
| Use cases           | HTTPS, HTTP, SMTP, POP, FTP, etc            | Video streaming, DNS, VoIP, etc    |

# Domain Name System (DNS)

Earlier we learned about IP addresses that enable every machine to connect with other machines. But as we know humans are more comfortable with names than numbers. It's easier to remember a name like `google.com` than something like `122.250.192.232`.

This brings us to Domain Name System (DNS) which is a hierarchical and decentralized naming system used for translating human-readable domain names to IP addresses.

## How DNS works

![how-dns-works](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/domain-name-system/how-dns-works.png)

DNS lookup involves the following eight steps:

1. A client types [example.com](http://example.com) into a web browser, the query travels to the internet and is received by a DNS resolver.
2. The resolver then recursively queries a DNS root nameserver.
3. The root server responds to the resolver with the address of a Top-Level Domain (TLD).
4. The resolver then makes a request to the `.com` TLD.
5. The TLD server then responds with the IP address of the domain's nameserver, [example.com](http://example.com).
6. Lastly, the recursive resolver sends a query to the domain's nameserver.
7. The IP address for [example.com](http://example.com) is then returned to the resolver from the nameserver.
8. The DNS resolver then responds to the web browser with the IP address of the domain requested initially.

Once the IP address has been resolved, the client should be able to request content from the resolved IP address. For example, the resolved IP may return a webpage to be rendered in the browser.

## Server types

Now, let's look at the four key groups of servers that make up the DNS infrastructure.

### DNS Resolver

A DNS resolver (also known as a DNS recursive resolver) is the first stop in a DNS query. The recursive resolver acts as a middleman between a client and a DNS nameserver. After receiving a DNS query from a web client, a recursive resolver will either respond with cached data, or send a request to a root nameserver, followed by another request to a TLD nameserver, and then one last request to an authoritative nameserver. After receiving a response from the authoritative nameserver containing the requested IP address, the recursive resolver then sends a response to the client.

### DNS root server

A root server accepts a recursive resolver's query which includes a domain name, and the root nameserver responds by directing the recursive resolver to a TLD nameserver, based on the extension of that domain (`.com`, `.net`, `.org`, etc.). The root nameservers are overseen by a nonprofit called the [Internet Corporation for Assigned Names and Numbers (ICANN)](https://www.icann.org).

There are 13 DNS root nameservers known to every recursive resolver. Note that while there are 13 root nameservers, that doesn't mean that there are only 13 machines in the root nameserver system. There are 13 types of root nameservers, but there are multiple copies of each one all over the world, which use [Anycast routing](https://en.wikipedia.org/wiki/Anycast) to provide speedy responses.

### TLD nameserver

A TLD nameserver maintains information for all the domain names that share a common domain extension, such as `.com`, `.net`, or whatever comes after the last dot in a URL.

Management of TLD nameservers is handled by the [Internet Assigned Numbers Authority (IANA)](https://www.iana.org), which is a branch of [ICANN](https://www.icann.org). The IANA breaks up the TLD servers into two main groups:

- **Generic top-level domains**: These are domains like `.com`, `.org`, `.net`, `.edu`, and `.gov`.
- **Country code top-level domains**: These include any domains that are specific to a country or state. Examples include `.uk`, `.us`, `.ru`, and `.jp`.

### Authoritative DNS server

The authoritative nameserver is usually the resolver's last step in the journey for an IP address. The authoritative nameserver contains information specific to the domain name it serves (e.g. [google.com](http://google.com)) and it can provide a recursive resolver with the IP address of that server found in the DNS A record, or if the domain has a CNAME record (alias) it will provide the recursive resolver with an alias domain, at which point the recursive resolver will have to perform a whole new DNS lookup to procure a record from an authoritative nameserver (often an A record containing an IP address). If it cannot find the domain, returns the NXDOMAIN message.

## Query Types

There are three types of queries in a DNS system:

### Recursive

In a recursive query, a DNS client requires that a DNS server (typically a DNS recursive resolver) will respond to the client with either the requested resource record or an error message if the resolver can't find the record.

### Iterative

In an iterative query, a DNS client provides a hostname, and the DNS Resolver returns the best answer it can. If the DNS resolver has the relevant DNS records in its cache, it returns them. If not, it refers the DNS client to the Root Server or another Authoritative Name Server that is nearest to the required DNS zone. The DNS client must then repeat the query directly against the DNS server it was referred.

### Non-recursive

A non-recursive query is a query in which the DNS Resolver already knows the answer. It either immediately returns a DNS record because it already stores it in a local cache, or queries a DNS Name Server which is authoritative for the record, meaning it definitely holds the correct IP for that hostname. In both cases, there is no need for additional rounds of queries (like in recursive or iterative queries). Rather, a response is immediately returned to the client.

## Record Types

DNS records (aka zone files) are instructions that live in authoritative DNS servers and provide information about a domain including what IP address is associated with that domain and how to handle requests for that domain.

These records consist of a series of text files written in what is known as _DNS syntax_. DNS syntax is just a string of characters used as commands that tell the DNS server what to do. All DNS records also have a _"TTL"_, which stands for time-to-live, and indicates how often a DNS server will refresh that record.

There are more record types but for now, let's look at some of the most commonly used ones:

- **A (Address record)**: This is the record that holds the IP address of a domain.
- **AAAA (IP Version 6 Address record)**: The record that contains the IPv6 address for a domain (as opposed to A records, which stores the IPv4 address).
- **CNAME (Canonical Name record)**: Forwards one domain or subdomain to another domain, does NOT provide an IP address.
- **MX (Mail exchanger record)**: Directs mail to an email server.
- **TXT (Text Record)**: This record lets an admin store text notes in the record. These records are often used for email security.
- **NS (Name Server records)**: Stores the name server for a DNS entry.
- **SOA (Start of Authority)**: Stores admin information about a domain.
- **SRV (Service Location record)**: Specifies a port for specific services.
- **PTR (Reverse-lookup Pointer record)**: Provides a domain name in reverse lookups.
- **CERT (Certificate record)**: Stores public key certificates.

## Subdomains

A subdomain is an additional part of our main domain name. It is commonly used to logically separate a website into sections. We can create multiple subdomains or child domains on the main domain.

For example, `blog.example.com` where `blog` is the subdomain, `example` is the primary domain and `.com` is the top-level domain (TLD). Similar examples can be `support.example.com` or `careers.example.com`.

## DNS Zones

A DNS zone is a distinct part of the domain namespace which is delegated to a legal entity like a person, organization, or company, who is responsible for maintaining the DNS zone. A DNS zone is also an administrative function, allowing for granular control of DNS components, such as authoritative name servers.

## DNS Caching

A DNS cache (sometimes called a DNS resolver cache) is a temporary database, maintained by a computer's operating system, that contains records of all the recent visits and attempted visits to websites and other internet domains. In other words, a DNS cache is just a memory of recent DNS lookups that our computer can quickly refer to when it's trying to figure out how to load a website.

The Domain Name System implements a time-to-live (TTL) on every DNS record. TTL specifies the number of seconds the record can be cached by a DNS client or server. When the record is stored in a cache, whatever TTL value came with it gets stored as well. The server continues to update the TTL of the record stored in the cache, counting down every second. When it hits zero, the record is deleted or purged from the cache. At that point, if a query for that record is received, the DNS server has to start the resolution process.

## Reverse DNS

A reverse DNS lookup is a DNS query for the domain name associated with a given IP address. This accomplishes the opposite of the more commonly used forward DNS lookup, in which the DNS system is queried to return an IP address. The process of reverse resolving an IP address uses PTR records. If the server does not have a PTR record, it cannot resolve a reverse lookup.

Reverse lookups are commonly used by email servers. Email servers check and see if an email message came from a valid server before bringing it onto their network. Many email servers will reject messages from any server that does not support reverse lookups or from a server that is highly unlikely to be legitimate.

_Note: Reverse DNS lookups are not universally adopted as they are not critical to the normal function of the internet._

## Examples

These are some widely used managed DNS solutions:

- [Route53](https://aws.amazon.com/route53)
- [Cloudflare DNS](https://www.cloudflare.com/dns)
- [Google Cloud DNS](https://cloud.google.com/dns)
- [Azure DNS](https://azure.microsoft.com/en-in/services/dns)
- [NS1](https://ns1.com/products/managed-dns)

# Load Balancing

Load balancing lets us distribute incoming network traffic across multiple resources ensuring high availability and reliability by sending requests only to resources that are online. This provides the flexibility to add or subtract resources as demand dictates.

![load-balancing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/load-balancing/load-balancer.png)

For additional scalability and redundancy, we can try to load balance at each layer of our system:

![load-balancing-layers](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/load-balancing/load-balancer-layers.png)

## But why?

Modern high-traffic websites must serve hundreds of thousands, if not millions, of concurrent requests from users or clients. To cost-effectively scale to meet these high volumes, modern computing best practice generally requires adding more servers.

A load balancer can sit in front of the servers and route client requests across all servers capable of fulfilling those requests in a manner that maximizes speed and capacity utilization. This ensures that no single server is overworked, which could degrade performance. If a single server goes down, the load balancer redirects traffic to the remaining online servers. When a new server is added to the server group, the load balancer automatically starts sending requests to it.

## Workload distribution

This is the core functionality provided by a load balancer and has several common variations:

- **Host-based**: Distributes requests based on the requested hostname.
- **Path-based**: Using the entire URL to distribute requests as opposed to just the hostname.
- **Content-based**: Inspects the message content of a request. This allows distribution based on content such as the value of a parameter.

## Layers

Generally speaking, load balancers operate at one of the two levels:

### Network layer

This is the load balancer that works at the network's transport layer, also known as layer 4. This performs routing based on networking information such as IP addresses and is not able to perform content-based routing. These are often dedicated hardware devices that can operate at high speed.

### Application layer

This is the load balancer that operates at the application layer, also known as layer 7. Load balancers can read requests in their entirety and perform content-based routing. This allows the management of load based on a full understanding of traffic.

## Types

Let's look at different types of load balancers:

### Software

Software load balancers usually are easier to deploy than hardware versions. They also tend to be more cost-effective and flexible, and they are used in conjunction with software development environments. The software approach gives us the flexibility of configuring the load balancer to our environment's specific needs. The boost in flexibility may come at the cost of having to do more work to set up the load balancer. Compared to hardware versions, which offer more of a closed-box approach, software balancers give us more freedom to make changes and upgrades.

Software load balancers are widely used and are available either as installable solutions that require configuration and management or as a managed cloud service.

### Hardware

As the name implies, a hardware load balancer relies on physical, on-premises hardware to distribute application and network traffic. These devices can handle a large volume of traffic but often carry a hefty price tag and are fairly limited in terms of flexibility.

Hardware load balancers include proprietary firmware that requires maintenance and updates as new versions, and security patches are released.

### DNS

DNS load balancing is the practice of configuring a domain in the Domain Name System (DNS) such that client requests to the domain are distributed across a group of server machines.

Unfortunately, DNS load balancing has inherent problems limiting its reliability and efficiency. Most significantly, DNS does not check for server and network outages, or errors. It always returns the same set of IP addresses for a domain even if servers are down or inaccessible.

## Routing Algorithms

Now, let's discuss commonly used routing algorithms:

- **Round-robin**: Requests are distributed to application servers in rotation.
- **Weighted Round-robin**: Builds on the simple Round-robin technique to account for differing server characteristics such as compute and traffic handling capacity using weights that can be assigned via DNS records by the administrator.
- **Least Connections**: A new request is sent to the server with the fewest current connections to clients. The relative computing capacity of each server is factored into determining which one has the least connections.
- **Least Response Time**: Sends requests to the server selected by a formula that combines the fastest response time and fewest active connections.
- **Least Bandwidth**: This method measures traffic in megabits per second (Mbps), sending client requests to the server with the least Mbps of traffic.
- **Hashing**: Distributes requests based on a key we define, such as the client IP address or the request URL.

## Advantages

Load balancing also plays a key role in preventing downtime, other advantages of load balancing include the following:

- Scalability
- Redundancy
- Flexibility
- Efficiency

## Redundant load balancers

As you must've already guessed, the load balancer itself can be a single point of failure. To overcome this, a second or `N` number of load balancers can be used in a cluster mode.

And, if there's a failure detection and the _active_ load balancer fails, another _passive_ load balancer can take over which will make our system more fault-tolerant.

![redundant-load-balancing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/load-balancing/redundant-load-balancer.png)

## Features

Here are some commonly desired features of load balancers:

- **Autoscaling**: Starting up and shutting down resources in response to demand conditions.
- **Sticky sessions**: The ability to assign the same user or device to the same resource in order to maintain the session state on the resource.
- **Healthchecks**: The ability to determine if a resource is down or performing poorly in order to remove the resource from the load balancing pool.
- **Persistence connections**: Allowing a server to open a persistent connection with a client such as a WebSocket.
- **Encryption**: Handling encrypted connections such as TLS and SSL.
- **Certificates**: Presenting certificates to a client and authentication of client certificates.
- **Compression**: Compression of responses.
- **Caching**: An application-layer load balancer may offer the ability to cache responses.
- **Logging**: Logging of request and response metadata can serve as an important audit trail or source for analytics data.
- **Request tracing**: Assigning each request a unique id for the purposes of logging, monitoring, and troubleshooting.
- **Redirects**: The ability to redirect an incoming request based on factors such as the requested path.
- **Fixed response**: Returning a static response for a request such as an error message.

## Examples

Following are some of the load balancing solutions commonly used in the industry:

- [Amazon Elastic Load Balancing](https://aws.amazon.com/elasticloadbalancing)
- [Azure Load Balancing](https://azure.microsoft.com/en-in/services/load-balancer)
- [GCP Load Balancing](https://cloud.google.com/load-balancing)
- [DigitalOcean Load Balancer](https://www.digitalocean.com/products/load-balancer)
- [Nginx](https://www.nginx.com)
- [HAProxy](http://www.haproxy.org)

# Clustering

At a high level, a computer cluster is a group of two or more computers, or nodes, that run in parallel to achieve a common goal. This allows workloads consisting of a high number of individual, parallelizable tasks to be distributed among the nodes in the cluster. As a result, these tasks can leverage the combined memory and processing power of each computer to increase overall performance.

To build a computer cluster, the individual nodes should be connected to a network to enable internode communication. The software can then be used to join the nodes together and form a cluster. It may have a shared storage device and/or local storage on each node.

![cluster](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/clustering/cluster.png)

Typically, at least one node is designated as the leader node and acts as the entry point to the cluster. The leader node may be responsible for delegating incoming work to the other nodes and, if necessary, aggregating the results and returning a response to the user.

Ideally, a cluster functions as if it were a single system. A user accessing the cluster should not need to know whether the system is a cluster or an individual machine. Furthermore, a cluster should be designed to minimize latency and prevent bottlenecks in node-to-node communication.

## Types

Computer clusters can generally be categorized into three types:

- Highly available or fail-over
- Load balancing
- High-performance computing

## Configurations

The two most commonly used high availability (HA) clustering configurations are active-active and active-passive.

### Active-Active

![active-active](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/clustering/active-active.png)

An active-active cluster is typically made up of at least two nodes, both actively running the same kind of service simultaneously. The main purpose of an active-active cluster is to achieve load balancing. A load balancer distributes workloads across all nodes to prevent any single node from getting overloaded. Because there are more nodes available to serve, there will also be an improvement in throughput and response times.

### Active-Passive

![active-passive](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/clustering/active-passive.png)

Like the active-active cluster configuration, an active-passive cluster also consists of at least two nodes. However, as the name _active-passive_ implies, not all nodes are going to be active. For example, in the case of two nodes, if the first node is already active, then the second node must be passive or on standby.

## Advantages

Four key advantages of cluster computing are as follows:

- High availability
- Scalability
- Performance
- Cost-effective

## Load balancing vs Clustering

Load balancing shares some common traits with clustering, but they are different processes. Clustering provides redundancy and boosts capacity and availability. Servers in a cluster are aware of each other and work together toward a common purpose. But with load balancing, servers are not aware of each other. Instead, they react to the requests they receive from the load balancer.

We can employ load balancing in conjunction with clustering, but it also is applicable in cases involving independent servers that share a common purpose such as to run a website, business application, web service, or some other IT resource.

## Challenges

The most obvious challenge clustering presents is the increased complexity of installation and maintenance. An operating system, the application, and its dependencies must each be installed and updated on every node.

This becomes even more complicated if the nodes in the cluster are not homogeneous. Resource utilization for each node must also be closely monitored, and logs should be aggregated to ensure that the software is behaving correctly.

Additionally, storage becomes more difficult to manage, a shared storage device must prevent nodes from overwriting one another and distributed data stores have to be kept in sync.

## Examples

Clustering is commonly used in the industry, and often many technologies offer some sort of clustering mode. For example:

- Containers (e.g. [Kubernetes](https://kubernetes.io), [Amazon ECS](https://aws.amazon.com/ecs))
- Databases (e.g. [Cassandra](https://cassandra.apache.org/_/index.html), [MongoDB](https://www.mongodb.com))
- Cache (e.g. [Redis](https://redis.io/docs/manual/scaling))

# Caching

_"There are only two hard things in Computer Science: cache invalidation and naming things." - Phil Karlton_

![caching](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/caching.png)

A cache's primary purpose is to increase data retrieval performance by reducing the need to access the underlying slower storage layer. Trading off capacity for speed, a cache typically stores a subset of data transiently, in contrast to databases whose data is usually complete and durable.

Caches take advantage of the locality of reference principle _"recently requested data is likely to be requested again"._

## Caching and Memory

Like a computer's memory, a cache is a compact, fast-performing memory that stores data in a hierarchy of levels, starting at level one, and progressing from there sequentially. They are labeled as L1, L2, L3, and so on. A cache also gets written if requested, such as when there has been an update and new content needs to be saved to the cache, replacing the older content that was saved.

No matter whether the cache is read or written, it's done one block at a time. Each block also has a tag that includes the location where the data was stored in the cache. When data is requested from the cache, a search occurs through the tags to find the specific content that's needed in level one (L1) of the memory. If the correct data isn't found, more searches are conducted in L2.

If the data isn't found there, searches are continued in L3, then L4, and so on until it has been found, then, it's read and loaded. If the data isn't found in the cache at all, then it's written into it for quick retrieval the next time.

## Cache hit and Cache miss

### Cache hit

A cache hit describes the situation where content is successfully served from the cache. The tags are searched in the memory rapidly, and when the data is found and read, it's considered a cache hit.

**Cold, Warm, and Hot Caches**

A cache hit can also be described as cold, warm, or hot. In each of these, the speed at which the data is read is described.

A hot cache is an instance where data was read from the memory at the _fastest_ possible rate. This happens when the data is retrieved from L1.

A cold cache is the _slowest_ possible rate for data to be read, though, it's still successful so it's still considered a cache hit. The data is just found lower in the memory hierarchy such as in L3, or lower.

A warm cache is used to describe data that's found in L2 or L3. It's not as fast as a hot cache, but it's still faster than a cold cache. Generally, calling a cache warm is used to express that it's slower and closer to a cold cache than a hot one.

### Cache miss

A cache miss refers to the instance when the memory is searched, and the data isn't found. When this happens, the content is transferred and written into the cache.

## Cache Invalidation

Cache invalidation is a process where the computer system declares the cache entries as invalid and removes or replaces them. If the data is modified, it should be invalidated in the cache, if not, this can cause inconsistent application behavior. There are three kinds of caching systems:

### Write-through cache

![write-through-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/write-through-cache.png)

Data is written into the cache and the corresponding database simultaneously.

**Pro**: Fast retrieval, complete data consistency between cache and storage.

**Con**: Higher latency for write operations.

### Write-around cache

![write-around-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/write-around-cache.png)

Where write directly goes to the database or permanent storage, bypassing the cache.

**Pro**: This may reduce latency.

**Con**: It increases cache misses because the cache system has to read the information from the database in case of a cache miss. As a result, this can lead to higher read latency in the case of applications that write and re-read the information quickly. Reads happen from slower back-end storage and experience higher latency.

### Write-back cache

![write-back-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/write-back-cache.png)

Where the write is only done to the caching layer and the write is confirmed as soon as the write to the cache completes. The cache then asynchronously syncs this write to the database.

**Pro**: This would lead to reduced latency and high throughput for write-intensive applications.

**Con**: There is a risk of data loss in case the caching layer crashes. We can improve this by having more than one replica acknowledging the write in the cache.

## Eviction policies

Following are some of the most common cache eviction policies:

- **First In First Out (FIFO)**: The cache evicts the first block accessed first without any regard to how often or how many times it was accessed before.
- **Last In First Out (LIFO)**: The cache evicts the block accessed most recently first without any regard to how often or how many times it was accessed before.
- **Least Recently Used (LRU)**: Discards the least recently used items first.
- **Most Recently Used (MRU)**: Discards, in contrast to LRU, the most recently used items first.
- **Least Frequently Used (LFU)**: Counts how often an item is needed. Those that are used least often are discarded first.
- **Random Replacement (RR)**: Randomly selects a candidate item and discards it to make space when necessary.

## Distributed Cache

![distributed-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/distributed-cache.png)

A distributed cache is a system that pools together the random-access memory (RAM) of multiple networked computers into a single in-memory data store used as a data cache to provide fast access to data. While most caches are traditionally in one physical server or hardware component, a distributed cache can grow beyond the memory limits of a single computer by linking together multiple computers.

## Global Cache

![global-cache](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/caching/global-cache.png)

As the name suggests, we will have a single shared cache that all the application nodes will use. When the requested data is not found in the global cache, it's the responsibility of the cache to find out the missing piece of data from the underlying data store.

## Use cases

Caching can have many real-world use cases such as:

- Database Caching
- Content Delivery Network (CDN)
- Domain Name System (DNS) Caching
- API Caching

**When not to use caching?**

Let's also look at some scenarios where we should not use cache:

- Caching isn't helpful when it takes just as long to access the cache as it does to access the primary data store.
- Caching doesn't work as well when requests have low repetition (higher randomness), because caching performance comes from repeated memory access patterns.
- Caching isn't helpful when the data changes frequently, as the cached version gets out of sync, and the primary data store must be accessed every time.

_It's important to note that a cache should not be used as permanent data storage. They are almost always implemented in volatile memory because it is faster, and thus should be considered transient._

## Advantages

Below are some advantages of caching:

- Improves performance
- Reduce latency
- Reduce load on the database
- Reduce network cost
- Increase Read Throughput

## Examples

Here are some commonly used technologies for caching:

- [Redis](https://redis.io)
- [Memcached](https://memcached.org)
- [Amazon Elasticache](https://aws.amazon.com/elasticache)
- [Aerospike](https://aerospike.com)

# Content Delivery Network (CDN)

A content delivery network (CDN) is a geographically distributed group of servers that work together to provide fast delivery of internet content. Generally, static files such as HTML/CSS/JS, photos, and videos are served from CDN.

![cdn-map](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/content-delivery-network/cdn-map.png)

## Why use a CDN?

Content Delivery Network (CDN) increases content availability and redundancy while reducing bandwidth costs and improving security. Serving content from CDNs can significantly improve performance as users receive content from data centers close to them and our servers do not have to serve requests that the CDN fulfills.

## How does a CDN work?

![cdn](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/content-delivery-network/cdn.png)

In a CDN, the origin server contains the original versions of the content while the edge servers are numerous and distributed across various locations around the world.

To minimize the distance between the visitors and the website's server, a CDN stores a cached version of its content in multiple geographical locations known as edge locations. Each edge location contains several caching servers responsible for content delivery to visitors within its proximity.

Once the static assets are cached on all the CDN servers for a particular location, all subsequent website visitor requests for static assets will be delivered from these edge servers instead of the origin, thus reducing the origin load and improving scalability.

For example, when someone in the UK requests our website which might be hosted in the USA, they will be served from the closest edge location such as the London edge location. This is much quicker than having the visitor make a complete request to the origin server which will increase the latency.

## Types

CDNs are generally divided into two types:

### Push CDNs

Push CDNs receive new content whenever changes occur on the server. We take full responsibility for providing content, uploading directly to the CDN, and rewriting URLs to point to the CDN. We can configure when content expires and when it is updated. Content is uploaded only when it is new or changed, minimizing traffic, but maximizing storage.

Sites with a small amount of traffic or sites with content that isn't often updated work well with push CDNs. Content is placed on the CDNs once, instead of being re-pulled at regular intervals.

### Pull CDNs

In a Pull CDN situation, the cache is updated based on request. When the client sends a request that requires static assets to be fetched from the CDN if the CDN doesn't have it, then it will fetch the newly updated assets from the origin server and populate its cache with this new asset, and then send this new cached asset to the user.

Contrary to the Push CDN, this requires less maintenance because cache updates on CDN nodes are performed based on requests from the client to the origin server. Sites with heavy traffic work well with pull CDNs, as traffic is spread out more evenly with only recently-requested content remaining on the CDN.

## Disadvantages

As we all know good things come with extra costs, so let's discuss some disadvantages of CDNs:

- **Extra charges**: It can be expensive to use a CDN, especially for high-traffic services.
- **Restrictions**: Some organizations and countries have blocked the domains or IP addresses of popular CDNs.
- **Location**: If most of our audience is located in a country where the CDN has no servers, the data on our website may have to travel further than without using any CDN.

## Examples

Here are some widely used CDNs:

- [Amazon CloudFront](https://aws.amazon.com/cloudfront)
- [Google Cloud CDN](https://cloud.google.com/cdn)
- [Cloudflare CDN](https://www.cloudflare.com/cdn)
- [Fastly](https://www.fastly.com/products/cdn)

# Proxy

A proxy server is an intermediary piece of hardware/software sitting between the client and the backend server. It receives requests from clients and relays them to the origin servers. Typically, proxies are used to filter requests, log requests, or sometimes transform requests (by adding/removing headers, encrypting/decrypting, or compression).

## Types

There are two types of proxies:

### Forward Proxy

A forward proxy, often called a proxy, proxy server, or web proxy is a server that sits in front of a group of client machines. When those computers make requests to sites and services on the internet, the proxy server intercepts those requests and then communicates with web servers on behalf of those clients, like a middleman.

![forward-proxy](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/proxy/forward-proxy.png)

**Advantages**

Here are some advantages of a forward proxy:

- Block access to certain content
- Allows access to [geo-restricted](https://en.wikipedia.org/wiki/Geo-blocking) content
- Provides anonymity
- Avoid other browsing restrictions

Although proxies provide the benefits of anonymity, they can still track our personal information. Setup and maintenance of a proxy server can be costly and requires configurations.

### Reverse Proxy

A reverse proxy is a server that sits in front of one or more web servers, intercepting requests from clients. When clients send requests to the origin server of a website, those requests are intercepted by the reverse proxy server.

The difference between a forward and reverse proxy is subtle but important. A simplified way to sum it up would be to say that a forward proxy sits in front of a client and ensures that no origin server ever communicates directly with that specific client. On the other hand, a reverse proxy sits in front of an origin server and ensures that no client ever communicates directly with that origin server.

![reverse-proxy](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/proxy/reverse-proxy.png)

Introducing reverse proxy results in increased complexity. A single reverse proxy is a single point of failure, configuring multiple reverse proxies (i.e. a failover) further increases complexity.

**Advantages**

Here are some advantages of using a reverse proxy:

- Improved security
- Caching
- SSL encryption
- Load balancing
- Scalability and flexibility

## Load balancer vs Reverse Proxy

Wait, isn't reverse proxy similar to a load balancer? Well, no as a load balancer is useful when we have multiple servers. Often, load balancers route traffic to a set of servers serving the same function, while reverse proxies can be useful even with just one web server or application server. A reverse proxy can also act as a load balancer but not the other way around.

## Examples

Below are some commonly used proxy technologies:

- [Nginx](https://www.nginx.com)
- [HAProxy](http://www.haproxy.org)
- [Traefik](https://doc.traefik.io/traefik)
- [Envoy](https://www.envoyproxy.io)

# Availability

Availability is the time a system remains operational to perform its required function in a specific period. It is a simple measure of the percentage of time that a system, service, or machine remains operational under normal conditions.

## The Nine's of availability

Availability is often quantified by uptime (or downtime) as a percentage of time the service is available. It is generally measured in the number of 9s.

$$
Availability = \frac{Uptime}{(Uptime + Downtime)}
$$

If availability is 99.00% available, it is said to have "2 nines" of availability, and if it is 99.9%, it is called "3 nines", and so on.

| Availability (Percent)   | Downtime (Year)    | Downtime (Month)  | Downtime (Week)    |
| ------------------------ | ------------------ | ----------------- | ------------------ |
| 90% (one nine)           | 36.53 days         | 72 hours          | 16.8 hours         |
| 99% (two nines)          | 3.65 days          | 7.20 hours        | 1.68 hours         |
| 99.9% (three nines)      | 8.77 hours         | 43.8 minutes      | 10.1 minutes       |
| 99.99% (four nines)      | 52.6 minutes       | 4.32 minutes      | 1.01 minutes       |
| 99.999% (five nines)     | 5.25 minutes       | 25.9 seconds      | 6.05 seconds       |
| 99.9999% (six nines)     | 31.56 seconds      | 2.59 seconds      | 604.8 milliseconds |
| 99.99999% (seven nines)  | 3.15 seconds       | 263 milliseconds  | 60.5 milliseconds  |
| 99.999999% (eight nines) | 315.6 milliseconds | 26.3 milliseconds | 6 milliseconds     |
| 99.9999999% (nine nines) | 31.6 milliseconds  | 2.6 milliseconds  | 0.6 milliseconds   |

## Availability in Sequence vs Parallel

If a service consists of multiple components prone to failure, the service's overall availability depends on whether the components are in sequence or in parallel.

### Sequence

Overall availability decreases when two components are in sequence.

$$
Availability \space (Total) = Availability \space (Foo) * Availability \space (Bar)
$$

For example, if both `Foo` and `Bar` each had 99.9% availability, their total availability in sequence would be 99.8%.

### Parallel

Overall availability increases when two components are in parallel.

$$
Availability \space (Total) = 1 - (1 - Availability \space (Foo)) * (1 - Availability \space (Bar))
$$

For example, if both `Foo` and `Bar` each had 99.9% availability, their total availability in parallel would be 99.9999%.

## Availability vs Reliability

If a system is reliable, it is available. However, if it is available, it is not necessarily reliable. In other words, high reliability contributes to high availability, but it is possible to achieve high availability even with an unreliable system.

## High availability vs Fault Tolerance

Both high availability and fault tolerance apply to methods for providing high uptime levels. However, they accomplish the objective differently.

A fault-tolerant system has no service interruption but a significantly higher cost, while a highly available system has minimal service interruption. Fault-tolerance requires full hardware redundancy as if the main system fails, with no loss in uptime, another system should take over.

# Scalability

Scalability is the measure of how well a system responds to changes by adding or removing resources to meet demands.

![scalability](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-I/scalability/scalability.png)

Let's discuss different types of scaling:

## Vertical scaling

Vertical scaling (also known as scaling up) expands a system's scalability by adding more power to an existing machine. In other words, vertical scaling refers to improving an application's capability via increasing hardware capacity.

### Advantages

- Simple to implement
- Easier to manage
- Data consistent

### Disadvantages

- Risk of high downtime
- Harder to upgrade
- Can be a single point of failure

## Horizontal scaling

Horizontal scaling (also known as scaling out) expands a system's scale by adding more machines. It improves the performance of the server by adding more instances to the existing pool of servers, allowing the load to be distributed more evenly.

### Advantages

- Increased redundancy
- Better fault tolerance
- Flexible and efficient
- Easier to upgrade

### Disadvantages

- Increased complexity
- Data inconsistency
- Increased load on downstream services

# Storage

Storage is a mechanism that enables a system to retain data, either temporarily or permanently. This topic is mostly skipped over in the context of system design, however, it is important to have a basic understanding of some common types of storage techniques that can help us fine-tune our storage components. Let's discuss some important storage concepts:

## RAID

RAID (Redundant Array of Independent Disks) is a way of storing the same data on multiple hard disks or solid-state drives (SSDs) to protect data in the case of a drive failure.

There are different RAID levels, however, and not all have the goal of providing redundancy. Let's discuss some commonly used RAID levels:

- **RAID 0**: Also known as striping, data is split evenly across all the drives in the array.
- **RAID 1**: Also known as mirroring, at least two drives contains the exact copy of a set of data. If a drive fails, others will still work.
- **RAID 5**: Striping with parity. Requires the use of at least 3 drives, striping the data across multiple drives like RAID 0, but also has a parity distributed across the drives.
- **RAID 6**: Striping with double parity. RAID 6 is like RAID 5, but the parity data are written to two drives.
- **RAID 10**: Combines striping plus mirroring from RAID 0 and RAID 1. It provides security by mirroring all data on secondary drives while using striping across each set of drives to speed up data transfers.

### Comparison

Let's compare all the features of different RAID levels:

| Features             | RAID 0   | RAID 1               | RAID 5               | RAID 6                      | RAID 10                                  |
| -------------------- | -------- | -------------------- | -------------------- | --------------------------- | ---------------------------------------- |
| Description          | Striping | Mirroring            | Striping with Parity | Striping with double parity | Striping and Mirroring                   |
| Minimum Disks        | 2        | 2                    | 3                    | 4                           | 4                                        |
| Read Performance     | High     | High                 | High                 | High                        | High                                     |
| Write Performance    | High     | Medium               | High                 | High                        | Medium                                   |
| Cost                 | Low      | High                 | Low                  | Low                         | High                                     |
| Fault Tolerance      | None     | Single-drive failure | Single-drive failure | Two-drive failure           | Up to one disk failure in each sub-array |
| Capacity Utilization | 100%     | 50%                  | 67%-94%              | 50%-80%                     | 50%                                      |

## Volumes

Volume is a fixed amount of storage on a disk or tape. The term volume is often used as a synonym for the storage itself, but it is possible for a single disk to contain more than one volume or a volume to span more than one disk.

## File storage

File storage is a solution to store data as files and present it to its final users as a hierarchical directories structure. The main advantage is to provide a user-friendly solution to store and retrieve files. To locate a file in file storage, the complete path of the file is required. It is economical and easily structured and is usually found on hard drives, which means that they appear exactly the same for the user and on the hard drive.

Example: [Amazon EFS](https://aws.amazon.com/efs), [Azure files](https://azure.microsoft.com/en-in/services/storage/files), [Google Cloud Filestore](https://cloud.google.com/filestore), etc.

## Block storage

Block storage divides data into blocks (chunks) and stores them as separate pieces. Each block of data is given a unique identifier, which allows a storage system to place the smaller pieces of data wherever it is most convenient.

Block storage also decouples data from user environments, allowing that data to be spread across multiple environments. This creates multiple paths to the data and allows the user to retrieve it quickly. When a user or application requests data from a block storage system, the underlying storage system reassembles the data blocks and presents the data to the user or application

Example: [Amazon EBS](https://aws.amazon.com/ebs).

## Object Storage

Object storage, which is also known as object-based storage, breaks data files up into pieces called objects. It then stores those objects in a single repository, which can be spread out across multiple networked systems.

Example: [Amazon S3](https://aws.amazon.com/s3), [Azure Blob Storage](https://azure.microsoft.com/en-in/services/storage/blobs), [Google Cloud Storage](https://cloud.google.com/storage), etc.

## NAS

A NAS (Network Attached Storage) is a storage device connected to a network that allows storage and retrieval of data from a central location for authorized network users. NAS devices are flexible, meaning that as we need additional storage, we can add to what we have. It's faster, less expensive, and provides all the benefits of a public cloud on-site, giving us complete control.

## HDFS

The Hadoop Distributed File System (HDFS) is a distributed file system designed to run on commodity hardware. HDFS is highly fault-tolerant and is designed to be deployed on low-cost hardware. HDFS provides high throughput access to application data and is suitable for applications that have large data sets. It has many similarities with existing distributed file systems.

HDFS is designed to reliably store very large files across machines in a large cluster. It stores each file as a sequence of blocks, all blocks in a file except the last block are the same size. The blocks of a file are replicated for fault tolerance.

# Databases and DBMS

## What is a Database?

A database is an organized collection of structured information, or data, typically stored electronically in a computer system. A database is usually controlled by a Database Management System (DBMS). Together, the data and the DBMS, along with the applications that are associated with them, are referred to as a database system, often shortened to just database.

## What is DBMS?

A database typically requires a comprehensive database software program known as a Database Management System (DBMS). A DBMS serves as an interface between the database and its end-users or programs, allowing users to retrieve, update, and manage how the information is organized and optimized. A DBMS also facilitates oversight and control of databases, enabling a variety of administrative operations such as performance monitoring, tuning, and backup and recovery.

## Components

Here are some common components found across different databases:

### Schema

The role of a schema is to define the shape of a data structure, and specify what kinds of data can go where. Schemas can be strictly enforced across the entire database, loosely enforced on part of the database, or they might not exist at all.

### Table

Each table contains various columns just like in a spreadsheet. A table can have as meager as two columns and upwards of a hundred or more columns, depending upon the kind of information being put in the table.

### Column

A column contains a set of data values of a particular type, one value for each row of the database. A column may contain text values, numbers, enums, timestamps, etc.

### Row

Data in a table is recorded in rows. There can be thousands or millions of rows in a table having any particular information.

## Types

![database-types](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/databases-and-dbms/database-types.png)

Below are different types of databases:

- **[SQL](https://karanpratapsingh.com/courses/system-design/sql-databases)**
- **[NoSQL](https://karanpratapsingh.com/courses/system-design/nosql-databases)**
  - Document
  - Key-value
  - Graph
  - Timeseries
  - Wide column
  - Multi-model

SQL and NoSQL databases are broad topics and will be discussed separately in [SQL databases](https://karanpratapsingh.com/courses/system-design/sql-databases) and [NoSQL databases](https://karanpratapsingh.com/courses/system-design/nosql-databases). Learn how they compare to each other in [SQL vs NoSQL databases](https://karanpratapsingh.com/courses/system-design/sql-vs-nosql-databases).

## Challenges

Some common challenges faced while running databases at scale:

- **Absorbing significant increases in data volume**: The explosion of data coming in from sensors, connected machines, and dozens of other sources.
- **Ensuring data security**: Data breaches are happening everywhere these days, it's more important than ever to ensure that data is secure but also easily accessible to users.
- **Keeping up with demand**: Companies need real-time access to their data to support timely decision-making and to take advantage of new opportunities.
- **Managing and maintaining the database and infrastructure**: As databases become more complex and data volumes grow, companies are faced with the expense of hiring additional talent to manage their databases.
- **Removing limits on scalability**: A business needs to grow if it's going to survive, and its data management must grow along with it. But it's very difficult to predict how much capacity the company will need, particularly with on-premises databases.
- **Ensuring data residency, data sovereignty, or latency requirements**: Some organizations have use cases that are better suited to run on-premises. In those cases, engineered systems that are pre-configured and pre-optimized for running the database are ideal.

# SQL databases

A SQL (or relational) database is a collection of data items with pre-defined relationships between them. These items are organized as a set of tables with columns and rows. Tables are used to hold information about the objects to be represented in the database. Each column in a table holds a certain kind of data and a field stores the actual value of an attribute. The rows in the table represent a collection of related values of one object or entity.

Each row in a table could be marked with a unique identifier called a primary key, and rows among multiple tables can be made related using foreign keys. This data can be accessed in many different ways without re-organizing the database tables themselves. SQL databases usually follow the [ACID consistency model](https://karanpratapsingh.com/courses/system-design/acid-and-base-consistency-models#acid).

## Materialized views

A materialized view is a pre-computed data set derived from a query specification and stored for later use. Because the data is pre-computed, querying a materialized view is faster than executing a query against the base table of the view. This performance difference can be significant when a query is run frequently or is sufficiently complex.

It also enables data subsetting and improves the performance of complex queries that run on large data sets which reduces network loads. There are other uses of materialized views, but they are mostly used for performance and replication.

## N+1 query problem

The N+1 query problem happens when the data access layer executes N additional SQL statements to fetch the same data that could have been retrieved when executing the primary SQL query. The larger the value of N, the more queries will be executed, the larger the performance impact.

This is commonly seen in GraphQL and ORM (Object-Relational Mapping) tools and can be addressed by optimizing the SQL query or using a dataloader that batches consecutive requests and makes a single data request under the hood.

## Advantages

Let's look at some advantages of using relational databases:

- Simple and accurate
- Accessibility
- Data consistency
- Flexibility

## Disadvantages

Below are the disadvantages of relational databases:

- Expensive to maintain
- Difficult schema evolution
- Performance hits (join, denormalization, etc.)
- Difficult to scale due to poor horizontal scalability

## Examples

Here are some commonly used relational databases:

- [PostgreSQL](https://www.postgresql.org)
- [MySQL](https://www.mysql.com)
- [MariaDB](https://mariadb.org)
- [Amazon Aurora](https://aws.amazon.com/rds/aurora)

# NoSQL databases

NoSQL is a broad category that includes any database that doesn't use SQL as its primary data access language. These types of databases are also sometimes referred to as non-relational databases. Unlike in relational databases, data in a NoSQL database doesn't have to conform to a pre-defined schema. NoSQL databases follow [BASE consistency model](https://karanpratapsingh.com/courses/system-design/acid-and-base-consistency-models#base).

Below are different types of NoSQL databases:

### Document

A document database (also known as a document-oriented database or a document store) is a database that stores information in documents. They are general-purpose databases that serve a variety of use cases for both transactional and analytical applications.

**Advantages**

- Intuitive and flexible
- Easy horizontal scaling
- Schemaless

**Disadvantages**

- Schemaless
- Non-relational

**Examples**

- [MongoDB](https://www.mongodb.com)
- [Amazon DocumentDB](https://aws.amazon.com/documentdb)
- [CouchDB](https://couchdb.apache.org)

### Key-value

One of the simplest types of NoSQL databases, key-value databases save data as a group of key-value pairs made up of two data items each. They're also sometimes referred to as a key-value store.

**Advantages**

- Simple and performant
- Highly scalable for high volumes of traffic
- Session management
- Optimized lookups

**Disadvantages**

- Basic CRUD
- Values can't be filtered
- Lacks indexing and scanning capabilities
- Not optimized for complex queries

**Examples**

- [Redis](https://redis.io)
- [Memcached](https://memcached.org)
- [Amazon DynamoDB](https://aws.amazon.com/dynamodb)
- [Aerospike](https://aerospike.com)

### Graph

A graph database is a NoSQL database that uses graph structures for semantic queries with nodes, edges, and properties to represent and store data instead of tables or documents.

The graph relates the data items in the store to a collection of nodes and edges, the edges representing the relationships between the nodes. The relationships allow data in the store to be linked together directly and, in many cases, retrieved with one operation.

**Advantages**

- Query speed
- Agile and flexible
- Explicit data representation

**Disadvantages**

- Complex
- No standardized query language

**Use cases**

- Fraud detection
- Recommendation engines
- Social networks
- Network mapping

**Examples**

- [Neo4j](https://neo4j.com)
- [ArangoDB](https://www.arangodb.com)
- [Amazon Neptune](https://aws.amazon.com/neptune)
- [JanusGraph](https://janusgraph.org)

### Time series

A time-series database is a database optimized for time-stamped, or time series, data.

**Advantages**

- Fast insertion and retrieval
- Efficient data storage

**Use cases**

- IoT data
- Metrics analysis
- Application monitoring
- Understand financial trends

**Examples**

- [InfluxDB](https://www.influxdata.com)
- [Apache Druid](https://druid.apache.org)

### Wide column

Wide column databases, also known as wide column stores, are schema-agnostic. Data is stored in column families, rather than in rows and columns.

**Advantages**

- Highly scalable, can handle petabytes of data
- Ideal for real-time big data applications

**Disadvantages**

- Expensive
- Increased write time

**Use cases**

- Business analytics
- Attribute-based data storage

**Examples**

- [BigTable](https://cloud.google.com/bigtable)
- [Apache Cassandra](https://cassandra.apache.org)
- [ScyllaDB](https://www.scylladb.com)

### Multi-model

Multi-model databases combine different database models (i.e. relational, graph, key-value, document, etc.) into a single, integrated backend. This means they can accommodate various data types, indexes, queries, and store data in more than one model.

**Advantages**

- Flexibility
- Suitable for complex projects
- Data consistent

**Disadvantages**

- Complex
- Less mature

**Examples**

- [ArangoDB](https://www.arangodb.com)
- [Azure Cosmos DB](https://azure.microsoft.com/en-in/services/cosmos-db)
- [Couchbase](https://www.couchbase.com)

# SQL vs NoSQL databases

In the world of databases, there are two main types of solutions, SQL (relational) and NoSQL (non-relational) databases. Both of them differ in the way they were built, the kind of information they store, and how they store it. Relational databases are structured and have predefined schemas while non-relational databases are unstructured, distributed, and have a dynamic schema.

## High-level differences

Here are some high-level differences between SQL and NoSQL:

### Storage

SQL stores data in tables, where each row represents an entity and each column represents a data point about that entity.

NoSQL databases have different data storage models such as key-value, graph, document, etc.

### Schema

In SQL, each record conforms to a fixed schema, meaning the columns must be decided and chosen before data entry and each row must have data for each column. The schema can be altered later, but it involves modifying the database using migrations.

Whereas in NoSQL, schemas are dynamic. Fields can be added on the fly, and each _record_ (or equivalent) doesn't have to contain data for each _field_.

### Querying

SQL databases use SQL (structured query language) for defining and manipulating the data, which is very powerful.

In a NoSQL database, queries are focused on a collection of documents. Different databases have different syntax for querying.

### Scalability

In most common situations, SQL databases are vertically scalable, which can get very expensive. It is possible to scale a relational database across multiple servers, but this is a challenging and time-consuming process.

On the other hand, NoSQL databases are horizontally scalable, meaning we can add more servers easily to our NoSQL database infrastructure to handle large traffic. Any cheap commodity hardware or cloud instances can host NoSQL databases, thus making it a lot more cost-effective than vertical scaling. A lot of NoSQL technologies also distribute data across servers automatically.

### Reliability

The vast majority of relational databases are ACID compliant. So, when it comes to data reliability and a safe guarantee of performing transactions, SQL databases are still the better bet.

Most of the NoSQL solutions sacrifice ACID compliance for performance and scalability.

## Reasons

As always we should always pick the technology that fits the requirements better. So, let's look at some reasons for picking SQL or NoSQL based database:

**For SQL**

- Structured data with strict schema
- Relational data
- Need for complex joins
- Transactions
- Lookups by index are very fast

**For NoSQL**

- Dynamic or flexible schema
- Non-relational data
- No need for complex joins
- Very data-intensive workload
- Very high throughput for IOPS

# Database Replication

Replication is a process that involves sharing information to ensure consistency between redundant resources such as multiple databases, to improve reliability, fault-tolerance, or accessibility.

## Master-Slave Replication

The master serves reads and writes, replicating writes to one or more slaves, which serve only reads. Slaves can also replicate additional slaves in a tree-like fashion. If the master goes offline, the system can continue to operate in read-only mode until a slave is promoted to a master or a new master is provisioned.

![master-slave-replication](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/database-replication/master-slave-replication.png)

### Advantages

- Backups of the entire database have relatively no impact on the master.
- Applications can read from the slave(s) without impacting the master.
- Slaves can be taken offline and synced back to the master without any downtime.

### Disadvantages

- Replication adds more hardware and additional complexity.
- Downtime and possibly loss of data when a master fails.
- All writes also have to be made to the master in a master-slave architecture.
- The more read slaves, the more we have to replicate, which will increase replication lag.

## Master-Master Replication

Both masters serve reads/writes and coordinate with each other. If either master goes down, the system can continue to operate with both reads and writes.

![master-master-replication](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/database-replication/master-master-replication.png)

### Advantages

- Applications can read from both masters.
- Distributes write load across both master nodes.
- Simple, automatic, and quick failover.

### Disadvantages

- Not as simple as master-slave to configure and deploy.
- Either loosely consistent or have increased write latency due to synchronization.
- Conflict resolution comes into play as more write nodes are added and as latency increases.

## Synchronous vs Asynchronous replication

The primary difference between synchronous and asynchronous replication is how the data is written to the replica. In synchronous replication, data is written to primary storage and the replica simultaneously. As such, the primary copy and the replica should always remain synchronized.

In contrast, asynchronous replication copies the data to the replica after the data is already written to the primary storage. Although the replication process may occur in near-real-time, it is more common for replication to occur on a scheduled basis and it is more cost-effective.

# Indexes

Indexes are well known when it comes to databases, they are used to improve the speed of data retrieval operations on the data store. An index makes the trade-offs of increased storage overhead, and slower writes (since we not only have to write the data but also have to update the index) for the benefit of faster reads. Indexes are used to quickly locate data without having to examine every row in a database table. Indexes can be created using one or more columns of a database table, providing the basis for both rapid random lookups and efficient access to ordered records.

![indexes](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/indexes/indexes.png)

An index is a data structure that can be perceived as a table of contents that points us to the location where actual data lives. So when we create an index on a column of a table, we store that column and a pointer to the whole row in the index. Indexes are also used to create different views of the same data. For large data sets, this is an excellent way to specify different filters or sorting schemes without resorting to creating multiple additional copies of the data.

One quality that database indexes can have is that they can be **dense** or **sparse**. Each of these index qualities comes with its own trade-offs. Let's look at how each index type would work:

## Dense Index

In a dense index, an index record is created for every row of the table. Records can be located directly as each record of the index holds the search key value and the pointer to the actual record.

![dense-index](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/indexes/dense-index.png)

Dense indexes require more maintenance than sparse indexes at write-time. Since every row must have an entry, the database must maintain the index on inserts, updates, and deletes. Having an entry for every row also means that dense indexes will require more memory. The benefit of a dense index is that values can be quickly found with just a binary search. Dense indexes also do not impose any ordering requirements on the data.

## Sparse Index

In a sparse index, index records are created only for some of the records.

![sparse-index](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/indexes/sparse-index.png)

Sparse indexes require less maintenance than dense indexes at write-time since they only contain a subset of the values. This lighter maintenance burden means that inserts, updates, and deletes will be faster. Having fewer entries also means that the index will use less memory. Finding data is slower since a scan across the page typically follows the binary search. Sparse indexes are also optional when working with ordered data.

# Normalization and Denormalization

## Terms

Before we go any further, let's look at some commonly used terms in normalization and denormalization.

### Keys

**Primary key**: Column or group of columns that can be used to uniquely identify every row of the table.

**Composite key**: A primary key made up of multiple columns.

**Super key**: Set of all keys that can uniquely identify all the rows present in a table.

**Candidate key**: Attributes that identify rows uniquely in a table.

**Foreign key**: It is a reference to a primary key of another table.

**Alternate key**: Keys that are not primary keys are known as alternate keys.

**Surrogate key**: A system-generated value that uniquely identifies each entry in a table when no other column was able to hold properties of a primary key.

### Dependencies

**Partial dependency**: Occurs when the primary key determines some other attributes.

**Functional dependency**: It is a relationship that exists between two attributes, typically between the primary key and non-key attribute within a table.

**Transitive functional dependency**: Occurs when some non-key attribute determines some other attribute.

### Anomalies

Database anomaly happens when there is a flaw in the database due to incorrect planning or storing everything in a flat database. This is generally addressed by the process of normalization.

There are three types of database anomalies:

**Insertion anomaly**: Occurs when we are not able to insert certain attributes in the database without the presence of other attributes.

**Update anomaly**: Occurs in case of data redundancy and partial update. In other words, a correct update of the database needs other actions such as addition, deletion, or both.

**Deletion anomaly**: Occurs where deletion of some data requires deletion of other data.

**Example**

Let's consider the following table which is not normalized:

| ID  | Name   | Role              | Team |
| --- | ------ | ----------------- | ---- |
| 1   | Peter  | Software Engineer | A    |
| 2   | Brian  | DevOps Engineer   | B    |
| 3   | Hailey | Product Manager   | C    |
| 4   | Hailey | Product Manager   | C    |
| 5   | Steve  | Frontend Engineer | D    |

Let's imagine, we hired a new person "John" but they might not be assigned a team immediately. This will cause an _insertion anomaly_ as the team attribute is not yet present.

Next, let's say Hailey from Team C got promoted, to reflect that change in the database, we will need to update 2 rows to maintain consistency which can cause an _update anomaly_.

Finally, we would like to remove Team B but to do that we will also need to remove additional information such as name and role, this is an example of a _deletion anomaly_.

## Normalization

Normalization is the process of organizing data in a database. This includes creating tables and establishing relationships between those tables according to rules designed both to protect the data and to make the database more flexible by eliminating redundancy and inconsistent dependency.

### Why do we need normalization?

The goal of normalization is to eliminate redundant data and ensure data is consistent. A fully normalized database allows its structure to be extended to accommodate new types of data without changing the existing structure too much. As a result, applications interacting with the database are minimally affected.

### Normal forms

Normal forms are a series of guidelines to ensure that the database is normalized. Let's discuss some essential normal forms:

**1NF**

For a table to be in the first normal form (1NF), it should follow the following rules:

- Repeating groups are not permitted.
- Identify each set of related data with a primary key.
- Set of related data should have a separate table.
- Mixing data types in the same column is not permitted.

**2NF**

For a table to be in the second normal form (2NF), it should follow the following rules:

- Satisfies the first normal form (1NF).
- Should not have any partial dependency.

**3NF**

For a table to be in the third normal form (3NF), it should follow the following rules:

- Satisfies the second normal form (2NF).
- Transitive functional dependencies are not permitted.

**BCNF**

Boyce-Codd normal form (or BCNF) is a slightly stronger version of the third normal form (3NF) used to address certain types of anomalies not dealt with by 3NF as originally defined. Sometimes it is also known as the 3.5 normal form (3.5NF).

For a table to be in the Boyce-Codd normal form (BCNF), it should follow the following rules:

- Satisfies the third normal form (3NF).
- For every functional dependency X → Y, X should be the super key.

_There are more normal forms such as 4NF, 5NF, and 6NF but we won't discuss them here. Check out this [amazing video](https://www.youtube.com/watch?v=GFQaEYEc8_8) that goes into detail._

In a relational database, a relation is often described as _"normalized"_ if it meets the third normal form. Most 3NF relations are free of insertion, update, and deletion anomalies.

As with many formal rules and specifications, real-world scenarios do not always allow for perfect compliance. If you decide to violate one of the first three rules of normalization, make sure that your application anticipates any problems that could occur, such as redundant data and inconsistent dependencies.

### Advantages

Here are some advantages of normalization:

- Reduces data redundancy.
- Better data design.
- Increases data consistency.
- Enforces referential integrity.

### Disadvantages

Let's look at some disadvantages of normalization:

- Data design is complex.
- Slower performance.
- Maintenance overhead.
- Require more joins.

## Denormalization

Denormalization is a database optimization technique in which we add redundant data to one or more tables. This can help us avoid costly joins in a relational database. It attempts to improve read performance at the expense of some write performance. Redundant copies of the data are written in multiple tables to avoid expensive joins.

Once data becomes distributed with techniques such as federation and sharding, managing joins across the network further increases complexity. Denormalization might circumvent the need for such complex joins.

_Note: Denormalization does not mean reversing normalization._

### Advantages

Let's look at some advantages of denormalization:

- Retrieving data is faster.
- Writing queries is easier.
- Reduction in number of tables.
- Convenient to manage.

### Disadvantages

Below are some disadvantages of denormalization:

- Expensive inserts and updates.
- Increases complexity of database design.
- Increases data redundancy.
- More chances of data inconsistency.

# ACID and BASE consistency models

Let's discuss the ACID and BASE consistency models.

## ACID

The term ACID stands for Atomicity, Consistency, Isolation, and Durability. ACID properties are used for maintaining data integrity during transaction processing.

In order to maintain consistency before and after a transaction relational databases follow ACID properties. Let us understand these terms:

### Atomic

All operations in a transaction succeed or every operation is rolled back.

### Consistent

On the completion of a transaction, the database is structurally sound.

### Isolated

Transactions do not contend with one another. Contentious access to data is moderated by the database so that transactions appear to run sequentially.

### Durable

Once the transaction has been completed and the writes and updates have been written to the disk, it will remain in the system even if a system failure occurs.

## BASE

With the increasing amount of data and high availability requirements, the approach to database design has also changed dramatically. To increase the ability to scale and at the same time be highly available, we move the logic from the database to separate servers. In this way, the database becomes more independent and focused on the actual process of storing data.

In the NoSQL database world, ACID transactions are less common as some databases have loosened the requirements for immediate consistency, data freshness, and accuracy in order to gain other benefits, like scale and resilience.

BASE properties are much looser than ACID guarantees, but there isn't a direct one-for-one mapping between the two consistency models. Let us understand these terms:

### Basic Availability

The database appears to work most of the time.

### Soft-state

Stores don't have to be write-consistent, nor do different replicas have to be mutually consistent all the time.

### Eventual consistency

The data might not be consistent immediately but eventually, it becomes consistent. Reads in the system are still possible even though they may not give the correct response due to inconsistency.

## ACID vs BASE Trade-offs

There's no right answer to whether our application needs an ACID or a BASE consistency model. Both the models have been designed to satisfy different requirements. While choosing a database we need to keep the properties of both the models and the requirements of our application in mind.

Given BASE's loose consistency, developers need to be more knowledgeable and rigorous about consistent data if they choose a BASE store for their application. It's essential to be familiar with the BASE behavior of the chosen database and work within those constraints.

On the other hand, planning around BASE limitations can sometimes be a major disadvantage when compared to the simplicity of ACID transactions. A fully ACID database is the perfect fit for use cases where data reliability and consistency are essential.

# CAP Theorem

CAP theorem states that a distributed system can deliver only two of the three desired characteristics Consistency, Availability, and Partition tolerance (CAP).

![cap-theorem](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/cap-theorem/cap-theorem.png)

Let's take a detailed look at the three distributed system characteristics to which the CAP theorem refers.

### Consistency

Consistency means that all clients see the same data at the same time, no matter which node they connect to. For this to happen, whenever data is written to one node, it must be instantly forwarded or replicated across all the nodes in the system before the write is deemed "successful".

### Availability

Availability means that any client making a request for data gets a response, even if one or more nodes are down.

### Partition tolerance

Partition tolerance means the system continues to work despite message loss or partial failure. A system that is partition-tolerant can sustain any amount of network failure that doesn't result in a failure of the entire network. Data is sufficiently replicated across combinations of nodes and networks to keep the system up through intermittent outages.

## Consistency-Availability Tradeoff

We live in a physical world and can't guarantee the stability of a network, so distributed databases must choose Partition Tolerance (P). This implies a tradeoff between Consistency (C) and Availability (A).

### CA database

A CA database delivers consistency and availability across all nodes. It can't do this if there is a partition between any two nodes in the system, and therefore can't deliver fault tolerance.

**Example**: [PostgreSQL](https://www.postgresql.org), [MariaDB](https://mariadb.org).

### CP database

A CP database delivers consistency and partition tolerance at the expense of availability. When a partition occurs between any two nodes, the system has to shut down the non-consistent node until the partition is resolved.

**Example**: [MongoDB](https://www.mongodb.com), [Apache HBase](https://hbase.apache.org).

### AP database

An AP database delivers availability and partition tolerance at the expense of consistency. When a partition occurs, all nodes remain available but those at the wrong end of a partition might return an older version of data than others. When the partition is resolved, the AP databases typically re-syncs the nodes to repair all inconsistencies in the system.

**Example**: [Apache Cassandra](https://cassandra.apache.org), [CouchDB](https://couchdb.apache.org).

# PACELC Theorem

The PACELC theorem is an extension of the CAP theorem. The CAP theorem states that in the case of network partitioning (P) in a distributed system, one has to choose between Availability (A) and Consistency (C).

PACELC extends the CAP theorem by introducing latency (L) as an additional attribute of a distributed system. The theorem states that else (E), even when the system is running normally in the absence of partitions, one has to choose between latency (L) and consistency (C).

_The PACELC theorem was first described by [Daniel J. Abadi](https://scholar.google.com/citations?user=zxeEF2gAAAAJ)._

![pacelc-theorem](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/pacelc-theorem/pacelc-theorem.png)

PACELC theorem was developed to address a key limitation of the CAP theorem as it makes no provision for performance or latency.

For example, according to the CAP theorem, a database can be considered available if a query returns a response after 30 days. Obviously, such latency would be unacceptable for any real-world application.

# Transactions

A transaction is a series of database operations that are considered to be a _"single unit of work"_. The operations in a transaction either all succeed, or they all fail. In this way, the notion of a transaction supports data integrity when part of a system fails. Not all databases choose to support ACID transactions, usually because they are prioritizing other optimizations that are hard or theoretically impossible to implement together.

_Usually, relational databases support ACID transactions, and non-relational databases don't (there are exceptions)._

## States

A transaction in a database can be in one of the following states:

![transaction-states](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/transactions/transaction-states.png)

### Active

In this state, the transaction is being executed. This is the initial state of every transaction.

### Partially Committed

When a transaction executes its final operation, it is said to be in a partially committed state.

### Committed

If a transaction executes all its operations successfully, it is said to be committed. All its effects are now permanently established on the database system.

### Failed

The transaction is said to be in a failed state if any of the checks made by the database recovery system fails. A failed transaction can no longer proceed further.

### Aborted

If any of the checks fail and the transaction has reached a failed state, then the recovery manager rolls back all its write operations on the database to bring the database back to its original state where it was prior to the execution of the transaction. Transactions in this state are aborted.

The database recovery module can select one of the two operations after a transaction aborts:

- Restart the transaction
- Kill the transaction

### Terminated

If there isn't any roll-back or the transaction comes from the _committed state_, then the system is consistent and ready for a new transaction and the old transaction is terminated.

# Distributed Transactions

A distributed transaction is a set of operations on data that is performed across two or more databases. It is typically coordinated across separate nodes connected by a network, but may also span multiple databases on a single server.

## Why do we need distributed transactions?

Unlike an ACID transaction on a single database, a distributed transaction involves altering data on multiple databases. Consequently, distributed transaction processing is more complicated, because the database must coordinate the committing or rollback of the changes in a transaction as a self-contained unit.

In other words, all the nodes must commit, or all must abort and the entire transaction rolls back. This is why we need distributed transactions.

Now, let's look at some popular solutions for distributed transactions:

## Two-Phase commit

![two-phase-commit](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/distributed-transactions/two-phase-commit.png)

The two-phase commit (2PC) protocol is a distributed algorithm that coordinates all the processes that participate in a distributed transaction on whether to commit or abort (roll back) the transaction.

This protocol achieves its goal even in many cases of temporary system failure and is thus widely used. However, it is not resilient to all possible failure configurations, and in rare cases, manual intervention is needed to remedy an outcome.

This protocol requires a coordinator node, which basically coordinates and oversees the transaction across different nodes. The coordinator tries to establish the consensus among a set of processes in two phases, hence the name.

### Phases

Two-phase commit consists of the following phases:

**Prepare phase**

The prepare phase involves the coordinator node collecting consensus from each of the participant nodes. The transaction will be aborted unless each of the nodes responds that they're _prepared_.

**Commit phase**

If all participants respond to the coordinator that they are _prepared_, then the coordinator asks all the nodes to commit the transaction. If a failure occurs, the transaction will be rolled back.

### Problems

Following problems may arise in the two-phase commit protocol:

- What if one of the nodes crashes?
- What if the coordinator itself crashes?
- It is a blocking protocol.

## Three-phase commit

![three-phase-commit](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/distributed-transactions/three-phase-commit.png)

Three-phase commit (3PC) is an extension of the two-phase commit where the commit phase is split into two phases. This helps with the blocking problem that occurs in the two-phase commit protocol.

### Phases

Three-phase commit consists of the following phases:

**Prepare phase**

This phase is the same as the two-phase commit.

**Pre-commit phase**

Coordinator issues the pre-commit message and all the participating nodes must acknowledge it. If a participant fails to receive this message in time, then the transaction is aborted.

**Commit phase**

This step is also similar to the two-phase commit protocol.

### Why is the Pre-commit phase helpful?

The pre-commit phase accomplishes the following:

- If the participant nodes are found in this phase, that means that _every_ participant has completed the first phase. The completion of prepare phase is guaranteed.
- Every phase can now time out and avoid indefinite waits.

## Sagas

![sagas](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/distributed-transactions/sagas.png)

A saga is a sequence of local transactions. Each local transaction updates the database and publishes a message or event to trigger the next local transaction in the saga. If a local transaction fails because it violates a business rule then the saga executes a series of compensating transactions that undo the changes that were made by the preceding local transactions.

### Coordination

There are two common implementation approaches:

- **Choreography**: Each local transaction publishes domain events that trigger local transactions in other services.
- **Orchestration**: An orchestrator tells the participants what local transactions to execute.

### Problems

- The Saga pattern is particularly hard to debug.
- There's a risk of cyclic dependency between saga participants.
- Lack of participant data isolation imposes durability challenges.
- Testing is difficult because all services must be running to simulate a transaction.

# Sharding

Before we discuss sharding, let's talk about data partitioning:

## Data Partitioning

Data partitioning is a technique to break up a database into many smaller parts. It is the process of splitting up a database or a table across multiple machines to improve the manageability, performance, and availability of a database.

### Methods

There are many different ways one could use to decide how to break up an application database into multiple smaller DBs. Below are two of the most popular methods used by various large-scale applications:

**Horizontal Partitioning (or Sharding)**

In this strategy, we split the table data horizontally based on the range of values defined by the _partition key_. It is also referred to as **_database sharding_**.

**Vertical Partitioning**

In vertical partitioning, we partition the data vertically based on columns. We divide tables into relatively smaller tables with few elements, and each part is present in a separate partition.

In this tutorial, we will specifically focus on sharding.

## What is sharding?

Sharding is a database architecture pattern related to _horizontal partitioning_, which is the practice of separating one table's rows into multiple different tables, known as _partitions_ or _shards_. Each partition has the same schema and columns, but also a subset of the shared data. Likewise, the data held in each is unique and independent of the data held in other partitions.

![sharding](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/sharding/sharding.png)

The justification for data sharding is that, after a certain point, it is cheaper and more feasible to scale horizontally by adding more machines than to scale it vertically by adding powerful servers. Sharding can be implemented at both application or the database level.

## Partitioning criteria

There are a large number of criteria available for data partitioning. Some most commonly used criteria are:

### Hash-Based

This strategy divides the rows into different partitions based on a hashing algorithm rather than grouping database rows based on continuous indexes.

The disadvantage of this method is that dynamically adding/removing database servers becomes expensive.

### List-Based

In list-based partitioning, each partition is defined and selected based on the list of values on a column rather than a set of contiguous ranges of values.

### Range Based

Range partitioning maps data to various partitions based on ranges of values of the partitioning key. In other words, we partition the table in such a way that each partition contains rows within a given range defined by the partition key.

Ranges should be contiguous but not overlapping, where each range specifies a non-inclusive lower and upper bound for a partition. Any partitioning key values equal to or higher than the upper bound of the range are added to the next partition.

### Composite

As the name suggests, composite partitioning partitions the data based on two or more partitioning techniques. Here we first partition the data using one technique, and then each partition is further subdivided into sub-partitions using the same or some other method.

## Advantages

But why do we need sharding? Here are some advantages:

- **Availability**: Provides logical independence to the partitioned database, ensuring the high availability of our application. Here individual partitions can be managed independently.
- **Scalability**: Proves to increase scalability by distributing the data across multiple partitions.
- **Security**: Helps improve the system's security by storing sensitive and non-sensitive data in different partitions. This could provide better manageability and security to sensitive data.
- **Query Performance**: Improves the performance of the system. Instead of querying the whole database, now the system has to query only a smaller partition.
- **Data Manageability**: Divides tables and indexes into smaller and more manageable units.

## Disadvantages

- **Complexity**: Sharding increases the complexity of the system in general.
- **Joins across shards**: Once a database is partitioned and spread across multiple machines it is often not feasible to perform joins that span multiple database shards. Such joins will not be performance efficient since data has to be retrieved from multiple servers.
- **Rebalancing**: If the data distribution is not uniform or there is a lot of load on a single shard, in such cases, we have to rebalance our shards so that the requests are as equally distributed among the shards as possible.

## When to use sharding?

Here are some reasons why sharding might be the right choice:

- Leveraging existing hardware instead of high-end machines.
- Maintain data in distinct geographic regions.
- Quickly scale by adding more shards.
- Better performance as each machine is under less load.
- When more concurrent connections are required.

# Consistent Hashing

Let's first understand the problem we're trying to solve.

## Why do we need this?

In traditional hashing-based distribution methods, we use a hash function to hash our partition keys (i.e. request ID or IP). Then if we use the modulo against the total number of nodes (server or databases). This will give us the node where we want to route our request.

![simple-hashing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/consistent-hashing/simple-hashing.png)

$$
\begin{align*}
& Hash(key_1) \to H_1 \bmod N = Node_0 \\
& Hash(key_2) \to H_2 \bmod N = Node_1 \\
& Hash(key_3) \to H_3 \bmod N = Node_2 \\
& ... \\
& Hash(key_n) \to H_n \bmod N = Node_{n-1}
\end{align*}
$$

Where,

`key`: Request ID or IP.

`H`: Hash function result.

`N`: Total number of nodes.

`Node`: The node where the request will be routed.

The problem with this is if we add or remove a node, it will cause `N` to change, meaning our mapping strategy will break as the same requests will now map to a different server. As a consequence, the majority of requests will need to be redistributed which is very inefficient.

We want to uniformly distribute requests among different nodes such that we should be able to add or remove nodes with minimal effort. Hence, we need a distribution scheme that does not depend directly on the number of nodes (or servers), so that, when adding or removing nodes, the number of keys that need to be relocated is minimized.

Consistent hashing solves this horizontal scalability problem by ensuring that every time we scale up or down, we do not have to re-arrange all the keys or touch all the servers.

Now that we understand the problem, let's discuss consistent hashing in detail.

## How does it work

Consistent Hashing is a distributed hashing scheme that operates independently of the number of nodes in a distributed hash table by assigning them a position on an abstract circle, or hash ring. This allows servers and objects to scale without affecting the overall system.

![consistent-hashing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/consistent-hashing/consistent-hashing.png)

Using consistent hashing, only `K/N` data would require re-distributing.

$$
R = K/N
$$

Where,

`R`: Data that would require re-distribution.

`K`: Number of partition keys.

`N`: Number of nodes.

The output of the hash function is a range let's say `0...m-1` which we can represent on our hash ring. We hash the requests and distribute them on the ring depending on what the output was. Similarly, we also hash the node and distribute them on the same ring as well.

$$
\begin{align*}
& Hash(key_1) = P_1 \\
& Hash(key_2) = P_2 \\
& Hash(key_3) = P_3 \\
& ... \\
& Hash(key_n) = P_{m-1}
\end{align*}
$$

Where,

`key`: Request/Node ID or IP.

`P`: Position on the hash ring.

`m`: Total range of the hash ring.

Now, when the request comes in we can simply route it to the closest node in a clockwise (can be counterclockwise as well) manner. This means that if a new node is added or removed, we can use the nearest node and only a _fraction_ of the requests need to be re-routed.

In theory, consistent hashing should distribute the load evenly however it doesn't happen in practice. Usually, the load distribution is uneven and one server may end up handling the majority of the request becoming a _hotspot_, essentially a bottleneck for the system. We can fix this by adding extra nodes but that can be expensive.

Let's see how we can address these issues.

## Virtual Nodes

In order to ensure a more evenly distributed load, we can introduce the idea of a virtual node, sometimes also referred to as a VNode.

Instead of assigning a single position to a node, the hash range is divided into multiple smaller ranges, and each physical node is assigned several of these smaller ranges. Each of these subranges is considered a VNode. Hence, virtual nodes are basically existing physical nodes mapped multiple times across the hash ring to minimize changes to a node's assigned range.

![virtual-nodes](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/consistent-hashing/virtual-nodes.png)

For this, we can use `k` number of hash functions.

$$
\begin{align*}
& Hash_1(key_1) = P_1 \\
& Hash_2(key_2) = P_2 \\
& Hash_3(key_3) = P_3 \\
& . . . \\
& Hash_k(key_n) = P_{m-1}
\end{align*}
$$

Where,

`key`: Request/Node ID or IP.

`k`: Number of hash functions.

`P`: Position on the hash ring.

`m`: Total range of the hash ring.

As VNodes help spread the load more evenly across the physical nodes on the cluster by dividing the hash ranges into smaller subranges, this speeds up the re-balancing process after adding or removing nodes. This also helps us reduce the probability of hotspots.

## Data Replication

To ensure high availability and durability, consistent hashing replicates each data item on multiple `N` nodes in the system where the value `N` is equivalent to the _replication factor_.

The replication factor is the number of nodes that will receive the copy of the same data. In eventually consistent systems, this is done asynchronously.

## Advantages

Let's look at some advantages of consistent hashing:

- Makes rapid scaling up and down more predictable.
- Facilitates partitioning and replication across nodes.
- Enables scalability and availability.
- Reduces hotspots.

## Disadvantages

Below are some disadvantages of consistent hashing:

- Increases complexity.
- Cascading failures.
- Load distribution can still be uneven.
- Key management can be expensive when nodes transiently fail.

## Examples

Let's look at some examples where consistent hashing is used:

- Data partitioning in [Apache Cassandra](https://cassandra.apache.org).
- Load distribution across multiple storage hosts in [Amazon DynamoDB](https://aws.amazon.com/dynamodb).

# Database Federation

Federation (or functional partitioning) splits up databases by function. The federation architecture makes several distinct physical databases appear as one logical database to end-users.

All of the components in a federation are tied together by one or more federal schemas that express the commonality of data throughout the federation. These federated schemas are used to specify the information that can be shared by the federation components and to provide a common basis for communication among them.

![database-federation](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-II/database-federation/database-federation.png)

Federation also provides a cohesive, unified view of data derived from multiple sources. The data sources for federated systems can include databases and various other forms of structured and unstructured data.

## Characteristics

Let's look at some key characteristics of a federated database:

- **Transparency**: Federated database masks user differences and implementations of underlying data sources. Therefore, the users do not need to be aware of where the data is stored.
- **Heterogeneity**: Data sources can differ in many ways. A federated database system can handle different hardware, network protocols, data models, etc.
- **Extensibility**: New sources may be needed to meet the changing needs of the business. A good federated database system needs to make it easy to add new sources.
- **Autonomy**: A Federated database does not change existing data sources, interfaces should remain the same.
- **Data integration**: A federated database can integrate data from different protocols, database management systems, etc.

## Advantages

Here are some advantages of federated databases:

- Flexible data sharing.
- Autonomy among the database components.
- Access heterogeneous data in a unified way.
- No tight coupling of applications with legacy databases.

## Disadvantages

Below are some disadvantages of federated databases:

- Adds more hardware and additional complexity.
- Joining data from two databases is complex.
- Dependence on autonomous data sources.
- Query performance and scalability.

# N-tier architecture

N-tier architecture divides an application into logical layers and physical tiers. Layers are a way to separate responsibilities and manage dependencies. Each layer has a specific responsibility. A higher layer can use services in a lower layer, but not the other way around.

![n-tier-architecture](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/n-tier-architecture/n-tier-architecture.png)

Tiers are physically separated, running on separate machines. A tier can call to another tier directly, or use asynchronous messaging. Although each layer might be hosted in its own tier, that's not required. Several layers might be hosted on the same tier. Physically separating the tiers improves scalability and resiliency and adds latency from the additional network communication.

An N-tier architecture can be of two types:

- In a closed layer architecture, a layer can only call the next layer immediately down.
- In an open layer architecture, a layer can call any of the layers below it.

A closed-layer architecture limits the dependencies between layers. However, it might create unnecessary network traffic, if one layer simply passes requests along to the next layer.

## Types of N-Tier architectures

Let's look at some examples of N-Tier architecture:

### 3-Tier architecture

3-Tier is widely used and consists of the following different layers:

- **Presentation layer**: Handles user interactions with the application.
- **Business Logic layer**: Accepts the data from the application layer, validates it as per business logic and passes it to the data layer.
- **Data Access layer**: Receives the data from the business layer and performs the necessary operation on the database.

### 2-Tier architecture

In this architecture, the presentation layer runs on the client and communicates with a data store. There is no business logic layer or immediate layer between client and server.

### Single Tier or 1-Tier architecture

It is the simplest one as it is equivalent to running the application on a personal computer. All of the required components for an application to run are on a single application or server.

## Advantages

Here are some advantages of using N-tier architecture:

- Can improve availability.
- Better security as layers can behave like a firewall.
- Separate tiers allow us to scale them as needed.
- Improve maintenance as different people can manage different tiers.

## Disadvantages

Below are some disadvantages of N-tier architecture:

- Increased complexity of the system as a whole.
- Increased network latency as the number of tiers increases.
- Expensive as every tier will have its own hardware cost.
- Difficult to manage network security.

# Message Brokers

A message broker is a software that enables applications, systems, and services to communicate with each other and exchange information. The message broker does this by translating messages between formal messaging protocols. This allows interdependent services to _"talk"_ with one another directly, even if they were written in different languages or implemented on different platforms.

![message-broker](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/message-brokers/message-broker.png)

Message brokers can validate, store, route, and deliver messages to the appropriate destinations. They serve as intermediaries between other applications, allowing senders to issue messages without knowing where the receivers are, whether or not they are active, or how many of them there are. This facilitates the decoupling of processes and services within systems.

## Models

Message brokers offer two basic message distribution patterns or messaging styles:

- **[Point-to-Point messaging](https://karanpratapsingh.com/courses/system-design/message-queues)**: This is the distribution pattern utilized in message queues with a one-to-one relationship between the message's sender and receiver.
- **[Publish-Subscribe messaging](https://karanpratapsingh.com/courses/system-design/publish-subscribe)**: In this message distribution pattern, often referred to as _"pub/sub"_, the producer of each message publishes it to a topic, and multiple message consumers subscribe to topics from which they want to receive messages.

_We will discuss these messaging patterns in detail in the later tutorials._

## Message brokers vs Event streaming

Message brokers can support two or more messaging patterns, including message queues and pub/sub, while event streaming platforms only offer pub/sub-style distribution patterns. Designed for use with high volumes of messages, event streaming platforms are readily scalable. They're capable of ordering streams of records into categories called _topics_ and storing them for a predetermined amount of time. Unlike message brokers, however, event streaming platforms cannot guarantee message delivery or track which consumers have received the messages.

Event streaming platforms offer more scalability than message brokers but fewer features that ensure fault tolerance like message resending, as well as more limited message routing and queueing capabilities.

## Message brokers vs Enterprise Service Bus (ESB)

[Enterprise Service Bus (ESB)](https://karanpratapsingh.com/courses/system-design/enterprise-service-bus) infrastructure is complex and can be challenging to integrate and expensive to maintain. It's difficult to troubleshoot them when problems occur in production environments, they're not easy to scale, and updating is tedious.

Whereas message brokers are a _"lightweight"_ alternative to ESBs that provide similar functionality, a mechanism for inter-service communication, at a lower cost. They're well-suited for use in the [microservices architectures](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices) that have become more prevalent as ESBs have fallen out of favor.

## Examples

Here are some commonly used message brokers:

- [NATS](https://nats.io)
- [Apache Kafka](https://kafka.apache.org)
- [RabbitMQ](https://www.rabbitmq.com)
- [ActiveMQ](https://activemq.apache.org)

# Message Queues

A message queue is a form of service-to-service communication that facilitates asynchronous communication. It asynchronously receives messages from producers and sends them to consumers.

Queues are used to effectively manage requests in large-scale distributed systems. In small systems with minimal processing loads and small databases, writes can be predictably fast. However, in more complex and large systems writes can take an almost non-deterministic amount of time.

![message-queue](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/message-queues/message-queue.png)

## Working

Messages are stored in the queue until they are processed and deleted. Each message is processed only once by a single consumer. Here's how it works:

- A producer publishes a job to the queue, then notifies the user of the job status.
- A consumer picks up the job from the queue, processes it, then signals that the job is complete.

## Advantages

Let's discuss some advantages of using a message queue:

- **Scalability**: Message queues make it possible to scale precisely where we need to. When workloads peak, multiple instances of our application can add all requests to the queue without the risk of collision.
- **Decoupling**: Message queues remove dependencies between components and significantly simplify the implementation of decoupled applications.
- **Performance**: Message queues enable asynchronous communication, which means that the endpoints that are producing and consuming messages interact with the queue, not each other. Producers can add requests to the queue without waiting for them to be processed.
- **Reliability**: Queues make our data persistent, and reduce the errors that happen when different parts of our system go offline.

## Features

Now, let's discuss some desired features of message queues:

### Push or Pull Delivery

Most message queues provide both push and pull options for retrieving messages. Pull means continuously querying the queue for new messages. Push means that a consumer is notified when a message is available. We can also use long-polling to allow pulls to wait a specified amount of time for new messages to arrive.

### FIFO (First-In-First-Out) Queues

In these queues, the oldest (or first) entry, sometimes called the _"head"_ of the queue, is processed first.

### Schedule or Delay Delivery

Many message queues support setting a specific delivery time for a message. If we need to have a common delay for all messages, we can set up a delay queue.

### At-Least-Once Delivery

Message queues may store multiple copies of messages for redundancy and high availability, and resend messages in the event of communication failures or errors to ensure they are delivered at least once.

### Exactly-Once Delivery

When duplicates can't be tolerated, FIFO (first-in-first-out) message queues will make sure that each message is delivered exactly once (and only once) by filtering out duplicates automatically.

### Dead-letter Queues

A dead-letter queue is a queue to which other queues can send messages that can't be processed successfully. This makes it easy to set them aside for further inspection without blocking the queue processing or spending CPU cycles on a message that might never be consumed successfully.

### Ordering

Most message queues provide best-effort ordering which ensures that messages are generally delivered in the same order as they're sent and that a message is delivered at least once.

### Poison-pill Messages

Poison pills are special messages that can be received, but not processed. They are a mechanism used in order to signal a consumer to end its work so it is no longer waiting for new inputs, and are similar to closing a socket in a client/server model.

### Security

Message queues will authenticate applications that try to access the queue, this allows us to encrypt messages over the network as well as in the queue itself.

### Task Queues

Tasks queues receive tasks and their related data, run them, then deliver their results. They can support scheduling and can be used to run computationally-intensive jobs in the background.

## Backpressure

If queues start to grow significantly, the queue size can become larger than memory, resulting in cache misses, disk reads, and even slower performance. Backpressure can help by limiting the queue size, thereby maintaining a high throughput rate and good response times for jobs already in the queue. Once the queue fills up, clients get a server busy or HTTP 503 status code to try again later. Clients can retry the request at a later time, perhaps with [exponential backoff](https://en.wikipedia.org/wiki/Exponential_backoff) strategy.

## Examples

Following are some widely used message queues:

- [Amazon SQS](https://aws.amazon.com/sqs)
- [RabbitMQ](https://www.rabbitmq.com)
- [ActiveMQ](https://activemq.apache.org)
- [ZeroMQ](https://zeromq.org)

# Publish-Subscribe

Similar to a message queue, publish-subscribe is also a form of service-to-service communication that facilitates asynchronous communication. In a pub/sub model, any message published to a topic is pushed immediately to all the subscribers of the topic.

![publish-subscribe](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/publish-subscribe/publish-subscribe.png)

The subscribers to the message topic often perform different functions, and can each do something different with the message in parallel. The publisher doesn't need to know who is using the information that it is broadcasting, and the subscribers don't need to know where the message comes from. This style of messaging is a bit different than message queues, where the component that sends the message often knows the destination it is sending to.

## Working

Unlike message queues, which batch messages until they are retrieved, message topics transfer messages with little or no queuing and push them out immediately to all subscribers. Here's how it works:

- A message topic provides a lightweight mechanism to broadcast asynchronous event notifications and endpoints that allow software components to connect to the topic in order to send and receive those messages.
- To broadcast a message, a component called a _publisher_ simply pushes a message to the topic.
- All components that subscribe to the topic (known as _subscribers_) will receive every message that was broadcasted.

## Advantages

Let's discuss some advantages of using publish-subscribe:

- **Eliminate Polling**: Message topics allow instantaneous, push-based delivery, eliminating the need for message consumers to periodically check or _"poll"_ for new information and updates. This promotes faster response time and reduces the delivery latency which can be particularly problematic in systems where delays cannot be tolerated.
- **Dynamic Targeting**: Pub/Sub makes the discovery of services easier, more natural, and less error-prone. Instead of maintaining a roster of peers where an application can send messages, a publisher will simply post messages to a topic. Then, any interested party will subscribe its endpoint to the topic, and start receiving these messages. Subscribers can change, upgrade, multiply or disappear and the system dynamically adjusts.
- **Decoupled and Independent Scaling**: Publishers and subscribers are decoupled and work independently from each other, which allows us to develop and scale them independently.
- **Simplify Communication**: The Publish-Subscribe model reduces complexity by removing all the point-to-point connections with a single connection to a message topic, which will manage subscriptions and decide what messages should be delivered to which endpoints.

## Features

Now, let's discuss some desired features of publish-subscribe:

### Push Delivery

Pub/Sub messaging instantly pushes asynchronous event notifications when messages are published to the message topic. Subscribers are notified when a message is available.

### Multiple Delivery Protocols

In the Publish-Subscribe model, topics can typically connect to multiple types of endpoints, such as message queues, serverless functions, HTTP servers, etc.

### Fanout

This scenario happens when a message is sent to a topic and then replicated and pushed to multiple endpoints. Fanout provides asynchronous event notifications which in turn allows for parallel processing.

### Filtering

This feature empowers the subscriber to create a message filtering policy so that it will only get the notifications it is interested in, as opposed to receiving every single message posted to the topic.

### Durability

Pub/Sub messaging services often provide very high durability, and at least once delivery, by storing copies of the same message on multiple servers.

### Security

Message topics authenticate applications that try to publish content, this allows us to use encrypted endpoints and encrypt messages in transit over the network.

## Examples

Here are some commonly used publish-subscribe technologies:

- [Amazon SNS](https://aws.amazon.com/sns)
- [Google Pub/Sub](https://cloud.google.com/pubsub)

# Enterprise Service Bus (ESB)

An Enterprise Service Bus (ESB) is an architectural pattern whereby a centralized software component performs integrations between applications. It performs transformations of data models, handles connectivity, performs message routing, converts communication protocols, and potentially manages the composition of multiple requests. The ESB can make these integrations and transformations available as a service interface for reuse by new applications.

![enterprise-service-bus](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/enterprise-service-bus/enterprise-service-bus.png)

## Advantages

In theory, a centralized ESB offers the potential to standardize and dramatically simplify communication, messaging, and integration between services across the enterprise. Here are some advantages of using an ESB:

- **Improved developer productivity**: Enables developers to incorporate new technologies into one part of an application without touching the rest of the application.
- **Simpler, more cost-effective scalability**: Components can be scaled independently of others.
- **Greater resilience**: Failure of one component does not impact the others, and each microservice can adhere to its own availability requirements without risking the availability of other components in the system.

## Disadvantages

While ESBs were deployed successfully in many organizations, in many other organizations the ESB came to be seen as a bottleneck. Here are some disadvantages of using an ESB:

- Making changes or enhancements to one integration could destabilize others who use that same integration.
- A single point of failure can bring down all communications.
- Updates to the ESB often impact existing integrations, so there is significant testing required to perform any update.
- ESB is centrally managed which makes cross-team collaboration challenging.
- High configuration and maintenance complexity.

## Examples

Below are some widely used Enterprise Service Bus (ESB) technologies:

- [Azure Service Bus](https://azure.microsoft.com/en-in/services/service-bus)
- [IBM App Connect](https://www.ibm.com/in-en/cloud/app-connect)
- [Apache Camel](https://camel.apache.org)
- [Fuse ESB](https://www.redhat.com/en/technologies/jboss-middleware/fuse)

# Monoliths and Microservices

## Monoliths

A monolith is a self-contained and independent application. It is built as a single unit and is responsible for not just a particular task, but can perform every step needed to satisfy a business need.

![monolith](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/monoliths-microservices/monolith.png)

### Advantages

Following are some advantages of monoliths:

- Simple to develop or debug.
- Fast and reliable communication.
- Easy monitoring and testing.
- Supports ACID transactions.

### Disadvantages

Some common disadvantages of monoliths are:

- Maintenance becomes hard as the codebase grows.
- Tightly coupled application, hard to extend.
- Requires commitment to a particular technology stack.
- On each update, the entire application is redeployed.
- Reduced reliability as a single bug can bring down the entire system.
- Difficult to scale or adopt new technologies.

## Modular Monoliths

A Modular Monolith is an approach where we build and deploy a single application (that's the _Monolith_ part), but we build it in a way that breaks up the code into independent modules for each of the features needed in our application.

This approach reduces the dependencies of a module in such as way that we can enhance or change a module without affecting other modules. When done right, this can be really beneficial in the long term as it reduces the complexity that comes with maintaining a monolith as the system grows.

## Microservices

A microservices architecture consists of a collection of small, autonomous services where each service is self-contained and should implement a single business capability within a bounded context. A bounded context is a natural division of business logic that provides an explicit boundary within which a domain model exists.

![microservices](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/monoliths-microservices/microservices.png)

Each service has a separate codebase, which can be managed by a small development team. Services can be deployed independently and a team can update an existing service without rebuilding and redeploying the entire application.

Services are responsible for persisting their own data or external state (database per service). This differs from the traditional model, where a separate data layer handles data persistence.

### Characteristics

The microservices architecture style has the following characteristics:

- **Loosely coupled**: Services should be loosely coupled so that they can be independently deployed and scaled. This will lead to the decentralization of development teams and thus, enabling them to develop and deploy faster with minimal constraints and operational dependencies.
- **Small but focused**: It's about scope and responsibilities and not size, a service should be focused on a specific problem. Basically, _"It does one thing and does it well"_. Ideally, they can be independent of the underlying architecture.
- **Built for businesses**: The microservices architecture is usually organized around business capabilities and priorities.
- **Resilience & Fault tolerance**: Services should be designed in such a way that they still function in case of failure or errors. In environments with independently deployable services, failure tolerance is of the highest importance.
- **Highly maintainable**: Service should be easy to maintain and test because services that cannot be maintained will be rewritten.

### Advantages

Here are some advantages of microservices architecture:

- Loosely coupled services.
- Services can be deployed independently.
- Highly agile for multiple development teams.
- Improves fault tolerance and data isolation.
- Better scalability as each service can be scaled independently.
- Eliminates any long-term commitment to a particular technology stack.

### Disadvantages

Microservices architecture brings its own set of challenges:

- Complexity of a distributed system.
- Testing is more difficult.
- Expensive to maintain (individual servers, databases, etc.).
- Inter-service communication has its own challenges.
- Data integrity and consistency.
- Network congestion and latency.

### Best practices

Let's discuss some microservices best practices:

- Model services around the business domain.
- Services should have loose coupling and high functional cohesion.
- Isolate failures and use resiliency strategies to prevent failures within a service from cascading.
- Services should only communicate through well-designed APIs. Avoid leaking implementation details.
- Data storage should be private to the service that owns the data
- Avoid coupling between services. Causes of coupling include shared database schemas and rigid communication protocols.
- Decentralize everything. Individual teams are responsible for designing and building services. Avoid sharing code or data schemas.
- Fail fast by using a [circuit breaker](https://karanpratapsingh.com/courses/system-design/circuit-breaker) to achieve fault tolerance.
- Ensure that the API changes are backward compatible.

### Pitfalls

Below are some common pitfalls of microservices architecture:

- Service boundaries are not based on the business domain.
- Underestimating how hard it is to build a distributed system.
- Shared database or common dependencies between services.
- Lack of Business Alignment.
- Lack of clear ownership.
- Lack of idempotency.
- Trying to do everything [ACID instead of BASE](https://karanpratapsingh.com/courses/system-design/acid-and-base-consistency-models).
- Lack of design for fault tolerance may result in cascading failures.

## Beware of the distributed monolith

Distributed Monolith is a system that resembles the microservices architecture but is tightly coupled within itself like a monolithic application. Adopting microservices architecture comes with a lot of advantages. But while making one, there are good chances that we might end up with a distributed monolith.

Our microservices are just a distributed monolith if any of these apply to it:

- Requires low latency communication.
- Services don't scale easily.
- Dependency between services.
- Sharing the same resources such as databases.
- Tightly coupled systems.

One of the primary reasons to build an application using microservices architecture is to have scalability. Therefore, microservices should have loosely coupled services which enable every service to be independent. The distributed monolith architecture takes this away and causes most components to depend on one another, increasing design complexity.

## Microservices vs Service-oriented architecture (SOA)

You might have seen _Service-oriented architecture (SOA)_ mentioned around the internet, sometimes even interchangeably with microservices, but they are different from each other and the main distinction between the two approaches comes down to _scope_.

Service-oriented architecture (SOA) defines a way to make software components reusable via service interfaces. These interfaces utilize common communication standards and focus on maximizing application service reusability whereas microservices are built as a collection of various smallest independent service units focused on team autonomy and decoupling.

## Why you don't need microservices

![architecture-range](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/monoliths-microservices/architecture-range.png)

So, you might be wondering, monoliths seem like a bad idea to begin with, why would anyone use that?

Well, it depends. While each approach has its own advantages and disadvantages, it is advised to start with a monolith when building a new system. It is important to understand, that microservices are not a silver bullet, instead, they solve an organizational problem. Microservices architecture is about your organizational priorities and team as much as it's about technology.

Before making the decision to move to microservices architecture, you need to ask yourself questions like:

- _"Is the team too large to work effectively on a shared codebase?"_
- _"Are teams blocked on other teams?"_
- _"Does microservices deliver clear business value for us?"_
- _"Is my business mature enough to use microservices?"_
- _"Is our current architecture limiting us with communication overhead?"_

If your application does not require to be broken down into microservices, you don't need this. There is no absolute necessity that all applications should be broken down into microservices.

We frequently draw inspiration from companies such as Netflix and their use of microservices, but we overlook the fact that we are not Netflix. They went through a lot of iterations and models before they had a market-ready solution, and this architecture became acceptable for them when they identified and solved the problem they were trying to tackle.

That's why it's essential to understand in-depth if your business _actually_ needs microservices. What I'm trying to say is microservices are solutions to complex concerns and if your business doesn't have complex issues, you don't need them.

# Event-Driven Architecture (EDA)

Event-Driven Architecture (EDA) is about using events as a way to communicate within a system. Generally, leveraging a message broker to publish and consume events asynchronously. The publisher is unaware of who is consuming an event and the consumers are unaware of each other. Event-Driven Architecture is simply a way of achieving loose coupling between services within a system.

## What is an event?

An event is a data point that represents state changes in a system. It doesn't specify what should happen and how the change should modify the system, it only notifies the system of a particular state change. When a user makes an action, they trigger an event.

## Components

Event-driven architectures have three key components:

- **Event producers**: Publishes an event to the router.
- **Event routers**: Filters and pushes the events to consumers.
- **Event consumers**: Uses events to reflect changes in the system.

![event-driven-architecture](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/event-driven-architecture/event-driven-architecture.png)

_Note: Dots in the diagram represents different events in the system._

## Patterns

There are several ways to implement the event-driven architecture, and which method we use depends on the use case but here are some common examples:

- [Sagas](https://karanpratapsingh.com/courses/system-design/distributed-transactions#sagas)
- [Publish-Subscribe](https://karanpratapsingh.com/courses/system-design/publish-subscribe)
- [Event Sourcing](https://karanpratapsingh.com/courses/system-design/event-sourcing)
- [Command and Query Responsibility Segregation (CQRS)](https://karanpratapsingh.com/courses/system-design/command-and-query-responsibility-segregation)

_Note: Each of these methods is discussed separately._

## Advantages

Let's discuss some advantages:

- Decoupled producers and consumers.
- Highly scalable and distributed.
- Easy to add new consumers.
- Improves agility.

## Challenges

Here are some challenges of event-drive architecture:

- Guaranteed delivery.
- Error handling is difficult.
- Event-driven systems are complex in general.
- Exactly once, in-order processing of events.

## Use cases

Below are some common use cases where event-driven architectures are beneficial:

- Metadata and metrics.
- Server and security logs.
- Integrating heterogeneous systems.
- Fanout and parallel processing.

## Examples

Here are some widely used technologies for implementing event-driven architectures:

- [NATS](https://nats.io)
- [Apache Kafka](https://kafka.apache.org)
- [Amazon EventBridge](https://aws.amazon.com/eventbridge)
- [Amazon SNS](https://aws.amazon.com/sns)
- [Google PubSub](https://cloud.google.com/pubsub)

# Event Sourcing

Instead of storing just the current state of the data in a domain, use an append-only store to record the full series of actions taken on that data. The store acts as the system of record and can be used to materialize the domain objects.

![event-sourcing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/event-sourcing/event-sourcing.png)

This can simplify tasks in complex domains, by avoiding the need to synchronize the data model and the business domain, while improving performance, scalability, and responsiveness. It can also provide consistency for transactional data, and maintain full audit trails and history that can enable compensating actions.

## Event sourcing vs Event-Driven Architecture (EDA)

Event sourcing is seemingly constantly being confused with [Event-driven Architecture (EDA)](https://karanpratapsingh.com/courses/system-design/event-driven-architecture). Event-driven architecture is about using events to communicate between service boundaries. Generally, leveraging a message broker to publish and consume events asynchronously within other boundaries.

Whereas, event sourcing is about using events as a state, which is a different approach to storing data. Rather than storing the current state, we're instead going to be storing events. Also, event sourcing is one of the several patterns to implement an event-driven architecture.

## Advantages

Let's discuss some advantages of using event sourcing:

- Excellent for real-time data reporting.
- Great for fail-safety, data can be reconstituted from the event store.
- Extremely flexible, any type of message can be stored.
- Preferred way of achieving audit logs functionality for high compliance systems.

## Disadvantages

Following are the disadvantages of event sourcing:

- Requires an extremely efficient network infrastructure.
- Requires a reliable way to control message formats, such as a schema registry.
- Different events will contain different payloads.

# Command and Query Responsibility Segregation (CQRS)

Command Query Responsibility Segregation (CQRS) is an architectural pattern that divides a system's actions into commands and queries. It was first described by [Greg Young](https://twitter.com/gregyoung).

In CQRS, a _command_ is an instruction, a directive to perform a specific task. It is an intention to change something and doesn't return a value, only an indication of success or failure. And, a _query_ is a request for information that doesn't change the system's state or cause any side effects.

![command-and-query-responsibility-segregation](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/command-and-query-responsibility-segregation/command-and-query-responsibility-segregation.png)

The core principle of CQRS is the separation of commands and queries. They perform fundamentally different roles within a system, and separating them means that each can be optimized as needed, which distributed systems can really benefit from.

## CQRS with Event Sourcing

The CQRS pattern is often used along with the Event Sourcing pattern. CQRS-based systems use separate read and write data models, each tailored to relevant tasks and often located in physically separate stores.

When used with the Event Sourcing pattern, the store of events is the write model and is the official source of information. The read model of a CQRS-based system provides materialized views of the data, typically as highly denormalized views.

## Advantages

Let's discuss some advantages of CQRS:

- Allows independent scaling of read and write workloads.
- Easier scaling, optimizations, and architectural changes.
- Closer to business logic with loose coupling.
- The application can avoid complex joins when querying.
- Clear boundaries between the system behavior.

## Disadvantages

Below are some disadvantages of CQRS:

- More complex application design.
- Message failures or duplicate messages can occur.
- Dealing with eventual consistency is a challenge.
- Increased system maintenance efforts.

## Use cases

Here are some scenarios where CQRS will be helpful:

- The performance of data reads must be fine-tuned separately from the performance of data writes.
- The system is expected to evolve over time and might contain multiple versions of the model, or where business rules change regularly.
- Integration with other systems, especially in combination with event sourcing, where the temporal failure of one subsystem shouldn't affect the availability of the others.
- Better security to ensure that only the right domain entities are performing writes on the data.

# API Gateway

The API Gateway is an API management tool that sits between a client and a collection of backend services. It is a single entry point into a system that encapsulates the internal system architecture and provides an API that is tailored to each client. It also has other responsibilities such as authentication, monitoring, load balancing, caching, throttling, logging, etc.

![api-gateway](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/api-gateway/api-gateway.png)

## Why do we need an API Gateway?

The granularity of APIs provided by microservices is often different than what a client needs. Microservices typically provide fine-grained APIs, which means that clients need to interact with multiple services. Hence, an API gateway can provide a single entry point for all clients with some additional features and better management.

## Features

Below are some desired features of an API Gateway:

- Authentication and Authorization
- [Service discovery](https://karanpratapsingh.com/courses/system-design/service-discovery)
- [Reverse Proxy](https://karanpratapsingh.com/courses/system-design/proxy#reverse-proxy)
- [Caching](https://karanpratapsingh.com/courses/system-design/caching)
- Security
- Retry and [Circuit breaking](https://karanpratapsingh.com/courses/system-design/circuit-breaker)
- [Load balancing](https://karanpratapsingh.com/courses/system-design/load-balancing)
- Logging, Tracing
- API composition
- [Rate limiting](https://karanpratapsingh.com/courses/system-design/rate-limiting) and throttling
- Versioning
- Routing
- IP whitelisting or blacklisting

## Advantages

Let's look at some advantages of using an API Gateway:

- Encapsulates the internal structure of an API.
- Provides a centralized view of the API.
- Simplifies the client code.
- Monitoring, analytics, tracing, and other such features.

## Disadvantages

Here are some possible disadvantages of an API Gateway:

- Possible single point of failure.
- Might impact performance.
- Can become a bottleneck if not scaled properly.
- Configuration can be challenging.

## Backend For Frontend (BFF) pattern

In the Backend For Frontend (BFF) pattern, we create separate backend services to be consumed by specific frontend applications or interfaces. This pattern is useful when we want to avoid customizing a single backend for multiple interfaces. This pattern was first described by [Sam Newman](https://samnewman.io).

Also, sometimes the output of data returned by the microservices to the front end is not in the exact format or filtered as needed by the front end. To solve this issue, the frontend should have some logic to reformat the data, and therefore, we can use BFF to shift some of this logic to the intermediate layer.

![backend-for-frontend](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/api-gateway/backend-for-frontend.png)

The primary function of the backend for the frontend pattern is to get the required data from the appropriate service, format the data, and sent it to the frontend.

_[GraphQL](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#graphql) performs really well as a backend for frontend (BFF)._

### When to use this pattern?

We should consider using a Backend For Frontend (BFF) pattern when:

- A shared or general purpose backend service must be maintained with significant development overhead.
- We want to optimize the backend for the requirements of a specific client.
- Customizations are made to a general-purpose backend to accommodate multiple interfaces.

## Examples

Following are some widely used gateways technologies:

- [Amazon API Gateway](https://aws.amazon.com/api-gateway)
- [Apigee API Gateway](https://cloud.google.com/apigee)
- [Azure API Gateway](https://azure.microsoft.com/en-in/services/api-management)
- [Kong API Gateway](https://konghq.com/kong)

# REST, GraphQL, gRPC

A good API design is always a crucial part of any system. But it is also important to pick the right API technology. So, in this tutorial, we will briefly discuss different API technologies such as REST, GraphQL, and gRPC.

## What's an API?

Before we even get into API technologies, let's first understand what is an API.

API stands for Application Programming Interface. It is a set of definitions and protocols for building and integrating application software. It's sometimes referred to as a contract between an information provider and an information user establishing the content required from the producer and the content required by the consumer.

In other words, if you want to interact with a computer or system to retrieve information or perform a function, an API helps you communicate what you want to that system so it can understand and complete the request.

## REST

A [REST API](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) (also known as RESTful API) is an application programming interface that conforms to the constraints of REST architectural style and allows for interaction with RESTful web services. REST stands for Representational State Transfer and it was first introduced by [Roy Fielding](https://roy.gbiv.com) in the year 2000.

_In REST API, the fundamental unit is a resource._

### Concepts

Let's discuss some concepts of a RESTful API.

**Constraints**

In order for an API to be considered _RESTful_, it has to conform to these architectural constraints:

- **Uniform Interface**: There should be a uniform way of interacting with a given server.
- **Client-Server**: A client-server architecture managed through HTTP.
- **Stateless**: No client context shall be stored on the server between requests.
- **Cacheable**: Every response should include whether the response is cacheable or not and for how much duration responses can be cached at the client-side.
- **Layered system**: An application architecture needs to be composed of multiple layers.
- **Code on demand**: Return executable code to support a part of your application. _(optional)_

**HTTP Verbs**

HTTP defines a set of request methods to indicate the desired action to be performed for a given resource. Although they can also be nouns, these request methods are sometimes referred to as _HTTP verbs_. Each of them implements a different semantic, but some common features are shared by a group of them.

Below are some commonly used HTTP verbs:

- **GET**: Request a representation of the specified resource.
- **HEAD**: Response is identical to a `GET` request, but without the response body.
- **POST**: Submits an entity to the specified resource, often causing a change in state or side effects on the server.
- **PUT**: Replaces all current representations of the target resource with the request payload.
- **DELETE**: Deletes the specified resource.
- **PATCH**: Applies partial modifications to a resource.

**HTTP response codes**

[HTTP response status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) indicate whether a specific HTTP request has been successfully completed.

There are five classes defined by the standard:

- 1xx - Informational responses.
- 2xx - Successful responses.
- 3xx - Redirection responses.
- 4xx - Client error responses.
- 5xx - Server error responses.

For example, HTTP 200 means that the request was successful.

### Advantages

Let's discuss some advantages of REST API:

- Simple and easy to understand.
- Flexible and portable.
- Good caching support.
- Client and server are decoupled.

### Disadvantages

Let's discuss some disadvantages of REST API:

- Over-fetching of data.
- Sometimes multiple round trips to the server are required.

### Use cases

REST APIs are pretty much used universally and are the default standard for designing APIs. Overall REST APIs are quite flexible and can fit almost all scenarios.

### Example

Here's an example usage of a REST API that operates on a **users** resource.

| URI           | HTTP verb | Description         |
| ------------- | --------- | ------------------- |
| /users        | GET       | Get all users       |
| /users/\{id\} | GET       | Get a user by id    |
| /users        | POST      | Add a new user      |
| /users/\{id\} | PATCH     | Update a user by id |
| /users/\{id\} | DELETE    | Delete a user by id |

_There is so much more to learn when it comes to REST APIs, I will highly recommend looking into [Hypermedia as the Engine of Application State (HATEOAS)](https://en.wikipedia.org/wiki/HATEOAS)._

## GraphQL

[GraphQL](https://graphql.org) is a query language and server-side runtime for APIs that prioritizes giving clients exactly the data they request and no more. It was developed by [Facebook](https://engineering.fb.com) and later open-sourced in 2015.

GraphQL is designed to make APIs fast, flexible, and developer-friendly. Additionally, GraphQL gives API maintainers the flexibility to add or deprecate fields without impacting existing queries. Developers can build APIs with whatever methods they prefer, and the GraphQL specification will ensure they function in predictable ways to clients.

_In GraphQL, the fundamental unit is a query._

### Concepts

Let's briefly discuss some key concepts in GraphQL:

**Schema**

A GraphQL schema describes the functionality clients can utilize once they connect to the GraphQL server.

**Queries**

A query is a request made by the client. It can consist of fields and arguments for the query. The operation type of a query can also be a [mutation](https://graphql.org/learn/queries/#mutations) which provides a way to modify server-side data.

**Resolvers**

Resolver is a collection of functions that generate responses for a GraphQL query. In simple terms, a resolver acts as a GraphQL query handler.

### Advantages

Let's discuss some advantages of GraphQL:

- Eliminates over-fetching of data.
- Strongly defined schema.
- Code generation support.
- Payload optimization.

### Disadvantages

Let's discuss some disadvantages of GraphQL:

- Shifts complexity to server-side.
- Caching becomes hard.
- Versioning is ambiguous.
- N+1 problem.

### Use cases

GraphQL proves to be essential in the following scenarios:

- Reducing app bandwidth usage as we can query multiple resources in a single query.
- Rapid prototyping for complex systems.
- When we are working with a graph-like data model.

### Example

Here's a GraphQL schema that defines a `User` type and a `Query` type.

```graphql
type Query {
  getUser: User
}

type User {
  id: ID
  name: String
  city: String
  state: String
}
```

Using the above schema, the client can request the required fields easily without having to fetch the entire resource or guess what the API might return.

```graphql
{
  getUser {
    id
    name
    city
  }
}
```

This will give the following response to the client.

```json
{
  "getUser": {
    "id": 123,
    "name": "Karan",
    "city": "San Francisco"
  }
}
```

_Learn more about GraphQL at [graphql.org](https://graphql.org)._

## gRPC

[gRPC](https://grpc.io) is a modern open-source high-performance [Remote Procedure Call (RPC)](https://en.wikipedia.org/wiki/Remote_procedure_call) framework that can run in any environment. It can efficiently connect services in and across data centers with pluggable support for load balancing, tracing, health checking, authentication and much more.

### Concepts

Let's discuss some key concepts of gRPC.

**Protocol buffers**

Protocol buffers provide a language and platform-neutral extensible mechanism for serializing structured data in a forward and backward-compatible way. It's like JSON, except it's smaller and faster, and it generates native language bindings.

**Service definition**

Like many RPC systems, gRPC is based on the idea of defining a service and specifying the methods that can be called remotely with their parameters and return types. gRPC uses protocol buffers as the [Interface Definition Language (IDL)](https://en.wikipedia.org/wiki/Interface_description_language) for describing both the service interface and the structure of the payload messages.

### Advantages

Let's discuss some advantages of gRPC:

- Lightweight and efficient.
- High performance.
- Built-in code generation support.
- Bi-directional streaming.

### Disadvantages

Let's discuss some disadvantages of gRPC:

- Relatively new compared to REST and GraphQL.
- Limited browser support.
- Steeper learning curve.
- Not human readable.

### Use cases

Below are some good use cases for gRPC:

- Real-time communication via bi-directional streaming.
- Efficient inter-service communication in microservices.
- Low latency and high throughput communication.
- Polyglot environments.

### Example

Here's a basic example of a gRPC service defined in a `*.proto` file. Using this definition, we can easily code generate the `HelloService` service in the programming language of our choice.

```protobuf
service HelloService {
  rpc SayHello (HelloRequest) returns (HelloResponse);
}

message HelloRequest {
  string greeting = 1;
}

message HelloResponse {
  string reply = 1;
}
```

## REST vs GraphQL vs gRPC

Now that we know how these API designing techniques work, let's compare them based on the following parameters:

- Will it cause tight coupling?
- How _chatty_ (distinct API calls to get needed information) are the APIs?
- What's the performance like?
- How complex is it to integrate?
- How well does the caching work?
- Built-in tooling and code generation?
- What's API discoverability like?
- How easy is it to version APIs?

| Type    | Coupling | Chattiness | Performance | Complexity | Caching | Codegen | Discoverability | Versioning |
| ------- | -------- | ---------- | ----------- | ---------- | ------- | ------- | --------------- | ---------- |
| REST    | Low      | High       | Good        | Medium     | Great   | Bad     | Good            | Easy       |
| GraphQL | Medium   | Low        | Good        | High       | Custom  | Good    | Good            | Custom     |
| gRPC    | High     | Medium     | Great       | Low        | Custom  | Great   | Bad             | Hard       |

### Which API technology is better?

Well, the answer is none of them. There is no silver bullet as each of these technologies has its own advantages and disadvantages. Users only care about using our APIs in a consistent way, so make sure to focus on your domain and requirements when designing your API.

# Long polling, WebSockets, Server-Sent Events (SSE)

Web applications were initially developed around a client-server model, where the web client is always the initiator of transactions like requesting data from the server. Thus, there was no mechanism for the server to independently send, or push, data to the client without the client first making a request. Let's discuss some approaches to overcome this problem.

## Long polling

HTTP Long polling is a technique used to push information to a client as soon as possible from the server. As a result, the server does not have to wait for the client to send a request.

In Long polling, the server does not close the connection once it receives a request from the client. Instead, the server responds only if any new message is available or a timeout threshold is reached.

![long-polling](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/long-polling-websockets-server-sent-events/long-polling.png)

Once the client receives a response, it immediately sends a new request to the server to have a new pending connection to send data to the client, and the operation is repeated. With this approach, the server emulates a real-time server push feature.

### Working

Let's understand how long polling works:

1. The client makes an initial request and waits for a response.
2. The server receives the request and delays sending anything until an update is available.
3. Once an update is available, the response is sent to the client.
4. The client receives the response and makes a new request immediately or after some defined interval to establish a connection again.

### Advantages

Here are some advantages of long polling:

- Easy to implement, good for small-scale projects.
- Nearly universally supported.

### Disadvantages

A major downside of long polling is that it is usually not scalable. Below are some of the other reasons:

- Creates a new connection each time, which can be intensive on the server.
- Reliable message ordering can be an issue for multiple requests.
- Increased latency as the server needs to wait for a new request.

## WebSockets

WebSocket provides full-duplex communication channels over a single TCP connection. It is a persistent connection between a client and a server that both parties can use to start sending data at any time.

The client establishes a WebSocket connection through a process known as the WebSocket handshake. If the process succeeds, then the server and client can exchange data in both directions at any time. The WebSocket protocol enables the communication between a client and a server with lower overheads, facilitating real-time data transfer from and to the server.

![websockets](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/long-polling-websockets-server-sent-events/websockets.png)

This is made possible by providing a standardized way for the server to send content to the client without being asked and allowing for messages to be passed back and forth while keeping the connection open.

### Working

Let's understand how WebSockets work:

1. The client initiates a WebSocket handshake process by sending a request.
2. The request also contains an [HTTP Upgrade](https://en.wikipedia.org/wiki/HTTP/1.1_Upgrade_header) header that allows the request to switch to the WebSocket protocol (`ws://`).
3. The server sends a response to the client, acknowledging the WebSocket handshake request.
4. A WebSocket connection will be opened once the client receives a successful handshake response.
5. Now the client and server can start sending data in both directions allowing real-time communication.
6. The connection is closed once the server or the client decides to close the connection.

### Advantages

Below are some advantages of WebSockets:

- Full-duplex asynchronous messaging.
- Better origin-based security model.
- Lightweight for both client and server.

### Disadvantages

Let's discuss some disadvantages of WebSockets:

- Terminated connections aren't automatically recovered.
- Older browsers don't support WebSockets (becoming less relevant).

## Server-Sent Events (SSE)

Server-Sent Events (SSE) is a way of establishing long-term communication between client and server that enables the server to proactively push data to the client.

![server-sent-events](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-III/long-polling-websockets-server-sent-events/server-sent-events.png)

It is unidirectional, meaning once the client sends the request it can only receive the responses without the ability to send new requests over the same connection.

### Working

Let's understand how server-sent events work:

1. The client makes a request to the server.
2. The connection between client and server is established and it remains open.
3. The server sends responses or events to the client when new data is available.

### Advantages

- Simple to implement and use for both client and server.
- Supported by most browsers.
- No trouble with firewalls.

### Disadvantages

- Unidirectional nature can be limiting.
- Limitation for the maximum number of open connections.
- Does not support binary data.

# Geohashing and Quadtrees

## Geohashing

Geohashing is a [geocoding](https://en.wikipedia.org/wiki/Address_geocoding) method used to encode geographic coordinates such as latitude and longitude into short alphanumeric strings. It was created by [Gustavo Niemeyer](https://twitter.com/gniemeyer) in 2008.

For example, San Francisco with coordinates `37.7564, -122.4016` can be represented in geohash as `9q8yy9mf`.

### How does Geohashing work?

Geohash is a hierarchical spatial index that uses Base-32 alphabet encoding, the first character in a geohash identifies the initial location as one of the 32 cells. This cell will also contain 32 cells. This means that to represent a point, the world is recursively divided into smaller and smaller cells with each additional bit until the desired precision is attained. The precision factor also determines the size of the cell.

![geohashing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/geohashing.png)

Geohashing guarantees that points are spatially closer if their Geohashes share a longer prefix which means the more characters in the string, the more precise the location. For example, geohashes `9q8yy9mf` and `9q8yy9vx` are spatially closer as they share the prefix `9q8yy9`.

Geohashing can also be used to provide a degree of anonymity as we don't need to expose the exact location of the user because depending on the length of the geohash we just know they are somewhere within an area.

The cell sizes of the geohashes of different lengths are as follows:

| Geohash length | Cell width | Cell height |
| -------------- | ---------- | ----------- |
| 1              | 5000 km    | 5000 km     |
| 2              | 1250 km    | 1250 km     |
| 3              | 156 km     | 156 km      |
| 4              | 39.1 km    | 19.5 km     |
| 5              | 4.89 km    | 4.89 km     |
| 6              | 1.22 km    | 0.61 km     |
| 7              | 153 m      | 153 m       |
| 8              | 38.2 m     | 19.1 m      |
| 9              | 4.77 m     | 4.77 m      |
| 10             | 1.19 m     | 0.596 m     |
| 11             | 149 mm     | 149 mm      |
| 12             | 37.2 mm    | 18.6 mm     |

### Use cases

Here are some common use cases for Geohashing:

- It is a simple way to represent and store a location in a database.
- It can also be shared on social media as URLs since it is easier to share, and remember than latitudes and longitudes.
- We can efficiently find the nearest neighbors of a point through very simple string comparisons and efficient searching of indexes.

### Examples

Geohashing is widely used and it is supported by popular databases.

- [MySQL](https://www.mysql.com)
- [Redis](https://redis.io)
- [Amazon DynamoDB](https://aws.amazon.com/dynamodb)
- [Google Cloud Firestore](https://cloud.google.com/firestore)

## Quadtrees

A quadtree is a tree data structure in which each internal node has exactly four children. They are often used to partition a two-dimensional space by recursively subdividing it into four quadrants or regions. Each child or leaf node stores spatial information. Quadtrees are the two-dimensional analog of [Octrees](https://en.wikipedia.org/wiki/Octree) which are used to partition three-dimensional space.

![quadtree](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/quadtree.png)

### Types of Quadtrees

Quadtrees may be classified according to the type of data they represent, including areas, points, lines, and curves. The following are common types of quadtrees:

- Point quadtrees
- Point-region (PR) quadtrees
- Polygonal map (PM) quadtrees
- Compressed quadtrees
- Edge quadtrees

### Why do we need Quadtrees?

Aren't latitudes and longitudes enough? Why do we need quadtrees? While in theory using latitude and longitude we can determine things such as how close points are to each other using [euclidean distance](https://en.wikipedia.org/wiki/Euclidean_distance), for practical use cases it is simply not scalable because of its CPU-intensive nature with large data sets.

![quadtree-subdivision](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/quadtree-subdivision.png)

Quadtrees enable us to search points within a two-dimensional range efficiently, where those points are defined as latitude/longitude coordinates or as cartesian (x, y) coordinates. Additionally, we can save further computation by only subdividing a node after a certain threshold. And with the application of mapping algorithms such as the [Hilbert curve](https://en.wikipedia.org/wiki/Hilbert_curve), we can easily improve range query performance.

### Use cases

Below are some common uses of quadtrees:

- Image representation, processing, and compression.
- Spacial indexing and range queries.
- Location-based services like Google Maps, Uber, etc.
- Mesh generation and computer graphics.
- Sparse data storage.

# Circuit breaker

The circuit breaker is a design pattern used to detect failures and encapsulates the logic of preventing a failure from constantly recurring during maintenance, temporary external system failure, or unexpected system difficulties.

![circuit-breaker](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/circuit-breaker/circuit-breaker.png)

The basic idea behind the circuit breaker is very simple. We wrap a protected function call in a circuit breaker object, which monitors for failures. Once the failures reach a certain threshold, the circuit breaker trips, and all further calls to the circuit breaker return with an error, without the protected call being made at all. Usually, we'll also want some kind of monitor alert if the circuit breaker trips.

## Why do we need circuit breaking?

It's common for software systems to make remote calls to software running in different processes, probably on different machines across a network. One of the big differences between in-memory calls and remote calls is that remote calls can fail, or hang without a response until some timeout limit is reached. What's worse is if we have many callers on an unresponsive supplier, then we can run out of critical resources leading to cascading failures across multiple systems.

## States

Let's discuss circuit breaker states:

### Closed

When everything is normal, the circuit breakers remain closed, and all the requests pass through to the services as normal. If the number of failures increases beyond the threshold, the circuit breaker trips and goes into an open state.

### Open

In this state circuit breaker returns an error immediately without even invoking the services. The Circuit breakers move into the half-open state after a certain timeout period elapses. Usually, it will have a monitoring system where the timeout will be specified.

### Half-open

In this state, the circuit breaker allows a limited number of requests from the service to pass through and invoke the operation. If the requests are successful, then the circuit breaker will go to the closed state. However, if the requests continue to fail, then it goes back to the open state.

# Rate Limiting

Rate limiting refers to preventing the frequency of an operation from exceeding a defined limit. In large-scale systems, rate limiting is commonly used to protect underlying services and resources. Rate limiting is generally used as a defensive mechanism in distributed systems, so that shared resources can maintain availability. It also protects our APIs from unintended or malicious overuse by limiting the number of requests that can reach our API in a given period of time.

![rate-limiting](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/rate-limiting/rate-limiting.png)

## Why do we need Rate Limiting?

Rate limiting is a very important part of any large-scale system and it can be used to accomplish the following:

- Avoid resource starvation as a result of Denial of Service (DoS) attacks.
- Rate Limiting helps in controlling operational costs by putting a virtual cap on the auto-scaling of resources which if not monitored might lead to exponential bills.
- Rate limiting can be used as defense or mitigation against some common attacks.
- For APIs that process massive amounts of data, rate limiting can be used to control the flow of that data.

## Algorithms

There are various algorithms for API rate limiting, each with its advantages and disadvantages. Let's briefly discuss some of these algorithms:

### Leaky Bucket

Leaky Bucket is an algorithm that provides a simple, intuitive approach to rate limiting via a queue. When registering a request, the system appends it to the end of the queue. Processing for the first item on the queue occurs at a regular interval or first-in, first-out (FIFO). If the queue is full, then additional requests are discarded (or leaked).

### Token Bucket

Here we use a concept of a _bucket_. When a request comes in, a token from the bucket must be taken and processed. The request will be refused if no token is available in the bucket, and the requester will have to try again later. As a result, the token bucket gets refreshed after a certain time period.

### Fixed Window

The system uses a window size of `n` seconds to track the fixed window algorithm rate. Each incoming request increments the counter for the window. It discards the request if the counter exceeds a threshold.

### Sliding Log

Sliding Log rate-limiting involves tracking a time-stamped log for each request. The system stores these logs in a time-sorted hash set or table. It also discards logs with timestamps beyond a threshold. When a new request comes in, we calculate the sum of logs to determine the request rate. If the request would exceed the threshold rate, then it is held.

### Sliding Window

Sliding Window is a hybrid approach that combines the fixed window algorithm's low processing cost and the sliding log's improved boundary conditions. Like the fixed window algorithm, we track a counter for each fixed window. Next, we account for a weighted value of the previous window's request rate based on the current timestamp to smooth out bursts of traffic.

## Rate Limiting in Distributed Systems

Rate Limiting becomes complicated when distributed systems are involved. The two broad problems that come with rate limiting in distributed systems are:

### Inconsistencies

When using a cluster of multiple nodes, we might need to enforce a global rate limit policy. Because if each node were to track its rate limit, a consumer could exceed a global rate limit when sending requests to different nodes. The greater the number of nodes, the more likely the user will exceed the global limit.

The simplest way to solve this problem is to use sticky sessions in our load balancers so that each consumer gets sent to exactly one node but this causes a lack of fault tolerance and scaling problems. Another approach might be to use a centralized data store like [Redis](https://redis.io) but this will increase latency and cause race conditions.

### Race Conditions

This issue happens when we use a naive _"get-then-set"_ approach, in which we retrieve the current rate limit counter, increment it, and then push it back to the datastore. This model's problem is that additional requests can come through in the time it takes to perform a full cycle of read-increment-store, each attempting to store the increment counter with an invalid (lower) counter value. This allows a consumer to send a very large number of requests to bypass the rate limiting controls.

One way to avoid this problem is to use some sort of distributed locking mechanism around the key, preventing any other processes from accessing or writing to the counter. Though the lock will become a significant bottleneck and will not scale well. A better approach might be to use a _"set-then-get"_ approach, allowing us to quickly increment and check counter values without letting the atomic operations get in the way.

# Service Discovery

Service discovery is the detection of services within a computer network. Service Discovery Protocol (SDP) is a networking standard that accomplishes the detection of networks by identifying resources.

## Why do we need Service Discovery?

In a monolithic application, services invoke one another through language-level methods or procedure calls. However, modern microservices-based applications typically run in virtualized or containerized environments where the number of instances of a service and their locations change dynamically. Consequently, we need a mechanism that enables the clients of service to make requests to a dynamically changing set of ephemeral service instances.

## Implementations

There are two main service discovery patterns:

### Client-side discovery

![client-side-service-discovery](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/service-discovery/client-side-service-discovery.png)

In this approach, the client obtains the location of another service by querying a service registry which is responsible for managing and storing the network locations of all the services.

### Server-side discovery

![server-side-service-discovery](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/service-discovery/server-side-service-discovery.png)

In this approach, we use an intermediate component such as a load balancer. The client makes a request to the service via a load balancer which then forwards the request to an available service instance.

## Service Registry

A service registry is basically a database containing the network locations of service instances to which the clients can reach out. A Service Registry must be highly available and up-to-date.

## Service Registration

We also need a way to obtain service information, often known as service registration. Let's look at two possible service registration approaches:

### Self-Registration

When using the self-registration model, a service instance is responsible for registering and de-registering itself in the Service Registry. In addition, if necessary, a service instance sends heartbeat requests to keep its registration alive.

### Third-party Registration

The registry keeps track of changes to running instances by polling the deployment environment or subscribing to events. When it detects a newly available service instance, it records it in its database. The Service Registry also de-registers terminated service instances.

## Service mesh

Service-to-service communication is essential in a distributed application but routing this communication, both within and across application clusters, becomes increasingly complex as the number of services grows. Service mesh enables managed, observable, and secure communication between individual services. It works with a service discovery protocol to detect services. [Istio](https://istio.io/latest/about/service-mesh) and [envoy](https://www.envoyproxy.io) are some of the most commonly used service mesh technologies.

## Examples

Here are some commonly used service discovery infrastructure tools:

- [etcd](https://etcd.io)
- [Consul](https://www.consul.io)
- [Apache Thrift](https://thrift.apache.org)
- [Apache Zookeeper](https://zookeeper.apache.org)

# SLA, SLO, SLI

Let's briefly discuss SLA, SLO, and SLI. These are mostly related to the business and site reliability side of things but good to know nonetheless.

## Why are they important?

SLAs, SLOs, and SLIs allow companies to define, track and monitor the promises made for a service to its users. Together, SLAs, SLOs, and SLIs should help teams generate more user trust in their services with an added emphasis on continuous improvement to incident management and response processes.

## SLA

An SLA, or Service Level Agreement, is an agreement made between a company and its users of a given service. The SLA defines the different promises that the company makes to users regarding specific metrics, such as service availability.

_SLAs are often written by a company's business or legal team._

## SLO

An SLO, or Service Level Objective, is the promise that a company makes to users regarding a specific metric such as incident response or uptime. SLOs exist within an SLA as individual promises contained within the full user agreement. The SLO is the specific goal that the service must meet in order to comply with the SLA. SLOs should always be simple, clearly defined, and easily measured to determine whether or not the objective is being fulfilled.

## SLI

An SLI, or Service Level Indicator, is a key metric used to determine whether or not the SLO is being met. It is the measured value of the metric described within the SLO. In order to remain in compliance with the SLA, the SLI's value must always meet or exceed the value determined by the SLO.

# Disaster recovery

Disaster recovery (DR) is a process of regaining access and functionality of the infrastructure after events like a natural disaster, cyber attack, or even business disruptions.

Disaster recovery relies upon the replication of data and computer processing in an off-premises location not affected by the disaster. When servers go down because of a disaster, a business needs to recover lost data from a second location where the data is backed up. Ideally, an organization can transfer its computer processing to that remote location as well in order to continue operations.

_Disaster Recovery is often not actively discussed during system design interviews but it's important to have some basic understanding of this topic. You can learn more about disaster recovery from [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/plan-for-disaster-recovery-dr.html)._

## Why is disaster recovery important?

Disaster recovery can have the following benefits:

- Minimize interruption and downtime
- Limit damages
- Fast restoration
- Better customer retention

## Terms

Let's discuss some important terms relevantly for disaster recovery:

![disaster-recovery](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/disaster-recovery/disaster-recovery.png)

### RTO

Recovery Time Objective (RTO) is the maximum acceptable delay between the interruption of service and restoration of service. This determines what is considered an acceptable time window when service is unavailable.

### RPO

Recovery Point Objective (RPO) is the maximum acceptable amount of time since the last data recovery point. This determines what is considered an acceptable loss of data between the last recovery point and the interruption of service.

## Strategies

A variety of disaster recovery (DR) strategies can be part of a disaster recovery plan.

### Back-up

This is the simplest type of disaster recovery and involves storing data off-site or on a removable drive.

### Cold Site

In this type of disaster recovery, an organization sets up basic infrastructure in a second site.

### Hot site

A hot site maintains up-to-date copies of data at all times. Hot sites are time-consuming to set up and more expensive than cold sites, but they dramatically reduce downtime.

# Virtual Machines (VMs) and Containers

Before we discuss virtualization vs containerization, let's learn what are virtual machines (VMs) and Containers.

## Virtual Machines (VM)

A Virtual Machine (VM) is a virtual environment that functions as a virtual computer system with its own CPU, memory, network interface, and storage, created on a physical hardware system. A software called a hypervisor separates the machine's resources from the hardware and provisions them appropriately so they can be used by the VM.

VMs are isolated from the rest of the system, and multiple VMs can exist on a single piece of hardware, like a server. They can be moved between host servers depending on the demand or to use resources more efficiently.

### What is a Hypervisor?

A Hypervisor sometimes called a Virtual Machine Monitor (VMM), isolates the operating system and resources from the virtual machines and enables the creation and management of those VMs. The hypervisor treats resources like CPU, memory, and storage as a pool of resources that can be easily reallocated between existing guests or new virtual machines.

### Why use a Virtual Machine?

Server consolidation is a top reason to use VMs. Most operating system and application deployments only use a small amount of the physical resources available. By virtualizing our servers, we can place many virtual servers onto each physical server to improve hardware utilization. This keeps us from needing to purchase additional physical resources.

A VM provides an environment that is isolated from the rest of a system, so whatever is running inside a VM won't interfere with anything else running on the host hardware. Because VMs are isolated, they are a good option for testing new applications or setting up a production environment. We can also run a single-purpose VM to support a specific use case.

## Containers

A container is a standard unit of software that packages up code and all its dependencies such as specific versions of runtimes and libraries so that the application runs quickly and reliably from one computing environment to another. Containers offer a logical packaging mechanism in which applications can be abstracted from the environment in which they actually run. This decoupling allows container-based applications to be deployed easily and consistently, regardless of the target environment.

### Why do we need containers?

Let's discuss some advantages of using containers:

**Separation of responsibility**

Containerization provides a clear separation of responsibility, as developers focus on application logic and dependencies, while operations teams can focus on deployment and management.

**Workload portability**

Containers can run virtually anywhere, greatly easing development and deployment.

**Application isolation**

Containers virtualize CPU, memory, storage, and network resources at the operating system level, providing developers with a view of the OS logically isolated from other applications.

**Agile development**

Containers allow developers to move much more quickly by avoiding concerns about dependencies and environments.

**Efficient operations**

Containers are lightweight and allow us to use just the computing resources we need.

## Virtualization vs Containerization

![virtualization-vs-containerization](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/virtual-machines-and-containers/virtualization-vs-containerization.png)

In traditional virtualization, a hypervisor virtualizes physical hardware. The result is that each virtual machine contains a guest OS, a virtual copy of the hardware that the OS requires to run, and an application and its associated libraries and dependencies.

Instead of virtualizing the underlying hardware, containers virtualize the operating system so each container contains only the application and its dependencies making them much more lightweight than VMs. Containers also share the OS kernel and use a fraction of the memory VMs require.

# OAuth 2.0 and OpenID Connect (OIDC)

## OAuth 2.0

OAuth 2.0, which stands for Open Authorization, is a standard designed to provide consented access to resources on behalf of the user, without ever sharing the user's credentials. OAuth 2.0 is an authorization protocol and not an authentication protocol, it is designed primarily as a means of granting access to a set of resources, for example, remote APIs or user's data.

### Concepts

The OAuth 2.0 protocol defines the following entities:

- **Resource Owner**: The user or system that owns the protected resources and can grant access to them.
- **Client**: The client is the system that requires access to the protected resources.
- **Authorization Server**: This server receives requests from the Client for Access Tokens and issues them upon successful authentication and consent by the Resource Owner.
- **Resource Server**: A server that protects the user's resources and receives access requests from the Client. It accepts and validates an Access Token from the Client and returns the appropriate resources.
- **Scopes**: They are used to specify exactly the reason for which access to resources may be granted. Acceptable scope values, and which resources they relate to, are dependent on the Resource Server.
- **Access Token**: A piece of data that represents the authorization to access resources on behalf of the end-user.

### How does OAuth 2.0 work?

Let's learn how OAuth 2.0 works:

![oauth2](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/oauth2-and-openid-connect/oauth2.png)

1. The client requests authorization from the Authorization Server, supplying the client id and secret as identification. It also provides the scopes and an endpoint URI to send the Access Token or the Authorization Code.
2. The Authorization Server authenticates the client and verifies that the requested scopes are permitted.
3. The resource owner interacts with the authorization server to grant access.
4. The Authorization Server redirects back to the client with either an Authorization Code or Access Token, depending on the grant type. A Refresh Token may also be returned.
5. With the Access Token, the client can request access to the resource from the Resource Server.

### Disadvantages

Here are the most common disadvantages of OAuth 2.0:

- Lacks built-in security features.
- No standard implementation.
- No common set of scopes.

## OpenID Connect

OAuth 2.0 is designed only for _authorization_, for granting access to data and features from one application to another. OpenID Connect (OIDC) is a thin layer that sits on top of OAuth 2.0 that adds login and profile information about the person who is logged in.

When an Authorization Server supports OIDC, it is sometimes called an Identity Provider (IdP), since it provides information about the Resource Owner back to the Client. OpenID Connect is relatively new, resulting in lower adoption and industry implementation of best practices compared to OAuth.

### Concepts

The OpenID Connect (OIDC) protocol defines the following entities:

- **Relying Party**: The current application.
- **OpenID Provider**: This is essentially an intermediate service that provides a one-time code to the Relying Party.
- **Token Endpoint**: A web server that accepts the One-Time Code (OTC) and provides an access code that's valid for an hour. The main difference between OIDC and OAuth 2.0 is that the token is provided using JSON Web Token (JWT).
- **UserInfo Endpoint**: The Relying Party communicates with this endpoint, providing a secure token and receiving information about the end-user

Both OAuth 2.0 and OIDC are easy to implement and are JSON based, which is supported by most web and mobile applications. However, the OpenID Connect (OIDC) specification is more strict than that of basic OAuth.

# Single Sign-On (SSO)

Single Sign-On (SSO) is an authentication process in which a user is provided access to multiple applications or websites by using only a single set of login credentials. This prevents the need for the user to log separately into the different applications.

The user credentials and other identifying information are stored and managed by a centralized system called Identity Provider (IdP). The Identity Provider is a trusted system that provides access to other websites and applications.

Single Sign-On (SSO) based authentication systems are commonly used in enterprise environments where employees require access to multiple applications of their organizations.

## Components

Let's discuss some key components of Single Sign-On (SSO).

### Identity Provider (IdP)

User Identity information is stored and managed by a centralized system called Identity Provider (IdP). The Identity Provider authenticates the user and provides access to the service provider.

The identity provider can directly authenticate the user by validating a username and password or by validating an assertion about the user's identity as presented by a separate identity provider. The identity provider handles the management of user identities in order to free the service provider from this responsibility.

### Service Provider

A service provider provides services to the end-user. They rely on identity providers to assert the identity of a user, and typically certain attributes about the user are managed by the identity provider. Service providers may also maintain a local account for the user along with attributes that are unique to their service.

### Identity Broker

An identity broker acts as an intermediary that connects multiple service providers with various different identity providers. Using Identity Broker, we can perform single sign-on over any application without the hassle of the protocol it follows.

## SAML

Security Assertion Markup Language is an open standard that allows clients to share security information about identity, authentication, and permission across different systems. SAML is implemented with the Extensible Markup Language (XML) standard for sharing data.

SAML specifically enables identity federation, making it possible for identity providers (IdPs) to seamlessly and securely pass authenticated identities and their attributes to service providers.

## How does SSO work?

Now, let's discuss how Single Sign-On works:

![sso](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/single-sign-on/sso.png)

1. The user requests a resource from their desired application.
2. The application redirects the user to the Identity Provider (IdP) for authentication.
3. The user signs in with their credentials (usually, username and password).
4. Identity Provider (IdP) sends a Single Sign-On response back to the client application.
5. The application grants access to the user.

## SAML vs OAuth 2.0 and OpenID Connect (OIDC)

There are many differences between SAML, OAuth, and OIDC. SAML uses XML to pass messages, while OAuth and OIDC use JSON. OAuth provides a simpler experience, while SAML is geared towards enterprise security.

OAuth and OIDC use RESTful communication extensively, which is why mobile, and modern web applications find OAuth and OIDC a better experience for the user. SAML, on the other hand, drops a session cookie in a browser that allows a user to access certain web pages. This is great for short-lived workloads.

OIDC is developer-friendly and simpler to implement, which broadens the use cases for which it might be implemented. It can be implemented from scratch pretty fast, via freely available libraries in all common programming languages. SAML can be complex to install and maintain, which only enterprise-size companies can handle well.

OpenID Connect is essentially a layer on top of the OAuth framework. Therefore, it can offer a built-in layer of permission that asks a user to agree to what the service provider might access. Although SAML is also capable of allowing consent flow, it achieves this by hard-coding carried out by a developer and not as part of its protocol.

_Both of these authentication protocols are good at what they do. As always, a lot depends on our specific use cases and target audience._

## Advantages

Following are the benefits of using Single Sign-On:

- Ease of use as users only need to remember one set of credentials.
- Ease of access without having to go through a lengthy authorization process.
- Enforced security and compliance to protect sensitive data.
- Simplifying the management with reduced IT support cost and admin time.

## Disadvantages

Here are some disadvantages of Single Sign-On:

- Single Password Vulnerability, if the main SSO password gets compromised, all the supported applications get compromised.
- The authentication process using Single Sign-On is slower than traditional authentication as every application has to request the SSO provider for verification.

## Examples

These are some commonly used Identity Providers (IdP):

- [Okta](https://www.okta.com)
- [Google](https://cloud.google.com/architecture/identity/single-sign-on)
- [Auth0](https://auth0.com)
- [OneLogin](https://www.onelogin.com)

# SSL, TLS, mTLS

Let's briefly discuss some important communication security protocols such as SSL, TLS, and mTLS. I would say that from a _"big picture"_ system design perspective, this topic is not very important but still good to know about.

## SSL

SSL stands for Secure Sockets Layer, and it refers to a protocol for encrypting and securing communications that take place on the internet. It was first developed in 1995 but since has been deprecated in favor of TLS (Transport Layer Security).

### Why is it called an SSL certificate if it is deprecated?

Most major certificate providers still refer to certificates as SSL certificates, which is why the naming convention persists.

### Why was SSL so important?

Originally, data on the web was transmitted in plaintext that anyone could read if they intercepted the message. SSL was created to correct this problem and protect user privacy. By encrypting any data that goes between the user and a web server, SSL also stops certain kinds of cyber attacks by preventing attackers from tampering with data in transit.

## TLS

Transport Layer Security, or TLS, is a widely adopted security protocol designed to facilitate privacy and data security for communications over the internet. TLS evolved from a previous encryption protocol called Secure Sockets Layer (SSL). A primary use case of TLS is encrypting the communication between web applications and servers.

There are three main components to what the TLS protocol accomplishes:

- **Encryption**: hides the data being transferred from third parties.
- **Authentication**: ensures that the parties exchanging information are who they claim to be.
- **Integrity**: verifies that the data has not been forged or tampered with.

## mTLS

Mutual TLS, or mTLS, is a method for mutual authentication. mTLS ensures that the parties at each end of a network connection are who they claim to be by verifying that they both have the correct private key. The information within their respective TLS certificates provides additional verification.

### Why use mTLS?

mTLS helps ensure that the traffic is secure and trusted in both directions between a client and server. This provides an additional layer of security for users who log in to an organization's network or applications. It also verifies connections with client devices that do not follow a login process, such as Internet of Things (IoT) devices.

Nowadays, mTLS is commonly used by microservices or distributed systems in a [zero trust security model](https://en.wikipedia.org/wiki/Zero_trust_security_model) to verify each other.

# System Design Interviews

System design is a very extensive topic and system design interviews are designed to evaluate your capability to produce technical solutions to abstract problems, as such, they're not designed for a specific answer. The unique aspect of system design interviews is the two-way nature between the candidate and the interviewer.

Expectations are quite different at different engineering levels as well. This is because someone with a lot of practical experience will approach it quite differently from someone who's new in the industry. As a result, it's hard to come up with a single strategy that will help us stay organized during the interview.

Let's look at some common strategies for system design interviews:

## Requirements clarifications

System design interview questions, by nature, are vague or abstract. Asking questions about the exact scope of the problem, and clarifying functional requirements early in the interview is essential. Usually, requirements are divided into three parts:

### Functional requirements

These are the requirements that the end user specifically demands as basic functionalities that the system should offer. All these functionalities need to be necessarily incorporated into the system as part of the contract.

For example:

- "What are the features that we need to design for this system?"
- "What are the edge cases we need to consider, if any, in our design?"

### Non-functional requirements

These are the quality constraints that the system must satisfy according to the project contract. The priority or extent to which these factors are implemented varies from one project to another. They are also called non-behavioral requirements. For example, portability, maintainability, reliability, scalability, security, etc.

For example:

- "Each request should be processed with the minimum latency"
- "System should be highly available"

### Extended requirements

These are basically "nice to have" requirements that might be out of the scope of the system.

For example:

- "Our system should record metrics and analytics"
- "Service health and performance monitoring?"

## Estimation and Constraints

Estimate the scale of the system we're going to design. It is important to ask questions such as:

- "What is the desired scale that this system will need to handle?"
- "What is the read/write ratio of our system?"
- "How many requests per second?"
- "How much storage will be needed?"

These questions will help us scale our design later.

## Data model design

Once we have the estimations, we can start with defining the database schema. Doing so in the early stages of the interview would help us to understand the data flow which is the core of every system. In this step, we basically define all the entities and relationships between them.

- "What are the different entities in the system?"
- "What are the relationships between these entities?"
- "How many tables do we need?"
- "Is NoSQL a better choice here?"

## API design

Next, we can start designing APIs for the system. These APIs will help us define the expectations from the system explicitly. We don't have to write any code, just a simple interface defining the API requirements such as parameters, functions, classes, types, entities, etc.

For example:

```tsx
createUser(name: string, email: string): User
```

It is advised to keep the interface as simple as possible and come back to it later when covering extended requirements.

## High-level component design

Now we have established our data model and API design, it's time to identify system components (such as Load Balancers, API Gateway, etc.) that are needed to solve our problem and draft the first design of our system.

- "Is it best to design a monolithic or a microservices architecture?"
- "What type of database should we use?"

Once we have a basic diagram, we can start discussing with the interviewer how the system will work from the client's perspective.

## Detailed design

Now it's time to go into detail about the major components of the system we designed. As always discuss with the interviewer which component may need further improvements.

Here is a good opportunity to demonstrate your experience in the areas of your expertise. Present different approaches, advantages, and disadvantages. Explain your design decisions, and back them up with examples. This is also a good time to discuss any additional features the system might be able to support, though this is optional.

- "How should we partition our data?"
- "What about load distribution?"
- "Should we use cache?"
- "How will we handle a sudden spike in traffic?"

Also, try not to be too opinionated about certain technologies, statements like "I believe that NoSQL databases are just better, SQL databases are not scalable" reflect poorly. As someone who has interviewed a lot of people over the years, my two cents here would be to be humble about what you know and what you do not. Use your existing knowledge with examples to navigate this part of the interview.

## Identify and resolve bottlenecks

Finally, it's time to discuss bottlenecks and approaches to mitigate them. Here are some important questions to ask:

- "Do we have enough database replicas?"
- "Is there any single point of failure?"
- "Is database sharding required?"
- "How can we make our system more robust?"
- "How to improve the availability of our cache?"

Make sure to read the engineering blog of the company you're interviewing with. This will help you get a sense of what technology stack they're using and which problems are important to them.

# URL Shortener

Let's design a URL shortener, similar to services like [Bitly](https://bitly.com), [TinyURL](https://tinyurl.com/app).

## What is a URL Shortener?

A URL shortener service creates an alias or a short URL for a long URL. Users are redirected to the original URL when they visit these short links.

For example, the following long URL can be changed to a shorter URL.

**Long URL**: [https://karanpratapsingh.com/courses/system-design/url-shortener](https://karanpratapsingh.com/courses/system-design/url-shortener)

**Short URL**: [https://bit.ly/3I71d3o](https://bit.ly/3I71d3o)

## Why do we need a URL shortener?

URL shortener saves space in general when we are sharing URLs. Users are also less likely to mistype shorter URLs. Moreover, we can also optimize links across devices, this allows us to track individual links.

## Requirements

Our URL shortening system should meet the following requirements:

### Functional requirements

- Given a URL, our service should generate a _shorter and unique_ alias for it.
- Users should be redirected to the original URL when they visit the short link.
- Links should expire after a default timespan.

### Non-functional requirements

- High availability with minimal latency.
- The system should be scalable and efficient.

### Extended requirements

- Prevent abuse of services.
- Record analytics and metrics for redirections.

## Estimation and Constraints

Let's start with the estimation and constraints.

_Note: Make sure to check any scale or traffic related assumptions with your interviewer._

### Traffic

This will be a read-heavy system, so let's assume a `100:1` read/write ratio with 100 million links generated per month.

**Reads/Writes Per month**

For reads per month:

$$
100 \times 100 \space million = 10 \space billion/month
$$

Similarly for writes:

$$
1 \times 100 \space million = 100 \space million/month
$$

**What would be Requests Per Second (RPS) for our system?**

100 million requests per month translate into 40 requests per second.

$$
\frac{100 \space million}{(30 \space days \times 24 \space hrs \times 3600 \space seconds)} = \sim 40 \space URLs/second
$$

And with a `100:1` read/write ratio, the number of redirections will be:

$$
100 \times 40 \space URLs/second = 4000 \space requests/second
$$

### Bandwidth

Since we expect about 40 URLs every second, and if we assume each request is of size 500 bytes then the total incoming data for write requests would be:

$$
40 \times 500 \space bytes = 20 \space KB/second
$$

Similarly, for the read requests, since we expect about 4K redirections, the total outgoing data would be:

$$
4000 \space URLs/second \times 500 \space bytes = \sim 2 \space MB/second
$$

### Storage

For storage, we will assume we store each link or record in our database for 10 years. Since we expect around 100M new requests every month, the total number of records we will need to store would be:

$$
100 \space million \times 10\space years \times 12 \space months = 12 \space billion
$$

Like earlier, if we assume each stored record will be approximately 500 bytes. We will need around 6TB of storage:

$$
12 \space billion \times 500 \space bytes = 6 \space TB
$$

### Cache

For caching, we will follow the classic [Pareto principle](https://en.wikipedia.org/wiki/Pareto_principle) also known as the 80/20 rule. This means that 80% of the requests are for 20% of the data, so we can cache around 20% of our requests.

Since we get around 4K read or redirection requests each second, this translates into 350M requests per day.

$$
4000 \space URLs/second \times 24 \space hours \times 3600 \space seconds = \sim 350 \space million \space requests/day
$$

Hence, we will need around 35GB of memory per day.

$$
20 \space percent \times 350 \space million \times 500 \space bytes = 35 \space GB/day
$$

### High-level estimate

Here is our high-level estimate:

| Type                 | Estimate   |
| -------------------- | ---------- |
| Writes (New URLs)    | 40/s       |
| Reads (Redirection)  | 4K/s       |
| Bandwidth (Incoming) | 20 KB/s    |
| Bandwidth (Outgoing) | 2 MB/s     |
| Storage (10 years)   | 6 TB       |
| Memory (Caching)     | ~35 GB/day |

## Data model design

Next, we will focus on the data model design. Here is our database schema:

![url-shortener-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/url-shortener/url-shortener-datamodel.png)

Initially, we can get started with just two tables:

**users**

Stores user's details such as `name`, `email`, `createdAt`, etc.

**urls**

Contains the new short URL's properties such as `expiration`, `hash`, `originalURL`, and `userID` of the user who created the short URL. We can also use the `hash` column as an [index](https://karanpratapsingh.com/courses/system-design/indexes) to improve the query performance.

### What kind of database should we use?

Since the data is not strongly relational, NoSQL databases such as [Amazon DynamoDB](https://aws.amazon.com/dynamodb), [Apache Cassandra](https://cassandra.apache.org/_/index.html), or [MongoDB](https://www.mongodb.com) will be a better choice here, if we do decide to use an SQL database then we can use something like [Azure SQL Database](https://azure.microsoft.com/en-in/products/azure-sql/database) or [Amazon RDS](https://aws.amazon.com/rds).

_For more details, refer to [SQL vs NoSQL](https://karanpratapsingh.com/courses/system-design/sql-vs-nosql-databases)._

## API design

Let us do a basic API design for our services:

### Create URL

This API should create a new short URL in our system given an original URL.

```tsx
createURL(apiKey: string, originalURL: string, expiration?: Date): string
```

**Parameters**

API Key (`string`): API key provided by the user.

Original URL (`string`): Original URL to be shortened.

Expiration (`Date`): Expiration date of the new URL _(optional)_.

**Returns**

Short URL (`string`): New shortened URL.

### Get URL

This API should retrieve the original URL from a given short URL.

```tsx
getURL(apiKey: string, shortURL: string): string
```

**Parameters**

API Key (`string`): API key provided by the user.

Short URL (`string`): Short URL mapped to the original URL.

**Returns**

Original URL (`string`): Original URL to be retrieved.

### Delete URL

This API should delete a given shortURL from our system.

```tsx
deleteURL(apiKey: string, shortURL: string): boolean
```

**Parameters**

API Key (`string`): API key provided by the user.

Short URL (`string`): Short URL to be deleted.

**Returns**

Result (`boolean`): Represents whether the operation was successful or not.

### Why do we need an API key?

As you must've noticed, we're using an API key to prevent abuse of our services. Using this API key we can limit the users to a certain number of requests per second or minute. This is quite a standard practice for developer APIs and should cover our extended requirement.

## High-level design

Now let us do a high-level design of our system.

### URL Encoding

Our system's primary goal is to shorten a given URL, let's look at different approaches:

**Base62 Approach**

In this approach, we can encode the original URL using [Base62](https://en.wikipedia.org/wiki/Base62) which consists of the capital letters A-Z, the lower case letters a-z, and the numbers 0-9.

$$
Number \space of \space URLs = 62^N
$$

Where,

`N`: Number of characters in the generated URL.

So, if we want to generate a URL that is 7 characters long, we will generate ~3.5 trillion different URLs.

$$
\begin{gather*}
62^5 = \sim 916 \space million \space URLs \\
62^6 = \sim 56.8 \space billion \space URLs \\
62^7 = \sim 3.5 \space trillion \space URLs
\end{gather*}
$$

This is the simplest solution here, but it does not guarantee non-duplicate or collision-resistant keys.

**MD5 Approach**

The [MD5 message-digest algorithm](https://en.wikipedia.org/wiki/MD5) is a widely used hash function producing a 128-bit hash value (or 32 hexadecimal digits). We can use these 32 hexadecimal digits for generating 7 characters long URL.

$$
MD5(original\_url) \rightarrow base62encode \rightarrow hash
$$

However, this creates a new issue for us, which is duplication and collision. We can try to re-compute the hash until we find a unique one but that will increase the overhead of our systems. It's better to look for more scalable approaches.

**Counter Approach**

In this approach, we will start with a single server which will maintain the count of the keys generated. Once our service receives a request, it can reach out to the counter which returns a unique number and increments the counter. When the next request comes the counter again returns the unique number and this goes on.

$$
Counter(0-3.5 \space trillion) \rightarrow base62encode \rightarrow hash
$$

The problem with this approach is that it can quickly become a single point for failure. And if we run multiple instances of the counter we can have collision as it's essentially a distributed system.

To solve this issue we can use a distributed system manager such as [Zookeeper](https://zookeeper.apache.org) which can provide distributed synchronization. Zookeeper can maintain multiple ranges for our servers.

$$
\begin{align*}
& Range \space 1: \space 1 \rightarrow 1,000,000 \\
& Range \space 2: \space 1,000,001 \rightarrow 2,000,000 \\
& Range \space 3: \space 2,000,001 \rightarrow 3,000,000 \\
& ...
\end{align*}
$$

Once a server reaches its maximum range Zookeeper will assign an unused counter range to the new server. This approach can guarantee non-duplicate and collision-resistant URLs. Also, we can run multiple instances of Zookeeper to remove the single point of failure.

### Key Generation Service (KGS)

As we discussed, generating a unique key at scale without duplication and collisions can be a bit of a challenge. To solve this problem, we can create a standalone Key Generation Service (KGS) that generates a unique key ahead of time and stores it in a separate database for later use. This approach can make things simple for us.

**How to handle concurrent access?**

Once the key is used, we can mark it in the database to make sure we don't reuse it, however, if there are multiple server instances reading data concurrently, two or more servers might try to use the same key.

The easiest way to solve this would be to store keys in two tables. As soon as a key is used, we move it to a separate table with appropriate locking in place. Also, to improve reads, we can keep some of the keys in memory.

**KGS database estimations**

As per our discussion, we can generate up to ~56.8 billion unique 6 character long keys which will result in us having to store 300 GB of keys.

$$
6 \space characters \times 56.8 \space billion = \sim 390 \space GB
$$

While 390 GB seems like a lot for this simple use case, it is important to remember this is for the entirety of our service lifetime and the size of the keys database would not increase like our main database.

### Caching

Now, let's talk about [caching](https://karanpratapsingh.com/courses/system-design/caching). As per our estimations, we will require around ~35 GB of memory per day to cache 20% of the incoming requests to our services. For this use case, we can use [Redis](https://redis.io) or [Memcached](https://memcached.org) servers alongside our API server.

_For more details, refer to [caching](https://karanpratapsingh.com/courses/system-design/caching)._

### Design

Now that we have identified some core components, let's do the first draft of our system design.

![url-shortener-basic-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/url-shortener/url-shortener-basic-design.png)

Here's how it works:

**Creating a new URL**

1. When a user creates a new URL, our API server requests a new unique key from the Key Generation Service (KGS).
2. Key Generation Service provides a unique key to the API server and marks the key as used.
3. API server writes the new URL entry to the database and cache.
4. Our service returns an HTTP 201 (Created) response to the user.

**Accessing a URL**

1. When a client navigates to a certain short URL, the request is sent to the API servers.
2. The request first hits the cache, and if the entry is not found there then it is retrieved from the database and an HTTP 301 (Redirect) is issued to the original URL.
3. If the key is still not found in the database, an HTTP 404 (Not found) error is sent to the user.

## Detailed design

It's time to discuss the finer details of our design.

### Data Partitioning

To scale out our databases we will need to partition our data. Horizontal partitioning (aka [Sharding](https://karanpratapsingh.com/courses/system-design/sharding)) can be a good first step. We can use partitions schemes such as:

- Hash-Based Partitioning
- List-Based Partitioning
- Range Based Partitioning
- Composite Partitioning

The above approaches can still cause uneven data and load distribution, we can solve this using [Consistent hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing).

_For more details, refer to [Sharding](https://karanpratapsingh.com/courses/system-design/sharding) and [Consistent Hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing)._

### Database cleanup

This is more of a maintenance step for our services and depends on whether we keep the expired entries or remove them. If we do decide to remove expired entries, we can approach this in two different ways:

**Active cleanup**

In active cleanup, we will run a separate cleanup service which will periodically remove expired links from our storage and cache. This will be a very lightweight service like a [cron job](https://en.wikipedia.org/wiki/Cron).

**Passive cleanup**

For passive cleanup, we can remove the entry when a user tries to access an expired link. This can ensure a lazy cleanup of our database and cache.

### Cache

Now let us talk about [caching](https://karanpratapsingh.com/courses/system-design/caching).

**Which cache eviction policy to use?**

As we discussed before, we can use solutions like [Redis](https://redis.io) or [Memcached](https://memcached.org) and cache 20% of the daily traffic but what kind of cache eviction policy would best fit our needs?

[Least Recently Used (LRU)](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>) can be a good policy for our system. In this policy, we discard the least recently used key first.

**How to handle cache miss?**

Whenever there is a cache miss, our servers can hit the database directly and update the cache with the new entries.

### Metrics and Analytics

Recording analytics and metrics is one of our extended requirements. We can store and update metadata like visitor's country, platform, the number of views, etc alongside the URL entry in our database.

### Security

For security, we can introduce private URLs and authorization. A separate table can be used to store user ids that have permission to access a specific URL. If a user does not have proper permissions, we can return an HTTP 401 (Unauthorized) error.

We can also use an [API Gateway](https://karanpratapsingh.com/courses/system-design/api-gateway) as they can support capabilities like authorization, rate limiting, and load balancing out of the box.

## Identify and resolve bottlenecks

![url-shortener-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/url-shortener/url-shortener-advanced-design.png)

Let us identify and resolve bottlenecks such as single points of failure in our design:

- "What if the API service or Key Generation Service crashes?"
- "How will we distribute our traffic between our components?"
- "How can we reduce the load on our database?"
- "What if the key database used by KGS fails?"
- "How to improve the availability of our cache?"

To make our system more resilient we can do the following:

- Running multiple instances of our Servers and Key Generation Service.
- Introducing [load balancers](https://karanpratapsingh.com/courses/system-design/load-balancing) between clients, servers, databases, and cache servers.
- Using multiple read replicas for our database as it's a read-heavy system.
- Standby replica for our key database in case it fails.
- Multiple instances and replicas for our distributed cache.

# WhatsApp

Let's design a [WhatsApp](https://whatsapp.com) like instant messaging service, similar to services like [Facebook Messenger](https://www.messenger.com), and [WeChat](https://en.wikipedia.org/wiki/WeChat).

## What is WhatsApp?

WhatsApp is a chat application that provides instant messaging services to its users. It is one of the most used mobile applications on the planet, connecting over 2 billion users in 180+ countries. WhatsApp is also available on the web.

## Requirements

Our system should meet the following requirements:

### Functional requirements

- Should support one-on-one chat.
- Group chats (max 100 people).
- Should support file sharing (image, video, etc.).

### Non-functional requirements

- High availability with minimal latency.
- The system should be scalable and efficient.

### Extended requirements

- Sent, Delivered, and Read receipts of the messages.
- Show the last seen time of users.
- Push notifications.

## Estimation and Constraints

Let's start with the estimation and constraints.

_Note: Make sure to check any scale or traffic-related assumptions with your interviewer._

### Traffic

Let us assume we have 50 million daily active users (DAU) and on average each user sends at least 10 messages to 4 different people every day. This gives us 2 billion messages per day.

$$
50 \space million \times 40 \space messages = 2 \space billion/day
$$

Messages can also contain media such as images, videos, or other files. We can assume that 5 percent of messages are media files shared by the users, which gives us additional 100 million files we would need to store.

$$
5 \space percent \times 2 \space billion = 100 \space million/day
$$

**What would be Requests Per Second (RPS) for our system?**

2 billion requests per day translate into 24K requests per second.

$$
\frac{2 \space billion}{(24 \space hrs \times 3600 \space seconds)} = \sim 24K \space requests/second
$$

### Storage

If we assume each message on average is 100 bytes, we will require about 200 GB of database storage every day.

$$
2 \space billion \times 100 \space bytes = \sim 200 \space GB/day
$$

As per our requirements, we also know that around 5 percent of our daily messages (100 million) are media files. If we assume each file is 100 KB on average, we will require 10 TB of storage every day.

$$
100 \space million \times 100 \space KB = 10 \space TB/day
$$

And for 10 years, we will require about 38 PB of storage.

$$
(10 \space TB + 0.2 \space TB) \times 10 \space years \times 365 \space days = \sim 38 \space PB
$$

### Bandwidth

As our system is handling 10.2 TB of ingress every day, we will require a minimum bandwidth of around 120 MB per second.

$$
\frac{10.2 \space TB}{(24 \space hrs \times 3600 \space seconds)} = \sim 120 \space MB/second
$$

### High-level estimate

Here is our high-level estimate:

| Type                      | Estimate   |
| ------------------------- | ---------- |
| Daily active users (DAU)  | 50 million |
| Requests per second (RPS) | 24K/s      |
| Storage (per day)         | ~10.2 TB   |
| Storage (10 years)        | ~38 PB     |
| Bandwidth                 | ~120 MB/s  |

## Data model design

This is the general data model which reflects our requirements.

![whatsapp-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/whatsapp/whatsapp-datamodel.png)

We have the following tables:

**users**

This table will contain a user's information such as `name`, `phoneNumber`, and other details.

**messages**

As the name suggests, this table will store messages with properties such as `type` (text, image, video, etc.), `content`, and timestamps for message delivery. The message will also have a corresponding `chatID` or `groupID`.

**chats**

This table basically represents a private chat between two users and can contain multiple messages.

**users_chats**

This table maps users and chats as multiple users can have multiple chats (N:M relationship) and vice versa.

**groups**

This table represents a group made up of multiple users.

**users_groups**

This table maps users and groups as multiple users can be a part of multiple groups (N:M relationship) and vice versa.

### What kind of database should we use?

While our data model seems quite relational, we don't necessarily need to store everything in a single database, as this can limit our scalability and quickly become a bottleneck.

We will split the data between different services each having ownership over a particular table. Then we can use a relational database such as [PostgreSQL](https://www.postgresql.org) or a distributed NoSQL database such as [Apache Cassandra](https://cassandra.apache.org/_/index.html) for our use case.

## API design

Let us do a basic API design for our services:

### Get all chats or groups

This API will get all chats or groups for a given `userID`.

```tsx
getAll(userID: UUID): Chat[] | Group[]
```

**Parameters**

User ID (`UUID`): ID of the current user.

**Returns**

Result (`Chat[] | Group[]`): All the chats and groups the user is a part of.

### Get messages

Get all messages for a user given the `channelID` (chat or group id).

```tsx
getMessages(userID: UUID, channelID: UUID): Message[]
```

**Parameters**

User ID (`UUID`): ID of the current user.

Channel ID (`UUID`): ID of the channel (chat or group) from which messages need to be retrieved.

**Returns**

Messages (`Message[]`): All the messages in a given chat or group.

### Send message

Send a message from a user to a channel (chat or group).

```tsx
sendMessage(userID: UUID, channelID: UUID, message: Message): boolean
```

**Parameters**

User ID (`UUID`): ID of the current user.

Channel ID (`UUID`): ID of the channel (chat or group) user wants to send a message to.

Message (`Message`): The message (text, image, video, etc.) that the user wants to send.

**Returns**

Result (`boolean`): Represents whether the operation was successful or not.

### Join or leave a channel

Allows the user to join or leave a channel (chat or group).

```tsx
joinGroup(userID: UUID, channelID: UUID): boolean
leaveGroup(userID: UUID, channelID: UUID): boolean
```

**Parameters**

User ID (`UUID`): ID of the current user.

Channel ID (`UUID`): ID of the channel (chat or group) the user wants to join or leave.

**Returns**

Result (`boolean`): Represents whether the operation was successful or not.

## High-level design

Now let us do a high-level design of our system.

### Architecture

We will be using [microservices architecture](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices) since it will make it easier to horizontally scale and decouple our services. Each service will have ownership of its own data model. Let's try to divide our system into some core services.

**User Service**

This is an HTTP-based service that handles user-related concerns such as authentication and user information.

**Chat Service**

The chat service will use WebSockets to establish connections with the client to handle chat and group message-related functionality. We can also use cache to keep track of all the active connections, sort of like sessions which will help us determine if the user is online or not.

**Notification Service**

This service will simply send push notifications to the users. It will be discussed in detail separately.

**Presence Service**

The presence service will keep track of the _last seen_ status of all users. It will be discussed in detail separately.

**Media service**

This service will handle the media (images, videos, files, etc.) uploads. It will be discussed in detail separately.

**What about inter-service communication and service discovery?**

Since our architecture is microservices-based, services will be communicating with each other as well. Generally, REST or HTTP performs well but we can further improve the performance using [gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#grpc) which is more lightweight and efficient.

[Service discovery](https://karanpratapsingh.com/courses/system-design/service-discovery) is another thing we will have to take into account. We can also use a service mesh that enables managed, observable, and secure communication between individual services.

_Note: Learn more about [REST, GraphQL, gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc) and how they compare with each other._

### Real-time messaging

How do we efficiently send and receive messages? We have two different options:

**Pull model**

The client can periodically send an HTTP request to servers to check if there are any new messages. This can be achieved via something like [Long polling](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#long-polling).

**Push model**

The client opens a long-lived connection with the server and once new data is available it will be pushed to the client. We can use [WebSockets](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#websockets) or [Server-Sent Events (SSE)](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#server-sent-events-sse) for this.

The pull model approach is not scalable as it will create unnecessary request overhead on our servers and most of the time the response will be empty, thus wasting our resources. To minimize latency, using the push model with [WebSockets](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#websockets) is a better choice because then we can push data to the client once it's available without any delay, given that the connection is open with the client. Also, WebSockets provide full-duplex communication, unlike [Server-Sent Events (SSE)](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#server-sent-events-sse) which are only unidirectional.

_Note: Learn more about [Long polling, WebSockets, Server-Sent Events (SSE)](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events)._

### Last seen

To implement the last seen functionality, we can use a [heartbeat](<https://en.wikipedia.org/wiki/Heartbeat_(computing)>) mechanism, where the client can periodically ping the servers indicating its liveness. Since this needs to be as low overhead as possible, we can store the last active timestamp in the cache as follows:

| Key    | Value               |
| ------ | ------------------- |
| User A | 2022-07-01T14:32:50 |
| User B | 2022-07-05T05:10:35 |
| User C | 2022-07-10T04:33:25 |

This will give us the last time the user was active. This functionality will be handled by the presence service combined with [Redis](https://redis.io) or [Memcached](https://memcached.org) as our cache.

Another way to implement this is to track the latest action of the user, once the last activity crosses a certain threshold, such as _"user hasn't performed any action in the last 30 seconds"_, we can show the user as offline and last seen with the last recorded timestamp. This will be more of a lazy update approach and might benefit us over heartbeat mechanism in certain cases.

### Notifications

Once a message is sent in a chat or a group, we will first check if the recipient is active or not, we can get this information by taking the user's active connection and last seen into consideration.

If the recipient is not active, the chat service will add an event to a [message queue](https://karanpratapsingh.com/courses/system-design/message-queues) with additional metadata such as the client's device platform which will be used to route the notification to the correct platform later on.

The notification service will then consume the event from the message queue and forward the request to [Firebase Cloud Messaging (FCM)](https://firebase.google.com/docs/cloud-messaging) or [Apple Push Notification Service (APNS)](https://developer.apple.com/documentation/usernotifications) based on the client's device platform (Android, iOS, web, etc). We can also add support for email and SMS.

**Why are we using a message queue?**

Since most message queues provide best-effort ordering which ensures that messages are generally delivered in the same order as they're sent and that a message is delivered at least once which is an important part of our service functionality.

While this seems like a classic [publish-subscribe](https://karanpratapsingh.com/courses/system-design/publish-subscribe) use case, it is actually not as mobile devices and browsers each have their own way of handling push notifications. Usually, notifications are handled externally via Firebase Cloud Messaging (FCM) or Apple Push Notification Service (APNS) unlike message fan-out which we commonly see in backend services. We can use something like [Amazon SQS](https://aws.amazon.com/sqs) or [RabbitMQ](https://www.rabbitmq.com) to support this functionality.

### Read receipts

Handling read receipts can be tricky, for this use case we can wait for some sort of [Acknowledgment (ACK)](<https://en.wikipedia.org/wiki/Acknowledgement_(data_networks)>) from the client to determine if the message was delivered and update the corresponding `deliveredAt` field. Similarly, we will mark the message as seen once the user opens the chat and update the corresponding `seenAt` timestamp field.

### Design

Now that we have identified some core components, let's do the first draft of our system design.

![whatsapp-basic-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/whatsapp/whatsapp-basic-design.png)

## Detailed design

It's time to discuss our design decisions in detail.

### Data Partitioning

To scale out our databases we will need to partition our data. Horizontal partitioning (aka [Sharding](https://karanpratapsingh.com/courses/system-design/sharding)) can be a good first step. We can use partitions schemes such as:

- Hash-Based Partitioning
- List-Based Partitioning
- Range Based Partitioning
- Composite Partitioning

The above approaches can still cause uneven data and load distribution, we can solve this using [Consistent hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing).

_For more details, refer to [Sharding](https://karanpratapsingh.com/courses/system-design/sharding) and [Consistent Hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing)._

### Caching

In a messaging application, we have to be careful about using cache as our users expect the latest data, but many users will be requesting the same messages, especially in a group chat. So, to prevent usage spikes from our resources we can cache older messages.

Some group chats can have thousands of messages and sending that over the network will be really inefficient, to improve efficiency we can add pagination to our system APIs. This decision will be helpful for users with limited network bandwidth as they won't have to retrieve old messages unless requested.

**Which cache eviction policy to use?**

We can use solutions like [Redis](https://redis.io) or [Memcached](https://memcached.org) and cache 20% of the daily traffic but what kind of cache eviction policy would best fit our needs?

[Least Recently Used (LRU)](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>) can be a good policy for our system. In this policy, we discard the least recently used key first.

**How to handle cache miss?**

Whenever there is a cache miss, our servers can hit the database directly and update the cache with the new entries.

_For more details, refer to [Caching](https://karanpratapsingh.com/courses/system-design/caching)._

### Media access and storage

As we know, most of our storage space will be used for storing media files such as images, videos, or other files. Our media service will be handling both access and storage of the user media files.

But where can we store files at scale? Well, [object storage](https://karanpratapsingh.com/courses/system-design/storage#object-storage) is what we're looking for. Object stores break data files up into pieces called objects. It then stores those objects in a single repository, which can be spread out across multiple networked systems. We can also use distributed file storage such as [HDFS](https://karanpratapsingh.com/courses/system-design/storage#hdfs) or [GlusterFS](https://www.gluster.org).

_Fun fact: WhatsApp deletes media on its servers once it has been downloaded by the user._

We can use object stores like [Amazon S3](https://aws.amazon.com/s3), [Azure Blob Storage](https://azure.microsoft.com/en-in/services/storage/blobs), or [Google Cloud Storage](https://cloud.google.com/storage) for this use case.

### Content Delivery Network (CDN)

[Content Delivery Network (CDN)](https://karanpratapsingh.com/courses/system-design/content-delivery-network) increases content availability and redundancy while reducing bandwidth costs. Generally, static files such as images, and videos are served from CDN. We can use services like [Amazon CloudFront](https://aws.amazon.com/cloudfront) or [Cloudflare CDN](https://www.cloudflare.com/cdn) for this use case.

### API gateway

Since we will be using multiple protocols like HTTP, WebSocket, TCP/IP, deploying multiple L4 (transport layer) or L7 (application layer) type load balancers separately for each protocol will be expensive. Instead, we can use an [API Gateway](https://karanpratapsingh.com/courses/system-design/api-gateway) that supports multiple protocols without any issues.

API Gateway can also offer other features such as authentication, authorization, rate limiting, throttling, and API versioning which will improve the quality of our services.

We can use services like [Amazon API Gateway](https://aws.amazon.com/api-gateway) or [Azure API Gateway](https://azure.microsoft.com/en-in/services/api-management) for this use case.

## Identify and resolve bottlenecks

![whatsapp-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/whatsapp/whatsapp-advanced-design.png)

Let us identify and resolve bottlenecks such as single points of failure in our design:

- "What if one of our services crashes?"
- "How will we distribute our traffic between our components?"
- "How can we reduce the load on our database?"
- "How to improve the availability of our cache?"
- "Wouldn't API Gateway be a single point of failure?"
- "How can we make our notification system more robust?"
- "How can we reduce media storage costs"?
- "Does chat service has too much responsibility?"

To make our system more resilient we can do the following:

- Running multiple instances of each of our services.
- Introducing [load balancers](https://karanpratapsingh.com/courses/system-design/load-balancing) between clients, servers, databases, and cache servers.
- Using multiple read replicas for our databases.
- Multiple instances and replicas for our distributed cache.
- We can have a standby replica of our API Gateway.
- Exactly once delivery and message ordering is challenging in a distributed system, we can use a dedicated [message broker](https://karanpratapsingh.com/courses/system-design/message-brokers) such as [Apache Kafka](https://kafka.apache.org) or [NATS](https://nats.io) to make our notification system more robust.
- We can add media processing and compression capabilities to the media service to compress large files similar to WhatsApp which will save a lot of storage space and reduce cost.
- We can create a group service separate from the chat service to further decouple our services.

# Twitter

Let's design a [Twitter](https://twitter.com) like social media service, similar to services like [Facebook](https://facebook.com), [Instagram](https://instagram.com), etc.

## What is Twitter?

Twitter is a social media service where users can read or post short messages (up to 280 characters) called tweets. It is available on the web and mobile platforms such as Android and iOS.

## Requirements

Our system should meet the following requirements:

### Functional requirements

- Should be able to post new tweets (can be text, image, video, etc.).
- Should be able to follow other users.
- Should have a newsfeed feature consisting of tweets from the people the user is following.
- Should be able to search tweets.

### Non-functional requirements

- High availability with minimal latency.
- The system should be scalable and efficient.

### Extended requirements

- Metrics and analytics.
- Retweet functionality.
- Favorite tweets.

## Estimation and Constraints

Let's start with the estimation and constraints.

_Note: Make sure to check any scale or traffic-related assumptions with your interviewer._

### Traffic

This will be a read-heavy system, let us assume we have 1 billion total users with 200 million daily active users (DAU), and on average each user tweets 5 times a day. This gives us 1 billion tweets per day.

$$
200 \space million \times 5 \space tweets = 1 \space billion/day
$$

Tweets can also contain media such as images, or videos. We can assume that 10 percent of tweets are media files shared by the users, which gives us additional 100 million files we would need to store.

$$
10 \space percent \times 1 \space billion = 100 \space million/day
$$

**What would be Requests Per Second (RPS) for our system?**

1 billion requests per day translate into 12K requests per second.

$$
\frac{1 \space billion}{(24 \space hrs \times 3600 \space seconds)} = \sim 12K \space requests/second
$$

### Storage

If we assume each message on average is 100 bytes, we will require about 100 GB of database storage every day.

$$
1 \space billion \times 100 \space bytes = \sim 100 \space GB/day
$$

We also know that around 10 percent of our daily messages (100 million) are media files per our requirements. If we assume each file is 50 KB on average, we will require 5 TB of storage every day.

$$
100 \space million \times 50 \space KB = 5 \space TB/day
$$

And for 10 years, we will require about 19 PB of storage.

$$
(5 \space TB + 0.1 \space TB) \times 365 \space days \times 10 \space years = \sim 19 \space PB
$$

### Bandwidth

As our system is handling 5.1 TB of ingress every day, we will require a minimum bandwidth of around 60 MB per second.

$$
\frac{5.1 \space TB}{(24 \space hrs \times 3600 \space seconds)} = \sim 60 \space MB/second
$$

### High-level estimate

Here is our high-level estimate:

| Type                      | Estimate    |
| ------------------------- | ----------- |
| Daily active users (DAU)  | 100 million |
| Requests per second (RPS) | 12K/s       |
| Storage (per day)         | ~5.1 TB     |
| Storage (10 years)        | ~19 PB      |
| Bandwidth                 | ~60 MB/s    |

## Data model design

This is the general data model which reflects our requirements.

![twitter-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/twitter/twitter-datamodel.png)

We have the following tables:

**users**

This table will contain a user's information such as `name`, `email`, `dob`, and other details.

**tweets**

As the name suggests, this table will store tweets and their properties such as `type` (text, image, video, etc.), `content`, etc. We will also store the corresponding `userID`.

**favorites**

This table maps tweets with users for the favorite tweets functionality in our application.

**followers**

This table maps the followers and [followees](https://en.wiktionary.org/wiki/followee) as users can follow each other (N:M relationship).

**feeds**

This table stores feed properties with the corresponding `userID`.

**feeds_tweets**

This table maps tweets and feed (N:M relationship).

### What kind of database should we use?

While our data model seems quite relational, we don't necessarily need to store everything in a single database, as this can limit our scalability and quickly become a bottleneck.

We will split the data between different services each having ownership over a particular table. Then we can use a relational database such as [PostgreSQL](https://www.postgresql.org) or a distributed NoSQL database such as [Apache Cassandra](https://cassandra.apache.org/_/index.html) for our use case.

## API design

Let us do a basic API design for our services:

### Post a tweet

This API will allow the user to post a tweet on the platform.

```tsx
postTweet(userID: UUID, content: string, mediaURL?: string): boolean
```

**Parameters**

User ID (`UUID`): ID of the user.

Content (`string`): Contents of the tweet.

Media URL (`string`): URL of the attached media _(optional)_.

**Returns**

Result (`boolean`): Represents whether the operation was successful or not.

### Follow or unfollow a user

This API will allow the user to follow or unfollow another user.

```tsx
follow(followerID: UUID, followeeID: UUID): boolean
unfollow(followerID: UUID, followeeID: UUID): boolean
```

**Parameters**

Follower ID (`UUID`): ID of the current user.

Followee ID (`UUID`): ID of the user we want to follow or unfollow.

**Returns**

Result (`boolean`): Represents whether the operation was successful or not.

### Get newsfeed

This API will return all the tweets to be shown within a given newsfeed.

```tsx
getNewsfeed(userID: UUID): Tweet[]
```

**Parameters**

User ID (`UUID`): ID of the user.

**Returns**

Tweets (`Tweet[]`): All the tweets to be shown within a given newsfeed.

## High-level design

Now let us do a high-level design of our system.

### Architecture

We will be using [microservices architecture](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices) since it will make it easier to horizontally scale and decouple our services. Each service will have ownership of its own data model. Let's try to divide our system into some core services.

**User Service**

This service handles user-related concerns such as authentication and user information.

**Newsfeed Service**

This service will handle the generation and publishing of user newsfeeds. It will be discussed in detail separately.

**Tweet Service**

The tweet service will handle tweet-related use cases such as posting a tweet, favorites, etc.

**Search Service**

The service is responsible for handling search-related functionality. It will be discussed in detail separately.

**Media service**

This service will handle the media (images, videos, files, etc.) uploads. It will be discussed in detail separately.

**Notification Service**

This service will simply send push notifications to the users.

**Analytics Service**

This service will be used for metrics and analytics use cases.

**What about inter-service communication and service discovery?**

Since our architecture is microservices-based, services will be communicating with each other as well. Generally, REST or HTTP performs well but we can further improve the performance using [gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#grpc) which is more lightweight and efficient.

[Service discovery](https://karanpratapsingh.com/courses/system-design/service-discovery) is another thing we will have to take into account. We can also use a service mesh that enables managed, observable, and secure communication between individual services.

_Note: Learn more about [REST, GraphQL, gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc) and how they compare with each other._

### Newsfeed

When it comes to the newsfeed, it seems easy enough to implement, but there are a lot of things that can make or break this feature. So, let's divide our problem into two parts:

**Generation**

Let's assume we want to generate the feed for user A, we will perform the following steps:

1. Retrieve the IDs of all the users and entities (hashtags, topics, etc.) user A follows.
2. Fetch the relevant tweets for each of the retrieved IDs.
3. Use a ranking algorithm to rank the tweets based on parameters such as relevance, time, engagement, etc.
4. Return the ranked tweets data to the client in a paginated manner.

Feed generation is an intensive process and can take quite a lot of time, especially for users following a lot of people. To improve the performance, the feed can be pre-generated and stored in the cache, then we can have a mechanism to periodically update the feed and apply our ranking algorithm to the new tweets.

**Publishing**

Publishing is the step where the feed data is pushed according to each specific user. This can be a quite heavy operation, as a user may have millions of friends or followers. To deal with this, we have three different approaches:

- Pull Model (or Fan-out on load)

![newsfeed-pull-model](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/twitter/newsfeed-pull-model.png)

When a user creates a tweet, and a follower reloads their newsfeed, the feed is created and stored in memory. The most recent feed is only loaded when the user requests it. This approach reduces the number of write operations on our database.

The downside of this approach is that the users will not be able to view recent feeds unless they "pull" the data from the server, which will increase the number of read operations on the server.

- Push Model (or Fan-out on write)

![newsfeed-push-model](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/twitter/newsfeed-push-model.png)

In this model, once a user creates a tweet, it is "pushed" to all the follower's feeds immediately. This prevents the system from having to go through a user's entire followers list to check for updates.

However, the downside of this approach is that it would increase the number of write operations on the database.

- Hybrid Model

A third approach is a hybrid model between the pull and push model. It combines the beneficial features of the above two models and tries to provide a balanced approach between the two.

The hybrid model allows only users with a lesser number of followers to use the push model. For users with a higher number of followers such as celebrities, the pull model is used.

### Ranking Algorithm

As we discussed, we will need a ranking algorithm to rank each tweet according to its relevance to each specific user.

For example, Facebook used to utilize an [EdgeRank](https://en.wikipedia.org/wiki/EdgeRank) algorithm. Here, the rank of each feed item is described by:

$$
Rank = Affinity \times Weight \times Decay
$$

Where,

`Affinity`: is the "closeness" of the user to the creator of the edge. If a user frequently likes, comments, or messages the edge creator, then the value of affinity will be higher, resulting in a higher rank for the post.

`Weight`: is the value assigned according to each edge. A comment can have a higher weightage than likes, and thus a post with more comments is more likely to get a higher rank.

`Decay`: is the measure of the creation of the edge. The older the edge, the lesser will be the value of decay and eventually the rank.

Nowadays, algorithms are much more complex and ranking is done using machine learning models which can take thousands of factors into consideration.

### Retweets

Retweets are one of our extended requirements. To implement this feature, we can simply create a new tweet with the user id of the user retweeting the original tweet and then modify the `type` enum and `content` property of the new tweet to link it with the original tweet.

For example, the `type` enum property can be of type tweet, similar to text, video, etc and `content` can be the id of the original tweet. Here the first row indicates the original tweet while the second row is how we can represent a retweet.

| id                  | userID              | type  | content                      | createdAt     |
| ------------------- | ------------------- | ----- | ---------------------------- | ------------- |
| ad34-291a-45f6-b36c | 7a2c-62c4-4dc8-b1bb | text  | Hey, this is my first tweet… | 1658905644054 |
| f064-49ad-9aa2-84a6 | 6aa2-2bc9-4331-879f | tweet | ad34-291a-45f6-b36c          | 1658906165427 |

This is a very basic implementation. To improve this we can create a separate table itself to store retweets.

### Search

Sometimes traditional DBMS are not performant enough, we need something which allows us to store, search, and analyze huge volumes of data quickly and in near real-time and give results within milliseconds. [Elasticsearch](https://www.elastic.co) can help us with this use case.

[Elasticsearch](https://www.elastic.co) is a distributed, free and open search and analytics engine for all types of data, including textual, numerical, geospatial, structured, and unstructured. It is built on top of [Apache Lucene](https://lucene.apache.org).

**How do we identify trending topics?**

Trending functionality will be based on top of the search functionality. We can cache the most frequently searched queries, hashtags, and topics in the last `N` seconds and update them every `M` seconds using some sort of batch job mechanism. Our ranking algorithm can also be applied to the trending topics to give them more weight and personalize them for the user.

### Notifications

Push notifications are an integral part of any social media platform. We can use a message queue or a message broker such as [Apache Kafka](https://kafka.apache.org) with the notification service to dispatch requests to [Firebase Cloud Messaging (FCM)](https://firebase.google.com/docs/cloud-messaging) or [Apple Push Notification Service (APNS)](https://developer.apple.com/documentation/usernotifications) which will handle the delivery of the push notifications to user devices.

_For more details, refer to the [WhatsApp](https://karanpratapsingh.com/courses/system-design/whatsapp#notifications) system design where we discuss push notifications in detail._

## Detailed design

It's time to discuss our design decisions in detail.

### Data Partitioning

To scale out our databases we will need to partition our data. Horizontal partitioning (aka [Sharding](https://karanpratapsingh.com/courses/system-design/sharding)) can be a good first step. We can use partitions schemes such as:

- Hash-Based Partitioning
- List-Based Partitioning
- Range Based Partitioning
- Composite Partitioning

The above approaches can still cause uneven data and load distribution, we can solve this using [Consistent hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing).

_For more details, refer to [Sharding](https://karanpratapsingh.com/courses/system-design/sharding) and [Consistent Hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing)._

### Mutual friends

For mutual friends, we can build a social graph for every user. Each node in the graph will represent a user and a directional edge will represent followers and followees. After that, we can traverse the followers of a user to find and suggest a mutual friend. This would require a graph database such as [Neo4j](https://neo4j.com) or [ArangoDB](https://www.arangodb.com).

This is a pretty simple algorithm, to improve our suggestion accuracy, we will need to incorporate a recommendation model which uses machine learning as part of our algorithm.

### Metrics and Analytics

Recording analytics and metrics is one of our extended requirements. As we will be using [Apache Kafka](https://kafka.apache.org) to publish all sorts of events, we can process these events and run analytics on the data using [Apache Spark](https://spark.apache.org) which is an open-source unified analytics engine for large-scale data processing.

### Caching

In a social media application, we have to be careful about using cache as our users expect the latest data. So, to prevent usage spikes from our resources we can cache the top 20% of the tweets.

To further improve efficiency we can add pagination to our system APIs. This decision will be helpful for users with limited network bandwidth as they won't have to retrieve old messages unless requested.

**Which cache eviction policy to use?**

We can use solutions like [Redis](https://redis.io) or [Memcached](https://memcached.org) and cache 20% of the daily traffic but what kind of cache eviction policy would best fit our needs?

[Least Recently Used (LRU)](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>) can be a good policy for our system. In this policy, we discard the least recently used key first.

**How to handle cache miss?**

Whenever there is a cache miss, our servers can hit the database directly and update the cache with the new entries.

_For more details, refer to [Caching](https://karanpratapsingh.com/courses/system-design/caching)._

### Media access and storage

As we know, most of our storage space will be used for storing media files such as images, videos, or other files. Our media service will be handling both access and storage of the user media files.

But where can we store files at scale? Well, [object storage](https://karanpratapsingh.com/courses/system-design/storage#object-storage) is what we're looking for. Object stores break data files up into pieces called objects. It then stores those objects in a single repository, which can be spread out across multiple networked systems. We can also use distributed file storage such as [HDFS](https://karanpratapsingh.com/courses/system-design/storage#hdfs) or [GlusterFS](https://www.gluster.org).

### Content Delivery Network (CDN)

[Content Delivery Network (CDN)](https://karanpratapsingh.com/courses/system-design/content-delivery-network) increases content availability and redundancy while reducing bandwidth costs. Generally, static files such as images, and videos are served from CDN. We can use services like [Amazon CloudFront](https://aws.amazon.com/cloudfront) or [Cloudflare CDN](https://www.cloudflare.com/cdn) for this use case.

## Identify and resolve bottlenecks

![twitter-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/twitter/twitter-advanced-design.png)

Let us identify and resolve bottlenecks such as single points of failure in our design:

- "What if one of our services crashes?"
- "How will we distribute our traffic between our components?"
- "How can we reduce the load on our database?"
- "How to improve the availability of our cache?"
- "How can we make our notification system more robust?"
- "How can we reduce media storage costs"?

To make our system more resilient we can do the following:

- Running multiple instances of each of our services.
- Introducing [load balancers](https://karanpratapsingh.com/courses/system-design/load-balancing) between clients, servers, databases, and cache servers.
- Using multiple read replicas for our databases.
- Multiple instances and replicas for our distributed cache.
- Exactly once delivery and message ordering is challenging in a distributed system, we can use a dedicated [message broker](https://karanpratapsingh.com/courses/system-design/message-brokers) such as [Apache Kafka](https://kafka.apache.org) or [NATS](https://nats.io) to make our notification system more robust.
- We can add media processing and compression capabilities to the media service to compress large files which will save a lot of storage space and reduce cost.

# Netflix

Let's design a [Netflix](https://netflix.com) like video streaming service, similar to services like [Amazon Prime Video](https://www.primevideo.com), [Disney Plus](https://www.disneyplus.com), [Hulu](https://www.hulu.com), [Youtube](https://youtube.com), [Vimeo](https://vimeo.com), etc.

## What is Netflix?

Netflix is a subscription-based streaming service that allows its members to watch TV shows and movies on an internet-connected device. It is available on platforms such as the Web, iOS, Android, TV, etc.

## Requirements

Our system should meet the following requirements:

### Functional requirements

- Users should be able to stream and share videos.
- The content team (or users in YouTube's case) should be able to upload new videos (movies, tv shows episodes, and other content).
- Users should be able to search for videos using titles or tags.
- Users should be able to comment on a video similar to YouTube.

### Non-functional requirements

- High availability with minimal latency.
- High reliability, no uploads should be lost.
- The system should be scalable and efficient.

### Extended requirements

- Certain content should be [geo-blocked](https://en.wikipedia.org/wiki/Geo-blocking).
- Resume video playback from the point user left off.
- Record metrics and analytics of videos.

## Estimation and Constraints

Let's start with the estimation and constraints.

_Note: Make sure to check any scale or traffic-related assumptions with your interviewer._

### Traffic

This will be a read-heavy system, let us assume we have 1 billion total users with 200 million daily active users (DAU), and on average each user watches 5 videos a day. This gives us 1 billion videos watched per day.

$$
200 \space million \times 5 \space videos = 1 \space billion/day
$$

Assuming a `200:1` read/write ratio, about 5 million videos will be uploaded every day.

$$
\frac{1}{200} \times 1 \space billion = 5 \space million/day
$$

**What would be Requests Per Second (RPS) for our system?**

1 billion requests per day translate into 12K requests per second.

$$
\frac{1 \space billion}{(24 \space hrs \times 3600 \space seconds)} = \sim 12K \space requests/second
$$

### Storage

If we assume each video is 100 MB on average, we will require about 500 TB of storage every day.

$$
5 \space million \times 100 \space MB = 500 \space TB/day
$$

And for 10 years, we will require an astounding 1,825 PB of storage.

$$
500 \space TB \times 365 \space days \times 10 \space years = \sim 1,825 \space PB
$$

### Bandwidth

As our system is handling 500 TB of ingress every day, we will require a minimum bandwidth of around 5.8 GB per second.

$$
\frac{500 \space TB}{(24 \space hrs \times 3600 \space seconds)} = \sim 5.8 \space GB/second
$$

### High-level estimate

Here is our high-level estimate:

| Type                      | Estimate    |
| ------------------------- | ----------- |
| Daily active users (DAU)  | 200 million |
| Requests per second (RPS) | 12K/s       |
| Storage (per day)         | ~500 TB     |
| Storage (10 years)        | ~1,825 PB   |
| Bandwidth                 | ~5.8 GB/s   |

## Data model design

This is the general data model which reflects our requirements.

![netflix-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/netflix/netflix-datamodel.png)

We have the following tables:

**users**

This table will contain a user's information such as `name`, `email`, `dob`, and other details.

**videos**

As the name suggests, this table will store videos and their properties such as `title`, `streamURL`, `tags`, etc. We will also store the corresponding `userID`.

**tags**

This table will simply store tags associated with a video.

**views**

This table helps us to store all the views received on a video.

**comments**

This table stores all the comments received on a video (like YouTube).

### What kind of database should we use?

While our data model seems quite relational, we don't necessarily need to store everything in a single database, as this can limit our scalability and quickly become a bottleneck.

We will split the data between different services each having ownership over a particular table. Then we can use a relational database such as [PostgreSQL](https://www.postgresql.org) or a distributed NoSQL database such as [Apache Cassandra](https://cassandra.apache.org/_/index.html) for our use case.

## API design

Let us do a basic API design for our services:

### Upload a video

Given a byte stream, this API enables video to be uploaded to our service.

```tsx
uploadVideo(title: string, description: string, data: Stream<byte>, tags?: string[]): boolean
```

**Parameters**

Title (`string`): Title of the new video.

Description (`string`): Description of the new video.

Data (`byte[]`): Byte stream of the video data.

Tags (`string[]`): Tags for the video _(optional)_.

**Returns**

Result (`boolean`): Represents whether the operation was successful or not.

### Streaming a video

This API allows our users to stream a video with the preferred codec and resolution.

```tsx
streamVideo(videoID: UUID, codec: Enum<string>, resolution: Tuple<int>, offset?: int): VideoStream
```

**Parameters**

Video ID (`UUID`): ID of the video that needs to be streamed.

Codec (`Enum<string>`): Required [codec](https://en.wikipedia.org/wiki/Video_codec) of the requested video, such as `h.265`, `h.264`, `VP9`, etc.

Resolution (`Tuple<int>`): [Resolution](https://en.wikipedia.org/wiki/Display_resolution) of the requested video.

Offset (`int`): Offset of the video stream in seconds to stream data from any point in the video _(optional)_.

**Returns**

Stream (`VideoStream`): Data stream of the requested video.

### Search for a video

This API will enable our users to search for a video based on its title or tags.

```tsx
searchVideo(query: string, nextPage?: string): Video[]
```

**Parameters**

Query (`string`): Search query from the user.

Next Page (`string`): Token for the next page, this can be used for pagination _(optional)_.

**Returns**

Videos (`Video[]`): All the videos available for a particular search query.

### Add a comment

This API will allow our users to post a comment on a video (like YouTube).

```tsx
comment(videoID: UUID, comment: string): boolean
```

**Parameters**

VideoID (`UUID`): ID of the video user wants to comment on.

Comment (`string`): The text content of the comment.

**Returns**

Result (`boolean`): Represents whether the operation was successful or not.

## High-level design

Now let us do a high-level design of our system.

### Architecture

We will be using [microservices architecture](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices) since it will make it easier to horizontally scale and decouple our services. Each service will have ownership of its own data model. Let's try to divide our system into some core services.

**User Service**

This service handles user-related concerns such as authentication and user information.

**Stream Service**

The stream service will handle video streaming-related functionality.

**Search Service**

The service is responsible for handling search-related functionality. It will be discussed in detail separately.

**Media service**

This service will handle the video uploads and processing. It will be discussed in detail separately.

**Analytics Service**

This service will be used for metrics and analytics use cases.

**What about inter-service communication and service discovery?**

Since our architecture is microservices-based, services will be communicating with each other as well. Generally, REST or HTTP performs well but we can further improve the performance using [gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#grpc) which is more lightweight and efficient.

[Service discovery](https://karanpratapsingh.com/courses/system-design/service-discovery) is another thing we will have to take into account. We can also use a service mesh that enables managed, observable, and secure communication between individual services.

_Note: Learn more about [REST, GraphQL, gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc) and how they compare with each other._

### Video processing

![video-processing-pipeline](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/netflix/video-processing-pipeline.png)

There are so many variables in play when it comes to processing a video. For example, an average data size of two-hour raw 8K footage from a high-end camera can easily be up to 4 TB, thus we need to have some kind of processing to reduce both storage and delivery costs.

Here's how we can process videos once they're uploaded by the content team (or users in YouTube's case) and are queued for processing in our [message queue](https://karanpratapsingh.com/courses/system-design/message-queues).

Let's discuss how this works:

- **File Chunker**

![file-chunking](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/netflix/file-chunking.png)

This is the first step of our processing pipeline. File chunking is the process of splitting a file into smaller pieces called chunks. It can help us eliminate duplicate copies of repeating data on storage, and reduces the amount of data sent over the network by only selecting changed chunks.

Usually, a video file can be split into equal size chunks based on timestamps but Netflix instead splits chunks based on scenes. This slight variation becomes a huge factor for a better user experience since whenever the client requests a chunk from the server, there is a lower chance of interruption as a complete scene will be retrieved.

- **Content Filter**

This step checks if the video adheres to the content policy of the platform. This can be pre-approved as in the case of Netflix according to [content rating](https://en.wikipedia.org/wiki/Motion_picture_content_rating_system) of the media or can be strictly enforced like by YouTube.

This entire process is done by a machine learning model which performs copyright, piracy, and NSFW checks. If issues are found, we can push the task to a [dead-letter queue (DLQ)](https://karanpratapsingh.com/courses/system-design/message-queues#dead-letter-queues) and someone from the moderation team can do further inspection.

- **Transcoder**

[Transcoding](https://en.wikipedia.org/wiki/Transcoding) is a process in which the original data is decoded to an intermediate uncompressed format, which is then encoded into the target format. This process uses different [codecs](https://en.wikipedia.org/wiki/Video_codec) to perform bitrate adjustment, image downsampling, or re-encoding the media.

This results in a smaller size file and a much more optimized format for the target devices. Standalone solutions such as [FFmpeg](https://ffmpeg.org) or cloud-based solutions like [AWS Elemental MediaConvert](https://aws.amazon.com/mediaconvert) can be used to implement this step of the pipeline.

- **Quality Conversion**

This is the last step of the processing pipeline and as the name suggests, this step handles the conversion of the transcoded media from the previous step into different resolutions such as 4K, 1440p, 1080p, 720p, etc.

It allows us to fetch the desired quality of the video as per the user's request, and once the media file finishes processing, it gets uploaded to a distributed file storage such as [HDFS](https://karanpratapsingh.com/courses/system-design/storage#hdfs), [GlusterFS](https://www.gluster.org), or an [object storage](https://karanpratapsingh.com/courses/system-design/storage#object-storage) such as [Amazon S3](https://aws.amazon.com/s3) for later retrieval during streaming.

_Note: We can add additional steps such as subtitles and thumbnails generation as part of our pipeline._

**Why are we using a message queue?**

Processing videos as a long-running task and using a [message queue](https://karanpratapsingh.com/courses/system-design/message-queues) makes much more sense. It also decouples our video processing pipeline from the upload functionality. We can use something like [Amazon SQS](https://aws.amazon.com/sqs) or [RabbitMQ](https://www.rabbitmq.com) to support this.

### Video streaming

Video streaming is a challenging task from both the client and server perspectives. Moreover, internet connection speeds vary quite a lot between different users. To make sure users don't re-fetch the same content, we can use a [Content Delivery Network (CDN)](https://karanpratapsingh.com/courses/system-design/content-delivery-network).

Netflix takes this a step further with its [Open Connect](https://openconnect.netflix.com) program. In this approach, they partner with thousands of Internet Service Providers (ISPs) to localize their traffic and deliver their content more efficiently.

**What is the difference between Netflix's Open Connect and a traditional Content Delivery Network (CDN)?**

Netflix Open Connect is a purpose-built [Content Delivery Network (CDN)](https://karanpratapsingh.com/courses/system-design/content-delivery-network) responsible for serving Netflix's video traffic. Around 95% of the traffic globally is delivered via direct connections between Open Connect and the ISPs their customers use to access the internet.

Currently, they have Open Connect Appliances (OCAs) in over 1000 separate locations around the world. In case of issues, Open Connect Appliances (OCAs) can failover, and the traffic can be re-routed to Netflix servers.

Additionally, we can use [Adaptive bitrate streaming](https://en.wikipedia.org/wiki/Adaptive_bitrate_streaming) protocols such as [HTTP Live Streaming (HLS)](https://en.wikipedia.org/wiki/HTTP_Live_Streaming) which is designed for reliability and it dynamically adapts to network conditions by optimizing playback for the available speed of the connections.

Lastly, for playing the video from where the user left off (part of our extended requirements), we can simply use the `offset` property we stored in the `views` table to retrieve the scene chunk at that particular timestamp and resume the playback for the user.

### Searching

Sometimes traditional DBMS are not performant enough, we need something which allows us to store, search, and analyze huge volumes of data quickly and in near real-time and give results within milliseconds. [Elasticsearch](https://www.elastic.co) can help us with this use case.

[Elasticsearch](https://www.elastic.co) is a distributed, free and open search and analytics engine for all types of data, including textual, numerical, geospatial, structured, and unstructured. It is built on top of [Apache Lucene](https://lucene.apache.org).

**How do we identify trending content?**

Trending functionality will be based on top of the search functionality. We can cache the most frequently searched queries in the last `N` seconds and update them every `M` seconds using some sort of batch job mechanism.

### Sharing

Sharing content is an important part of any platform, for this, we can have some sort of URL shortener service in place that can generate short URLs for the users to share.

_For more details, refer to the [URL Shortener](https://karanpratapsingh.com/courses/system-design/url-shortener) system design._

## Detailed design

It's time to discuss our design decisions in detail.

### Data Partitioning

To scale out our databases we will need to partition our data. Horizontal partitioning (aka [Sharding](https://karanpratapsingh.com/courses/system-design/sharding)) can be a good first step. We can use partitions schemes such as:

- Hash-Based Partitioning
- List-Based Partitioning
- Range Based Partitioning
- Composite Partitioning

The above approaches can still cause uneven data and load distribution, we can solve this using [Consistent hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing).

_For more details, refer to [Sharding](https://karanpratapsingh.com/courses/system-design/sharding) and [Consistent Hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing)._

### Geo-blocking

Platforms like Netflix and YouTube use [Geo-blocking](https://en.wikipedia.org/wiki/Geo-blocking) to restrict content in certain geographical areas or countries. This is primarily done due to legal distribution laws that Netflix has to adhere to when they make a deal with the production and distribution companies. In the case of YouTube, this will be controlled by the user during the publishing of the content.

We can determine the user's location either using their [IP](https://karanpratapsingh.com/courses/system-design/ip) or region settings in their profile then use services like [Amazon CloudFront](https://aws.amazon.com/cloudfront) which supports a geographic restrictions feature or a [geolocation routing policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-geo.html) with [Amazon Route53](https://aws.amazon.com/route53) to restrict the content and re-route the user to an error page if the content is not available in that particular region or country.

### Recommendations

Netflix uses a machine learning model which uses the user's viewing history to predict what the user might like to watch next, an algorithm like [Collaborative Filtering](https://en.wikipedia.org/wiki/Collaborative_filtering) can be used.

However, Netflix (like YouTube) uses its own algorithm called Netflix Recommendation Engine which can track several data points such as:

- User profile information like age, gender, and location.
- Browsing and scrolling behavior of the user.
- Time and date a user watched a title.
- The device which was used to stream the content.
- The number of searches and what terms were searched.

_For more detail, refer to [Netflix recommendation research](https://research.netflix.com/research-area/recommendations)._

### Metrics and Analytics

Recording analytics and metrics is one of our extended requirements. We can capture the data from different services and run analytics on the data using [Apache Spark](https://spark.apache.org) which is an open-source unified analytics engine for large-scale data processing. Additionally, we can store critical metadata in the views table to increase data points within our data.

### Caching

In a streaming platform, caching is important. We have to be able to cache as much static media content as possible to improve user experience. We can use solutions like [Redis](https://redis.io) or [Memcached](https://memcached.org) but what kind of cache eviction policy would best fit our needs?

**Which cache eviction policy to use?**

[Least Recently Used (LRU)](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>) can be a good policy for our system. In this policy, we discard the least recently used key first.

**How to handle cache miss?**

Whenever there is a cache miss, our servers can hit the database directly and update the cache with the new entries.

_For more details, refer to [Caching](https://karanpratapsingh.com/courses/system-design/caching)._

### Media streaming and storage

As most of our storage space will be used for storing media files such as thumbnails and videos. Per our discussion earlier, the media service will be handling both the upload and processing of media files.

We will use distributed file storage such as [HDFS](https://karanpratapsingh.com/courses/system-design/storage#hdfs), [GlusterFS](https://www.gluster.org), or an [object storage](https://karanpratapsingh.com/courses/system-design/storage#object-storage) such as [Amazon S3](https://aws.amazon.com/s3) for storage and streaming of the content.

### Content Delivery Network (CDN)

[Content Delivery Network (CDN)](https://karanpratapsingh.com/courses/system-design/content-delivery-network) increases content availability and redundancy while reducing bandwidth costs. Generally, static files such as images, and videos are served from CDN. We can use services like [Amazon CloudFront](https://aws.amazon.com/cloudfront) or [Cloudflare CDN](https://www.cloudflare.com/cdn) for this use case.

## Identify and resolve bottlenecks

![netflix-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/netflix/netflix-advanced-design.png)

Let us identify and resolve bottlenecks such as single points of failure in our design:

- "What if one of our services crashes?"
- "How will we distribute our traffic between our components?"
- "How can we reduce the load on our database?"
- "How to improve the availability of our cache?"

To make our system more resilient we can do the following:

- Running multiple instances of each of our services.
- Introducing [load balancers](https://karanpratapsingh.com/courses/system-design/load-balancing) between clients, servers, databases, and cache servers.
- Using multiple read replicas for our databases.
- Multiple instances and replicas for our distributed cache.

# Uber

Let's design an [Uber](https://uber.com) like ride-hailing service, similar to services like [Lyft](https://www.lyft.com), [OLA Cabs](https://www.olacabs.com), etc.

## What is Uber?

Uber is a mobility service provider, allowing users to book rides and a driver to transport them in a way similar to a taxi. It is available on the web and mobile platforms such as Android and iOS.

## Requirements

Our system should meet the following requirements:

### Functional requirements

We will design our system for two types of users: Customers and Drivers.

**Customers**

- Customers should be able to see all the cabs in the vicinity with an ETA and pricing information.
- Customers should be able to book a cab to a destination.
- Customers should be able to see the location of the driver.

**Drivers**

- Drivers should be able to accept or deny the customer-requested ride.
- Once a driver accepts the ride, they should see the pickup location of the customer.
- Drivers should be able to mark the trip as complete on reaching the destination.

### Non-functional requirements

- High reliability.
- High availability with minimal latency.
- The system should be scalable and efficient.

### Extended requirements

- Customers can rate the trip after it's completed.
- Payment processing.
- Metrics and analytics.

## Estimation and Constraints

Let's start with the estimation and constraints.

_Note: Make sure to check any scale or traffic-related assumptions with your interviewer._

### Traffic

Let us assume we have 100 million daily active users (DAU) with 1 million drivers and on average our platform enables 10 million rides daily.

If on average each user performs 10 actions (such as request a check available rides, fares, book rides, etc.) we will have to handle 1 billion requests daily.

$$
100 \space million \times 10 \space actions = 1 \space billion/day
$$

**What would be Requests Per Second (RPS) for our system?**

1 billion requests per day translate into 12K requests per second.

$$
\frac{1 \space billion}{(24 \space hrs \times 3600 \space seconds)} = \sim 12K \space requests/second
$$

### Storage

If we assume each message on average is 400 bytes, we will require about 400 GB of database storage every day.

$$
1 \space billion \times 400 \space bytes = \sim 400 \space GB/day
$$

And for 10 years, we will require about 1.4 PB of storage.

$$
400 \space GB \times 10 \space years \times 365 \space days = \sim 1.4 \space PB
$$

### Bandwidth

As our system is handling 400 GB of ingress every day, we will require a minimum bandwidth of around 5 MB per second.

$$
\frac{400 \space GB}{(24 \space hrs \times 3600 \space seconds)} = \sim 5 \space MB/second
$$

### High-level estimate

Here is our high-level estimate:

| Type                      | Estimate    |
| ------------------------- | ----------- |
| Daily active users (DAU)  | 100 million |
| Requests per second (RPS) | 12K/s       |
| Storage (per day)         | ~400 GB     |
| Storage (10 years)        | ~1.4 PB     |
| Bandwidth                 | ~5 MB/s     |

## Data model design

This is the general data model which reflects our requirements.

![uber-datamodel](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/uber/uber-datamodel.png)

We have the following tables:

**customers**

This table will contain a customer's information such as `name`, `email`, and other details.

**drivers**

This table will contain a driver's information such as `name`, `email`, `dob` and other details.

**trips**

This table represents the trip taken by the customer and stores data such as `source`, `destination`, and `status` of the trip.

**cabs**

This table stores data such as the registration number, and type (like Uber Go, Uber XL, etc.) of the cab that the driver will be driving.

**ratings**

As the name suggests, this table stores the `rating` and `feedback` for the trip.

**payments**

The payments table contains the payment-related data with the corresponding `tripID`.

### What kind of database should we use?

While our data model seems quite relational, we don't necessarily need to store everything in a single database, as this can limit our scalability and quickly become a bottleneck.

We will split the data between different services each having ownership over a particular table. Then we can use a relational database such as [PostgreSQL](https://www.postgresql.org) or a distributed NoSQL database such as [Apache Cassandra](https://cassandra.apache.org/_/index.html) for our use case.

## API design

Let us do a basic API design for our services:

### Request a Ride

Through this API, customers will be able to request a ride.

```tsx
requestRide(customerID: UUID, source: Tuple<float>, destination: Tuple<float>, cabType: Enum<string>, paymentMethod: Enum<string>): Ride
```

**Parameters**

Customer ID (`UUID`): ID of the customer.

Source (`Tuple<float>`): Tuple containing the latitude and longitude of the trip's starting location.

Destination (`Tuple<float>`): Tuple containing the latitude and longitude of the trip's destination.

**Returns**

Result (`Ride`): Associated ride information of the trip.

### Cancel the Ride

This API will allow customers to cancel the ride.

```tsx
cancelRide(customerID: UUID, reason?: string): boolean
```

**Parameters**

Customer ID (`UUID`): ID of the customer.

Reason (`string`): Reason for canceling the ride _(optional)_.

**Returns**

Result (`boolean`): Represents whether the operation was successful or not.

### Accept or Deny the Ride

This API will allow the driver to accept or deny the trip.

```tsx
acceptRide(driverID: UUID, rideID: UUID): boolean
denyRide(driverID: UUID, rideID: UUID): boolean
```

**Parameters**

Driver ID (`UUID`): ID of the driver.

Ride ID (`UUID`): ID of the customer requested ride.

**Returns**

Result (`boolean`): Represents whether the operation was successful or not.

### Start or End the Trip

Using this API, a driver will be able to start and end the trip.

```tsx
startTrip(driverID: UUID, tripID: UUID): boolean
endTrip(driverID: UUID, tripID: UUID): boolean
```

**Parameters**

Driver ID (`UUID`): ID of the driver.

Trip ID (`UUID`): ID of the requested trip.

**Returns**

Result (`boolean`): Represents whether the operation was successful or not.

### Rate the Trip

This API will enable customers to rate the trip.

```tsx
rateTrip(customerID: UUID, tripID: UUID, rating: int, feedback?: string): boolean
```

**Parameters**

Customer ID (`UUID`): ID of the customer.

Trip ID (`UUID`): ID of the completed trip.

Rating (`int`): Rating of the trip.

Feedback (`string`): Feedback about the trip by the customer _(optional)_.

**Returns**

Result (`boolean`): Represents whether the operation was successful or not.

## High-level design

Now let us do a high-level design of our system.

### Architecture

We will be using [microservices architecture](https://karanpratapsingh.com/courses/system-design/monoliths-microservices#microservices) since it will make it easier to horizontally scale and decouple our services. Each service will have ownership of its own data model. Let's try to divide our system into some core services.

**Customer Service**

This service handles customer-related concerns such as authentication and customer information.

**Driver Service**

This service handles driver-related concerns such as authentication and driver information.

**Ride Service**

This service will be responsible for ride matching and quadtree aggregation. It will be discussed in detail separately.

**Trip Service**

This service handles trip-related functionality in our system.

**Payment Service**

This service will be responsible for handling payments in our system.

**Notification Service**

This service will simply send push notifications to the users. It will be discussed in detail separately.

**Analytics Service**

This service will be used for metrics and analytics use cases.

**What about inter-service communication and service discovery?**

Since our architecture is microservices-based, services will be communicating with each other as well. Generally, REST or HTTP performs well but we can further improve the performance using [gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc#grpc) which is more lightweight and efficient.

[Service discovery](https://karanpratapsingh.com/courses/system-design/service-discovery) is another thing we will have to take into account. We can also use a service mesh that enables managed, observable, and secure communication between individual services.

_Note: Learn more about [REST, GraphQL, gRPC](https://karanpratapsingh.com/courses/system-design/rest-graphql-grpc) and how they compare with each other._

### How is the service expected to work?

Here's how our service is expected to work:

![uber-working](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/uber/uber-working.png)

1. Customer requests a ride by specifying the source, destination, cab type, payment method, etc.
2. Ride service registers this request, finds nearby drivers, and calculates the estimated time of arrival (ETA).
3. The request is then broadcasted to the nearby drivers for them to accept or deny.
4. If the driver accepts, the customer is notified about the live location of the driver with the estimated time of arrival (ETA) while they wait for pickup.
5. The customer is picked up and the driver can start the trip.
6. Once the destination is reached, the driver will mark the ride as complete and collect payment.
7. After the payment is complete, the customer can leave a rating and feedback for the trip if they like.

### Location Tracking

How do we efficiently send and receive live location data from the client (customers and drivers) to our backend? We have two different options:

**Pull model**

The client can periodically send an HTTP request to servers to report its current location and receive ETA and pricing information. This can be achieved via something like [Long polling](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#long-polling).

**Push model**

The client opens a long-lived connection with the server and once new data is available it will be pushed to the client. We can use [WebSockets](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#websockets) or [Server-Sent Events (SSE)](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#server-sent-events-sse) for this.

The pull model approach is not scalable as it will create unnecessary request overhead on our servers and most of the time the response will be empty, thus wasting our resources. To minimize latency, using the push model with [WebSockets](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#websockets) is a better choice because then we can push data to the client once it's available without any delay, given that the connection is open with the client. Also, WebSockets provide full-duplex communication, unlike [Server-Sent Events (SSE)](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events#server-sent-events-sse) which are only unidirectional.

Additionally, the client application should have some sort of background job mechanism to ping GPS location while the application is in the background.

_Note: Learn more about [Long polling, WebSockets, Server-Sent Events (SSE)](https://karanpratapsingh.com/courses/system-design/long-polling-websockets-server-sent-events)._

### Ride Matching

We need a way to efficiently store and query nearby drivers. Let's explore different solutions we can incorporate into our design.

**SQL**

We already have access to the latitude and longitude of our customers, and with databases like [PostgreSQL](https://www.postgresql.org) and [MySQL](https://www.mysql.com) we can perform a query to find nearby driver locations given a latitude and longitude (X, Y) within a radius (R).

```sql
SELECT * FROM locations WHERE lat BETWEEN X-R AND X+R AND long BETWEEN Y-R AND Y+R
```

However, this is not scalable, and performing this query on large datasets will be quite slow.

**Geohashing**

[Geohashing](https://karanpratapsingh.com/courses/system-design/geohashing-and-quadtrees#geohashing) is a [geocoding](https://en.wikipedia.org/wiki/Address_geocoding) method used to encode geographic coordinates such as latitude and longitude into short alphanumeric strings. It was created by [Gustavo Niemeyer](https://twitter.com/gniemeyer) in 2008.

Geohash is a hierarchical spatial index that uses Base-32 alphabet encoding, the first character in a geohash identifies the initial location as one of the 32 cells. This cell will also contain 32 cells. This means that to represent a point, the world is recursively divided into smaller and smaller cells with each additional bit until the desired precision is attained. The precision factor also determines the size of the cell.

![geohashing](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/geohashing.png)

For example, San Francisco with coordinates `37.7564, -122.4016` can be represented in geohash as `9q8yy9mf`.

Now, using the customer's geohash we can determine the nearest available driver by simply comparing it with the driver's geohash. For better performance, we will index and store the geohash of the driver in memory for faster retrieval.

**Quadtrees**

A [Quadtree](https://karanpratapsingh.com/courses/system-design/geohashing-and-quadtrees#quadtrees) is a tree data structure in which each internal node has exactly four children. They are often used to partition a two-dimensional space by recursively subdividing it into four quadrants or regions. Each child or leaf node stores spatial information. Quadtrees are the two-dimensional analog of [Octrees](https://en.wikipedia.org/wiki/Octree) which are used to partition three-dimensional space.

![quadtree](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/quadtree.png)

Quadtrees enable us to search points within a two-dimensional range efficiently, where those points are defined as latitude/longitude coordinates or as cartesian (x, y) coordinates.

We can save further computation by only subdividing a node after a certain threshold.

![quadtree-subdivision](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-IV/geohashing-and-quadtrees/quadtree-subdivision.png)

[Quadtree](https://karanpratapsingh.com/courses/system-design/geohashing-and-quadtrees#quadtrees) seems perfect for our use case, we can update the Quadtree every time we receive a new location update from the driver. To reduce the load on the quadtree servers we can use an in-memory datastore such as [Redis](https://redis.io) to cache the latest updates. And with the application of mapping algorithms such as the [Hilbert curve](https://en.wikipedia.org/wiki/Hilbert_curve), we can perform efficient range queries to find nearby drivers for the customer.

**What about race conditions?**

Race conditions can easily occur when a large number of customers will be requesting rides simultaneously. To avoid this, we can wrap our ride matching logic in a [Mutex](<https://en.wikipedia.org/wiki/Lock_(computer_science)>) to avoid any race conditions. Furthermore, every action should be transactional in nature.

_For more details, refer to [Transactions](https://karanpratapsingh.com/courses/system-design/transactions) and [Distributed Transactions](https://karanpratapsingh.com/courses/system-design/distributed-transactions)._

**How to find the best drivers nearby?**

Once we have a list of nearby drivers from the Quadtree servers, we can perform some sort of ranking based on parameters like average ratings, relevance, past customer feedback, etc. This will allow us to broadcast notifications to the best available drivers first.

**Dealing with high demand**

In cases of high demand, we can use the concept of Surge Pricing. Surge pricing is a dynamic pricing method where prices are temporarily increased as a reaction to increased demand and mostly limited supply. This surge price can be added to the base price of the trip.

_For more details, learn how [surge pricing works](https://www.uber.com/us/en/drive/driver-app/how-surge-works) with Uber._

### Payments

Handling payments at scale is challenging, to simplify our system we can use a third-party payment processor like [Stripe](https://stripe.com) or [PayPal](https://www.paypal.com). Once the payment is complete, the payment processor will redirect the user back to our application and we can set up a [webhook](https://en.wikipedia.org/wiki/Webhook) to capture all the payment-related data.

### Notifications

Push notifications will be an integral part of our platform. We can use a message queue or a message broker such as [Apache Kafka](https://kafka.apache.org) with the notification service to dispatch requests to [Firebase Cloud Messaging (FCM)](https://firebase.google.com/docs/cloud-messaging) or [Apple Push Notification Service (APNS)](https://developer.apple.com/documentation/usernotifications) which will handle the delivery of the push notifications to user devices.

_For more details, refer to the [WhatsApp](https://karanpratapsingh.com/courses/system-design/whatsapp#notifications) system design where we discuss push notifications in detail._

## Detailed design

It's time to discuss our design decisions in detail.

### Data Partitioning

To scale out our databases we will need to partition our data. Horizontal partitioning (aka [Sharding](https://karanpratapsingh.com/courses/system-design/sharding)) can be a good first step. We can shard our database either based on existing [partition schemes](https://karanpratapsingh.com/courses/system-design/sharding#partitioning-criteria) or regions. If we divide the locations into regions using let's say zip codes, we can effectively store all the data in a given region on a fixed node. But this can still cause uneven data and load distribution, we can solve this using [Consistent hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing).

_For more details, refer to [Sharding](https://karanpratapsingh.com/courses/system-design/sharding) and [Consistent Hashing](https://karanpratapsingh.com/courses/system-design/consistent-hashing)._

### Metrics and Analytics

Recording analytics and metrics is one of our extended requirements. We can capture the data from different services and run analytics on the data using [Apache Spark](https://spark.apache.org) which is an open-source unified analytics engine for large-scale data processing. Additionally, we can store critical metadata in the views table to increase data points within our data.

### Caching

In a location services-based platform, caching is important. We have to be able to cache the recent locations of the customers and drivers for fast retrieval. We can use solutions like [Redis](https://redis.io) or [Memcached](https://memcached.org) but what kind of cache eviction policy would best fit our needs?

**Which cache eviction policy to use?**

[Least Recently Used (LRU)](<https://en.wikipedia.org/wiki/Cache_replacement_policies#Least_recently_used_(LRU)>) can be a good policy for our system. In this policy, we discard the least recently used key first.

**How to handle cache miss?**

Whenever there is a cache miss, our servers can hit the database directly and update the cache with the new entries.

_For more details, refer to [Caching](https://karanpratapsingh.com/courses/system-design/caching)._

## Identify and resolve bottlenecks

![uber-advanced-design](https://raw.githubusercontent.com/karanpratapsingh/portfolio/master/public/static/courses/system-design/chapter-V/uber/uber-advanced-design.png)

Let us identify and resolve bottlenecks such as single points of failure in our design:

- "What if one of our services crashes?"
- "How will we distribute our traffic between our components?"
- "How can we reduce the load on our database?"
- "How to improve the availability of our cache?"
- "How can we make our notification system more robust?"

To make our system more resilient we can do the following:

- Running multiple instances of each of our services.
- Introducing [load balancers](https://karanpratapsingh.com/courses/system-design/load-balancing) between clients, servers, databases, and cache servers.
- Using multiple read replicas for our databases.
- Multiple instances and replicas for our distributed cache.
- Exactly once delivery and message ordering is challenging in a distributed system, we can use a dedicated [message broker](https://karanpratapsingh.com/courses/system-design/message-brokers) such as [Apache Kafka](https://kafka.apache.org) or [NATS](https://nats.io) to make our notification system more robust.

# Back-of-the-Envelope Estimation

> **Why it matters in interviews:** Interviewers want to see that you can make quick, defensible order-of-magnitude calculations instead of guessing blindly. You will do this in *every* design question, so learn the numbers by heart.

A "back-of-the-envelope" estimate is a rough calculation used to sanity-check a design before building it. We estimate **traffic (QPS/requests)**, **storage**, **bandwidth**, **cache size**, and **server count**, and then we sanity-check our numbers.

## The three tables you must memorize

### 1. Powers of Two (byte sizes)

Roughly: 2^10 = 1,024 (K), 2^20 = 1,048,576 (M), 2^30 (GB), 2^40 (TB), 2^50 (PB), 2^60 (EB).

| Power | Approximate value | Bytes |
|-------|-------------------|-------|
| 2^10 | 1 Thousand | 1 KB |
| 2^20 | 1 Million | 1 MB |
| 2^30 | 1 Billion | 1 GB |
| 2^40 | 1 Trillion | 1 TB |
| 2^50 | 1 Quadrillion | 1 PB |

### 2. Latency numbers every programmer should know (2018/2021 link)

Use these to reason about bottlenecks. They are more important than most people think.

| Operation | Time | Note |
|-----------|-------|------|
| L1 cache reference | ~1 ns | |
| L2 cache reference | ~4 ns | |
| Main memory (RAM) reference | ~100 ns | |
| SSD random read | ~150 us | |
| Read 1 MB sequentially from memory | ~250 us | |
| Round trip within same datacenter | ~500 us | |
| Send 1 MB over 1 Gbps network | ~10 ms | |
| SSD sequential read | ~1 ms | |
| Rotational disk (HDD) seek | ~10 ms | |
| Network round trip within same region | ~1-30 ms | |
| Network round trip cross-region / cross-continent | ~100-150 ms | |

**Memory is ~1000x faster than disk — this is the entire reason we cache.**

### 3. Availability numbers (9's)

| Availability | Downtime / year |
|-------------|-----------------|
| 99% (two nines) | ~3.65 days |
| 99.9% (three nines) | ~8.77 hours |
| 99.99% (four nines) | ~52.6 minutes |
| 99.999% (five nines) | ~5.26 minutes |
| 99.9999% (six nines) | ~31.6 seconds |

## The standard formula set

```
Requests per second (RPS)  = daily active users (DAU) x requests per user per day / 86400
Peak RPS                   = RPS x peak factor (usually 2-5x)
Read:Write ratio          = split reads vs writes (e.g., 90/10)
Storage per day            = writes per day x avg object size
Storage over N years       = storage per day x 365 x N   (multiply by 1.3 for replication/overhead)
Bandwidth                  = QPS x request size (inbound + outbound separately)
Cache size                 = Caching percentage x aggregate size of unique keys  (only of some days worth of hot data)
Number of servers          = RPS / (throughput per server)  ; or = Peak RPS / (RPS a single box can handle)
```

## Worked example: Design Twitter-size app

Assume 500M DAU (daily active users), each tweets 2 posts/day, and reads 10x more than writes.

```
DAU                           = 500 million
Tweets per day                = 500M x 2    = 1B posts/day
Write QPS                     = 1B / 86,400 ~= 11.5k/sec
Peak write QPS                = 11.5k * 3   ~= 35k/sec
Reads (10:1)                  = 115k/sec avg, ~350k peak
Storage per tweet (+media ref)= ~1 KB text + media pointer
New data per day              = 1B x 1 KB = 1 TB/day
New data per year             = 1 TB * 365 * 1.5 (replication) ~= 550 TB/year
Level caching                = 20% hot users = 100M users x 1 KB x 50 tweets cached = 5 TB
```

## Delivering half of system design is estimates — deliver them as a table

Present the numbers like this (keeps you crisp and fast):

| Parameter | Estimate | Basis |
|-----------|----------|-------|
| Active users | 500M | Given in requirements |
| Avg write QPS | 11.5K | 1B posts/86 400s |
| Peak write QPS | 27K | 3x avg |
| Read QPS | 115K | 1:10 read/write |
| Storage / day | 1TB | 1.5x for replication |
| Cache (hot feed) | ~7 TB | 250 templates of 28 bytes |

Then **write it on the board** — interviewers love a clean estimation block.

## Common estimation mistakes

- Forgetting time unit (QPS is per second, not per day).
- Not multiplying peak-vs-average.
- Not considering replication overhead on storage.
- Mixing up MB vs TB.
- Underestimating reads: most social apps have high read:write ratio.

> **Related diagram:** [`diagrams/back-of-the-envelope.excalidraw`](diagrams/back-of-the-envelope.excalidraw) (see the Diagram Index at the end of this course). Every case study below uses this estimation block format.

# Unique ID Generation

> **When used:** Distributed systems cannot rely on an auto-increment `id` in a single DB — that becomes a bottleneck and a single point of failure. Every design needs a way to mint globally-unique IDs that also carry meaning (order, shard, timestamp).

## Properties a good distributed ID should have

- **Unique** across the whole cluster (no coordination on the write path).
- **Sortable / roughly time-ordered** (insertion order ~ ID order) — great for pagination keys, feeds, and B-trees.
- **Numerical** (compact, index-friendly, easy to page).
- **High throughput** — minted at very low latency.

## Options compared

| Option | Pros | Cons | Use when |
|--------|------|------|----------|
| Auto-increment primary key | Simple | SPOF, impossible across many DBs | Single DB demos |
| UUID v4 (random) | Free, client-side, unique | 128-bit heavy, unsorted | No ordering needed; content-addressable things |
| UUID v7 (time-ordered) | Time-ordered + unique | 128-bit | Most current "good default" |
| Snowflake-style | Time + worker + sequence (64-bit) | Needs cluster coordination of worker IDs; clock issues | **The classic distributed answer** |
| Central key service (KGS) | De-dup, strong guarantees | Extra RPC, DB table of issued keys | Legacy, precomputed keys |
| Object storage IDs (S3-like) | Often UUID/ULID under hood | Not human friendly | Storage references |
| ULID / KSUID / xid | Compact, sortable strings | Newer, string storage | Modern services |

## Snowflake-style ID (the interview answer)

64-bit layout:

```
 0         42 bits           10 bits        12 bits
 sign      timestamp        machine id     sequence
```

- `timestamp (41-42 bits)` — ms since epoch. Gives ordering.
- `machine / worker id (10 bits)` — which node, e.g., 1024 nodes.
- `sequence (12 bits)` — per-node counter; resets each ms; allows 4096 IDs per ms per node => ~4M IDs/sec aggregate.

Why this is the right answer:
- IDs are **temporally sortable** (feed/pagination).
- **No single point of failure** (each node mints its own).
- **No coordination on the hot path** (just a counter and the node's id).
- Downside: **clock skew** (NTP backwards can create duplicate IDs) — mitigate with monotonically-advanced clock, gossip time, or a "last timestamp" guard that delays if clock goes backwards.

Common follow-up: "How do you guarantee 1M+ IDs/sec?" — Because each server handles its own seq per ms, we get `nodes x 4096 / ms`. 100K servers isn't needed; 10k nodes x 4096 = 40M/ms.

> **Related diagram:** [`diagrams/unique-id.excalidraw`](diagrams/unique-id.excalidraw).

<h4>One more concept often asked together</h4>
- **ULID** = same idea but 128-bit: 48-bit timestamp + 80-bit randomness, Crockford base32, lexicographically sortable.
- **UUID v7** = 48-bit ms timestamp + version + random; time-ordered like ULID but a real UUID.

Now you can answer "How do you generate unique IDs in a distributed setting?" in one minute, before moving on to the storage layer.

# Probabilistic Data Structures (Bloom Filters)

> **When:** "How do you avoid processing a URL twice in a crawler?" / "How does a cache avoid hitting DB for keys that don't exist?" / "How does a CDN quickly know a snippet key isn't cached?" — all answered by a **Bloom filter**: a small, fast, probabilistic membership test that can answer **"definitely not in set"** or **"probably in set"** with no false negatives.

## How it works

- A bit array of size `m` and `k` hash functions.
- **Insert(x):** set the `k` bits `h1(x), ... , hk(x)`.
- **Lookup(x):** if any of the `k` bits is 0 -> **definitely not present**. If all `k` bits are 1 -> **probably present**.

## Trade-offs

- **No false negatives** (never incorrectly says "absent").
- **Erroneous false positives** — controlled by sizing `m` and `k` (formulas below).
- **Can't delete** a standard element; use **counting Bloom filter** (counters instead of bits) or **Cuckoo filter** if deletion needed.

Approximately (for a target false-positive rate p, n elements):

```
m = -(n * ln p) / (ln 2)^2         # bits
k = (m/n) * ln 2                    # number of hash functions
```

Example: for n = 10^9 items, p = 1% (~0.01) => m ≈ 9.6 billion bits ≈ 1.2 GB, k = 7.

## The three interview uses

1. **Web crawler dedup** — "have we already fetched this URL?" Avoid storing the full visited-set in memory; string once Bloom filter, on false-positive just skip (rarely, lowers worst quality slightly). Degraph to allow re-checking against a DB for false positives.
2. **Cache-bypass / negative caching** — a service that checks "is this key in cache?" often misses for keys that never exist (threrender). Put a Bloom filter on the cache/service to answer "probably cached", saving latency; the same trick used by systems like Cassandra's bloomfilters on SSTables before disk access.
3. **Duplicate SMS/Notification de-dup & fan-out filtering** — check a Bloom filter to skip sending the same notification twice.

Complementing structures you should slot into your interview deck:
- **HyperLogLog** — count unique items approx in ~1.5 KB for up to 10^9 distinct values (e.g., unique visits).
- **Count-Min Sketch** — approximate frequency of items (top-N heavy hitters, for "trending" features).
- **Frequent/DSWC** — stream summaries.

## Related diagram
[`diagrams/bloom-filter.excalidraw`](diagrams/bloom-filter.excalidraw) (see Diagram Index).

# Distributed Coordination: Consensus, Leader Election, and Distributed Locks

> **When:** any interview where you must pick one "primary/leader" (cron, Kafka partition leader, DB leader failover), keep a config in sync (feature flags), or prevent two processes from doing the same work (payment job, gradle lockfile). The answer frequently: "use ZooKeeper / etcd / a consensus service (Raft)."

## The core problem

Distributed systems need **(a) a total order of events** that everyone agrees on, **(b) one node to act as coordinator**, and **(c) mutual exclusion for shared work**. You cannot do these reliably with a normal DB heartbeat alone — network partitions make nodes unsure whether the leader is alive (the **"two generals" / split-brain** problem).

## Consensus algorithms (Raft, Paxos, Zab)

- Every decision (log entry, leader term = proposal) goes through a **majority quorum of nodes** (2n/2+1). A leader, guided by a term, replicates entries to a majority and commits them.
- **Raft** is the practical, explainable one: **leader election, log replication, safety**. It's implemented in etcd, Consul, TiKV, CockroachDB; **Paxos** underpins Google Spanner/Chubby (hard to port).
- Key consequence you cite: **"majority agreement guarantees linearizability under partitions; no system can keep strong consistency + availability at once (CAP)."**

## Leader election

- Nodes register ephemeral **sequential znode** in ZooKeeper; the lowermost sequence wins; ephemeral node disappears on disconnect → next in line takes over.
- Same pattern: **etcd leases**, **Kubernetes lease API**, **Redis SETNX with TTL (Not recommended for critical elections)**.
- Always include a **heartbeat/lease** so a dead leader yields before two leaders run.

## Distributed lock vs leader election (know the difference)

| | Distributed lock | Leader election |
|---|---|---|
| Purpose | Mutual exclusion on a resource | Exactly one instance performs a role |
| Scope | short / per-operation | long (raft-like) |
| Approach | Acquire/release + TTL renew | Lease + quorum election |
| Example | Idempotent job de-dup, DB row lock | Kafka partition leaders, cron leader |

**Lock gotchas for interviews:** (1) **no TTL = a dead lock**; (2) **client must renew (or lease-revocation)**; (3) mind the **fencing token** — a lock that allowed but wasn't renewed can still write later; compare a monotonically increasing token before writes ("fencing").

## Suggested answer (30 seconds of speech)

"A distributed lock / election service needs to survive network partitions; I'd use a consensus service (ZooKeeper/etcd, Raft under the hood). For leader election use an ephemeral or lease-based node; clients watch it; on disconnect ZK fires a callback and the next in line becomes leader. For critical mutual exclusion I shall also add fencing tokens and TTL renewal so slow clients cannot clobber newer writes."

## Related diagram
[`diagrams/leader-election.excalidraw`](diagrams/leader-election.excalidraw).

# Data Pipelines: Batch Processing and Stream Processing

> **When:** Interviews about analytics, Search index, ML feature pipelines, dedup, joins, change-data-capture, and real-time eventing. Understand the batch-vs-stream tradeoff and the message-broker anatomy (already covered in Message Brokers chapter) because many designs hide behind it.

## Batch vs Stream at a glance

| | Batch | Stream |
|---|---|---|
| Latency | Minutes–Hours | Millis–Seconds |
| Volume | Large fixed slices (daily/hourly) | Continuous, unbounded |
| Examples | Spark SQL daily ETL, MapReduce | Kafka + Flink, Spark Streaming, Kinesis |
| Use cases | Reports, warehouse loads, backfill | Real-time analytics, alerting, CDC, feature lookup |
| Failure handling | Re-run the batch | Checkpoints + replay from offset |

**Two engineering questions:**
1. `What about exactly-once vs at-least-once?` → see Idempotency chapter.
2. `How do you keep an index/search fresh?` → CDC: capture DB changes into Kafka (Debezium/CDC), apply to search index asynchronously.

## Standard pipeline anatomy (say it from left to right)

```
Sources (app events, DB CDC, logs) -> Ingest (Kafka, Kinesis) -> Stream process (Flink/Spark, transforms, dedup)
   -> Sinks (warehouse/DB/cache/search/hub)  +  backpressure handling between every hop
```

Health anchors while interviewing:
- **Partitioning** = parallelism; keys deterministically routed to same partition to preserve per-key order.
- **Offset + checkpoint** = per-consumer progress; replay on crash; beware re-processing on `at-least-once` (idempotent sinks).
- **Dead-letter queue (DLQ)** = parking bad records; monitor it; reprocess with backfill pipeline.
- **Exactly-once via** Kafka transactional producer/consumer + idempotent stores—or accept at-least-once with idempotency.
- **Backpressure** — when a downstream consumer is slower than producer: bounded buffers, or scaling consumers/partitions, or trading latency (see Message Queues chapter).

## Change Data Capture (CDC) — a crowd-pleaser

CDC reads the DB write-ahead log (binlog/WAL) and forwards "insert/update/delete" events to Kafka. Used to:
- Replicate into the search index (Elasticsearch), 
- update caches without double-writes,
- feed aggregates/metrics,
- migrate monolith->microservices without downtime.

## Related diagram
[`diagrams/pipelines.excalidraw`](diagrams/pipelines.excalidraw).

# Reliability Engineering and Failure Handling

> **Why interviews ask this:** The differentiators between a candidate who draws boxes and a candidate who thinks about what breaks. You are expected to discuss **failure handling** even if the interviewer didn't explicitly say so.

## The failure-handling toolbox (each observable in your design)

| Pattern | What it solves | How implemented |
|---------|----------------|-----------------|
| **Timeouts** | Slow/no-such dependency | Set per-call deadline (connect + read + total). Fail fast. |
| **Retries with exponential backoff + jitter** | Transient faults under load | Retry 3x, backoff 100ms/200/400 + random jitter to avoid thundering herd/peroll |
| **Circuit breaker** | Avoid hammering an unhealthy downstream | Open/closed/half-open states; fail fast, probe half-open, cooldown (see Circuit breaker chapter) |
| **Bulkhead / isolation** | One slow pod stalls another | Separate connection pools/thread pools per dependency; degrade gracefully |
| **Rate limiting & load shedding** | Overload protection | Token bucket / sliding window at edge + capacity reservation for peak |
| **Health checks** | Detect dead nodes | /healthz endpoints, self-hosted probe + registry |
| **Supervisor/restart** | Crash loop | Supervisor, k8s restartPolicy, sidecar |
| **Graceful degradation & fallbacks** | Partial availability | Stale cache reads, soft-deactivate features, queue-buffer |

## Does it "fail ~ default safe"?
For any design, explicitly reason about what happens when the cache dies, when DB dies, when the message bus is down:
- **Cache dies** → hit database directly with circuit breaker / cache-aside warm-up (avoid stampede!). Discuss cache stampede: high fanout that floods DB when a hot key expires. Mitigate with single-flight/locking and jittered TTLs.
- **DB dies** → read-replicas (failover), connection pool circuit brake, graceful read-only.
- **Bus down** → at-least-once semantics + DLQ persistence, consumers resume/ replay later.

## The classic checklist to end the design

1. Add **timeout + retry + circuit breaker** to every dependency call.
2. Add **status endpoint + metrics** (health, latency histograms, error rates).
3. **Backpressure / buffering** for write spikes.
4. **Graceful degradation** — degrade features stepwise rather than total outage.
5. **Disaster recovery**: RTO/RPO, multi-AZ/region (see Disaster recovery chapter) + backups.
6. **Load testing + canary** deployments for confidence.

## Related diagram
[`diagrams/circuit-breaker.excalidraw`](diagrams/circuit-breaker.excalidraw) (covered in Circuit breaker chapter).

# Idempotency and Exactly-Once Semantics

> **When:** Any interview about payments, notifications, writes to a message bus, dedup of events, "at-least-once vs exactly-once". The interviewer silently tests whether you know **retries are dangerous unless operations are idempotent**.

## Definitions in one line each

- **Idempotent operation:** executing it multiple times yields the same result as executing it once (e.g., `set balance = 0`; not `balance = balance - 5` on a duplicated debit).
- **At-least-once**: duplicate deliveries possible (client retries/redelivery); each message processed >=1 time.
- **Exactly-once**: processed exactly once — extremely hard; content-addr... usually implemented as **at-least-once + idempotent processing** (dedup on the consumer).
- **At-most-once**: dropped messages acceptable; each processed <=1 time.

## Got to have the "how" for each

| Approach | What | Where |
|----------|------|-------|
| `Idempotency-Key` header / request-id | Client sends unique key; server stores mapping key→result; on retry, returns the stored result (no double debiting) | Payment/checkout APIs, webhooks |
| DB uniqueness constraint | `INSERT ... ON CONFLICT DO NOTHING` on natural key (e.g., shipping_id, event_id) | DB writes |
| Version / optimistic locking | Update only if `version = expectedVersion` — aborts stale writes | Counter increments, reservation |
| FIFO + dedup in consumer | Dedup window on consumer (Redis or Bloom) keyed by event id | MQ consumers |
| Transactional outbox pattern | DB transaction writes; a background poller publishes exactly the committed rows to the bus → db and bus stay in sync, no double-write | Microservice eventing |
| Exactly-once stream processing | Kafka transactions (`transactional.id`) + idempotent sink; or `idempotent producer` | Flink/Kafka pipelines |

## One-minute answer template

> "I'll treat the pipeline as at-least-once and make the consumer side idempotent. For payments, I accept an `Idempotency-Key` in the request and store `key -> result` so retries (from network failures or client retry) return the original result instead of double-charging. Writes go through a unique-hash DB insert. For events, I'll use idempotence of the whole operation in the consumer or a transaction outbox, so duplicated delivery does not duplicate side effects."

## Related pointers
- Transactional outbox and CDC covered in Data Pipelines chapter.
- Killer example: a **payment gate** interview — see Case Study: Payment and Checkout below.

# Multi-Region Deployment and Global Infrastructure

> **When:** "How would you serve users across the world?", "What do you do when a whole AWS region fails?", "Where do you put caches?"

Many candidates stop at a single-region diagram. Senior answers extend to **regions, zones, edge, and failover**.

## Vocabulary map

- **Region** = a geographic cluster of data centers (e.g., us-east-1).
- **AZ (Availability Zone)** — one or more data centers in a region with independent power/networking.
- **Edge / PoP** — caches and DNS close to the user (CDN, global LB).
- **Active-active**: both regions serve traffic.
- **Active-passive (warm standby)**: one region primary, replica lags (RPO based on replication).
- **Failover**: shift traffic DNS/LB-level to backup region; sets RTO.

## What you must mention for a global system

1. **CDN + global Anycast/LB** at the edge for static content and low-latency near users (see CDN chapter).
2. **Multi-region data strategy**:
   - Write where locally, replicate async to remote (global secondary, DynamoDB global tables), or
   - Single source-of-truth (leader) region + read replicas, or
   - Multi-master with last-writer-wins (acceptable for social content like post likes). Decide consistency per-entity: e.g., **users must be strongly consistent** (auth), **posts can be eventually consistent**.
3. **Placement: replicate user-profile data near user; feed fan-out pulled against nearest cache tier.**
4. **Disaster recovery**: RPO (acceptable data loss) and RTO (time to recover) drive a hot/ warm/ cold posture (DR chapter covers them).

## The two-drill verbs interviewers test

- **"Run it for 27 regions"**: focus on control-plane (config sync, schema migration), per-region caches, failover checks — not storing the whole planet in one Bigtable host.
- **"One region goes down"**: DNS redirect, LB remapping, standby region promoted, data grace time (RPO), runbook/canary.

## Related diagram
[`diagrams/multi-region.excalidraw`](diagrams/multi-region.excalidraw).

# How to Answer a System Design Interview (Step-by-Step)

> This is the playbook. The single most common reason a strong candidate loses is **not answering "broadly and deep" in order** — they jump to a solution before confirming scope. This is the exact structure interviewers grade against.

## The 45-minute script (adjust for your level)

**Minutes 0-5 — Understand & clarify (GET the requirements):**
- Echo the problem back: "So you want a service where users can X with Y users?" 
- Functional: the top 3–5 user stories. Non-functional: scale, latency, consistency, availability.
- Ask: expected scale (users/QPS), read:write ratio, global or single region, definition of done.
- State assumptions out loud, then write them with: "Given that, I'll design for the following scale: ..."

**Minutes 5-15 — High-level design (GET to a block diagram fast):**
- Start with a small single-node design: Client → API → [App] → [DB].
- Then scale box-by-box: LB → stateless app → cache → DB with replicas; async where possible (queue); CDN for static.
- Draw **boxes and arrows**; label each arrow with what flows (data vs control).

**Minutes 15-30 — Deep dive (Choose 2–3 deep topics; answer trade-offs):**
- Pick the 2-3 highest-risk parts of your system (usually storage/sharding, feed fan-out, message flow, index/placement) and go deep:
  - "How are we partitioning? Hash vs range. Why?" 
  - "What's the cache policy (write-through? cache-aside? write-behind)?" 
  - "What happens when a node dies (replication, failover, circuit breaker)?"
- For each micro-decision state **"because"** + a **counter-argument** + "in that case I'd ...".

**Minutes 30-40 — Warnings and follow-ups (stress test):**
- Cover failure: timeout/retry, cache stampede, DB down, queue down, partial write.
- Cover peak: what happens at 10x traffic? What gets slow first?
- Cover edge: exactly-once, idempotency, consistency per-entity.

**Minutes 40-45 — Wrap up:**
- Restate the architecture in 3 sentences, list what you'd add with more time (monitoring, DR, migrations), and ask if they'd like you to go deeper somewhere.

## Checklist the interviewer scores you on (L4/L5/L6)

| Skill | L4 behavioral | L5 | Staff |
|-------|----------------|-----|-------|
| Clarify + constraints | Yes, decent | Strongly drives scope | Sets own scope |
| Numbers | Rough estimate | Reasonable & backed | Fine-grained + tradeoffs |
| Trade-offs reasoned | Names some | Explains with rationale | Shows option analysis vs alternative |
| Failure/full design | mentions | deep per component | system-wide + capacity plan, measures |
| Communication | Answer first, then why | Structured | Leads conversation |

## Communication conventions that earn points

1. **Answer-first**: "I recommend a cache-aside cache in front of DB because reads are 10:1; the tradeoff is..."
2. **One diagram grows**: Don't erase; add to the same diagram so the interviewer sees the whole system.
3. **Ask one clarifying question back when scope is vague** — e.g., "Do you also want to support web + mobile?"
4. **If you don't know a latency number** — say "I'll approximate; I can verify later", don't freeze.
5. **Finish every block with "what breaks"** — shows production experience.

## One worked mock (the "signal call" first-block)

Problem: "Design a URL shortener." (Full solution in Chapter V.)

5:00 — "I'll plan for 100M URLs/month ≈ 4M/day: write QPS ≈ 340, read QPS ≈ 27k, total ~ 100s of QPS." Then the block diagram: Client → LB → stateless shortener service → Redis check-first → PostgreSQL. "DB holds url_key (PK, base62 8 chars) → long_url + metrics; cache holds 'recently shortened' + popular redirects." Then deep dive: "Encoding = base62 of integer; we pre-generate keys (KGS service) or use Snowflake-style. Cache-aside with write-through; TTL 24h for hottest keys." Then bottlenecks: "The write path is a single primary — I'd shard by key hash, add read replicas; cleanup via TTL/expiry task."

This pattern is exactly how every Case Study in the next chapter is structured.

## Fatal no-nos

- Jumping to a concrete DB or AWS product before knowing the requirements.
- Never saying "distributed X" without the trade-offs.
- Not drawing — always draw.
- Saying "we'll just use Kubernetes/cache" without "what scale does that solve?"

# Case Study: Rate Limiter

## What is it?
A service/component that caps how many requests a client can make in a window (e.g., 3 req/min for free tier, 100 req/sec for pro). Protect APIs from abuse, cost, and DDoS protection.

## How to approach
1. Clarify scope: per-user? per-IP? API keys? Client-side or server-side? Which algorithms (fixed/sliding window, token bucket)?
2. State the two big decisions: **storage of counters** (in-memory vs distributed Redis) and **where to enforce** (gateway edge vs app).
3. Draw the pipeline: Client → **Rate limiter (middleware)** → API. Limiter fetches counter, checks, decrements; on violation returns 429 with `Retry-After` header.

## Requirements
- (F) Limit requests per key (user/IP/API-key) per time window.
- (F) Return `429 Too Many Requests` + `Retry-After`; allow configs to change live.
- (N) Extremely low overhead (< 1% latency), fault-tolerant, works distributed across many limiter instances, consistent-ish counters.
- (E) Tiered quotas per plan, alerts on abuse spikes.

## Estimation
- e.g., 1B requests/day peak, 1% counters live in Redis: QPS for limiter lookups = read+write ~ 2x the RPS (check + increment). Latency budget < 50ms added.

## Data model
- Counter key in Redis: `rate:{domain}:{user}{window}` → count + window start. Distinguish `sliding_log` (list of timestamps) vs `counter window`. Use hash/counting-same.

## API design (as middleware, not a separate service)
```http
GET /limited-resource        (protected by middleware)
Rate limit headers rounded: X-RateLimit-Remaining, X-RateLimit-Reset
HTTP 429 + Retry-After: <seconds>
```

## High-level design
```
Client -> [Edge LB] -> [Rate Limiter (stateless, owns Redis/Lua)] -> API servers
                                 |
                            Redis (counters, Lua scripts atomic)
```
Best practice: enforce both at the gateway (crude per-IP) and in service (per-account logic), with **Redis + Lua** for atomic check-and-decrement.

## Detailed design
- **Distributed correctness:** use Lua scripts (atomic) or Redis INCR + EXPIRE; race conditions avoided by single-key atomic ops.
- **Algorithm choice:** token bucket (smooth), sliding window (precise), fixed window (cheap but double-burst at boundary). Prefer **sliding window via Redis** — count via sorted set or two counters.
- **Cache misses during failure:** if Redis goes down, default-open (allow) for a short TTL, and mark degraded; never fail-closed on critical path blindly. Redis cluster + replication handles scale.
- Bonus staleness: use **`X-RateLimit-Remaining`** header rounding; punish no-limit bots by blacklisting at IP level.

## Bottlenecks & follow-ups
- "Two valid requests inside a window get zero drops even for rate < limit?" (sliding precision).
- "What if Redis dies or times out?" → degraded mode: rate-limit wall to 80% of quota in memory locally & retry Redis in background.
- "Distributed atomic?" → Lua single-key scripts; keep the whole counter in ONE key per user to avoid cross-shard tradeoffs.

## How to say it in the interview (script)
> "I'll put the limiter as close to the edge as possible (API gateway). The core is a distributed counter—Redis with atomic Lua. For accuracy I'll use a sliding window; for clients of different tiers, separate bucket keys. When Redis is briefly down I fail-open with a local in-memory reserve and keep the pipeline alive."

## Diagram

![rate-limiting](diagrams/png/rate-limiting.png)
[`diagrams/rate-limiting.excalidraw`](diagrams/rate-limiting.excalidraw).

# Case Study: Key-Value Store (Dynamo)

## What is it?
Design a highly available, horizontally scalable key-value store (like DynamoDB/Cassandra/Riak) with `put/get`, eventual consistency, over 10k QPS, multi-node replicas.

## How to approach
This is a "storage fabric" question — the interview checks your **consistent hashing, replication, consistency/availability trade-offs, vector clock conflicts, and gossip**.

1. Clarify: strong or eventual consistency? Ordered keys? TTL? ACID or KV?
2. Recommend consistent hashing on the ring; virtual nodes for load balance.
3. Explain quorum `N,R,W`: a `put` writes to N nodes, `get` reads from N nodes; R+W > N gives strong. 
4. Discuss failure: hinted handoff, sloppy quorum, anti-entropy with Merkle trees, gossip membership (each node has a partial view — no central registry).

## Requirements
- (F) Key-value read/write; one or two composite key types.
- (F) Horizontal scaling (add nodes seamlessly); must remain available during partition.
- (N) Millisecond p99 latency; replication factor ≥ 3; must survive node/rack/region failures.
- (E) Optional TTL and secondary indexes.

## Estimation (say a plausible scale, not exact)
- 100M keys, 10 KB average → 1.5 TB; nodes with 4 TB → ~400 nodes with replication N=3. Star topology gossip.

## Data model
- `key → value` blob, `vclock` (version vector) for conflict detection; `vector clock` entries per pair.
- Sort key supports range scan.

## API design
```json
PUT    /kv/{key}  {value}     → 200 (with version in header)
GET    /kv/{key}              → 200 {value, vclock}  | 409 wrong version? (eventually ok)
DELETE /kv/{key}
```
Exception: Chain-"Cluster wide": during the write use `Put` with quorum.

## High-level design
```
Client → [Harness ring keyspace] → node responsible (consistent hash)
       nodes replicate to R successors (with virtual nodes)
       ring, P2P: no central config
```
Write path: coordinator → partition node → replicates to N-1 peers → ack R. Read path: query, merge versions, apply LWW or keep siblings, decrement, return.

## Detailed design
- **Consistent hashing with vnodes** — even distribution + minimal rehash; each physical node owns many virtual tokens; rebalancing moves only a slice.
- **Quorum:** pick N=3 (RF), R=2, W=2 → available under one node failure; strong-read requires R+W > N.
- **Failure:** hinted handoff (each node keeps an ephemeral hint to re-send when peer returns); read repair (lazy repair); Merkle tree anti-entropy to sync in the background.
- **Consistency:** sloppy quorum during partition + LWW for value conflicts; for ordered keys the deterministic tiebreaker is `last-write-wins` or the client supplies its own.
- **Split brain:** quorum + leases; prefer availability (AP) for this design.

## Bottlenecks & follow-ups
- "Read-heavy?" → add read-replica nodes and RF/ R tuning.
- "Hot key?" → split a hot key across shards (`key#1..#N`), or rebalance vnodes.
- "What about consistency between dc?" → global tables / cross-region replication + conflict reconciliation at client.

## How to say it in the interview (script)
> "I'll build an AP, eventually-consistent KV store on a consistent-hash ring with virtual nodes. Write = quorum W of N, read = quorum R. I use vector clocks to detect conflicts, hinted handoff + read repair + Merkle syncing for anti-entropy, and gossip for membership. A client that needs strong reads can ask R=3 momentarily."

## Diagram

![consistent-hashing](diagrams/png/consistent-hashing.png)
![distributed-consensus](diagrams/png/distributed-consensus.png)
[`diagrams/consistent-hashing.excalidraw`](diagrams/consistent-hashing.excalidraw) + `diagrams/distributed-consensus` (see Diagram Index).

# Case Study: Notification System

## What is it?
Deliver push (mobile), SMS, email, and in-app notifications to users at scale: 1M+ sends/day, dedup, privacy, rate limits, and retries.

## How to approach
1. Clarify channels: push / SMS / email / in-app? All four.
2. Emphasize the **outbox/event model**: service → (persist event) → queue → channel workers → provider (APNs/FCM/SES/Twilio).
3. Uncover the hard parts: dedup ("don't send twice"), ordering of dedup per user, privacy/rate limiting (user-level channel quotas), provider volatility (APNs throttles), and delivery status/re-consistency.

## Requirements
- (F) Push/email/SMS/in-app; personalized templates; schedule/deliver-at-time.
- (F) Read receipts optional for in-app only.
- (N) Fast (per-user channel), durable (no loses), scalable to 1M+ events/min, dedup within ~5 min window, resilient to provider outages.
- (E) Rate-limiting per user+channel, audit/tracking for analytics.

## Estimation
```
Daily notifications: 100M per day (~4M/hour)
Events per second avg ~ 1,150, peak ~ 3,500
Each event is small (template + userId + channel metadata ~ 1-2 KB after enqueue)
Queue retention ~ 7 days → few hundred GB
Store only the last-delivered status per user (a table) — not the payloads
```

## Data model
- `notification_events(event_id, user_id, channel, type, payload_ref, dedup_key, scheduled_at, status)`
- `dedup` — store keyed by `(user_id, dedup_key)` for 5–30 min in Redis with TTL; also a DB unique constraint as backstop.
- `preferences` table for opt-in/out per channel.

## API design
```json
POST /api/v1/notifications        // create event
     { userId, type, channels:[push,sms], template, locale, dedupKey }
GET  /api/v1/notifications/{userId}
```
Edge: the actual delivery to push providers is internal (APNs/FCM), not user-facing REST.

## High-level design
```
                                                   [APNs/FCM/sms/email adapters]
Event service → Kafka (topics: push, sms, email, inapp) → [Worker pools]
   → [Channel rate limiter] → [Provider client (with retry + backoff)]
                              ↘ DLQ for permanent failures (after N retries)
   → event store (status ledger, used by read receipts + dedup)
```
- Use separate topics per channel so email slowness doesn't block push.
- Providers are flaky: exponential backoff + dead-letter queue; triage invalid endpoints into a "dead push tokens" cache.

## Detailed design
- **Dedup:** Redis key `dedup:{dedupKey}` with TTL; set before enqueueing. For safety also a DB unique index on `(user_id, dedup_key, channel)`.
- **Fan-out: NOT fan-out to each device from the bus** — group by device tokens per user, batch to provider (APNs allows push to token lists) to save provider quota.
- **Per-user channel rate-limit** (avoid outage) e.g., max 5 push/min per user.
- **Retries / provider quirk:** exponential backoff + jitter, per-provider dead-letter. Requeue scheduler: a "delivery attempt" table with next_attempt timestamp selected by a cron picker — the classic "delivery_scheduler".
- **Privacy:** never push to denylisted tokens; respect preferences; encrypt payloads at rest.
- **Observability:** track attempted, delivered, failed per provider per minute.

## Bottlenecks & follow-ups
- "What if APNs goes down for an hour?" → queue backlog + watch RED metrics, provider circuit breaker, hold deliveries and later flush at low-rate.
- "What if the same notification must be sent exactly once?" → dedup via DB unique constraint (idempotency).
- "Millions of users scheduled at 9am cluster burst?" → pre-compute batches the night before; spread delivery across the window (smoothing).

## How to say it in the interview (script)
> "I'll persist notifications as events, enqueue per-channel batches, and fan them out with rate limiting per user. Dedup is a hash + TTL plus DB constraint. For durability every event goes to a queue; we track delivery state per message, and retries handled by the delivery scheduler with exponential backoff so we never exceed provider limits."

## Diagram

![notification-service](diagrams/png/notification-service.png)
[`diagrams/notification-service.excalidraw`](diagrams/notification-service.excalidraw).

# Case Study: Social News Feed

## What is it?
A personalized, chronological/ranked feed of posts from people/entities a user follows: design for 500M DAU, mostly-read traffic, freshness within ~seconds.

## How to approach
The one decision this interview pivots on is **fan-out on write vs fan-out on read**. Know both deeply and pick, or blend.
1. Clarify: chronological or ranked? Home-only or also profile? Freshness budget (~30s)? Your IF.
2. Then the feed storage + ranking model.

## Requirements
- (F) Post creation (tweet), follow/unfollow, home feed timeline, profile feed.
- (N) Feed load < 500ms mobile; availability over consistency (occasional duplicate/reorder acceptable), read:write ~ 100:1.
- (E) Search, retweet/like aggregates, trending.

## Estimation
```
DAU = 500M; avg 10 posts read / 1 posted → reads/writes 10k Q → see Back-of-the-Envelope chapter
Feeds are mostly read: reads = 500M x 10/day /86400 ~ 58k per second, peak 3x.
Total feed requests much higher: mobile pull every ~1 min.
```
- Caching: hot feed in Redis; we cache ~ "recent 50 posts" per user.

## Data model
- `posts(user_id, post_id, content, ts, media_refs)` — partition by user_id (profile) hash.
- `user_follows` (follower_id, followee_id) — graph; partition by follower.
- `timeline(user_id, post_id, score)` cache in Redis; DB fallback.

## API design
```http
POST /posts                  # create a post (idempotent by client_post_id)
GET  /home/timeline          # returns my feed (cursor paginated)
POST /follow/{userId}        # follow/unfollow
```

## High-level design: choose fan-out carefully

**Fan-out on write (pull/push your "write path"):**
- When a user posts, we push the post into each follower's timeline (Redis list, capped at ~N).
- Pros: read is O(1) (just read your list), low read latency, favorite for feeds. Cons: **celebrity fan-out storm** (200M followers x async write = fanout amplification); for celebrity accounts we need a read-path fallback.

**Fan-out on read (pull):**
- At view time, merge posts from followees (SQL across follow lists or user aggregate). No write amplification; but reads pay merge latency especially hot reads.

**Answer the interview with a hybrid:**
- Regular users → push (write fan-out).
- Power users (followers > ~10k / verified) → pull: their posts are inserted, and at read time we hybrid-merge from a cache of "recent celebrity posts".
- Always cap the timeline length and let "show more" move into "load more".

## Architecture diagram (high-level)
```
Author posts
   → post service → (write) → posted storage + outbox event
   → feed fanout worker (async) → Redis feed per follower (capped 800) 
         (+precomputed ranked score)
Feed fetch: GET /home → edge → feed service → read feed cache → rank → return
Celebrity posts: profile worker inserts into a small "popular feed cache", merged on read.
```

## Detailed design
- **Ranking:** chronological = p99 hazards; hybrid scored `score = f(freshness, affinity, engagement)` (like the classic integrate score f(t)=timeRelevance - exponential age bias).
- **Timeline cache**: Redis list per user; write fanout uses async workers + a durable outbox so we don't lose events; caches get only top N.
- **Failover**: timeline cache is primary; on miss → merge-on-read fallback (camera at 10-20%).
- **Chatty customers reading writes duplicated**: use idempotent append (post_id dedupe) so re-fanout doesn't duplicate.
- **Celebrity storm**: followers personal feed update deferred: push only top influencers instantly (e.g. followers who are "very recent tethered"), others merge on read; twitter's "relationship table" approach.

## Bottlenecks & follow-ups
- "Fan-out at peak = 5k tweets/sec x 10k followers" → batch workers, partition by batch per user, backpressure via Kafka.
- "Read-heavy → each read hits Redis list" → Redis cluster (# open), steady.
- "Your own feed shows quick latency" → push path with warm cache gives <300ms read.
- "Guarantees if fanout dies?" → outbox replay (see Idempotency chapter) — fanout workers can recompute.

## How to say it in the interview (script)
> "For most users I push writes into pre-computed per-user timelines (fan-out on write) — reads are cheap and latency stays sub-second. Because a single celebrity post can double write amplification, I cap fanout: celebrities post to a small 'hot pool' that's merged on read. Timelines get cached in Redis, and if a timeline is cold I fall back to a pull-merge, adding the outbox pattern for durability."
## Diagram

![twitter](diagrams/png/twitter.png)
[`diagrams/twitter.excalidraw`](diagrams/twitter.excalidraw) (in the Chapter V section).

# Case Study: Web Crawler

## What is it?
Recursively fetch pages from the internet at hundreds of millions of pages/day, extract links, store content + metadata for search index. Classic Google/Bing/LinkedIn/system test of **politeness, dedup, and scale**.

## How to approach
The 3 controlled subsystems: **URL frontier**, **fetcher + politeness**, **storage + dedup (Bloom filter)**. Also DNS resolver (cache) and a **dedup of content** (similar pages).

1. Clarify: crawl depth/scope? Do we index the web or a subset? Need politeness ("don't hammer a website 1k QPS")?
2. Draw the classic front: frontier → fetcher → link extractor → frontier.

## Requirements
- (F) Fetch page, extract links, add to frontier, store content, handle robots.txt & politeness (<= ~10 req/s per domain at 10B scale).
- (N) Crawl rate ~ thousands/sec per cluster, respect domains, avoid duplicate fetches, handle HTML/PDF/etc parsing errors.
- (E) Resumable, deterministic replay of a run (seek frontier state), blacklists.

## Estimation
```
10 billion pages total; crawl 100M pages/day → ~1,150 pages/sec sustained
Avg page 100 KB HTML + links → storage/day ≈ 10 TB raw; compression 3x → ~3.5 TB new/day
Frontier holds pending URLs (e.g., 500M pending) — dedupe via Hash or Bloom filter
DNS: 1 DNS lookup + fetch ≈ sub-domain chunks in email: burst or cached DNS obj
```

## Data model
- `crawl_state(domain, last_fetched_at, politeness_pause)` — per-domain throttle.
- `urls_visited` in Bloom filter (`visited` ≈ 10B entries); do not store full set.
- `pages_processed(page_id, url, content_hash, process_meta)` — content-store S3/blob.

## API design (internal)
```http
POST /crawl { seedUrls }          # enqueue seeds into frontier
POST /crawl/{id}/pause            # stop a domain queue politely
GET  /crawl/stats                 # per-domain rate, queues, dedup size
```

## High-level design (architecture)
```
Scheduler (cron partitioner) → [URL frontier] (per-domain FIFO)
  → fetcher workers (respect DNS cache, UA) → content parser → link extractor
  → dedup (Bloom) → update frontier + content store → feeds index/search (see Search Engine chapter)
```
Per-domain "frontier" is a **queue per domain host** (or partitioned by top-level+subnet) so politeness is trivially encoded: only allow a single fetch per domain at a time (a "distributed lock per domain" = short-lease key in Redis).

## Detailed design
- **Politeness:** a Redis "crawl_lock:{domain}" — a worker holds it while it fetches that domain and releases after deadline; scheduler pauses further fetch if the key exists.
- **Dedup:** Bloom filter a keyed hash of url → "maybe seen"; behind it a DB/check in URL→seen store for negatives. Also **content-level dedup** via SimHash near-duplicate detection so we index near duplicates once.
- **Resume / crash-safety:** frontier is backed to DB (zealous but durable); workers persist "fetch completed" offsets (idempotency), replays on restart.
- **Priority:** freshness of known-good domains; fresh (sitemap) > generic. DNS: per-thread resolver caching + RoundRobin for heavy hits, single interface degrading well offline.
- **Fault tolerance:** if content parse crashes per page, DLQ; if domain unreachable, exponential backoff per domain.

## Bottlenecks & follow-ups
- "Full bloom fight: false positive → we skip a page rarely → acceptable." (20B bit array ≈ 30 GB → maybe 8 spread RAM — fine.)
- "How fast can it be?" — throttle politeness first, then fetchers.
- "Distributed lock per domain?" — Redis key with TTL; if it conflicts with crawler restarts, use ZooKeeper/etcd leader id (Consensus chapter).

## How to say it in the interview (script)
> "I'll separate frontier (per-domain queues for politeness), fetchers (with per-domain lock), and dedup behind a Bloom filter + resume checkpoint. Crawl state lives in a durable store; each completed fetch is idempotent. DNS cached in-process, and content lands in object storage, with content-dedup via SimHash."

## Diagram

![crawler](diagrams/png/crawler.png)
[`diagrams/crawler.excalidraw`](diagrams/crawler.excalidraw) + related `bloom-filter.excalidraw`.

# Case Study: Search Autocomplete

## What is it?
Return top-K suggested completions fast as the user types (e.g., autocomplete for Search, product, city). Key trade survey: **Trie design**, **top-K ranking**, **caching** and **async index refresh**.

## How to approach
1. Clarify: scope (search/shopping/global), top-K (default 10), freshness budget (1 day? 1 hour?), case/locale, spam filtering of terms.
2. Data first: build a **trie** over strings; node stores children + **popularity/frequency list** of top completions, so the top-K answer is found in O(ret ended-k) and returned from precomputed lists.
3. Fill in: ingestion pipeline (search logs → counter/sketch → trie build → search DB), serving (cache front), and storage (trie on a sharded set).

## Requirements
- (F) Given a prefix, return top 10 autocomplete terms.
- (F) Return in <100ms typical; support punctuation? lowercase.
- (N) 1B queries/day; search read QPS high (typing 5 keystrokes → 5 calls); cache to survive spikes; privacy (google autocomplete undefined for adults content ok).
- (E) Trending injection + manual blacklists, language/locale variants.

## Estimation
- Search special needs: 1B days → typed queries = 5-7 keystrokes => 5-7 autocomplete calls each → autocomplete QPS = 50-80B/day. Rough: 30B→ ~350k QPS avg; cache many duplicate keystrokes.
- Trie storage ~ 10 GB (billion trie nodes @ tiny Rc); per-node top-10 lists of terms (term_id + score).

## Data model
- **Counter store** — aggregate searches: `(query, locale, ts_bucket)` → count. Output to a time-series / K the realtime-query log.
- **Trie** — a compact prefix tree; each node stores (a) child map, (b) **top-10** list of (term, freq) precomputed.
- **Term dictionary** : term→id mapping, shared.

## API design
```http
GET /autocomplete?prefix=app&locale=en&top=10
    -> { suggestions: [{ term, score }] }
```

## High-level design (serving path)
```
type-head keystroke
 → @CDN edge cache (prefix → top-K json) TTL 5 min
 → Autocomplete service (trie lookup, O(prefix len + K))
   → every node pointer in trie cache (or in-memory RAM shard)
 → fallback/db: search termspace (if trie miss) similarly cheap
```
- **Sharding**: split trie by prefix hash/partition (top-10 intact) OR shard by 2-letter prefix using consistent hashing.
- **The critical intelligence shard: "top-K" is precomputed, not computed at request time** so query time is pure trie walk.

## Detailed design
- **Index freshness pipeline:** search clicks/impressions → Kafka → hourly top-K builder → publishes trie snapshot (versioned). Serving switches snapshot atomically; stale ~ 1 hour — acceptable, and always instant.
- **Cache:** Redis front per prefix + locale; edge reuse. TTL 5-15 min, invalidate on index bump.
- **Security/policy:** blacklist profane/adult: separate legal filter at top-10 build time.
- **Multi-locale:** independent tries per locale/geo.
- **Cold start**: revert to full-text top terms service with periodic summary.

## Bottlenecks & follow-ups
- "Hot prefix (COVID) bursts"? → rate limit downworker, dashboards; cache edge reuse; Trie bounded + merge like partition.
- "Large memory for global trie"? → sharding by prefix; across DC locality sharded replicas.
- "Zombie spear queries corrupt stats?" → probabilistic counting with MinHash/Count-min to dedupe.
- "Non-latin scripts/cyrillic"? → same trie, per-script partition.

## How to say it in the interview (script)
> "I'll keep a prefix trie where each node also precomputes its top-K suggestions, so serving is a single trie walk + return. The heavy stats (per-query counters) build off a queue and refresh the trie asynchronously (once an hour), while a CDN/Redis cache holds hot prefixes for instant responses. For scale, I shard the trie across nodes by prefix, consistent-hash the locale buckets, and TTL cache edge results."

## Diagram

![autocomplete](diagrams/png/autocomplete.png)
![rate-limiting](diagrams/png/rate-limiting.png)
[`diagrams/autocomplete.excalidraw`](diagrams/autocomplete.excalidraw) + [`diagrams/rate-limiting.excalidraw`](diagrams/rate-limiting.excalidraw) (applies to keystroke bursts).

# Case Study: Distributed File Storage (Dropbox)

## What is it?
Sync and store user files: upload/download, versioning, multi-device sync, sharing, dedup, offline edits eventually consistent.

## How to approach
The interview probes three layers: **client sync engine concept (delta/DLA), object storage + metadata, and CRDTs for conflicts**. Design the flow for upload, download, and conflict.
1. Clarify: size limits (GB?), sync speed, versioning retention, offline edits allowed?
2. Architecture: edge sync service → metadata cluster + chunk/object store.

## Requirements
- (F) Upload/download, sync across devices, version history (say 30 days), sharing, notifications of changes.
- (N) Sync latency near realtime (1-5s), durability (dupe 3x across regions), ACID-y metadata, offline edits that later merge.
- (E) Search, comments, audit, file-scan/antivirus.

## Estimation
```
500M users; 1.2 billion files; avg file 1 MB (64 GB prescribed plan distrib);
Sync backend stores file metadata: ~2-3 MB per file in DB (file_id, size, chunk refs) = few TB
Daily file events ~ 50M writes to metadata DB (a few thousand QPS)
Object store capacity trivial (S3): store each chunk 4 MB; dedupe hash of chunk
```

## Data model & design spikes
**Chunking:** content-addressed chunks (e.g., 4 MiB) keyed by SHA-256; **dedupe identical chunks across users** (block-level). Resume-upload (multipart), verification (CRC/length) with server-side.

**Versioning + delta:** store per file: `(version, chunk list) + delta-log` so we only sync changed chunks. Rolling update via CDC events.

**Sync model (the "sync layer"):**
```
Client daemon monitors FS → upload changes (chunks/int) → metadata service:
       file version updated (new chunk refs) → enqueue sync event to other devices
Other devices' syncer pulls deltas → apply to local, lock revision conflict
```
- Server keeps a **per-file "revision counter" (CVR)** to merge.

**Conflict resolution / CRDT-ish:** Use "sync + semantics": each device tracks its last synced revision; if timeline diverges (offline edits on two devices), we apply either "last-writer-wins" for docs or a **merge** for text (like Google Docs using CRDT or OT); File-level: keep both as "conflict copy", as Dropbox does.

## API design
```json
POST /files (multipart / chunk upload)   → chunk refs
POST /v{FILE}/delta  (delta of changed chunk hashes)
PATCH /sync/state    {dev, nextRevision}
GET  /changes?cursor=...
```

## High-level design
```
Client agent ←── (long-poll/ws webhook) ── Sync-service (metadata + revs)
  ↕                ↕
Chunk store (S3) + blast   Metadata DB (SQL, partitioned by user)
                       ↕ event queue → push updates to devices
```

## Detailed design & robustness
- Compute similarity for content-dedup: identical chunk hash → dedupe upload; different → store new.
- **Versioning table** pruned by retention policy; deleted file → tombstone GC.
- **Anti-malware scan**, object-lock for legal holds.
- **Multi-region**: sync metadata geo-partition by user; DB replication + active-active conflict handling via CVR; object store in regions with high upload locality.

## Bottlenecks & follow-ups
- "200MB file upload slower than expected" → chunked + parallel multipart + resume.
- "Two users edit while one is offline" → device version + conflict detect; resolution rule = LWW or keep copies (like Dropbox conflict + extra copy).
- "Is CRDT needed always?" → for lists/inplace editing yes; for whole-file docs we can version & keep-last-write-wins in most feeds.
- "ACID for folder tree" → keep folder hierarchy + constraints (exists, not cyclic, same domain ownership).

## How to say it in the interview (script)
> "Files are chunked at ~4MB and deduplicated by content hash, stored in object storage. A metadata service (SQL backed, sharded by user) tracks file→chunk refs and a per-file revision. Sync is push via event bus; clients pull delta diffs so they only fetch changed chunks. For conflicts, I use per-file revision vs device revision and apply last-write-wins or CRDT for collaborative docs; offline edits replay when the device reconnects."

## Diagram

![dropbox](diagrams/png/dropbox.png)
[`diagrams/dropbox.excalidraw`](diagrams/dropbox.excalidraw).

# Case Study: Proximity Service (Yelp)

## What is it?
Serve "find restaurants/businesses within X meters of me, ranked" for hundreds of millions points of interest (POI) and thousands of QPS of location queries.

## How to approach
1. Clarify: geo model (point vs radius vs bounding box), data size, update rate, ranking criteria (rating/distance/promoted), real-time (driver locations) or static (restaurants)?
2. Data structure choice — **Geohash** vs **S2** vs **QuadTree** (the chapter introduced Geohashing and Quadtrees). For lecture précis: geohash grids built via z-ordered cells; quadtree hierarchical for density.
3. Pipeline: ingest POIs → geo-index builder → serving (spatial index → proximity scan → filter/rank).

## Requirements
- (F) Find nearby by point+radius (e.g., 1 km) / bounding box; optional category filter; ranking by distance + score.
- (N) 100k-1M QPS at holiday; p99 < 100ms; 100M+ POIs; geospatial updates for moving entities (drivers) need low update latency, static POIs infrequent.
- (E) Text search (name/category), pagination (next page), timezone/hours filtering.

## Estimation
- 100M restaurant-like POIs; each ~ 1 KB → shallow index.
- Query size: 1-2 geo cells scanned per uptake; avg radius ~ maybe 50 cells.
- 100% read-heavy; updates mostly nightly.

## Data model
- `poi(poi_id, name, category, lat, lng, geohash_prefix, rating, ts)`
- Spatial structure = chosen cell scheme (below).
- Live entities (drivers) live in a separate hot index.

## API design
```http
GET /search/nearby?lat=..&lng=..&radius=1000&category=food&cursor=..
    -> { items: [{poi_id, name, distance, rating}], nextCursor }
PUT /poi/{id} { lat, lng, ... }   # update location (drivers: high-frequency)
```

## Choosing the spatial structure (say this table in the answer)

| Structure | Pros | Cons | Best when |
|-----------|------|------|-----------|
| **Geohash / z-order** | simple, one-dim ordering, prefix = area | edge cells (neighbors need 8-cell fetch) | POI location data, latitude/long goals known-size query |
| **QuadTree** | dynamic density, no waste, neighbor search cheap | more complex balance | varying density, driver real-time |
| **Google S2 / Uber H3** | cells, major cells, parent/child rules, good borders | complex, big deps | at-scale maps (Uber, Google) |
| **Add: R-tree / PostGIS** | strong DB bullets | DB-bound scalability | if SQL-first | 

Simple plan: hash-map by geohash prefix + k nearest (query neighbor cell set), or quadtree for real-time driver feeds.

## High-level design
```
POI updates → ingest service → aggregate store (search index; PostgreSQL + PostGIS or ES)
Read query: user point → geohash prefix (level = radius) → fetch cells (cell + 8 neighbors)
    → filter radius → rank (distance + rating) → return top-20 + cursor
```
- Live driver positions: a **quadtree**, updated via stream (posession updates), each leaf nodes as a bucket; server-side for Uber-like matching.

## Detailed design
- **Cell sizing**: dynamic prefix (based on radius) to control cells scanned.
- **Latency**: hot cells cached (Redis) keyed by (cell, filters); POI reshuffle seldom — TTL hours for static, seconds for live driver cells.
- **Ranking**: score = f(distance, rating, business metrics); separate promoted server.
- **Edge**: users at cell boundaries → include 8 neighbors; pagination via `after_id` cursor; no geo-cluster overshoot.
- **Multi-region**: per-region index replicas by geohash range (others local).

## Bottlenecks & follow-ups
- "High density Tokyo vs rural" → quadtree / S2 cells of varying size; cache by density.
- "Driver positions update 1-…Hz → big write floor" → keep it in a **live quadtree/Redis sorted per-neighborhood**, don't put in a bolt-on DB.
- "Search with filters (20 cuisines)" → index by (category, geohash).

## How to say it in the interview (script)
> "POIs get geocoded to cells (geohash preferred for simplicity). A radius query computes the geohash prefix for the radius, fetches ~9 cells, filters with exact distance, and caches hot results. For live entity (drivers), I use a quadtree with update events and server-side matching. Strong scale via region-local replicas."

## Diagram

![geohash-quadtree](diagrams/png/geohash-quadtree.png)
[`diagrams/geohash-quadtree.excalidraw`](diagrams/geohash-quadtree.excalidraw).

# Case Study: Ticket Booking System

## What is it?
Buy tickets for events/concerts/cinemas with **seat inventory, concurrent seat holds, expiration, and payments**. The core tension: **concurrency + consistency on a hot write path** while staying available.

## How to approach
1. Clarify: seat selection exact seat or zone? Peak concurrency (a launch sale = 100k concurrent users on 20k seats)? Payment failure/expiry handling?
2. State that the hardest part is **inventory consistency**; choose a row/DB approach, locking, or pre-allocated seat bucket.
3. Solve in stages: browse → seat map → hold → payment → confirm.

## Requirements
- (F) Browse events + showtimes + seat maps; select seats; hold; pay; issue ticket (QR); cancel/refund.
- (N) Sale peak: handle 100k concurrent seat requests per event; strong consistency on seat availability; no overselling; booking p95 < 2s.
- (E) Fair-queue for premium launches, waitlist, partial seats, dynamic pricing.

## Estimation
```
Peak launch: 100k users, 20k seats/event → 100k select calls over a short window
Holds expire after 10 min → 100k holds/s ≈ if burst at t0..; 
Typical background: 10k QPS reads (showtimes) + few hundred seat-hold writes
```
Seat state per show: (event_id, seat_id, status, holder, hold_expires_at).

## Data model
- `shows(show_id, event, venue, datetime)`
- `seats(show_id, seat_id, zone, row, number)` static; `seat_state(show_id, seat_id, status[free|held|booked], user_id, hold_expires_at, booking_id)` 
- `bookings(booking_id, show_id, seat_ids[], status, created_at, paid_at)`
- Use **Postgres row-level locking** for seats (the strong-consistency heart).

## API design
```json
GET    /shows/{id}/seats            → seat map
POST   /shows/{id}/hold             {seatIds} → hold token + 10min TTL
POST   /shows/{id}/book             {holdToken, paymentRef} → booking (atomic seats)
POST   /bookings/{id}/cancel
```

## High-level design
```
Client → API gateway → booking service (transaction per hold)
  hold: BEGIN; SELECT ... FOR UPDATE seats; mark held; COMMIT; TTL scheduler releases
  book: verify hold + payment → mark booked → emit event (QR generation, analytics)
Scheduler: every minute, expired-holds → free seats (re-entrant, idempotent)
```
- **Inventory concurrency answer:** rely on the DB row lock for the seat (single source of truth), NOT optimistic retry loops; alternatively a Redis lock per seat for lower latency + DB as final check — the golden pattern is "Redis pre-check, DB authoritative".

## Detailed design
- **Hot seat write contention:** hold is short (10 min). For the launch peak, shard seats by `seat_id % N` across DB partitions; a booking touches few seats in the same partition (seat group).
- **Idempotent booking:** `booking_id` as idempotency key; payment callback retries safe.
- **Payment split:** reserve seat at payment start; if payment fails/timeout → free seats; if confirmed → book. (Payment patterns → Case Study: Payment.)
- **Expiry scheduler:** index `(status, hold_expires_at)`; free expirations; use lease to avoid double-free.
- **Fair queue / throttling:** rate-limit seat writes per user; a `waiting room` for launch (progressively admit) like real booking sites.
- **Observability:** seat-hold duration, conversion, oversell alert.

## Bottlenecks & follow-ups
- "Thundering herd on the same seat?" → Redis per-seat lock + queue per seat; DB is final arbiter.
- "Two users hold same seat?" → one succeeds (row lock), other gets 409/seat-unavailable.
- "Machine cannot go down mid-booking" → booking in one DB transaction; SAGA for payment (seat-hold/release compensations).
- "Distributed across shows?" → partition per show id; per-show capacity planning.

## How to say it in the interview (script)
> "Seat availability is the single source of truth in a relational store with row-level locks: a hold is a transaction that marks seats 'held' with a 10-min TTL, and a scheduler frees expired holds. Bookings are one atomic transaction that verifies the hold and payment, and I make book/cancel idempotent with a booking id. For very hot launches I add a Redis pre-check and a waiting room, while the DB stays authoritative, so we never oversell."

## Diagram

![ticketing](diagrams/png/ticketing.png)
[`diagrams/ticketing.excalidraw`](diagrams/ticketing.excalidraw).

# Case Study: Payment and Checkout System

## What is it?
Design an e-commerce checkout that takes orders, debits money via payment providers, and never double-charges even when networks retry. The interview's gift to you: **idempotency, exactly-once, and 3-phase payment state machine**.

## How to approach
1. Clarify: money safe assumptions; payment rails (card/wallet/UPI, bill), refunds, authorization vs capture model, 3-DS.
2. Split responsibilities: **order service**, **payment gateway (our own)**, **external PSP**, **ledger**.
3. The golden line: "The mandate is money safety: ops will be idempotent, and financial state is append-only."

## Requirements
- (F) Start payment, authorize (hold), capture (charge), refund, void; status returned to UI; webhooks into merchant UIs.
- (N) Correctness over speed (99.99%); no double charge ever; availability for reads A_, minus payment latency; each result recorded to audit log.
- (E) Multi-currency, partial captures, installment, cross-border FX, compliance (PCI, recons).

## Estimation
```
Transactions: 1M orders/day = ~12 QPS avg; peak 100.
Ledger rows append ~ 1.000.000/day plus reference (order->payment_info).
Store result idempotency-key→result; these rows small (KB) — trivial.
```
(Note: correctness >> scale here; analyze as money machine.)

## Data model
- `orders(id, user_id, amount, status)`
- `payments(id, order_id, psp_ref, status[auth|pending|captured|refunded], idempotency_key, amount, currency)`
- `ledger(entry_id, account, amount_cents, type, ref, ts)` — append-only double-entries.
- `psp_status_mapping` for PSP callbacks.

## State machine (draw this)
```
PAYMENT_CREATED ─ authorize → AUTHORIZED ─ capture → CAPTURED
      ↘  authorize_fail → FAILED (release)          ↘ refund → REFUNDED
```
- **Authorization** freezes the amount; capture is the actual money movement (split into parts allowed).
- **capture only once** — guarded by idempotency key + DB unique constraint `(order_id, capture_index)`.

## API design
```http
POST /payments { orderId, amount, currency, Idempotency-Key }
     -> 201 { paymentId, status: "AUTHORIZED" }
POST /payments/{id}/capture { amount? }   # one-time capture, idempotent
POST /payments/{id}/refund  { reason }
```

## High-level design
```
Checkout → order-service → create order → payment-service create payment
   → call PSP (save psp_ref) → PSP async (webhook) / callback
   → poller reconcile (periodic status check by psp_ref)
   → on success → mark captured → emit events (invoice, inventory, mail)
   Each step idempotent; DLQ/replay for failures.
```
Use a **transactional outbox**: order + payment rows are written in the same DB transaction; a relay publishes "payment_created" events to Kafka, guaranteeing exactly-once event → exactly-once worker.

## Detailed contract = idempotency
- Client sends `Idempotency-Key` in `POST`.
- Payment service stores `(key → payment row)`; a retry returns the stored record (no double charge).
- PSP retry semantics: store PSP ref; guard with unique constraint.

## Detailed design (reliability and durability)
- PSP then returns webhook; validate signature + store psp_ref mapping; idempotent processing of repeated callbacks.
- On timeout → mark `UNKNOWN`, poll; never mark failed on timeout (timeout ≠ failure).
- **Money always fits**: amounts in cents (integers); ledger append-only; reconciliation job vs PSP day-end report.
- **Audit + compliance**: immutable record with reason codes, retention.

## Bottlenecks & follow-ups
- "Webhook lost?" → active polling fallback.
- "Double-charge?" → idempotency key + unique DB constraint; never compensate blindly (ask reconciliation).
- "TPP=ups ring flash" → capture vs authorize, partial capture.
- "Currency conversion?" → FX engine, quote + settle.

## How to say it in the interview (script)
> "All money operations take an idempotency key; the payment entity has a unique constraint so a retried request returns the same original response. I use a three-state machine (created → authorized → captured) with PSP references and append-only ledger rows, and a transactional outbox relays events to Kafka for exactly-once processing. Timeouts move the row to UNKNOWN + polling rather than marking failed."

## Diagram

![payment-flow](diagrams/png/payment-flow.png)
[`diagrams/payment-flow.excalidraw`](diagrams/payment-flow.excalidraw).

# Case Study: Metrics and Monitoring

## What is it?
Collect metrics (counters, gauges, histograms) from millions of hosts/services at 10s-100s of millions of data points/sec; query them fast; alert on anomalies.

## How to approach
The three stages: **ingest → query/serve → alert** — plus the special bit **time-series DB** for metrics storage.
1. Clarify: metrics types (counter/gauge/histogram), retention (e.g., raw 15mo 5s, 6mo 1min, 1yr 5min?), cardinality (tags), alerting hooks.
2. Emphasize **downsampling + rollups** and the **write path** being the hot one (telemetry is write-heavy), not read.

## Requirements
- (F) Tagged metrics (host, service, dc), query over ranges, dashboards, alerts (thresholds, rate, anomaly).
- (N) 100M datapoints/sec ingest; queries < 1s (p95); hot-write scaling; loss tolerance (best-effort is default) with drop policy under pressure. Up to ~25M active series.
- (E) Histograms/percentiles, trace/seen correlation.

## Estimation
- e.g., 10,000 services x 400 metrics each x 30 sec?? → say 100B points/day ≈ 1.2M/sec sustained, burst 3x.
- 1 datapoint avg ~= 40 bytes raw → ~5 PB/day raw → downsample for 5:1 → ~1 PB/day retained.
- Query shape: single metric: select avg(count) from series where host in (...) over 24h → time-bounded, ~1000ms budget.

## Data model (time-series)
- Store: `(metric_name, tags) → appends of `(ts, value)`. Storage engine important:
  - **LSM / columnar** (Cassandra/ClickHouse) or **in-HMTSB** style with downsample tiers.
  - Each tag set is a `series_id` (dictionary) to save tag-level strength.
  - **Downsampling:** raw 5s → 1m → 5m; merge old tiers; queries hit the right tier.
- Single "hot" path is the writer: aggregate batches (Dedup by series), sort by ts.

## API design
```http
POST /v1/ingest { series, tags, datapoints }   # batch push
GET  /v1/query?metric=..&filter=host:web-01&range=24h&agg=p95
GET  /v1/series?metric=..                          # series registry
```

## High-level design
```
Agents (DaemonSet) → local flush (in-memory, batching) → [log/metrics ingest LB]
   → [kafka partitions by series] → [ingest workers: dedup + translate → time-series store]
Store (columnar TSDB per shard by series hash) + [rollup/aggregation tier]
Query path: API → (query planner) → scan shards/look up recent bucket → merge → compute pctl → return
Alerting: stream rule eval (check last bucket) → alert manager → channels
```
Redundancy: ingest is durable (Kafka); store is distributed across shards; alerts have own state (to avoid flapping).

## Detailed design
- **Storage partition:** by series hash for write locality; downsample maintains rollup (up to 2 tiers).
- **Cardinality control:** high-cardinality queries alert to avoid explosion (tag dry). Avoid "tags as dimension in a fixed max" design.
- **Query planning:** use time-range to pick resolution; aggregation functions (avg, p95 approximation via histograms).
- **Alerts:** evaluate continuous/per-bucket; dedupe + hysteresis + m, notification channels.
- **Correctness:** losing a few points tolerable (best-effort); never block the host agent on slow network (drop buffers).

## Bottlenecks & follow-ups
- "Sampling strategy when volume > budget?" → sample structured samples; always keep count.
- "How queries stay fast at 100B pts?" → index series registry, prune with retention, tiered rollups.
- "Alerts flaps?" → hysteresis + min duration stay before notify.

## How to say it in the interview (script)
> "Telemetry is write-heavy, so ingest is the focus: agents batch into Kafka, ingested and written into a sharded columnar TSDB keyed by series-id, then downsampled to keep the query fast. The query path uses time-tier rollups and a series-registry to serve dashboards quickly. Alerts run on rolled buckets with dedupe and hysteresis so they don't flap. Sampling is the escape hatch on volume spikes."
## Diagram

![monitoring](diagrams/png/monitoring.png)
[`diagrams/monitoring.excalidraw`](diagrams/monitoring.excalidraw).

# Case Study: Distributed Message Queue

## What is it?
Build a log/queue that producers and consumers of millions of messages/min decouple and process. The interviewer is probing **ordering, durability, consumer groups, and backpressure** more than product fluff.

## How to approach
1. Clarify protocol: point-to-point queue (each message to one consumer) or pub/sub (each consumer group) — or both.
2. State the guarantees: **ordering per partition/key**, **at-least-once** with consumer idempotency detection (see Idempotency chapter).
3. Draw it as a **partitioned log**: append-only, consumers track offsets.

## Requirements
- (F) Produce/consume, per-key ordering, replay from offset, consumer group, TTL/retention, DLQ.
- (N) Throughput 100k+ msg/sec per topic; end-to-end latency < 100ms; durable (msg not lost after ack); brokers can crash.
- (E) Exactly-once option, multi-topic, schema registry, metrics.

## Estimation
```
300k msg/s; avg msg 200 B text => write rate 60 MB/s → brokers must keep up
Retention 7 days => data ~535 GB;  across multiplex broker nodes
    → partition plan: 6-12 shards (partitions); consumers to 3x partitions for parallelism.
```

## Data model & topic
- Topic = list of **partitions** (ordered log). Message = `offset(long), key(optional), value`.
- **Partition = ordering unit.** Same key ⇒ same partition ⇒ strict per-key order.
- `consumer_group` tracks per-partition **offset** = checkpoint. Conside Idempotency.

## API design
```http
POST /topics/{t} { key, value }            # produce
POST /consumer-groups/{g}/commit { offsets } # consumer checkpoint
GET  /topics/{t}/partitions/{p}?offset=..    # fetch by offset
```

## High-level design
```
Producers → [LB → broker (leader partition)] → append to segment log (RAFT replicate to N-1)
  → consumers poll by offset → consumer-group coordinator assigns partitions → offset commit
Partitions leaders carry writes: replication via write-ahead log to followers (Raft-ish), min-ISR = acks.
```
- **Throughput trick to mention:** keep append-only logs (no random access on write), use page-cache-friendly writes, zero-copy reads.

## Detailed design
- **Ordering:** one consumer per partition (within a group) to preserve key order; multiple consumers → partitions map deterministically.
- **Durability:** leader fsync + replicate to ISR (in-sync replicas), commit when ISR = quorum; `acks=all` for producers.
- **Replay & offset commits:** consumer commits offset after processing (at-least-once — duplicates possible → consumer must be idempotent, e.g., by key).
- **Exactly-once** = transaction marker in the log + consumer detect (Kafka transactional/idempotent producer).
- **DLQ:** message with no consumer after N retries → routing DLQ topic, monitor level.
- **Backpressure:** bounded quotient; slow consumer → its partition retains (offset lags); alerts on lag.
- **Tombstones/retention**: retention by time; compact topics by key (log compaction).

## Bottlenecks & follow-ups
- "Ordering across keys?" → cannot have strict global order at scale; promise per-key only.
- "Broker crash?" → leadership via Raft across replicas; offsets persist.
- "Hot partition, unbalanced load?" → re-partition key design (compound keys) or heavier key distribution, and use more partitions than servers.
- "Exactly-once involves 'transactional id' etc." → keep honest: at-least-once + idempotent consumer accepted widely.

## How to say it in the interview (script)
> "I'll design a partitioned append-only log: producers write to a leader broker partition, replicated to a quorum of ISRs, and consumers in a group each own partitions by offset, giving per-key order. I get at-least-once + idempotent sinks for monotonic; optional transactional markers give exactly-once streams. Failover is Raft-leader across replicas, retention/compaction by age or key, and DLQ for poison messages."

## Diagram

![message-queues](diagrams/png/message-queues.png)
[`diagrams/message-queues.excalidraw`](diagrams/message-queues.excalidraw) (Chapter III) and `distributed-transactions`.

# Case Study: Photo App (Instagram)

## What is it?
A media social app: upload photos/videos, follow, home feed, explore, stories, likes/comments, notifications. It's "Twitter + media pipeline + object store".

## How to approach
Reuse Twitter feed design (fan-out hybrid) and add the **media upload pipeline (transcode/resize, CDN, metadata)**, stories (24h TTL), explore/search. Drive the interview to reuse patterns — that's a strength signal.
1. Clarify: focus feed or also explore/stories? media sizes? scale (users)?
2. Feed = Case Study: Social Feed. Media = object store + CDN + processing queue. Stories = TTL + short CDN. Explore = ranking + embedding vectors.

## Requirements
- (F) Upload media + caption, follow, home feed, like/comment, notifications, stories (24h), explore.
- (N) Feed latency < 300ms (read-heavy 100:1), media global delivery via CDN, availability over strict consistency, content moderation async.
- (E) Search, DMs (see WhatsApp), ads.

## Estimation
```
500M MAU; 50M posts/day; 1 media each (2 MB avg after resize; stored 3x) → ~300 TB/day raw→ CDN offload
Read:write feed 100:1; media GETs served overwhelmingly by CDN
Cache hot feed per user (Redis) — see feed study numbers
```

## Data model
- `posts(post_id, user_id, caption, media_refs, created_at)`
- `media_objects(media_id, raw_ref, sizes, hash)`
- `stories(story_id, user_id, media_ref, expires_at)`
- Feed = Redis timelines (Social Feed case); follows graph.

## API design
```http
POST /upload { chunk, uploadId, index }   # chunked multipart, idempotent
POST /posts { caption, mediaRefs }
GET  /feed?cursor=..
GET  /explore?cursor=..
```

## High-level design (pieces)
```
[Upload] client → media service → object store (raw) → [processing queue]
   → workers: resize (S/M/L), transcode video, blur/hash for moderation, extract thumbnails
   → metadata DB (post_id, media_refs, user, ts) + [index CDN]
[Feed] same as Social Feed (push fanout hybrid, Redis timelines, outbox)
[Stories] short-lived object store keys TTL 24h + CDN; row with story_id, expires_at
[Explore] embeddings service (pca/vectors) + ANN (FAISS) search index → ranked posts
```
- **Media CDN flow:** uploads are chunked multipart → CDN edge push/pull; served from edge; if a country loads via regional CDN.

## Detailed design
- **Idempotent uploads:** client uploads chunk with `uploadId`, finalize once; dedupe identical chunks.
- **Async moderation:** blur-safety via ML queue before public feed; captions flagged.
- **Feed cache** — see Feed case (write fan-out for normals, read merge for celebrities).
- **Stories atomic**: single row insert; TTL cleanup cron; CDN invalidation on delete.
- **Explore** — vector similarity at scale: approximate nearest neighbor (FAISS/HNSW), weekly embeddings, freshness filter.

## Bottlenecks & follow-ups
- "CDN misses under launch?" → pre-warm CDN for trending posts; edge pushes on hot detect.
- "Viral video conversion is CPU-bound" → processing queue autoscale; prioritize thumbnails quickly, full transcode async.
- "Region latency for uploads" → regional upload buckets + replication to global CDN edge.
- "Feed cold cache on holiday spike?" → read-merge fallback (backfill) per earlier case.

## How to say it in the interview (script)
> "I'd reuse a Twitter-style feed (fan-out write hybrid, Redis timelines). Media goes to an object store, async workers resize/transcode and push to CDN edge; uploads are idempotent chunked multipart. Stories are TTL-objects plus a 24h expiry sweep. Explore uses embedding + ANN index refreshed weekly. All feed reads hit the CDN/cache tiers, and availability beats strict consistency for this content."

## Diagram

![instagram](diagrams/png/instagram.png)
[`diagrams/instagram.excalidraw`](diagrams/instagram.excalidraw).

# Case Study: Search Engine

## What is it?
Quick lookup: data ingested into an **inverted index**, queries answered fast, plus ranking (BM25), typo handling, filters. Candidates often panic — decompose into crawler (already done), parser, indexer, query/ranker.

## How to approach
1. Clarify scale of corpus (billions of docs), freshness needs (seconds for updates?), ranking needs, filters (lang, date).
2. Explain the three stages: **Index building (offline)**, **Serving (online)**, **Ranking model**.
3. Show the **inverted index** (term → postings list) as the core; distributed via shards.

## Requirements
- (F) Query by term/phrase; OR/AND; rank by relevance; filters (lang, date); pagination; typo-tolerant.
- (N) Query qps high (e.g., 50k QPS); latency < 200ms; crawl interval typical; strong freshness for news index.
- (E) Spelling suggestions, snippets, analytics.

## Estimation
```
100B pages; avg 20 unique terms/doc → 1-5 postings entries/doc.. let's:
postings volume ~ 100B x 30 = 3T entries; store termID→list; use compression (Delta/vByte) ≈ 1.5KB/doc compressed
Query qps = 30k, each touches few postings (avg 0-5k entries) → era of read-mostly; shards serve separately
```
- Outline: Map stage counts per-token freq, Reduce stage groups, posts unsorted.

## Data model & structure
- **Inverted index:** `term → postings list [(docId, termFreq...)]`. Compressed. Document store (id → content/fields) for snippets.
- **Forward index** optional (term freq per doc) for ranking features.
- **Segment-based** (like Lucene): append new docs to a new segment; merge periodically; delete = tombstone.

## API design
```http
GET /search?q=terms&filters=lang:en,after:2026-01-01&page=1
    -> { results: [{docId, title, url, snippet, score}], total }
GET /suggest?q=term&top=5        # typo corrections
POST /index { docId, fields }    # near-real-time doc update
```

## High-level design
```
[Offline] crawl/corpus → parse (tokenize/normalize, stopwords) → build inverted index → segment store (HDFS/S3)
   → indexer shards by term-range; each shard hosts a sorted segment set
[Serving] query → parse (query grammar) → term lookup → [Executor: per shard: 
   iterates postings, applies BM25 / filters] → merge top-K from each shard → rank → order → snippets → result
   plus cache for hot queries; spelling via edit-distance dictionary
```
If using sharding by term: each shard covers all terms of a subset; query fans to all shards (classic "term-partition"). The alternative: **doc-partition** (each shard full index for a subset of docs) — queries go to every shard and merge; doc-partition is simpler for neutral top-K.

## Detailed design
- **Ranking:** BM25 (okapi) of term frequency + idf, field boosts (title > body); freshness decay; personalization/click features.
- **Typo & suggestions:** prefix trie for autozoom; bigram/trigram index for "did you mean" correction sugarpot.
- **Freshness:** near-real-time index — small in-memory segment updated by change events (CDC via the pipeline), merge async; bulk for historic.
- **Scalability:** shards docs; merge by top-K; query fan-out; cache top queries.
- **Failure:** index replica per shard (leader serves reads); loss of segment → rebuild from S3 snapshot + recent changes replay.

## Bottlenecks & follow-ups
- "Phrase matching cost high?" → positional index or n-gram first steps, plus trainer idf facts.
- "Sparse trends hot term?" → cache top query results per prefix (memoize), warm-up.
- "Freshness vs rebuild": segmented index with in-memory buffer = seconds; full rebuild hours.
- "Multilingual analysis?" → analyzers per language in a single index.

## How to say it in the interview (script)
> "The corpus is transformed into an inverted index split across shards, built offline and refreshed with in-memory segments. Queries fan out to shard executors that intersect postings and score with BM25; results are merged into top-K with a freshness/recency boost. A trie-based suggester fixes typos, and CDN/Redis caches hot terms. Doc-partition for neutrality, term-partition for recall is my sharding choice depending on query pattern."

## Diagram

![search-engine](diagrams/png/search-engine.png)
[`diagrams/search-engine.excalidraw`](diagrams/search-engine.excalidraw).

# Case Study: Distributed Cache

## What is it?
A high-throughput in-memory key-value cache that sits between app and DB to cut read latency and DB load. Also the stage for "cache stampede / consistency / eviction" questions.

## How to approach
1. Clarify: in-process vs shared remote cache? Consistency synced with DB? TTLs? Read-heavy?
2. The big decisions: **consistency model (cache-aside vs write-through)**, **eviction policy (LRU)** and scale-out & failure behavior (stampede).
3. Design: API (GET/SET/INCR/TTL), sharding (consistent hashing to minimize invalidation waves), replicas for availability, multiplexing.

## Requirements
- (F) get/set/delete, TTL, atomic incr/decr, eviction (LRU); optional set-exists.
- (N) sub-ms p99 read, scale to 1M ops/sec, survive node churn, minimal key invalidation on resize.
- (E) Compression, multi-get, read-replicas for hot regions.

## Estimation
```
1M ops/s peak; each key ~ 50 bytes value ~ 1 KB
Cache 80% of read load; hundreds of node slots; memory per node 64GB
```

## Data model
- Key → value blob; metadata: `ttl`, `version`, `evict_epoch`.
- Slab allocator per node; LRU list per slab for bounded memory.
- Key hashed on a consistent-hash ring; virtual nodes for spread.

## API design
```http
GET    /cache/{key}          # miss -> 404 -> caller falls back to DB
SET    /cache/{key} {value} [ttl]
INCR   /cache/{key}
DELETE /cache/{key}
```

## High-level design
```
App layer → [cache client/library → consistent-hash ring → cache nodes]
               node holds in-memory dict + LRU/freelist + TTL/slab allocator; + a
               [warm replica] optional (evicted-on-write-node) for availability
```
- Node stat: connection multiplexing (single port), friendly ETW: only O(1) LRU on eviction.
- No disk persistence by design (crash → cache warm-up vs DB).

## Detailed design
- **Consistent hashing + virtual nodes** → minimal rehash on add/remove; clients route by key hash.
- **Eviction:** LRU approximated; TTL natural lazy expiry; explicit `delete` on invalidation linked from DB writes (the "write-through / cache-aside follow DB update").
- **Cache stampede:** hot key expires → 100k reqs hit DB. Mitigate: **lock/single-flight per key**, jittered TTL, or background refresh ("refresh ahead").
- **Cheese/negative caching** — cache DB misses briefly with a sentinel to avoid spam.
- **Read replicas** per shard for availability; but be cautious of multi-key consistency / cross-shard ops (avoid them at this layer).

## Bottlenecks & follow-ups
- "Machine join/leave storms?" → virtual nodes + replication factor adjust minimally.
- "Hot key?" → key sharding by hash but also per-key counter split (key#1..N).
- "Cache poisoning / stale data?" → TTLs, version tags, or write-through + immediate cache delete on DB write.
- "Eviction when full?" → consistent LRU; metrics on hit rate to catch upgrades / capacity.

## How to say it in the interview (script)
> "A shared, in-memory cache fronting the DB, with consistent-hashing shards for minimal cache storms on scale changes. Reads are cache-aside; writes are either write-through (DB update then cache set) or cache-delete then lazy load to prevent palatable staleness. I handle stampedes with single-flight + jittered TTL and cache negatives briefly. LRU eviction and TTLs keep the working set bounded."

## Diagram

![caching](diagrams/png/caching.png)
[`diagrams/caching.excalidraw`](diagrams/caching.excalidraw).

# Case Study: API Gateway

## What is it?
A single entry point for all client traffic in front of many backend microservices. It handles **routing, composition, authentication, rate limiting, and protocol translation** so backend services stay simple and consistent.

## How to approach
1. Clarify scope: is it just routing (L7 reverse proxy) or does it also do auth, rate limiting, request/response transformation, and aggregation (BFF)?
2. State the two design axes: **where** the gateway sits (edge vs service mesh) and **what** it does (routing vs full security + aggregation).
3. Draw: Client → API Gateway → (auth + rate-limit + transform) → Services. Emphasize that the gateway is on the hot path — keep it thin and stateless.

## Requirements
- (F) Route requests to the right service based on path/host.
- (F) Enforce auth (JWT/OIDC) and rate limits; optionally aggregate multiple backend calls into one response.
- (N) Low added latency (< 5 ms p99); horizontal scaling (stateless, config-driven); zero-downtime config/route updates; observability.
- (E) TLS termination, request/response transforms, WebSocket upgrade, canary traffic splits.

## Estimation
- e.g., 200k RPS aggregate across all APIs -> 20-40 gateway instances on ~4 cores each (2-4 k RPS/instance). No state, so add instances freely behind a global LB.
- Each request crosses the gateway exactly once; cache JWKS + permission decisions in-memory to keep auth cheap (~1 ms).

## Data model
- Route table (config): `pathPrefix -> service:port`, matching rules (exact/prefix/regex).
- In-memory: JWT verification keys, local rate-limit shards, circuit-breaker state per dependency.
- For sticky features (WebSocket), a session map routes back to the same backend instance.

## API design (the gateway's own surface)
```
Client -> GET /api/orders           (gateway -> orders_svc)
Client -> GET /api/orders/:id/recmd (gateway fans out to 3 services + merges)
Errors: 401 (auth), 429 (rate limit), 503 (circuit open)
Gateway-reserved routes: /__health, /__config/version
```

## High-level design
```
Client -> [Global LB] -> [API Gateway (stateless, many replicas)]
                             |-- route table (pushed config)
                             |-- auth: JWT verify / IdentitySvc (cached)
                             |-- rate limit: Redis token bucket
                             +-- forward -> Orders / Payments / Catalog ...
```
Gateways share configuration from a config service; each replica is stateless, so scaling = more pods behind the LB.

## Detailed design
- **Routing:** exact/prefix match against route table; unknown paths -> 404. Weighted routing for canary (5% to v2).
- **Auth:** validate JWT signature + expiry locally (no round trip), check scopes, forward user id to backend headers.
- **Rate limiting:** token bucket per (API key, endpoint); Redis Lua for atomic check-and-consume; write `X-RateLimit-Remaining`.
- **Aggregation/BFF:** one endpoint fans out to 2-3 services with concurrency and merges (saves mobile clients round trips).
- **Failure handling:** circuit breaker per service (fail fast), timeouts + retries with idempotency headers, degrade with partial response + `X-Partial-Result`.
- **Observability:** propagate `request_id`, access logs (latency, status, target), tracing span per downstream call.

## Bottlenecks & follow-ups
- "Why not have clients call services directly?" -> auth + rate-limit repeated everywhere, versioning, aggregation for mobile.
- "Gateway is a single point of failure?" -> stateless + N replicas + no session in gateway; config updates async (never blocking).
- "Too slow to compose many calls?" -> safe-GET caching at the edge, or split BFFs per client type.

## How to say it in the interview (script)
> "I'll put a stateless API gateway at the edge — it routes by path, verifies the JWT locally with cached keys, applies Redis token-bucket rate limits, and fans out a few reads with concurrency for the mobile client. It's the only place that holds a route table and auth config, so backends stay simple. Being stateless, I scale it horizontally under an internal LB, and I add per-service circuit breakers and request IDs so one slow backend can't take down the whole edge."

## Diagram

![api-gateway](diagrams/png/api-gateway.png)
[`diagrams/api-gateway.excalidraw`](diagrams/api-gateway.excalidraw).

# Case Study: Event-Driven Order Pipeline (Outbox + SAGA)

## What is it?
An order system that must update its own state and notify other services (inventory, payment, shipping) reliably — without coupling or data loss. Two named problems: the **dual-write problem** (DB + separate event bus) and **distributed transactions** (multiple services must all succeed or be undone).

## How to approach
1. Frame it: "I need atomicity between the order row and the event that announces it, and end-to-end consistency across services."
2. Solve the dual-write problem with the **outbox pattern** — write order + outbox event in the same DB transaction.
3. Solve cross-service consistency with a **SAGA** — each service does a local transaction then publishes the next event; on failure run *compensations* of the previous steps.

## Requirements
- (F) Every new order produces inventory-reserve, payment, and shipping events, in order; a failure rolls back the previous steps.
- (F) No event is lost if the process crashes after writing the DB row.
- (N) At-least-once delivery with idempotent consumers; order of events preserved per order; eventually consistent across services.
- (E) Retry with dead-letter for poison events; tracing across services.

## Estimation
- 100k orders/day -> ~5 events each -> ~700k/day peak; thousands of QPS on the outbox publisher. Outbox rows purged with TTL.
- Bus must handle bursty order spikes with minimal retry backpressure.

## Data model
- Orders service table + **outbox table** in the same DB:
```
outbox(id, agg_id, event_name, payload, created_at, published_at NULL)
```
- `event_log` for replay; `saga` table to track step state and compensations.

## API design (events as the contract)
```
{ "event": "order.created", "order_id": "o_123", "user_id": "u9",
  "items": [...], "amount": 49.99, "occurred_at": "...", "trace_id": "t1" }
```
Compensations are the same events with `"compensating": true`, consumed by the SAGA orchestrator.

## High-level design
```
[Order svc] -> (txn: order + outbox) -> poller/CDC -> [Kafka]
    -> Inventory   (reserve -> ok / out-of-stock)
    -> Payment     (charge  -> ok / failed)
    -> Shipping    (reserve courier)
SAGA orchestrator tracks state; on failure sends compensating events backward.
```
Two flavors: **orchestration** (central coordinator — easier to debug) vs **choreography** (each service emits the next event — fewer hops, harder to reason) — say you start orchestrated.

## Detailed design
- **Outbox reader:** a poller (every 100 ms) or **CDC** (e.g., Debezium reading the binlog) publishes pending outbox rows to Kafka in order and marks `published_at`. This makes "DB commit AND notify" atomic.
- **Exactly-once effect:** consumers dedupe on `event_id`; retries for transient; dead-letter queue after N tries.
- **SAGA coordinator:** persisted table (`saga_id, order_id, state, current_step`); each step = command + compensating command (`cancelReserve`, `refund`). On timeout, run compensating commands backward with backoff.
- **Ordering:** partition key = `order_id` so one order's events are ordered and stuck in one partition.
- **Failure handling:** idempotent refunds, retry budgets, DLQ + alert, exactly-once-effect via dedupe.

## Bottlenecks & follow-ups
- "What if debit/credit fire out of order?" -> single partition per order + version/state.
- "What if the SAGA dies mid-way?" -> coordinator persisted, idempotently restartable steps.
- "Outbox poller too slow?" -> CDC instead of polling, batch publish, partition by aggregate.

## How to say it in the interview (script)
> "The key pivot for me is the outbox pattern: I write the order and its event in the same DB transaction, then a CDC reader streams outbox rows to Kafka. That makes the DB commit and the notification atomic — no dual-write problem. For the multi-service workflow I use an orchestrated SAGA: each step is a small local transaction, a coordinator tracks state, and on failure I run compensations — cancel reservation, refund payment. Every consumer is idempotent, poison messages land in a DLQ, and per-order partitioning keeps ordering."

## Diagram

![event-order](diagrams/png/event-order.png)
[`diagrams/event-order.excalidraw`](diagrams/event-order.excalidraw).

# Case Study: Time-Series Database

## What is it?
A database that ingests high-frequency timestamped samples (metrics, IoT, logs, prices) and serves range + aggregation queries. Unlike an OLTP store it must be **write-optimized, append-only, and good at time-window aggregations**.

## How to approach
1. Schema is a **series** (metric name + labels) with values over time; maintain an **inverted index over series labels** and **columnar chunks over time**.
2. Storage is append-only; recent data lives in memory (WAL), flushed to compressed blocks; old blocks get merged, downsampled, and TTL'd.
3. Queries do a range scan over the matched series and aggregate in-memory with vector ops.

## Requirements
- (F) Append timestamped values per (metric, labels) — millions of series.
- (F) Query any time range: `avg/count/min/max/percentile` per metric with label filters; latest value per series.
- (N) Low write amplification; hot recent range resident in memory; horizontal scale; hundreds of millions of points/sec ingest.
- (E) Downsampling + retention tiers (7d raw -> 30d @1m -> 1y @1h), backfill.

## Estimation
- Ingest: 1M series x 1 sample/s = 1M writes/s; at ~16 bytes/sample plus 24 bytes overhead -> ~40 MB/s, ~6-10 TB of raw/day on a very large deployment. Downsampling cuts it ~60x.
- Query: thousands of aggregate queries/s, each scanning a bounded time range.

## Data model
```
series: (name, labels{k:v}, ts, value)
chunks: [ts_start, ts_end] -> compacted []values + delta-encoded timestamps
ts_index: labelset -> seriesId        (inverted index)
retention: raw_7d, 1m_for_30d, 1h_for_1y
```

## API design
```
POST /write  { "metric": "latency", "ts": "2026-...", "value": 0.1, "labels": {"host":"a"} }
GET  /query?metric=latency&start=..&end=..&agg=avg&step=1m&host=a
GET  /query/latest?metric=latency&labels=host=a
```

## High-level design
```
[producers] -> [ingest: buffer + WAL] -> [memory chunk]
              -> flush -> [columnar blocks]
              -> [compaction + downsampling + TTL]
[query] -> [inverted label index] -> [range over blocks] -> [vectorized aggregation]
```
This is the shape of Prometheus / Influx / Timescale: hot writes in memory, cold read-optimized history on disk.

## Detailed design
- **Ingest:** batched + WAL; append to the in-memory chunk, flush hourly to a compressed block; sharding by series hash.
- **Label index:** series identity -> a set of blocks; new series learned at ingest time; high-cardinality bounded.
- **Compression:** XOR/delta encoding; ~10x reduction over raw doubles → smaller storage + faster scans.
- **Query:** resolve series from index, load only matching time chunks, vectorized compute for avg/percentile; hottest ranges cached.
- **Downsampling/TTL:** background jobs produce coarser-resolution blocks and delete raw; retention tiers as config.

## Bottlenecks & follow-ups
- "High-cardinality memory blowup?" -> cap cardinality per series, sampled series, or shard by series hash.
- "Read heavy?" -> cache hot ranges; columnar layout so scans read only needed time columns.
- "Percentiles too slow?" -> precompute t-digests / histograms at ingest.

## How to say it in the interview (script)
> "I build the store around series — each metric name plus its label set — with an inverted index mapping labels to which chunks hold its data. Writes are append-only into an in-memory chunk buffered by a WAL, then flushed to compressed, time-ordered blocks. Queries first resolve the label filter, then scan only the matching chunks and aggregate using vectorized ops. I add downsampling and TTL tiers so storage stays small, and I keep the hot recent range in memory."

## Diagram

![time-series](diagrams/png/time-series.png)
[`diagrams/time-series.excalidraw`](diagrams/time-series.excalidraw).

# Case Study: Real-Time Analytics Dashboard

## What is it?
A system that ingests high-frequency events (clicks, plays, orders, metrics) and serves near-real-time **counts, funnels, and trends** on a dashboard with fresh-at-seconds.

## How to approach
1. Classic pipeline: **stream -> window -> aggregation -> OLAP serving**; freshness target decides tech (5 sec for counts, minutes for funnels).
2. Decide aggregation model: **pre-aggregate per bucket** (upserts to a KV) vs **store raw + query-time aggregation** for flexible drill-down.
3. Trade-off: freshness and cost of pre-aggregation vs query flexibility.

## Requirements
- (F) Ingest event streams continuously (100s of millions/day), aggregate by time dimensions and attribute keys (region, device, page).
- (F) Dashboard trends with thresholds; alerts on metric crossing a value; rollups by hour/day.
- (N) End-to-end freshness in seconds; high write QPS, moderate read QPS; availability > 99.9%.
- (E) Team-level permissions, raw retention, export.

## Estimation
- 1B events/day ~ 11.6k/s; each event ~200 B -> ~2.3 MB/s ingested at peak. 100M clicks/s pre-aggregated to 10k buckets/s with per-minute resolution.
- Serving: a few thousand dashboard reads/s with ~100 ms p99.

## Data model
```
raw: event(id, ts, dims{k:v}, value)     [stream, retained briefly]
bucket: (granularity, dims(product, region), ts_start) -> counters  [KV / columnar]
rollups: (1m) -> (1h) -> (1d)
```

## API design
```
POST /events        { "type":"click", "ts":..., "dims":{"page":"p1","region":"IN"}, "value":1 }
GET  /dash/trends?metric=clicks&gran=1m&from=..&to=..&by=page
GET  /dash/threshold?metric&op=gt&val=..  (alerts)
```

## High-level design
```
[clients] -> [edge write API] -> [Kafka] -> [aggregator (window + bucketing)]
                                                  |--> [KV/OLAP store of buckets]
                                                  |--> [alert rules]
[dashboard] -> [query API] -> [KV bucket store] -> [tile aggregation]
```

## Detailed design
- **Streaming aggregation:** window aggregator consumes Kafka, upserts per (granularity, dims) buckets; μ de-dup with Kafka offsets.
- **Rollups:** hourly job computes hourly/daily; keeps query tier small.
- **Query:** merge from the tile/bucket store across time ranges; safe to compute `sum` incremental.
- **Alerts:** rule engine checks bucket deltas; throttle so a spike alerts once, not 100 times.
- **Storage:** columnar + compression; retention tiering; KV for the hot minute buckets; time-series store for the rest.

## Bottlenecks & follow-ups
- "Late-arriving events in the bucket?" -> window + allowed-lateness reprocess (re-up the bucket) backed by offsets.
- "Hot dimension (a page spiking)?" -> fan-out bucketing by dimension-hash then merge at query time.
- "Freshness vs cost?" -> two tiers: seconds-old tiny hot buckets and hourly rollups.

## How to say it in the interview (script)
> "Events go to Kafka, and a streaming aggregator turns them into bucketed counters — by minute, dimension keys like page and region — so the dashboard query tier is small. I keep two tiers: hot buckets updated within seconds and hourly rollups for long trends. Alerts run on the bucket stream with throttling. If a dimension blows up I split the bucket key and merge at query time. This keeps dashboards sub-second while costing modest storage."

## Diagram

![analytics](diagrams/png/analytics.png)
[`diagrams/analytics.excalidraw`](diagrams/analytics.excalidraw).

# Case Study: Collaborative Editor (Google Docs)

## What is it?
A multi-user document editor where many people edit the same text at once and everyone converges to the same content, with at-most low-delay sync and conflict resolution.

## How to approach
1. Nail the concurrency model up front: **CRDT vs Operational Transformation (OT)** — this is the heart of the question.
2. Decide transport (WebSocket), persistence (append-only versioned document), and presence (cursors).
3. Simplify: OT with a single server is usually the presentation that fits an interview; CRDT is the resilient alternative.

## Requirements
- (F) Multiple users edit simultaneously; concurrent edits merge; each user sees a consistent doc.
- (F) Cursors and presence (who is where); version history + undo.
- (N) Sync latency < 100-300 ms; eventual consistency; must survive disconnects/reconnects; model scales to groups of ~20-100 collaborators/doc.
- (E) Comments, revisions/diffs, permissions.

## Estimation
- Document of a few hundred KB of text; edits a few per second per user; each op ~100 B; 100 users/doc peak -> few K ops/s per doc hotspot. Documents sharded by doc id across collab servers.

## Data model
- **OT:** `doc -> list of ops {op_id, type, position, content}`; server transforms convo and broadcasts. Timeline stored in `op log` (version per user = last seen op index).
- **CRDT:** each char has a unique id; peer merges by id order, so no transform needed; struct is a linked list / YATA / RGA tree.

## API design
```
WS /collab/:docId   -> stream of ops (JSON)
{ "seq": 12, "type": "insert", "pos": 44, "content": "hi", "author": "u1", "v": 5 }
GET /doc/:docId/history?since=v3    (catch-up after reconnect)
GET /doc/:docId                     (initial load)
```

## High-level design
```
[User A]  <--WebSocket-->  [Collab server: room registry + OT/CRDT engine]
[User B]                    |--> [Versioned doc store (append-only)]
   ...
                            `--> broadcast transformed ops to the room
```
State: presence (active users), doc versioning, op log.

## Detailed design
- **OT flow:** each op gets a sequence; the server applies, transforms against concurrent ops, appends to log, broadcasts. Clients maintain `version = last applied seq` and send ops with that; server transforms future ops to match.
- **Undo/redo:** a stack of inverse ops (subject to transformation).
- **Reconnect catch-up:** client sends last `v`; server replays the log tail. If too big, send snapshot + ops.
- **Snapshots:** periodic full-doc snapshot to keep log bounded; version = (snapshot_v, index).
- **Cursors:** ephemeral presence sent separately, not part of the log.
- **Persistence:** document log in Cassandra/Postgres range table; snapshot in object store; reads from cache.

## Bottlenecks & follow-ups
- "Doc hotspot? idle rooms never sync?" -> shard docs by hash; per-room server affinity; idle rooms shed and re-load from snapshot+log.
- "Offline long then burst?" -> send ops in batches with logical order; cap log tail fallback to snapshot.
- "Scalability far beyond 100 users/doc?" -> move to CRDT with no central bottleneck, or sub-doc granularity.

## How to say it in the interview (script)
> "Real-time collab is a concurrency question. I'll use OT over a WebSocket: each edit becomes an operation with a sequence number, the collab server attaches consistency and transforms ops so everyone converges, and it broadcasts to the room. I keep a versioned op log plus periodic snapshots, so reconnecting is cheap. Cursors are ephemeral presence, kept out of the log. If I needed to scale far beyond a small room, I'd switch to CRDTs — no transform server needed, only convergence is guaranteed by construction."

## Diagram

![collab-editor](diagrams/png/collab-editor.png)
[`diagrams/collab-editor.excalidraw`](diagrams/collab-editor.excalidraw).

# Case Study: Hotel / Room Booking (Airbnb / Booking.com)

## What is it?
A booking system with **search over inventory, per-date availability, dynamic pricing, booking transaction, and calendar sync** — the ticket-booking pattern plus calendar/host complexity.

## How to approach
1. Reuse the ticket-booking pieces (hold, inventory, transaction) but add the two hotel-specific parts: **search by dates/location/price** and **the host calendar** (an inventory of room·date cells).
2. Availability = a matrix (room × date). Search filters inventory by date range and price, then ranks.
3. Booking = hold dates -> create booking -> payment -> confirm; compensating release on cancel/expire.

## Requirements
- (F) Search listings by city, dates, guests, price, amenities; show live availability + price.
- (F) Book a specific range of nights with payment; hold until confirmed; confirmation + it appears in both guest and host calendars.
- (N) Availability must not be oversold (unique cells); search latency P99 < 300 ms; booking p99 < 2 s; high availability.
- (E) Cancellation policies, dynamic pricing, reviews, multi-calendar (guest/host).

## Estimation
- 10M listings; ~5% active per day; 50M searches/day (~600 QPS avg, bursty), each scanning filtered candidates; 1M bookings/week peak; inventory matrix ~ (listings x 365) rows with a sparse cells index.

## Data model
```
listing(id, host_id, lat/lng, base_price, max_guests, location_id)
availability: (listing_id, date) -> count         [timeseries-ish, sparse]
price: (listing_id, date) -> override or base     [calendar]
booking: (id, listing_id, guest_id, checkin, checkout, status, total)
```

## API design
```
GET /search?city=..&checkin=..&checkout=..&guests=..&price_min=..&price_max=..
GET /listings/:id/calendar?start=..&end=..
POST /bookings  { listing_id, dates, guests }  -> hold id (idempotency via client token)
POST /bookings/:id/confirm
DELETE /bookings/:id (cancellation -> returns availability)
```

## High-level design
```
[guest] -> [search API] -> [filter: geo + inventory + price index] -> [rank]
[guest] -> [booking API] -> [transaction start: lock listing range]
   -> [create/pay/confirm] -> [release locks] -> [update calendar]
[host]  -> [calendar API] -> [block / price / availability]
```

## Detailed design
- **Search:** index by city/location (geohash prefix), filter by dates via a bitmap over the availability matrix (each date a bit), price range via a secondary range index. Materialize/denorm to listing-with-price ranges.
- **Availability** stored as cells (listing, start, end, count) enabling date-range lookups; write is cheap because only hosts change rarely.
- **Booking transaction**: open idempotency sales + derive price from calendar; within a transaction check availability for every night (bitmap AND), decrement cell counts and block; then payment; on payment fail -> rollback cells. Use a coordinator (inventory service) with locks;
- **Hold/expiry**: temporary holds (e.g., 5-10 min) hold inventory, expire and release on timeout, retry with fresh token.
- **Pricing**: list price from calendar as base with markups (weekend, occupancy); dynamic pricing edits the calendar price column.
- **Idempotency**: `client_token` key on bookings so retries do not double-book.

## Bottlenecks & follow-ups
- "High-frequency same-listing writes?" -> single-host write path: availability merge/upsert + locks on (listing,date) cells; the "hot date" is solved by strong row locking on the matrix.
- "Expensive inventory check?" -> check with bitmaps (AND across dates) O(d); writing is rare.
- "Double-click booking?" -> idempotency key + checkout guard, so a crash replay can't double.

## How to say it in the interview (script)
> "It's ticket booking plus a calendar. Search is geo + an availability bitmap over (listing x date), with a price range filter; booking is a two-phase hold: reserve every night in the inventory matrix, then confirm via payment within a timeout — the same idempotency key on the request so retries don't double-book. Calendar writes come from the host, conflated via cells. I'll keep holds browser-expiring and transactions small by isolating the inventory row per listing."

## Diagram

![hotel-booking](diagrams/png/hotel-booking.png)
[`diagrams/hotel-booking.excalidraw`](diagrams/hotel-booking.excalidraw).

# Case Study: Food Delivery (Ola, Zomato, DoorDash)

## What is it?
Order food from restaurants; driver delivers hot. The challenge is **real-time matching + tracking + ETA**, not the shopping cart itself.

## How to approach
1. Split into four flows: order placement → restaurant fulfillment → driver dispatch (matching + ETA) → live tracking until delivered.
2. The interesting half is the **dispatch**: candidates via geospatial index, ETA via driving time, and matching (assignment) — then track drivers and push updates.
3. Mention the two hard consistency needs: restaurant inventory/acceptance (who accepts) and honest ETAs.

## Requirements
- (F) Browse/search menu, place order, track delivery live (map), pay.
- (F) Order → restaurant confirmation → driver assignment → delivery complete → rating.
- (N) Order-to-confirm p99 < 5 s; tracking refresh ~1-5 s; ETA reasonable; driver state consistent; handles spikes (lunch).
- (E) Surge, multi-restaurant orders, cancellation mid-flight.

## Estimation
- 1M orders/day; 60-80% during 12-2pm and 7-9pm (5k-20k orders/hour peak). Drivers: ~100k. Tracking: fleet positions every 5-30 s → ~2k/s updates.
- Geo index membership: active drivers per city shard (lat/lng grid / geohash).

## Data model
```
order(id, user, restaurant, items, status, timestamps, eta)
driver(id, status[idle|busy], loc(geo), order_id)
restaurant(id, menu, prep_time, location, busy_flag)
messages: (order_id) ordering
position: (driver_id, ts, lat, lng)   -> streaming
```

## API design
```
REST: GET /restaurants?latlng&…, POST /order {items, addr}, POST /order/:id/cancel
      services: POST /order/:id/accept (restaurant), 
                WS /track/:orderId -> driver+eta updates
      internal: dispatch/match, driver pickup/deliver
```

## High-level design
```
[user app] <--> [API/order svc] ---- [restaurant mgmt]
                          |          [dispatch svc: geo index + matcher]
                          |          [tracking svc (WS)]
                          +- [driver app] (location push, route)
[delivery]  <--> [event bus] <- [order lifecycle]
```

## Detailed design
- **Geo matching:** index active drivers by geohash (radius N), candidate (distance + prep time + busy driver), assign by score (best ETA) — per-city shard.
- **ETA engine:** call maps provider (route + time) with caching by origin-dest-cell; a naive base = distance/speed + prep; refine live with provider.
- **Tracking:** drivers push GPS (heartbeat), dedupe + keep latest per driver; each order gets a WS subscription; position events propagate to the assigned order; event bus streams positions to order+dispatch.
- **Conversation with restaurant:** order accepted via push; if reject, re-dispatch (brokerage).
- **Order lifecycle state machine:** placed→accepted→picked→delivered→rated; every step an event; SAGA-lite for cancel/refund.
- **Fault tolerance:** if a dispatch message is lost, eventual status reconciliation; idempotent accept; DLQ.
- **ETA:** server-side derived via provider cache + updates to order channel (bandwidth small).

## Bottlenecks & follow-ups
- "Concurrent dispatch of same driver?" -> lease the driver before assignment.
- "ETA inaccurate?" -> provider + fallback heuristic (km * factor + prep), recalcs on-route.
- "Hot city night?" -> city shard, replicate geo index per shard, small write patch per driver.

## How to say it in the interview (script)
> "Food delivery is matching plus tracking: I put drivers in a per-city geohash index, and dispatch scores candidate drivers by ETAs (distance plus the restaurant's prep time). Each order is a state machine — placed, accepted, picked up, delivered — and every transition is an event that streams positions and a WS channel to the user's phone. I lease a driver before assignment so two orders can't claim one, and I keep ETAs on a server-side provider with a cached fallback."

## Diagram

![food-delivery](diagrams/png/food-delivery.png)
[`diagrams/food-delivery.excalidraw`](diagrams/food-delivery.excalidraw).

# Case Study: Social Graph Service

## What is it?
A service that stores the friend/follow graph of a social network and answers "who are my friends", "mutual friends", friend suggestions, and "is A connected to B" — at billions of edges.

## How to approach
1. Model the graph: **nodes + edges (directed follow / undirected friend)**. Solutions trade classic adjacency lists for a dedicated graph store.
2. Pick reads: most requests are **neighbor queries** (friends of X), a few are path/2-hop. Columnar adjacency (per-user edge list) wins over a generic graph DB.
3. Systems words: edge sharding by user hash, 2-hop via two lookups + merge, mutual counts via intersect.

## Requirements
- (F) Add/remove edges (follow/unfriend), list a user's friends, mutual friends, suggest (2-hop), and "is connected".
- (N) Read-heavy (feed bursts); edge writes modest; p95 < 50 ms for adjacency; availability + durability per edge.
- (E) Privacy/visibility rules (public vs private), blocking.

## Estimation
- 1B users: average ~200 out-edges → ~200B edges total (social network is sparse). Each edge ~16-24 B in a compact encoding → tens of TB. Writes maybe a few thousand/s; reads much higher.
- Lookup = one row (user_id → friend list) or two rows (2-hop), so caches help a lot.

## Data model
```
node: user_id
edge: (from_user, to_user, type, created_at)    [directed; friend = 2 directed]
Shard by hash(user_id) -> each shard holds that user's adjacency list.
Supporting tables: followers of X (inverse), following of X.
```
Store as wide rows sorted by user_id; one user's list is a single hot read in one shard.

## API design
```
GET  /users/:id/friends?cursor=&limit=       (page; social proof)
POST /users/:id/follow { target, type }
GET  /suggestions/:id?limit=20              (2-hop mutual friends)
GET  /graph/connected?u=..&v=..             (rare)
```

## High-level design
```
[API] -> [graph read service] -> [cache (per user friend list)] -> [graph storage (sharded by user_id)]
[follow event] -> [write/appender] -> [durable store] -> [suggest service (async sampling)]
```
Read path: cache + 1-row read. Write path: append row; update stats in counts service. Suggestion service is a background job (2-hop sample).

## Detailed design
- **Storage:** wide rows per user (friend ids + weights), columnar per shard. Two-replica; writes behind a queue.
- **Caching:** per-user friend list cached; invalidated on follows. 2-hop: cache neighbors count.
- **2-hop/mutual:** `friends(X)` intersect `friends(Y)` via intersection on exported lists; suggest by ranking 2-hop counts, minus existing, minus blocked.
- **Read path:** direct-user lists reads; use a read replica + cache to scale reads.
- **Ship counts:** keep `followCount(X)` and `followerCount(X)` in the same row to avoid full scans.
- **Privacy:** private users' edges held but filtered at read.

## Bottlenecks & follow-ups
- "Hot user (celebrity) with 100M followers?" -> fan-out write per follower when they follow, or lazily compute "who follows" with a huge-but-read replication; cache the row.
- "Second hop expensive?" -> precompute candidate lists offline for suggestions; mutual via intersection.
- "Talk big cities; batch for graph analytics" -> separate batch/offline graph processor (MapReduce via slicing).

## How to say it in the interview (script)
> "I'd model adjacency lists sharded by user id, so each user's friends are one locality-friendly row per shard. Reads (friends list, mutual, suggestions) hit a cache and then a single shard read; writes go to an async job so follows are cheap. Suggestions are computed offline by sampling 2-hop candidates, ranking by count, and I precompute counts in a counters service. For rare disconnected queries I intersect depth-1 lists — that's cheaper than a graph DB for this problem."

## Diagram

![social-graph](diagrams/png/social-graph.png)
[`diagrams/social-graph.excalidraw`](diagrams/social-graph.excalidraw).

# Case Study: Realtime Presence (Who is online now)

## What is it?
Track which users are online/away/offline **right now** and stream that to other users (friends, members in a channel). Think: the little green dot, active typers, who's in the chat room.

## How to approach
1. It's a **state service**: every user has a presence key `user {id} -> status` with a TTL that refreshes on heartbeat.
2. The freshness question: clients send heartbeat (1-30s) or the presence reads from the connections layer (WebSocket state == online).
3. Deliver presence states as **events** — push via WS to friends/subscribers rather than polling.

## Requirements
- (F) `presence(status)`: online/offline/away; heartbeat-based expiry; query a set of users; subscribe to changes.
- (F) Status must update quickly (away only after ~2 heartbeats).
- (N) Cheap W/s to thousands of writes/s; subsecond change delivery; graceful network loss (no false offline); huge global users.
- (E) Groups (presence per channel), devices off, exact last_seen.

## Estimation
- 100M active badge draws/day; heartbeats: assume 3/5 min → write QPS proportional to users/restore. A 1-5s × heartbeat ≈ 300k/s worst. Redis keys are small; each set uses ~60 bytes.

## Data model
```
presence: {user_id} -> {status, last_beat, device_type}
   key per user, TTL=2-3 beats, refresh on each beat
channels: {channel_id} -> [user_id ...] for filters
status_feed: streams of (user,status) to subscribers
```

## API design
```
WS connect <-> presence push (user.badge)
Client: heartbeat { user_id } every 10-30s
Server: presence/{user_id} -> {status, ts}
Subscription: subscribe friends / channel presence -> only most-recent change
```

## High-level design
```
[apps] <--> [presence gateway (WS)] -> [presence service (event loop)] 
                 -> [presence store (Redis)]  (status + TTL)
                 -> [pub/sub bus] (status change events)
                 -> [subscriber fan-out (WS pools)] 
```

## Detailed design
- **heartbeat:** the presence store is an in-memory + Redis key with a TTL. The client sends heartbeats every 10-30 s; the gateway updates the key with `EX/PSETEX`; after (≈3× interval) Redis TTL expires → the key is gone → considered offline (that's the "away" state) keep an index of expired "last seen".
- **Status sources of truth:** when the client connects, WS is the authority — user appears in `active_ws` mapping. Sending status on disconnect flushes. Use gateway state as online; Redis as durable fallback.
- **Deliver:** presence changes publish to Redis pub/sub (or Kafka topic per region) and the gateway notifies subscribers (only those subscribed). Batched subscriptions avoid a mass of small events.
- **Fan-out efficiency:** "who sees me" = subscriber sets kept in Redis; when status flips, push to the (smaller) subscribers not all users.
- **Graceful network:** exponential timeout (offline after 2-3 missed beats), client endpoint events for manual quit.

## Bottlenecks & follow-ups
- "Heartbeat false offline when the client is idle?" -> keep TTL generous, AFK logic client-side.
- "Billions of heartbeats?" -> shard Redis by hash, gateway batches (respect latency). Grouped pubsub pushes.
- "Peers exploited," "mass friend list check?" -> only transfer on subscribe; throttle updates to a max per second per channel.

## How to say it in the interview (script)
> "Presence is a simple state service with a big push problem. Each user's state is a key in Redis with a short TTL refreshed by a heartbeat, and the WebSocket gateway is the authority for 'online right now'. Change events fan out through pub/sub only to subscribing friends or room members — not to all users. This keeps the system pull-free from clients: they open a WS once, and every few seconds the backend pushes presence."

## Diagram

![presence](diagrams/png/presence.png)
[`diagrams/presence.excalidraw`](diagrams/presence.excalidraw).

# Case Study: Live Streaming Chat & Real-Time Polls (Twitch/YouTube)

## What is it?
Chat that supports **100k+ simultaneous viewers** posting messages fast, deduped, moderated, with commands/emotes — plus poll-like interactions. The hard part is *fan-out*, not the chat protocol.

## How to approach
1. Clarify the scale: **read-heavy fan-out** — 100k viewers, 10k live senders, messages broadcast to all who are joined to a room.
2. The standard answer: **a chat hub per room (bridge server)** that relays messages to subscribers; ordering per room; no per-message persistence at write time.
3. Moderation + rate limiting + grown-up delivery (WS), optional history for replay.

## Requirements
- (F) Join a live room, post messages; every member sees them in order; commands (ban/delete) work in real time.
- (F) Moderation (inappropriate content filtered), rate limit (spam), mute, and room roster.
- (N) 100k viewers/room; low latency (<500ms) p99; sends at ~1-5k msg/s peak; join quickly.
- (E) replay history, profanity filter, slow-mo, share.

## Estimation
- Popular live stream: 500k viewers, 10k simultaneous lines/s; each event ~100 B. If we fan out to all viewers: 500k × 10k = 5G msg/s — so the pipeline stores once, decodes, prep-pushes, but *delivery* dominates.

## Data model
```
room: {roomId, members(subscribers set), created_by}
message: (roomId, msgId, user, text, ts) -> only persisted if replay enabled
subscriptions: (user -> rooms)  and (room -> user set)  in Redis
```

## API design
```
WS /chat/:roomId/join  -> WS /chat/:roomId/send {message}
WS /chat/:roomId/direct (niche) 
For moderation: POST /chat/:roomId/ban {user}
```

## High-level design
```
[App clients] <--WS--> [Chat gateways (region)] -> [Chat coordinator/room FD]
      |                                            [room shards]
      |                                            (messages + member set)
[moderator] -> [mod service] -> [event bus]
```
Write path: send {roomId,msg} → gateway → room store (Redis) → broadcast to room subscribers.
Read path: join → register user in the room's subscription set → start receiving the room's push.

## Detailed design
- **Fan-out:** use a **pub/sub within one region** (each room pinned to a shard). The room's calculator keeps the subscriber list; on `send` it pushes to subscribers (chunks of 100) via WS. Delivery uses simple broker like Redis pub/sub, but bounded shards.
- **Moderation:** incoming text passes through a classify filter (fast), then message origin; offenders rate limited / timed out. Toxic spam uses a sliding rate counter per user. Deleting = broadcast a `delete` reply.
- **History:** an append log per room (Redis list or Kafka) enables new joiners to see last N and replay; retention bounded.
- **Rate limiting / spam:** token bucket per user per window in Redis.
- **Persistence:** only for replay — buffer to Kafka topic per room then batch to long-term for VOD (optional).
- **Auto-scaling:** room shards scale independently (a 1M-viewer event gets 10+ shards of subscribers).

## Bottlenecks & follow-ups
- "100k client fan-out meltdown?" -> persuasive delivery on WS; browsers send-few frames; shard the room.
- "Any message to everyone synchronous-in a stateless host?" -> because fan-out dominates, create vertical per-room shards.
- "How to guarantee some historical context on slow clients?" -> replay N from the room list.

## How to say it in the interview (script)
> "This is a fan-out problem more than a chat problem. I'll pin each live room to a shard that holds the room's subscriber set; incoming messages validate, hit a filter, and push to that set in batches over WebSocket—each viewer gets roughly the same frame. Moderation and rate limits run before the broadcast. If replay matters, I append to a per-room stream. When a room exceeds one shard, I split it into multiple delivery shards and fan out per shard."

## Diagram

![live-chat](diagrams/png/live-chat.png)
[`diagrams/live-chat.excalidraw`](diagrams/live-chat.excalidraw).

# Case Study: Payment / Digital Wallet & UPI

## What is it?
A wallet/UPI system: balances, fund transfers between users, and settlement with banks. The core is a **double-entry ledger** with exactly-once effect, plus balance updates and reconciliation.

## How to approach
1. Distinguish three domains: **wallet accounts/balance**, **ledger (journal of txns)**, and **PSP/bank integration** for settlement.
2. The money rule: **every transfer is a double-entry journal entry** (debit one account, credit another) executed atomically, idempotently.
3. Consistency: balance can be derived from the ledger; wallet is a cache. Reconcile with bank batches.

## Requirements
- (F) Register user wallet; top-up (bank/UPI); send money; withdraw; full history.
- (F) Ledger that is always balanced (double-entry); no money created or destroyed.
- (N) Exactly-once semantics; high write concurrency; atomic within a transaction; availability high (money); survive retries/disasters.
- (E) Interest, disputes, chargebacks, settlement.

## Estimation
- 50M users; 10M txns/day peak ~2k tps; txn record ~200 bytes; history ~2TB/quarter (retention fine).

## Data model
```
wallets: (account_id, user_id, currency, version, settable balance)
ledger_entries: (txn_id, timestamp, debit_account, credit_account, amount, currency, nonce)
               unique nonce per logical payment => idempotency
transfers: (idempotency_key, status, ...)
```
Ledger is append-only journal; balance is a materialized column updated in the same transaction.

## API design
```
POST /wallet/topup    { account, amount, method, idempotency_key }
POST /wallet/send     { from, to, amount, idempotency_key }
GET  /wallet/balance/{account}
GET  /wallet/history/{account}
```

## High-level design
```
[App] -> [Wallet API] -> [ledger service (writes journal + transfers)]
                  ledger (append-only) -> [balance cache (Redis)]
[Bank/UPI] <- [settlement worker: reconcile]
[Cashback/refund] -> [ledger]
```
Each transfer = one atomic unit via the ledger service.

## Detailed design
- **Atomic transfer:** inside one transaction, POST both debit & credit rows keyed by idempotency_key (UPDATE wallets with condition `balance >= amt`, else fail). Unique constraint on (idempotency_key) gives exactly-once on retry.
- **Ledger as source of truth:** balance = sum of completed debits/credits by account; run validation (`sum submissions` per txn = credit) as background.
- **UPI height:** a third party (bank/UPI) is async: fire `pending`, then a webhook confirms; settle via idempotent state move (pending→success). States: requested → settling → success/failed.
- **Reconciliation:** daily job compares intra-day ledger to bank statements; flags unmatched (re-run, manual), dispute logs.
- **Balance cache:** Redis only for read fast-path; flushed by ledger events.
- **Fraud:** rule checks (velocity, amount, unusual device) in the same request path (fast pre-checks) plus batch patterns.

## Bottlenecks & follow-ups
- "Hot account (a celebrity's)"? -> shard account by sub-accounts or ledger row lock; high write volume moved to separate balance partition.
- "Duplicate retry sneak in?" -> only the `idempotency_key` ever applies, per-open DB unique.
- "Two users send at once, overspend?" -> `UPDATE ... WHERE id AND balance >= amount` (atomic guard), not read-modify-write transactions.
- "Ledger reconciliation failed?" -> DLQ recovery, manual queue.

## How to say it in the interview (script)
> "Money lives in a double-entry ledger: every transfer posts one debit and one credit under an idempotency key, in a single transaction where I also update balances conditionally (`balance >= amount`) so double-spends can't happen. A bank/UPI leg is async — the request goes pending, a webhook later settles it, and re-traps the same idempotency key for retries. The wallet file is a cache of balances; the ledger is the source of truth, and a daily reconciliation job compares it to bank statements. That covers exactly-once, ordering, and disaster."

## Diagram

![wallet](diagrams/png/wallet.png)
[`diagrams/wallet.excalidraw`](diagrams/wallet.excalidraw).

# Case Study: E-Commerce Platform (Amazon / Shopify-style)

## What is it?
A full shopping platform: **catalog + search, cart, checkout, orders, inventory, payments** — basically several earlier case studies composed. The interview wants you to scope it and show composition + the hard parts (catalog search, cart, order/inventory consistency).

## How to approach
1. Scope it: usually "core checkout" not the whole company — confirm which slices (browse, cart, order, payments, inventory, reviews?).
2. Decompose into the sub-systems: Catalog & Search → Cart (session) → Checkout (order + payment) → Inventory (reserve) → Fulfillment (ship) + Reviews.
3. Reuse patterns: catalog = search engine (Ch. Search), cart = session store, checkout = outbox + idempotent payment (Ch. Payment), inventory = the ticket-booking reserve.

## Requirements
- (F) Browse + search products (filters, facets), view details, add to cart.
- (F) Checkout → order → payment → confirmation; view order status; cancel/refund.
- (N) Read-heavy catalog (P95 < 100 ms), buy-path p99 < 1-2 s; consistency of stock and money is paramount; highly available.
- (E) Recommendations, reviews, promo codes, subscriptions.

## Estimation
- 100M products; 10M daily shoppers; catalog reads ~100k RPS; orders ~20k/min peak (Black Friday); carts session ~1 GB-scale cache; orders/day write.

## Data model
```
catalog: product(id, title, category_id, attrs, images, seller)   [search index + DB]
cart: {user_id} -> list of (product, qty, price_at_add)            [Redis session]
order: order(id, user, items, totals, state, payment_id, txn_ts)
inventory: (sku, location) -> qty                                   [reserve via counter]
payment: idempotent with PSP                                      [Ch. Payment]
```

## API design
```
GET  /products?q=&filters=&sort=&page=   (catalog search)
POST /cart/items { sku, qty } ; GET /cart
POST /checkout { items, address, payment_method, idempotency_key }
GET  /orders/:id ; POST /orders/:id/cancel
```

## High-level design
```
[user] -> [CDN/edge for static] -> [API GW]
   -> [catalog svc + search (index)]
   -> [cart svc (Redis session)]
   -> [checkout svc] -> [order svc (state machine)] -> [inventory svc (reserve)]
        -> [payment svc (idempotent)] -> [confirmation + email]
   -> [event bus] -> [fulfillment, analytics, recommendations]
```

## Detailed design
- **Catalog/search:** Elasticsearch-style inverted index over products (filter facets, price range, category), sharded by category; product detail from the row store; image via CDN. Cache hot category browse.
- **Cart:** per-user Redis key (session); cart items include price snapshot; reconcile on checkout (re-check stock + price, present cart diff).
- **Checkout flow:** idempotency key per checkout; create order with states (pending → confirmed → processing → shipped → delivered). On confirm, reserve inventory (atomic decrement per SKU within the same txn as order update, or via a coordinated job); if a SKU is short, split shipment or fail the item gracefully.
- **Payments:** wrap Ch. Payment — PSP via async webhook; order state only advances on payment success; refunds idempotent.
- **Event bus:** every transition published (outbox) → drives email, analytics, recommendations, fraud.
- **Inventory:** counters (SKU × warehouse) with conditional updates; oversell impossible; returns increment.

## Bottlenecks & follow-ups
- "Cart vs catalog hot item (iPhone launch)?" -> inventory counter row locks on the single SKU; queue purchase vs allow (request holds). Cache inventory counts, but reserve only against real DB counter.
- "Black Friday surge?" -> horizontal stateless checkout + isolated payment; cart offload; capacity plan.
- "One click buy?" -> reuse cart + skip review, idempotency, fast path.
- "Recommendation?" -> reuse the recommendation case.

## How to say it in the interview (script)
> "I'd compose several building blocks: the catalog is a search index over a product store; the cart is a session-scoped Redis key with a price snapshot; checkout is an idempotent order state machine that reserves inventory with conditional updates — never overselling — and confirms only after an async payment webhook. Every order transition goes through an outbox so fulfillment, analytics, and recommendations are consistent. That reuses the search, payment, and inventory patterns cleanly, and the real risks are hot SKUs and payment idempotency."

## Diagram

![ecommerce](diagrams/png/ecommerce.png)
[`diagrams/ecommerce.excalidraw`](diagrams/ecommerce.excalidraw).

# Case Study: CI / CD Pipeline

## What is it?
The system that takes a code change from a developer's commit to production safely: **build, test, package, promote through environments (dev → staging → prod), deploy (canary / blue-green), and roll back**.

## How to approach
1. Separate the two halves: **CI** (build + test + artifact) and **CD** (promote + deploy + rollback). The interesting part is CD: how do you ship to prod without breaking it?
2. Core concepts: artifact immutability, deployment strategies (canary, blue-green, rolling), feature flags, and automated rollback gates.
3. Draw the pipeline as stages with gates: commit → build → test → artifact → staging → canary % → full → monitor → (rollback on regressions).

## Requirements
- (F) On every push, build + run tests + publish a versioned, immutable artifact.
- (F) Promote artifacts through envs; deploy canary with gradual %; full rollout on pass; automatic rollback on error-rate regressions.
- (N) Deployments with zero or near-zero downtime; build < 15 min typical; auditable; reproducible; env parity.
- (E) Feature flags to toggle features independently of deploy; A/B experiments.

## Estimation
- 1,000 devs, 200-500 commits/day merged; builds ~2-3k/day. Each build produces an image + SBOM. Orchestrator schedules a few hundred concurrent build/test jobs on pooled runners; CD events a few hundred/day.

## Data model
```
pipeline_run: (id, repo, commit, status, stages[], artifact_id, created_at)
artifact: (id, sha, image_tag, build_log_ref, sbom)
deployment: (id, artifact_id, env, strategy, percent, status, rolled_back_from, metrics_ref)
feature_flag: (name, env, target_users, enabled)
```

## API design
```
POST /builds          { repo, commit }          -> pipeline_run
GET  /runs/:id/status
POST /deploys         { artifact, env, percent } -> deployment
POST /deploys/:id/promote / POST /deploys/:id/rollback
GET  /flags/:name   (feature flag service)
```

## High-level design
```
[git] -> [CI workers (build+test on pool)] -> [artifact registry (image + SBOM)]
   -> [CD orchestrator] -> [env gate: dev -> staging -> prod]
       prod: [canary (1% -> 10% -> 50% -> 100%)] with [traffic split]
          |-> [metrics/alert gate] -> on error budget breach: [auto rollback]
          `-> [feature flags] toggle features independent of deploy
```

## Detailed design
- **CI:** trigger on push/PR; run tests in isolated containers; produce a single immutable artifact (image) keyed by commit SHA; store logs + SBOM; enforce gates (lint, unit, integration) before publish.
- **Artifact registry:** immutable tags only (`git-<sha>`); never retag; every deploy references exactly one artifact.
- **Deploy strategies:** canary (n% traffic) → observe SLO for N min → promote; blue-green (second stack, switch LB) for zero-downtime; rolling (few pods at a time) when canary can't split easily.
- **Rollback gate:** metrics (error rate, latency p95, saturation) compared to a baseline; auto-rollback to the previous artifact if breached — because artifacts are immutable, rollback = "deploy previous sha", cheap.
- **Feature flags:** a control plane that toggles code paths; decouples release from deploy; enables kill-switches without redeploy.
- **Env parity:** staging mirrors prod config (same image, same env vars), so "works in staging" is meaningful.
- **Failure handling:** pipeline step retries, artifact never deleted, audit log of who/what/when, and a "press button to roll back" that any on-call can do.

## Bottlenecks & follow-ups
- "Long builds?" → cache layers, parallel sharded tests, incremental builds; keep artifact build hermetic.
- "Canary not representative (no traffic on new version)?" → route a controlled cohort by id/user flag; or use shadow traffic.
- "Rollback not instant (LB draining)?" → blue-green avoids draining; canary minimizes blast radius.
- "Database migrations in deploy?" → forward-only migrations that run before app cutover; keep compatibility window between old and new.

## How to say it in the interview (script)
> "I'll keep artifacts immutable and versioned by commit SHA, then make CD a sequence of gated promotions: CI builds once and tests, staging mirrors prod, and production gets a canary that ramps 1% → 10% → 100% while I watch error rate and latency against baseline. Any breach triggers automatic rollback to the previous artifact — trivial because it's just 'deploy the last SHA'. Feature flags are a separate control plane so we can kill a feature without redeploying, and every deploy is an audited event."

## Diagram

![ci-cd](diagrams/png/ci-cd.png)
[`diagrams/ci-cd.excalidraw`](diagrams/ci-cd.excalidraw).

# Case Study: Pastebin (Snippet / Code Sharing)

## What is it?
A service where users paste text/code and get a short URL to share it, optionally with expiration, language highlighting, and (optionally) a "secret" bin. It is the **URL shortener plus object storage** family — read-mostly, way more reads than writes, plus some write bursts at sharing time.

## How to approach
1. Scope the two classic questions: does the pasted content live in a **database row** (most pastes are < memory) or an **object store** (huge files, pastebin-pro)? Default: small pastes → DB-backed with cache; large → S3.
2. It's a **keyed lookup system**: the short key is the pasted share URL. Best to reuse the URL Shortener design (base62 key) and add paste-specific pieces (TTL, raw view, syntax highlight, expiry cleanup).
3. Emphasize the read:write ratio (~50:1 to 100:1), which justifies cache in front.

## Requirements
- (F) Paste text/code, get a short URL (e.g., `/AbCdEf`); view raw or highlight; optional password / burn-after-read.
- (F) Expiration: default 30 days, up to 1 year, or "once".
- (N) Reads dominate writes; global read latency; durable; prevent enumeration (unguessable keys).
- (E) Language detection + highlighting, export, abuse filtering (huge/private pastes).

## Estimation
- 100k pastes/day, avg 2-4 KB text; lifetime instead ~ large: 30-day window retention. Reads ~10M/day. That's tiny: ~0.4 MB/s writes worst-case; storage dominated by raw + highlight takes a few TB over months even at 100k/day.

## Data model
```
paste: (key, content_raw [CLOB], lang, expiry_ts, owner_optional, created_at)
key: base62-encoded id (≈8 chars → 62^8 ≈ 2e14 keys")
options: once -> row with read_count + delete-after-read
```
For huge pastes: key → object store URL → fetch + stream; keep metadata in DB.

## API design
```
POST /api/pastes    { content, lang?, expire?, private? } -> GET /pastes/{key}
GET  /pastes/:key              (rendered HTML)
GET  /pastes/:key/raw          (plain text)
DELETE /pastes/:key (owner)
```
Cache reads with Cache-Control; `raw` returns text/plain.

## High-level design
```
[User] -> [LB] -> [Paste API svc]
        -> cache (Redis) [key -> content]
        -> DB (Postgres: paste row)   (+ optional S3 for > size)
        -> cleanup worker (expiry scan, Cascade Cron loop)
```
Read path: cache hit (fast, common) → miss reads DB → populate cache.

## Detailed design
- **Key gen:** base62 random 8-char or counter-based; check collision, retry a few, rare collision acceptable at 2e14 space. Precompute/idempotent on post (avoid dup rows).
- **Expiry/TTL:** worker scans `created_at + expire < now` in batches and deletes in batches; in-memory cache TTL mirrors the row TTL (LRU).
- **Highlighting:** do it at write time (store rendered HTML) or on read; cached with content so read path is cheap.
- **Big pastes:** content above a threshold (~1-2 MB) → object store; DB holds metadata + storage URL (reuse Object Storage case).
- **Security:** rate-limiter on the POST endpoint (spam), abuse filter on size; key unguessable; private paste = random URL only (adv: no auth needed).

## Bottlenecks & follow-ups
- "Hot paste going viral?" → cache + CDN cache control; single-handed keyed row; abuse limits.
- "Expiry worker not precise?" → TTL job scans index; acceptable drift; "once"-read uses a `deleted` flag.
- "Big upload slow?" → direct-to-S3 with pre-signed URLs; DB only references.

## How to say it in the interview (script)
> "It's a URL shortener plus a content store. Small pastes live as a row in Postgres with a base62 key, large ones go to object storage with the URL in the index. The key random-enough to be unguessable, and I expire rows with a cleanup worker. Reads are cached in Redis with CDN-level caching for very viral pastes, so the service is basically a lookup. Rate limit the create path to stop spam; that solves the whole abuse surface."

## Diagram

![url-shortener](diagrams/png/url-shortener.png)
![object-storage](diagrams/png/object-storage.png)
[`diagrams/url-shortener.excalidraw`](diagrams/url-shortener.excalidraw) (+ reuse [`diagrams/object-storage.excalidraw`](diagrams/object-storage.excalidraw) for the large-blob path).

# Case Study: Video Sharing Feed + Stories

## What is it?
A media feed where users post short videos and ephemeral "stories" (auto-delete after 24h), friends see them in a scrollable feed, and stories show in a top bar. Think Instagram Stories / Snapchat.

## How to approach
1. It's the **Photo App (Instagram)** case plus two deltas: **video processing** (transcode + CDN) and **stories** (TTL-driven content + a "seen" feature).
2. Feed = the standard **fan-out on write/read** choice; stories = short-lived with low durability needs (still need the record: who saw, count).
3. Emphasize the media path (upload → object store → transcode → CDN) because short-video stresses throughput.

## Requirements
- (F) Post video/photo to own timeline; followers see it in a pull feed; stories visible to followers 24 hours then gone.
- (F) Video playback on mobile (adaptive quality, resume), reactions, seen-status on stories.
- (N) Upload of 1-20 MB videos smooth; playback start < 1 s via CDN; read-heavy feed (100x writes); stories delete after expiry.
- (E) Stickers/caption overlays, notifications for views, per-user privacy.

## Estimation
- 10M DAU; 1M posts/day, avg video 5 MB → ~80 TB new media/month; CDN is essential. Reads: feed = 10s of requests during a session; feed QPS millions peaks. Stories: ~20% of users post a story in 24h; viewed 5× each.

## Data model
```
post: (id, user_id, media_urls[], caption, created_at, media_kind)
story: (id, user_id, media_url, created_at, expires_at=created+24h, viewers[])
feed_cache: (user_id, list of post_id)  — materialized per read or on-write fanout
media: (id, user_id, object_key, transcodes{orig,720p,360p}, thumb_keys, ts)
```

## API design
```
POST /posts { media, caption }          -> { post_id }
POST /stories { media }                 -> { story_id }
GET  /feed/:userId?cursor=&limit=       (timeline)
GET  /stories/:userId?cursor=           -> unexpired story list for that user
POST /stories/:id/seen { viewer }
Deterministic cursor (created_at) for infinite scroll.
```

## High-level design
```
[App] -> [API gateway] -> [Post/Story svc]
  -> [Object store (media upload)] -> [Transcode svc (async queue)] -> [CDN]
  -> [Feed svc] -> [timeline cache (Redis)]  (fan-out by user)
  -> [Metadata DB]
Stories: write story row + expire worker; viewer set in Redis + DB.
```

## Detailed design
- **Upload pipeline:** client → pre-signed URL → object store → event → transcode (async queue, per resolution); mark ready when thumbnails done → post row.
- **Feed fan-out:** on write: push to follower timeline caches (Instagram style, "a big account" goes to the pull (read) path). Small writes → fanout list into per-user Redis lists; then the pull path reads those.
- **Stories:** row with expires_at + Redis TTL; feed merges "friends who posted a story in last 24h"; expiry deletes media from CDN/obj store just by TTL; viewers list is a first-class counter (saw X) in Redis + persisted.
- **View tracking:** store viewer row (story_id,user_id,ts) dedup; capped PRIV for "seen" only; analytics for "views in first hour".
- **CDN:** media URLs stable + signed; invalidation on expiry; private users scope at read.

## Bottlenecks & follow-ups
- "Big profile (celebrity has 50M followers)?" → their posts skip fan-out: feed pulls celebrity posts via a separate "celeb timeline" merge, never fan-out-Writes.
- "Stories load == cold read spike?" → precompute the 24h story list per friend, cache; story content in CDN, only seen-status is DB.
- "Video max csize / resolution?" → transcode max 1080p, ABR for slow phones.

## How to say it in the interview
> "I split it into the media pipeline and the feed. Uploads go to object storage via pre-signed URLs, then an async transcoder produces thumbnails and several resolutions that CDN-servers with stable URLs. Feeds are the Instagram choice: small creators fan out their posts to followers' caches, celebrities skip fan-out and merge in on read. Stories are entries with a 24-hour TTL, their media lives in the CDN, and I persist only viewer logs. That covers the always-on pull + very hot-story spikes."

## Diagram

![instagram](diagrams/png/instagram.png)
![object-storage](diagrams/png/object-storage.png)
[`diagrams/instagram.excalidraw`](diagrams/instagram.excalidraw) (media/feed) + [`diagrams/object-storage.excalidraw`](diagrams/object-storage.excalidraw) (upload path).

# AI/ML Systems Design Foundations

> **Why this matters (2026):** Many FAANG and MNC interviews (Google, Meta, Amazon, Microsoft, OpenAI, Uber, Netflix, fintech) now include at least one **AI/generative system design** round — recommenders, RAG/LLM pipelines, feature stores, search ranking, or vertical deployments (ads, risk, health curve). This chapter gives the vocabulary; the case studies that follow apply it.

## Core vocabulary (know these cold)

- **Online vs Offline inference:** 
  - *Offline:* batch precompute model outputs (e.g., nightly "related items" tables) — cheap, high latency allowed, easy to A/B.
  - *Online:* real-time scoring at request time — needs low latency, model served behind an endpoint, caching + fallback.
  - The same concept behind every ML design: **"what can be precomputed vs what must be computed live"**.

- **Two model-interaction worlds:**
  - **Discriminative / supervised**: input → label/score (fraud, ranking). Input features come from data store.
  - **Generative / LLM**: tokens in → tokens out. Runs on GPU, expensive, adds latency + context management.

- **Components of /ML systems ("the ML pipeline"):**
  - Data / **feature store** (fresh + historical features)
  - **Training pipeline** (data prep, training, eval, model registry)
  - **Model serving** (inference endpoint, batching, GPU/CPU sizing, canary)
  - **Feedback / logging** (labels via user behavior → retraining loops)

## The three arrays you must know

**1. The feature store** — a system that stores, computes and serves features (user age, item price, running engagement distribution) with two sides:
- **Offline store** for training (arbitrary slices of history, Spark/Presto),
- **Online store** for inference (low-latency key-value, e.g., Redis/Cassandra/Druid).
Consistency: point-in-time correctness — no label leakage (features only from before prediction time).

**2. Vector search & approximate nearest neighbors (ANN)** — embedding → `[ ]` vectors; search top-K nearest across billions:
- **HNSW / IVF-PQ / FAISS** — the main libraries.
- HNSW = navigable graph, good recall/Latency, memory-heavy. IVF-PQ = quantized, cheap memory, lower recall.
- Deployed as a dedicated **vector database/service** (Pinecone, Milvus, Vespa, Qdrant) scaled by sharding + replicas.

**3. Model registry + experiment platform** — metadata store of trained models, their versions, metrics, and I/O signature; the "git for models"; enabling canary, rollback, A/B.

## Typical ML system interview arc

1. **Clarify**: cold start OK? Latency budget? Training freshness (daily vs streaming)? Skews (user/item counts)?
2. **Two-system view** (draw BOTH):
   - *Offline*: data → features → training → registered model.
   - *Online*: request → feature fetch → inference → ranked/response → logged.
3. **Deeper disclosures (choose 1-2)**, each with a tradeoff and real technique:
   - Cold start (new user/item) → defaults, popularity backfill, hybrid filtering.
   - Personalization vs scale (compute @ match) → recall stage (constrain candidates) + rank stage (score).
   - Staleness vs freshness of model → daily retrain vs online learners.
4. **Reliability**: model unavailability → explicit fallback rules (popularity), shadow traffic, A/B, drift monitoring.

## One-liner "script" you can reuse

> "I'll split the system into offline (features → train → model registry) and online (features → inference → rank → log), with a feature store as the bridge. The candidate list is limited by a recall stage, then online scoring ranks the top H. Every model ships with its feature snapshot and A/B gate; we monitor live input drift and fall back to rules if the model errors."

## Related diagram
[`diagrams/ml-system-design.excalidraw`](diagrams/ml-system-design.excalidraw) (see Diagram Index).

# Case Study: Recommendation System (Netflix)

## What is it?
Pick items each user will engage with (watch/buy/click) from a catalog of millions, at thousands of QPS, personalized while staying fresh.

## How to approach
Interviewers test whether you split the problem into the classic **three-stage funnel**: elicitation → recall (candidates) → scoring/rank — and whether you handle **cold start** and **real-time updates**.
1. Clarify: scope (homepage banner? next-row? directly personalized feed?), latency, model type (rankable), freshness.
2. Draw offline + online in the same diagram.

## Requirements
- (F) Rank N items for a user on request; respect filters (explicit "not interested", region, rating).
- (N) p99 < 150ms; 10k-100k QPS; candidates from catalog of 1M+; personalize at scale; deal with new users/items.
- (E) Explanation surfaces ("because you watched X"), multi-signal (engagement, freshness, explicit rating).

## Estimation (compact)
```
10M DAU, 50 items/homepage → served rankings ~ 500M/day
Recall stage: candidate pool per user ~ 1-2k (from graphs + popularity + trending)
Online scoring: top-200 scored/filtered per request; model GPU + CPU hybrid
Feature stores: embeddings (user/item) + engagement counters → ~ tens of GB hot online, TB offline
```

## Data model
- `user_events(user_id, item_id, action, ts)` — streamed via Kafka (implicit labels).
- `user_embeddings`, `item_embeddings` — cosine similarity soul of recommendation.
- `scored_items(user_id, item_ids[], score, expiry)` — precomputed offline cache.
- Feedback/`engagement_stats(days, item)` aggregates for backfill.

## API design
```http
GET /reco/home?userId=u&limit=30&ctx=region:in   -> { items:[{itemId, score, reason}] }
POST /events { userId, itemId, action, meta }    -> async ingestion
POST /reco/explain/{user}/{item}                  -> { reasons: [...], weights: [...] }
```

## High-level design (draw two lanes)
```
OFFLINE: behavior logs -> feature store -> training (collab filter + content)+ embeddings
         -> precompute top-per-user (~sample Log per user) -> tabled cache (Redis/table)
ONLINE : realtime events -> quick engagement signal -> candidates set assembled
         -> online rank (configurable mix: log-odds behavior + item quality + penalties)
         -> final 30 items with reasons -> respond
```
- **Recall** is the place to trim candidates: neighborhood / swing graphs (billion-scale collaborative), approximate-vect KNN by embedding (path FAISS), content bands, popular trends fallback.

## Detailed design
- **Top-K per user cache** is precomputed; the ONLINE rank is cheap computation on a small candidate set (score vectors), no need to GPU-rank all catalog.
- **Cold start** — new user: population-based recs (popularity + regional + "because trending"), then gradually shift to user-specific as events accumulate (hybrid).
- **Staleness/freshness**: two versions — "static profile recs" (daily) + "real-time tail" (last 30 min of sessions) blended with fraction model.
- **Explanations**: derive "impact sources in score decomposition" & present reason string from top source.
- **Reliability**: explicit filter list + popularity fallback; a/b gates; drift alerts (rec diversity, niche ratio).

## Bottlenecks & follow-ups
- "New item warms up?" → content embeddings + engagement-based exploration (bandit) until it converges.
- "Scale to rankings in 150ms?" → candidate recall is a lookup (top-K cache), online scoring on CPUs; GPU rack serves near-instant for fallback.
- "Bias (popularity bias / feedback loops)?" → sample with exploration, disentangle engagement vs relevance, debias features.

## How to say it in the interview (script)
> "I treat recommendation as a two-stage pipeline: offline commends a per-user candidate list (embedding + collab filtering) cached in a scoring table; online I blend it with the last-minute activity, apply constrained ranking (filters) and return with an explanation. New users get popularity/exploration default; the model is retrained daily with a feature snapshot, features via the feature store, and I log from the loop for A/B control. If the model service briefly errors, rankings fall back to rules so the page never fails."

## Diagram

![recommendation-system](diagrams/png/recommendation-system.png)
[`diagrams/recommendation-system.excalidraw`](diagrams/recommendation-system.excalidraw)

# Case Study: RAG and LLM System

## What is it?
A service that answers questions about a private/ever-changing corpus by **retrieving the relevant snippets first, then having an LLM generate an answer grounded in them** (Google-style AI search, enterprise copilots, support bots).

## How to approach
The parts interviewers probe: **the ingestion/index path**, **the retrieve path**, **the generation path**, and **evaluation/hallucination control**.
1. Clarify: corpus size & update cadence (docs, PDFs; near-real-time or batch?), latency budget (interactive < 2-4s at p95?), quality bar (citations required?), multi-tenancy.
2. Core loop: docs → chunk → embed → index; query → embed → ANN search → top-k → LLM with context → grounded answer + citations.

## Requirements
- (F) Ingest docs (PDF, markdown, internal pages), answer in grounded (evidence-attributed) manner, stream responses, support filters (namespace/tenant), keep citations per answer.
- (N) p95 < 3s total; scale to 100k queries/day to + huge body of docs; each query MUST have source evidence.
- (E) Entity/table of contents answers, multi-hop retrieval, convo memory, admin moderation.

## Estimation
```
e.g., 50M documents; av 6KB → ~300 GB; chunk 512 tokens (~2KB) → ~25M chunks
Embedding dim common 1536 (or 768); vector DB indexes 25M vectors
Query path: embed(q) ~ tens of ms; ANN top-100 + rerank (MS ~ 100ms); LLM generate 200-500 tok ~ 1-3s GPU
GPU fleet sized to concurrent generation; cache common/similar queries (emb + answer) heavily
```

## Data model / plumbing
- `chunks(chunk_id, doc_id, text, sha256, created_at)`
- `embeddings` in a vector DB (Milvus/Pinecone/Qdrant or Opensearch k-NN); metadata filters (tenant, doc_type).
- `docs_meta(doc_id, title, source_url, version, status)`.
- `index_sync` — a pipeline marking "changed docs → re-embed → swap" using events from docs platform.

## API design
```http
POST /queries { question, namespace, topK, stream? } -> { answer, citations[], latency }
POST /ingest { docId, sourceUrl, tenant, format }      # async; returns index status
GET  /eval  { querySetId }                             # offline eval harness
```

## High-level design (draw loops)
```
INGEST: repo/docs events -> worker -> parse -> chunk (overlap) -> embed (GPU) -> ANN store + cache
QUERY:  user question -> rewrite/router (and maybe query expansion) -> embed -> retrieve top-K
          -> re-rank (cross-encoder) -> pack prompt (system + top-K context + tokens quota)
          -> LLM generate (stream tokens; JSON; with citations = doc ids)
          -> post-filter (safety, length) -> respond + citation list
FEEDBACK: thumbs/logged -> eval harness (offline golden set) + drift monitor
```

## Detailed design
- **Chunking & rerank**: overlap-aware chunks reduce lost context; top-K (e.g., 20) → cross-encoder rerank → final 5-8 chunks (much better accuracy than pure vector top-K).
- **Hybrid retrieval:** combine dense ANN + sparse (BM25) to handle exact names/IDs; merge by score (RRF). This is the "which" most candidates miss — say it.
- **LLM gate:** context length budget + "answer only from context" system prompt; if relevance low → refuse / say "not in the corpus" (reduces hallucination).
- **Scale & cost:** generation is GPU-bound; cache exact & near-duplicate queries (semantic cache = smaller embed + LLM reply reuse), and batch/offline answers for popular ones; multi-tenant reasoning isolation.
- **Reliability:** embedder fail → return BM25-only (degrade); LLM timeout/overload → circuit breaker → return retrieved passages with snippet (graceful); evaluate on a golden eval set gate releases.

## Bottlenecks & follow-ups
- "How do you stop hallucinations?" → chunk boundaries, "answer only from provided context", refusal path, citations are the mitigation.
- "Latency?" → ANN recall is fast; biggest is LLM — use smaller model for easy queries, cache.
- "Fresh data mid-day?" → event-driven re-embed; indexes swap; document-level replace, no full rebuild.
- "Multi-tenant" → tenant filter in metadata at retrieval + namespace partitioned index.

## How to say it in the interview (script)
> "Ingest: parse docs into overlap-aware chunks, embed, index in an ANN vector store carrying tenant/type metadata. Query: embed, retrieve top-K with hybrid dense+sparse recall, cross-encode rerank down to ~5 context chunks, then generate with only that context and citations, with a refusal path when nothing is relevant. I stream, cache similar queries, and if LLM is down I degrade to returning retrieved passages. Evaluation runs on a labeled golden set for feedback."

## Diagram

![rag-system](diagrams/png/rag-system.png)
[`diagrams/rag-system.excalidraw`](diagrams/rag-system.excalidraw)

# Case Study: Feature Store (ML Platform)

## What is it?
The system that lets ML teams define a feature once and reuse it for both **training** (offline, historical) and **serving** (online, low-latency), with **consistency between the two** — the heart of reliable ML engineering.

## How to approach
1. Clarify: who consumes it (training jobs + online services), freshness needs, feature kinds (user/profile counters, event aggregates, embeddings), governance requirements.
2. Nail the single most important idea: **point-in-time correctness** — features used at prediction time must not have seen the future (no label leakage). That's the whole reason to have an offline+online store split.
3. Architecture: writers (streams/batch) → compute → offline store + online store, with a metadata layer binding versions.

## Requirements
- (F) Define features (name, type, owner, how computed); materialize for training (historical slices) and online (current values); consistent schema.
- (N) Online reads sub-ms/ms p99 at high QPS; offline reads of TB-scale slices; freshness for streaming features 1-5 min; backfill capability.
- (E) Versioning, lineage, monitoring (staleness, drift, offline/online skew).

## Types of features and where they live

| Kind | Example | Offline | Online |
|------|---------|---------|--------|
| Slow-moving (profile attributes) | age, segment | batch table | KV cache (Redis/Cassandra) |
| Fast aggregate | "clicks in last 5 min", "avg price day" | historical via pipeline | streaming-joined KV |
| Item/content | description, popularity score | snapshot table | KV (precomputed) |
| Request-time | device, context | n/a | computed in request path |

## Estimation (compact)
```
10k features × 100M keys (avg 10 cum cores/user) → online KV hundreds of GB–TB
Training slice: 30 days × 100M rows × featured width → TBs; compute by Spark/Presto daily
Online QPS up to 100k; p50 < 5ms per feature fetch; cache-aware, hot keys
```

## Data model
- `features` registry: name, type, owner, compute definition (versioned).
- Offline: columnar slices `(entity_id, event_ts, feature_name, value)` — big data joins.
- Online: KV `feature_id:entity_id -> latest_value + version`.

## API design
```http
GET    /features/{name}/{entity}              # online fetch (single / batch)
POST   /features/fetch { names[], entity } -> { values }
GET    /features/offline/{name}?asof=2026-08-09&limit=..   # training slice
POST   /features/register { name, schema, compute }        # definitions
```

## High-level design
```
Sources (app events, DB CDC, model outputs) 
   -> [feature pipeline: batch (daily) + stream (per-second/minute) + windowed agg]
   -> OFFLINE store (Spark/Presto tables in lake) for training
   -> ONLINE store (Redis/Cassandra keyed feature_id:entity_id) for serving
   -> metadata/catalog: feature definitions + versions; lineage from source to store
Consumers: training job pulls by point-in-time key join; model server fetches online batch
```

## Detailed design
- **Point-in-time correctness** — train on a join of labels with **the feature values as-of** each event's timestamp (asof-join), never the current value. The offline store exposes `get_features(entity, as_of=ts)`.
- **Online KV**: key = `feature_id:entity_id`; value = latest version+value; support multi-fetch (batch to cut RTT); Redis cluster with rep, Cassandra for larger.
- **Freshness**: batch freshness daily; streaming features updated by consumers (async queue), writes are idempotent upserts.
- **Consistency guarantee**: same feature names/schemas/types in both stores; a validation job compares offline vs online distributions and alerts (drift).
- **Governance**: definitions in code (YAML/Python), versioning; feature keys (pk schema), registry as single source of truth; every model ships with the exact feature versions it needs.
- **Reliability**: materialization is idempotent (repeated batch runs safe); if online store misses → return default/fallback value defined per feature (not NaN).

## Bottlenecks & follow-ups
- "Training vs serving skew?" → point-in-time store + online/offline checks.
- "High cardinality features / millions of entities?" → design keys as `feature_id:partition`; streaming+incremental reactors; batch recompute offpeak.
- "What if the online store lags by 10 min?" → that's the freshness SLA; consumers must tolerate; use change-data-capture of sources.
- "You said use the same store?" → interviewers love the clarification: real systems have distinct offline/online but shared definitions.

## How to say it in the interview (script)
> "I'll centralize feature definitions in a registry/catalog, production their materialization through a batch + streaming pipeline into two stores: an offline, historical columnar layout for point-in-time training joins, and an online low-latency KV for live inference. The offline and online values share schema + version so training and serving can't diverge (point-in-time correctness). I monitor staleness and drift and treat re-compute as idempotent upserts."

## Diagram

![feature-store](diagrams/png/feature-store.png)
[`diagrams/feature-store.excalidraw`](diagrams/feature-store.excalidraw)

# Case Study: Real-Time Video Conferencing (WebRTC)

## What is it?
Multi-party real-time audio/video calls with hundreds of participants, sub-500ms end-to-end latency, screen sharing, chat, and resilience to poor networks. The hardest interview point: **"how do media streams actually flow?"**

## How to approach
1. Clarify: participant scale (2-8 small vs 100-1000 webinars), latency focus, recording/sharing, H264 vs VP9, region.
2. The two data planes to design: **signaling (low traffic, control)** and **media (high throughput, real-time)**.
3. The three media topologies every candidate must be able to compare: **mesh, SFU (selective-forwarding-unit), and MCU (mixing)**.

## Topology comparison (say this table)

| | Mesh (P2P) | SFU | MCU |
|---|---|---|---|
| Model | everyone sends to everyone | server forwards each participant's stream | server mixes audio/video into one stream |
| Upload/CPU cost | high (n^2) | low (receive-1-send-n uplink) | highest on server |
| Scale ceiling | ~4-6 users | hundreds-thousands (meet) | heavy, few per machine |
| Why choose | small rooms | **industry standard for video conf** | older/juristic TV qualities |
Use **SFU** for plain scalable rooms; **P2P mesh** for small (<4) ad-hoc; MCU only niche.

## Requirements
- (F) Multi-participant A/V, screen sharing, chat, mute/unmute, kick, raised hand; recording; viewing-only participants.
- (N) E2E latency < 600ms (audio < 150ms round-trip speech), availability ~ 99.9% per room, graceful degradation on bad network, no echo, video continuity.
- (E) Simulcast/transcodings, low-bandwidth mode, multi-region room placement.

## Estimation
```
1-10K concurrent rooms; ~10 echo-avg participants → 100k-1M RTP sessions
Per participant: sending 500k-1.5Mbps (video) → SFU forward cost = N x uplink (per room)
Media bytes/day can be Tbps aggregate at peak — the SFU fleet dominates
Signaling (control) is tiny but latency-sensitive (SIP/WebSocket + turn-channel)
```

## Data model
- Signaling: `rooms(room_id, host_id, region, state)`, `participants(room_id, user_id, joined_at)`.
- Media: no durable store — SFU relays in-memory RTP stream references.
- Session metadata (bitrate, codec) kept in memory + monitoring counters.

## API design (control plane)
```http
POST /rooms { topic, privacy }          -> { meetingCode }
POST /rooms/{id}/join { userId, device }
PATCH /rooms/{id}/streams { participant, video:enabled|disabled }
```

## High-level design
```
Participants -> [load-balancer] -> Gateway(s) (sockets/SDLP signaling)
        -> Collaboration server (rooms) --- session info (participants, routes)
        -> [SFU / media server cluster] (WebRTC media path; region-local; high bandwidth)
Media rule: every participant sends ONE uplink to its assigned SFU Region node;
SFU forwards streams to all others (selective forwarding, not mixing/transcoding for main);
Audio mixing + reduce video for weaker viewers (simulcast layered scalability).
Signaling: WebSocket/Deploy (STUN/TURN for NAT traversal) — TURN relays when P2P impossible.
```

## Detailed design (the bits interviewers prize)
- **Choose SFU over MCU for most multi-party rooms** (mixing/transcoding is CPU heavy; forwarding scales). Use small SFU per room, a room pinned to one SFU cluster.
- **NAT traversal** — each client does STUN; falls into **TURN** (cell-phone-level relay) when symmetric NAT; TURN is expensive bandwidth, allocate carefully.
- **Layered/adaptivity** — use **SVC/TLS layered video (VP9/AV1)**: each client receives the base + fitted layer matching its bandwidth; SFU drops upper layers under congestion. Audio first (WebRTC adaption), video/frame drop, then resolution DICTIONARY.
- **Choreography:** signaling for join/leave/mute must ALL participants; use read-relay via gateway (exponential your WebSocket needs).
- **Privacy/security** — E2EE optional (participant-key), DTLS-SRTP media encryption mandatory (SRTP), room hashes, connection caps.
- **Resilience** — room switch = seamless (new SFU join/leaves, media cream); record via SFU tapping into recording streams; regional placement via meeting location (room created in lowest-latency region).

## Bottlenecks & follow-ups
- "Echo / feedback?" → AEC, denoise applier at the client side.
- "Bad network?" → UDP + FEC + congestion controller (WebRTC GC), codec bitrate adaptation.
- "1000-viewer webinar?" → SFU + AV1 low-bitrate layers; throttle the number of high-resolution sends; research MCU only for specialized broadcast mixing.
- "Bandwidth at city scale?" → scale out SFU fleet per region, cap.

## How to say it in the interview (script)
> "I'd use an SFU-based WebRTC topology: signaling on WebSockets over a chatty relay, and every client sends a single stream to an SFU in its closest region; the SFU selectively forwards to room members, picking video layers by each viewer's bandwidth. NAT traversal via STUN with TURN relay as fallback, media encrypted over DTLS-SRTP. Recording taps the SFU; rooms recover onto a redundant node with a server-side state bus."
## Diagram

![webrtc-sfu](diagrams/png/webrtc-sfu.png)
[`diagrams/webrtc-sfu.excalidraw`](diagrams/webrtc-sfu.excalidraw)

# Case Study: Leaderboard and Top-K Ranking (Gaming)

## What is it?
Maintain global + per-region + per-league rankings of player scores in near-real-time (update on every match/score) and serve "my rank", "top 100", "my neighbors" quickly for 50M-100M players.

## How to approach
The critical realization: **updates are frequent; ranking is read-heavy but you only need top-K and relative order, not a full sort of everyone.** Pick a structure: sorted-by-score index (Redis ZSET), a data structure for top-K events, or an LSM/table with weekly cutpoints.
1. Clarify: update freq (per kill/serving vs per match-end), set size, ranking scope (global/region/friends), APIs needed (rank of user, neighbors of user, top-K page, percentile).
2. The design tension: **exact global ordering at 100M scale is hard**; most games accept "exact within a band + approximate beyond".

## Requirements
- (F) Record score updates; serve top-100 global + per region; get rank of a specific player; neighbors around a rank; tie-break by earlier timestamp; reset each season.
- (N) Update latency < 50-100ms visible; read p99 < 30ms; 100M+ players; tolerate short inconsistency window (retry/write-behind).
- (E) Percentile curves, archiving, distributions of score.

## Estimation
```
Player base 50M; updates/day 200M → ~2.3k/s average, 7k peak
Reads (top-K, user rank) much higher: 1k-10k/s
Score space: e.g., integer mins 0-10^6; ~1M distinct scores buckets to consider
Storage: records per user small (id, score, ts) → tens of GB per season
```

## Design options (know all three)
1. **Redis sorted set** (`ZADD`) — the "default answer": O(log N) per update, O(log N) top-K via `ZREVRANGE`. Perfect for 100M users in memory (few GB) on shards; ranking by equal-score = lexicographic tie-break or encoded ts. Replicated + recommended del kept.
2. **Relational table with index** — insert/update on `(score)` with index; `ORDER BY score DESC LIMIT 100` uses index; rank of user = `COUNT(*) WHERE score > mine`. Simple but O(N) rank query at scale; fine for small.
3. **Bucketized counting arrays** (score-distribution + prefixes) — much wildcards O(1) count and "rank" queries via prefix sums over ~1M score buckets; top-K needs a stored top list; O(1) approximations.

For "top-K + rank + neighbors" at 50M players and bursts, the **Redis Sorted Set + partition by region** is the standard, pragmatic answer; mention the alternatives and trade loss of exactness.

## Data model
- `scores(region, user_id, score, ts)` — source of truth.
- Redis ZSET `lb:{region}` → member=user_id, score=composite (score+ts tie-break).
- Per-season key rotation; no history in hot set.

## API design
```http
GET /leaderboard?region=..&top=100            -> [{user, score, rank}]
GET /rank/{userId}?region=..                  -> { rank, score, above, below }
GET /neighbors/{userId}?n=10&region=..        -> { above:[], below:[] }
POST /score { userId, region, delta }         # idempotent upsert
```

## High-level design
```
Client → API/gateway → score update → leaderboard service:
   - ZADD key:region score user_id (atomic)
   - evict-old-season via rotate key (alpha), keep aggregates
Read API:
   GET /leaderboard?region=NA&top=100 -> ZREVRANGE withscores
   GET /rank/{user} -> ZSCORE->ZREVRANK (rank lookup clustered)
   GET /neighbors/:user?n=10 -> ZRANGEBYSCORE around rank
Caching: top-K page cached few sec; rank-cache per-user TTL; shard by region
```
**Partitioning:** by region key; further strategy "score-bucket replicas" if hot.

## Detailed design
- **Updates:** idempotent `ZADD` (idempotent by score); batch within a client-server interval; tie-break = `score * 100 + (MAXTS - ts)` encodes freshness.
- **Consistency:** eventual OK (apply last-write-wins). On a node fail → replicas; ZSET of an authoritative shard.
- **Scale-out of ZSETs:** cluster by region or by hash if single global; read replicas to serve top-K.
- **Cold reads:** hot leaderboard cached; staleness 1-5s.
- **Monitoring**: leaderboard build lag, update qps, memory.

## Bottlenecks & follow-ups
- "Ties / same score ordering?" → deterministic tie-break using integer-encoded score+ts; or `bm:score:ts` composite key.
- "Both top-K AND rank needed?" → sorted set covers both; bucket approach better when only counts needed.
- "Update storm on event (kill)?." → aggregate updates every few sec per simulated action (b). — write coalescing.
- "100M within one server?" → Redis Cluster (shard key), region shards.

## How to say it in the interview (script)
> "I'd store the global score map as a Redis sorted set, sharded by region, with O(log N) updates and O(log N) top-K reads. Ties disambiguated by packing timestamp into a composite score, and the page of results cached. Rank/neighbor queries are ZREVRANK/ZRANGEBYSCORE on the same structure. It is eventually consistent and I rotate the key at season boundaries."
## Diagram

![leaderboard](diagrams/png/leaderboard.png)
[`diagrams/leaderboard.excalidraw`](diagrams/leaderboard.excalidraw)

# Case Study: Distributed Job Scheduler

## What is it?
Run millions of recurring jobs, dependencies between them, and scheduled/triggered pipelines across a cluster (cron, Airflow/Dagster-style orchestration, retry, resource allocation). Also the home of "distributed leader election" (only one master at a time).

## How to approach
1. Clarify: job types (stateless tasks vs long-running pods, business tasks), trigger styles (cron, dependencies, event), SLA (missed run acceptable?), checkpointing/resumability, fanout scale.
2. Two subsystems to draw: **a scheduler (the dispatch brain)** and **executors (where work runs)**, with a durable **state store** between them.
3. Emphasize "at-least-once execution + idempotent workers" (see Idempotency) — jobs that cannot be duplicated need a lease/fencing.

## Requirements
- (F) Register cron/depends-on/on-event jobs; run 100k jobs/day; retry policies; priority; concurrency limits per job/queue; DAG prevention of cycles; stop/pause.
- (N) exactly-once *scheduling intent* (each trigger fires once), at-least-once execution with idempotency, p99 runway under bursts, scheduler survives node loss.
- (E) SLA tracking, backfill, windowed catch-up "CatchUp", reruns, kill/cancel, dynamic resource.

## Estimation
```
100k jobs/day, 40% in a peak hour → ~30 jobs/s avg; peaks ~300/s of scheduling events
Total executions at-some-fine: 100k attempts/day with retry multiplier
Executor fleet ephemeral: container per task; metadata DB holds jobs+runs, tens of GB
```

## Data model
- `jobs(job_id, def, schedule_cron, owner, priority)` — definitions.
- `runs(run_id, job_id, scheduled_at, status, lease_token, executor)` — execution state.
- `dependencies` adjacency; `triggers` for event kinds.

## API design
```http
POST /jobs { fn, schedule, retries }          # create cron/dag
POST /triggers { job_id, payload }           # event-triggered run
GET  /runs?job_id=&status=&after=            # run history
POST /runs/{id}/kill  PATCH /runs/{id}/retry
```

## High-level design (architecture)
```
[Job API + definitions DB (worker-pool stateless)]
   → Scheduler (leader-elected, one active leader within consensus, e.g., etcd/ZK-leader)
   → sees due tasks (poll time-indexed runs) -> dispatch to executor manager
   → Executors run tasks (container/pod), report state via heartbeats
   → State store (RDBMS or blob task state) persists runs + assignment + retries
   → Event bus (job completes -> schedule children / rerun as needed)
Leader election: the scheduler is NOT duplicated; only one contributes dispatch — prevents double-trigger
```

## Detailed design
- **Reliability of the trigger**: the "run" row inserted transactionally (DB unique key job+run-at) ensures at-most-once dispatch from scheduler; executor claims a run with a lease (heartbeat) — the crime-watch key that both guarantees in-progress visibility and fenced executors (Generation).
- **Catch-up/backfills:** windowed schedule: scheduler snapshots time windows and evaluates "missed parts" — post-hoc backfill creates and runs run instances.
- **Dependencies/DAG:** runs resolved by graph (rdbms adjacency), topo order scheduling; only run child when parent succeeded; failure policy configurable.
- **Priorities/concurrency:** per-queue quotas, one more conductor runs higher tiers; competing-queue binpacking.
- **Missed/exception:** exponential backoff + DLQ per type; crash of executor → lease expiry → requeue (safe because jobs idempotent).
- **Fairness:** epochs/weighted queues (k8s-like), prioritize SLA-critical + fairness between teams.

## Bottlenecks & follow-ups
- "Two masters (split brain)?" → single-leader via Raft; elections elements — the "leader-elected" part is the crux. Fencing token required for idempotency.
- "Worker crashes mid-long-task?" → lease renewal; if killed, another Q worker picks up (at-least-once), task must be idempotent or checkpointed inside.
- "DAGs of thousands nodes?" → partition graph processing; topo batch per minute.
- "Peak at midnight (all daily jobs)?" → jittered start scheduler offset, burst capacity / queue.

## How to say it in the interview (script)
> "Jobs are defined in the metadata store; one elected leader schedules from a due-set (leased expires), dispatching to a fleet of executors that report heartbeats and run each task with a lease. Because the scheduler is single-leader (Raft/etcd), we avoid double-trigger; individual runs are at-least-once with idempotent tasks and checkpoints for long jobs — if an executor dies, the lease expires and it resumes. Events notify dependents, DAGs resolve topo-order, and a DLQ catches permanent failures."
## Diagram

![job-scheduler](diagrams/png/job-scheduler.png)
[`diagrams/job-scheduler.excalidraw`](diagrams/job-scheduler.excalidraw)

# Case Study: Object Storage (S3)

## What is it?
An infinitely scalable "bucket of blobs" with keys (prefix/name), byte-range reads, 11-nines durability, used by CDNs, backups, media. The interview tests **how to store a huge number of small/large blobs with cheap durability and read performance**.

## How to approach
1. Clarify: total data & object size distribution (media, logs, backups), access pattern (mostly write once/read), required semantics (strong consistency on writes?), retention.
2. Decompose: **an object = metadata (key→locations) + content-addressed blobs in a file/datastore-agnostic layer**, with availability via replication.
3. Draw: write path (upload / multipart), durability (erasure/replication), read path (GET streaming).

## Requirements
- (F) PUT/GET/DELETE/LIST by key; range reads; multipart upload; optional versioning/copy; presigned URLs; delete-after-TTL.
- (N) Durability (no data loss), strong read-after-write per user, sub-second p99 reads, infinite scale, multi-region.
- (E) Lifecycle transitions (hot→archive), server-side encryption, event notifications on writes.

## Estimation
```
10 PB data, avg object 1 MB → 10^10 objects; metadata rows small (key, size, refs)
Hot reads 1M QPS reads, writes feeds ~10k/s; storage slab 100 GB disks; drive loss cheap
Replication: 3-11 nine durability via erasure codes (e.g., 12+4) or 3x replication
Multiplexed infrastructure: metadata DB (sharded by 2-char prefix), + blob store
```

## Data model
- `object_meta(object_key, owner, size, version, blob_refs)` — one row per object/version.
- `blobs(blob_id, hash, size, node_set)` — content-addressed chunks on data nodes.
- `buckets(name, policy, region)`.

## API design
```http
PUT    /b/{bucket}/{key}      (single PUT or multipart)
GET    /b/{bucket}/{key}          -> stream body (Range support)
HEAD/RANGE via metadata first then blob read
DELETE /b/{bucket}/{key}
```
- Strong consistency: read-your-writes after the metadata commit.

## High-level design (storage layout)
```
Client -> [API/gateway (auth, bucket routing)] 
      -> [metadata layer: partition map key-prefix → shard; DB (Postgres/Cassandra-like)]
      -> [blob store: chunk-manager; large object = ordered content-addressed chunks on data nodes]
      -> durability: sync to N peers (erasure code) ; background scrub + repair
Read path: GET key -> metadata give blob locations -> data node(s) stream chunks (byte-range OK)
```
- A good pattern: an 'object' to blobs at 'storage nodes' (consistent sizing), plus a **metatdata writes every object** for the index registry per partition.
- **Tiering**: hot (SSD/data nodes) → warm (HDD) → archive (long tape/local store).

## Detailed design
- **Data path durability**: write-append to a "log" of a *write-ahead* node + replicate to N Ack quorum (like HDFS or Cassandra): durability = quorum; choose consistency level.
- **Content addressing** — identical content stored once (dedupe across keys/versions when the hash matches); a copy is metadata-only.
- **Metadata scale**: shard the key space by prefix; each shard is a leader+replicas; **LIST/prefix fast** via prefix index.
- **Multipart upload**: splitter client chunks EACH ≤ 5GB ≤ 10000 parts; server assembles by index; upload_id-idempotent. Resume = re-upload missing parts only.
- **Range read**: retrieve the blob parts in order; stream; optional prefetch.
- **Versioning**: metadata rows append history; delete = tombstone; expiry GC job scans for unreferenced blobs (garbage collection requires care to never delete live content).
- **Consistency**: strong read-after-write per bucket (redis cache invalidation) by atomic commit of object→ version in metadata then data nodes; multi-AZ.

## Bottlenecks & follow-ups
- "Many tiny files (e.g., 1M small icons)?" → consolidate: blob-embedd small payload into chunk groups (store 100 tiny blobs inside one), metadata lists.
- "Hot key (viral image)?" → use CDN in front; origin may shard hot keys.
- "Consistency during downtime?" → leader metadata replica; last-writer-wins for version.
- "Cost vs durability?" → erasure coding (12+4) over 3x replication; tiers.

## How to say it in the interview (script)
> "An object has two parts: a small metadata row (key→holder of chunks) and the content chunked into a blob store. Writes go to a logging layer, acked and replicated for durability; large uploads use multipart idempotent assembly. The object list is sharded by key-prefix, so single-key GET/RANGE/LIST run in a tiny shard. Strong read-after-write is achieved by the metadata commit path; expiry GC cleanly removes unreferenced versions; CDN/edge offloads the hot part."
## Diagram

![object-storage](diagrams/png/object-storage.png)
[`diagrams/object-storage.excalidraw`](diagrams/object-storage.excalidraw)

# Case Study: Ad Serving System

## What is it?
Serve the right ad to the right user/ad domain within an auction run in milliseconds, track impressions/clicks to payers, subject to budgets, targeting, reserve/real-time bidding.

## How to approach
All ads follow the **auction archetype**: given request → (1) recall eligible ads (targeting filters), (2) price/AUCGet, (3) rank (relevancy + auction metrics), (4) serve + log; then **reporting/journey** behind.
1. Clarify: search vs social vs display; real-time bidding (RTB) vs direct; who pays (CPM/CPC); your KPI (revenue vs relevance).
2. Stress the **two sides**: the serving path (fast, real-time auction) and the ingestion/reporting path (batch/stream).

## Requirements
- (F) Accept ad request (context: user, page, keywords); filter eligible ads; compute auction; return chosen ad + price; click/track event; support budget pacing & frequency capping.
- (N) Auction decision < 100ms at 10k-100k QPS; consistent eligibility; audit of spend; no overspend of daily budget.
- (E) RTB integration, holdout/A-B, anti-ad-fraud filtering, sensitive-category policy.

## Estimation (a plausible "big" shop)
```
Page requests 50k QPS; ads shown ~10% → 5k auctions/serve per sec
Ads catalog 1B active ads; each filtered by campaign targeting (region, device, keywords)
Event logs 100B impressions + clicks/day → few TB/day into reports (druid, bigquery)
Unit: each auction touches < 100 candidates (filtered) before ranking
```

## Data model
- `campaigns(id, advertiser, budget_cents, pacing, targets[])`
- `creatives(id, campaign_id, media, labels/notes)`
- Targeting inverted index (keyword/geo/device -> campaign-list)
- `events: impressions/clicks/auctions` -> Kafka for reporting.

## API design
```http
POST /adserver/auction { context }          -> { ad, price, creative }  (or 204 no match)
POST /events/track { kind: impression|click, auctionId, userId }
POST /campaigns { budget, filters, bid }
```

## High-level design
```
Real-time path:
Client -> edge/LB -> [Adservice gateway] -> auction service
   -> reel candidates (campaign index by targeting keys: geo, keywords, device) 
   -> fetch budget/status (Redis budget/status list) + ad creative metadata
   -> score rank (relevancy) x bid; run auction (eCPM = bid x predicted CTR, GSP pricing)
   -> win → build response (creative) → emit bid + track events (Kafka)
Reporting path: Kafka -> batch/stream warehouse (impressions, clicks, conversions) → dashboards, ROI
External path: RTB exchange bridge; optional reserve/priority deal floors
```

## Detailed design
- **Targeting index:** campaign targeting inverted index (keyword→campaigns, geo→campaigns); the request does an overfetch → intersect → prune by budget/policy → ranked.
- **Budget pacing:** each campaign's daily budget; a **pacing controller** decides "spend now or wait" (smoothen spend across day); enforce via Redis countdown + tolerant under-run; block at budget=0.
- **Frequency capping:** per-user counts in in-memory Redis mantissa+TTL; don't show the same creative to a user too many times.
- **Auction & pricing:** second-price won with min-bid; multiple players merges tie by bid then rank breakdown from ML (CTR model) + campaign bid → eCPM. Safety: no negative CTR.
- **Reliability:** if scoring model cache-misses → fallback category CTR; budget check for default approve within 5% of budget to keep latency; circuit breaker on ML/Redis; sampling for reporting loss allowed.
- **Fraud/latency**: request-level dedupe (not counting a second click), ip/hdc filtering; opinion.
- **Logging**: unified event format; partition by ts; replay for reconc.

## Bottlenecks & follow-ups
- "Latency at 100ms for the whole auction?" → cache budgets; candidates; scoring fast path (mostly rules + lightest model), heavy ML off-critical.
- "Daily budget races (two requests spent it)" → Redis INCR/expire atomically, return no-ad when counter exceeds.
- "A/B and budget pacing" → the same auction with different models/channels.
- "Privacy / GDPR" → consent gating, aggregated reporting, no raw PII in logs.

## How to say it in the interview (script)
> "Every request runs a real-time auction: filter the campaign targeting index to a few hundred, fetch budget/frequency state from Redis, compute a relevance score — light model or cached CTR — and use second-price logic, debouncing the winner and money against the daily pacing budget. The decision log fans out to Kafka for impressions/clicks and a reporting pipeline, while RTB and payers get sampled, idempotent events. I keep budget checks atomic in Redis and add circuit breakers on the scoring model."
## Diagram

![ads-system](diagrams/png/ads-system.png)
[`diagrams/ads-system.excalidraw`](diagrams/ads-system.excalidraw)

# System Design Formula Cheat-Sheet

> **Purpose:** every number and formula you need **cold** for back-of-the-envelope estimation. Memorize the "must-know" tables, then apply them in the worked drills that follow.

## 1. Units and prefixes (know instantly)

| Prefix | Decimal | Meaning |
|---|---|---|
| KB | 10^3 | 1,000 bytes |
| MB | 10^6 | 1,000 KB |
| GB | 10^9 | 1,000 MB |
| TB | 10^12 | 1,000 GB |
| PB | 10^15 | 1,000 TB |

- 1 ASCII char = 1 byte; a UTF-8 char is up to 4 bytes. **8 bits = 1 byte** (bits vs bytes trip people up in bandwidth math).
- Always work in powers of 10 (not 1024) for interviews to keep numbers round.

## 2. Latency numbers every engineer memorizes

| Operation | Latency |
|---|---|
| L1 / L2 cache | 1-7 ns |
| Main memory (RAM) | ~100 ns |
| SSD random read | ~150 us |
| HDD (hard disk) random read / seek | ~10 ms |
| Network round trip (same datacenter) | ~0.5 ms |
| Network round trip (cross-region / internet) | ~50-150 ms |
| TLS handshake extra | ~1-2 RTT |
| Indexed database query | ~1 ms |

**Golden ratios to quote:** memory is ~1000x faster than a disk seek; a disk seek is ~1000x slower than RAM. Same-DC round trip ~0.5 ms; internet round trip ~50-150 ms.

## 3. The estimation workflow (memorize the order)

```
1. Total users      (choose a reasonable number for the company's scale)
2. DAU              = total users x 20-30%
3. Requests per user per day   (justify: feed 100-250, chat 10-60, search 5-30)
4. Average QPS      = DAU x requests_per_user / 86,400
5. Peak QPS         = average QPS x 3-5  (show you know peak vs average)
6. Storage          = write QPS x 86,400 x avg row size x retention
7. Bandwidth        = QPS x avg bytes per response
8. Node / cache count based on the above
```

**Worked example:** 200M DAU, 100 requests/user/day →
avg QPS = 200e6 x 100 / 86,400 ~= 231k QPS → peak ~700k QPS.

## 4. QPS unit translations (instant recall)

| Daily requests | QPS |
|---|---|
| 1M / day | ~12 QPS |
| 10M / day | ~116 QPS |
| 100M / day | ~1,157 QPS |
| 1B / day | ~11,574 QPS |

Rule to memorize: **1M requests/day is roughly 12 QPS; 1B requests/day is roughly 11-12k QPS.**

## 5. Storage math

```
rows/day = write QPS * 86,400
storage/day = rows/day * avg row size
storage/year = storage/day * 365
```

**Example (the classic):** 1M writes/day at 1 KB = 1 GB/day = ~365 GB/year. Easy anchor.
**Example (large):** 100M new rows/day at 100 bytes = 10 GB/day ~= 3.65 TB/year.

## 6. Bandwidth formulas

```
bytes/sec = QPS * avg response bytes
Gbps      = bytes/sec * 8 / 1e9
```

**Example:** 1M QPS * 200 bytes = 200 MB/s = 1.6 Gbps avg (~5 Gbps peak). For video (Netflix): 300 Mbps per stream * concurrent viewers — streaming dominates.

## 7. Node / machine count

```
nodes_needed = peak_QPS / per-node_capacity
```
- A reasonable per-node capacity quote: 500-5,000 req/s depends; safer to say "~1k QPS on a commodity node behind a cache" then make reserves. For storage: nodes = total_bytes / per-disk-TB with a replication factor multiplier.
- Always add: "then x2-3 for redundancy/RF."

## 8. Cache sizing

```
cache_size = hot_data_footprint (top 5-20% hosts most requests)
```
- Typical cache hit ratio: feed/text 90-98%+, API 85-95%.
- Multi-level: per-host local (GB), shared Redis (10s-100s GB), CDN edge.
- "If 95% of reads hit cache, DB sees 5% of read QPS" — that's how you size DB read capacity.

## 9. Replication & consistency

- **Replication factor (RF) = 3** typical.
- **Quorum: R + W > N** (e.g., N=3 with W=2/R=2) gives consistent + durable.
- RF=3 duplicates storage x3 and lets you survive 2 concurrent failures of copies.

## 10. Availability (the nines) — memorize this table

| Availability | Downtime / year | Downtime / month |
|---|---|---|
| 99% | 3.65 days | 7.3 hours |
| 99.9% | 8.76 hours | 43 min |
| 99.99% | 52.5 min | 4.4 min |
| 99.999% | 5.26 min | 26 sec |
| 99.9999% | 31.5 sec | 2.6 sec |

## 11. Ballpark throughput numbers

| Component | Typical |
|---|---|
| Single PostgreSQL / MySQL node | ~1k-10k writes/s, 10k-100k cached reads/s |
| Redis / Memcached | ~100k-1M ops/s per node |
| Kafka partition | ~10k-50k msgs/s |
| CDN edge node | hits served in ms, effectively unbounded scale |

## 12. What you must be able to do from memory

1. DAU -> QPS -> peak QPS.
2. QPS * bytes -> MB/s -> Gbps.
3. Rows/day -> GB -> TB/year.
4. QPS -> node count with x2-3 for redundancy.
5. Quote the nines table and the latency numbers.
6. Sanity check every answer with "does this need a distributed system?" rule.

## Diagram for this chapter

[`diagrams/back-of-the-envelope.excalidraw`](diagrams/back-of-the-envelope.excalidraw) (see the estimation chapter).

# Estimation Drills: Fully Worked Practice Problems

> Use the Formula Cheat-Sheet first. Each drill below shows the full assumption chain and arithmetic you would reproduce on a whiteboard.

## Drill 1: URL Shortener sizing

**Ask:** 100M registered users, ~10M DAU. Each user shortens 2 URLs/day, each shortened URL is then read ~10 times.

1. **Write QPS:** 10M DAU x 2 = 20M shortens/day → 20e6 / 86,400 ≈ **230 writes/s** (peak ~700).
2. **Read QPS:** 20M new URLs/day x 10 reads = 200M reads/day → 200e6 / 86,400 ≈ **2,300 reads/s** (peak ~7k).
3. **Storage:** ~20M rows/day; 1 KB per row (long URL + slug + metadata) → ~20 GB/day ≈ **7 TB/yr**. Plus indexes.
4. **Cache:** reads are hot (recent URLs) — Redis over the hottest 80%, cutting DB read QPS to ~20%.
5. **Nodes:** 2-3 app servers, 1 primary + 1 replica Postgres, 1 Redis cluster. Tiny — that is the correct answer.

## Drill 2: Chat messaging (WhatsApp-style)

**Ask:** 500M users, 300M DAU, each user sends ~40 messages/day.

1. **Writes:** 300M x 40 = 12B msgs/day → 12e9 / 86,400 ≈ **139k writes/s** (peak ~420k).
2. **Storage:** 12B msgs x ~200 B avg (text) = 2.4 TB/day ≈ **~875 GB/yr; say ~1 PB/yr** with metadata and a 4.3x working factor.
3. **Bandwidth (reads/fan-out):** a message must be pushed/delivered to ~2 recipients → ~280k egress msgs/s x 200 B ≈ **56 MB/s avg ≈ ~450 Gbps peak** (media doubles it — use CDN).
4. **Nodes:** delivery fleet + Kafka-like broker; DB is to be sharded heavily (>1 PB/year). This is the "why you need a broker + sharding" progression.

## Drill 3: Video streaming (Netflix-style)

**Ask:** 500M registered, 100M DAU, each active user streams 2 hours/day at average 2 Mbps.

1. **Concurrent streams:** if peak fraction of DAU is 40% watching at once → 100M x 0.4 = **40M concurrent streams** (peak).
2. **Egress bandwidth:** 40M x 2 Mbps = **8 Tbps (!!)**. This number decides the entire architecture: CDN at the edge, caching viral titles, adaptive bitrate, regional peering.
3. **Storage:** 100 new titles/day = long-form, ~1.5 GB/hr per quality; average 2h, 3 qualities → 100 x 2 x 3 x ~2 GB ≈ 1.2 TB/day ≈ **~440 TB/yr**... adjust with compression → "we'll quote per-bucket".
4. **Sanity to surface:** "This is why they use CDN and don't serve from a single DC — the network is the bottleneck, not compute."

## Drill 4: High-write database feature

**Ask:** train feature: 10M writes/hour for a KV claims store, avg 500 B.

1. **QPS:** 10e6 / 3600 ≈ **~2,800 writes/s**.
2. **Storage/day:** 10M x 24h... wait — 10M writes **per hour**: 24h x 10e6 = 240M rows/day x 500 B = **120 GB/day ≈ ~43 TB/yr**. With RF 3 and 10 years of retention → ~1.3 PB → definitely sharded.
3. **Node math:** 2,800 writes/s is comfortably one node, but 240M rows/day means **you outgrow disk**; conclusion — "shard by key, use a KV (Dynamo-DB style), RF 3". Great example of QPS being fine while storage drives design.

## The 5 rules of thumb (memorize for every useful)

1. **Round ruthlessly:** 100M not 93M; 3x not 3.7x.
2. **Chain units:** users → DAU → requests/day → QPS → peak QPS (x3).
3. **Always show peak = avg x 3** and "plus headroom".
4. **Convert instantly:** 1M/day ≈ 12 QPS; 1B/day ≈ 12k QPS.
5. **Check feasibility at the end:** "is this a reasonable system?" — a small answer is usually correct.

## Diagram for this chapter

[`diagrams/back-of-the-envelope.excalidraw`](diagrams/back-of-the-envelope.excalidraw)

# Deep Dive: TCP, Congestion, and Flow Control

> The original course covers TCP vs UDP at the basics level. This deep-dive gives the interview-grade detail: how a connection is established, how the network stays reliable, and how congestion control works — the things you'll actually discuss in FAANG networking-ish (or "explain TCP three-way handshake") questions and that explain why distributed systems behave the way they do.

## 1. The TCP header (what actually travels)

| Field | Purpose |
|---|---|
| Source/Destination ports | 16-bit each, demux by sockets |
| Sequence number (32 bits) | byte offset of first data byte in this segment |
| Acknowledgment (ACK) | next byte the receiver expects |
| SYN / ACK / FIN / RST flags | setup, acknowledgement, teardown, reset |
| Window Size | receiver's available buffer (flow control) |
| Checksum | integrity check |

## 2. Connection establishment: three-way handshake

```
Client                                 Server
  |-------- SYN (seq=x) -------->|
  |<------ SYN+ACK (seq=y, ack=x+1)---------|
  |-------- ACK (seq=x+1, ack=y+1)--------->|
  |   connection established        |
```

- Why 3 steps? Because both sides must agree on ISN (initial sequence numbers) and the client must prove it can, and gets, reachability — 2-way is used if the server already knows the client (TCP fast open).
- **What is a static sequence starting values** — initial sequence numbers are random to avoid hijacking.

## 3. Teardown: the four-way FIN dance

```
Active closer: FIN -> passive ACK -> passive FIN -> active ACK
```
- Also: **RST** kills instantly (used when one side crashes), and half-close allows data in one direction after FIN.

## 4. Reliable delivery mechanisms (the "guaranteed" part)

- **Sequence + ACK:** every byte numbered; receiver ACKs the next byte hoped for = cumulative.
- **Retransmission on:** (a) timeout (RTO) — exponential backoff, or (b) fast retransmit — 3 duplicate ACKs trigger retransmit before RTO expires.
- **Checksum** — detects corruption; segment dropped and silently waits for sender's timeout/retransmit.
- **Ordering:** receiver buffering re-assembles the byte system in order.

## 5. Flow control (receiver window)

- Sender limited by **receive window (rwnd)** advertised by the receiver.
- `max bytes in flight = min(cwnd, rwnd)`.
- If receiver is busy, `rwnd=0`; as the window opens, sender gets a probe (persist timer).

## 6. Congestion control (shared-path fairness)

The sender self-adapts *loss* signals to not starvation the network:

- **Slow start:** cwnd starts small (1-10 MSS; RFC 5681 says 10), **doubles every RTT** (exponential) until:
- **Ssthresh** hit → **congestion avoidance**: cwnd grows by ~1 MSS per RTT (linear).
- **On loss (3 dup ACK):** fast retransmit + fast recovery: cwnd = ssthresh; but on RTO timeout: cwnd = 1 MSS (back to slow start).
- Effect: a "knee" — probing, backing off when the network saturates.

**Growth curve (memorize sequence):**
```
cwnd
  |__/______/~                                    (logarithmic growth in slow start,
  |      fast ramp-up                                    linear in congestion-avoid)
  |                            ssthresh line
  |--------- RTT axis
```

- **Why it matters in systems interviews:** every bullet on server/CLB/networks assumes TCP back-off; understanding "receive window vs congestion window" answers a lot of load-balancer questions.

## 7. TCP throughput formula (the one you'll be asked)

For a single connection, the approximate bottleneck with loss-prone networks:

```
Throughput <=  MSS * cwnd / RTT   (bound by window)
With loss-periodic approx (rough):  Throughput = MSS / (RTT * sqrt(p))
```

Where `MSS` = max segment size (~1460 B typical), `RTT` = round-trip time, `p = packet loss rate`.

**Interview answer:** "A single TCP connection can be bounded by bandwidth-delay; use parallel connections / multiple flows for large transfers."

## 8. TCP vs UDP recap in one line

- **TCP:** connected, ordered, reliable: WWW, API, chat.
- **UDP:** datagram, unordered, best-effort: VOIP/live video, DNS, QUIC base.

## 9. QUIC (the modern upgrade, know the one-liner)

- Runs over UDP, built-in TLS 1.3, avoids head-of-line blocking by multiple streams in one connection, and much faster first RTT establishment (0-RTT for resumption).
- Used by HTTP/3 — places in the "would you choose TCP or UDP?" question.

## Diagram for this chapter

[`diagrams/tcp-congestion-control.excalidraw`](diagrams/tcp-congestion-control.excalidraw) (congestion/flow) + base [`diagrams/tcp-udp.excalidraw`](diagrams/tcp-udp.excalidraw).

# Distributed Tracing and Observability

> A systems-design (and debugging-reality) topic: how do you find which service caused a slow request across 50 microservices? Observability = logs + metrics + traces. This chapter gives the traces system design.

## 1. The three pillars

| Pillar | Question answered | Example |
|---|---|---|
| Logs | What happened at a point? | errors, full events |
| Metrics | What is the rate/level? | QPS, error rate, p95 latency, SLO |
| Traces | What is the full journey of one request? | spans across services |

## 2. Core concepts: spans and trace context

- **Trace:** the whole journey of one user request.
- **Span:** one unit of work (HTTP call, DB query, wait). Has name, start/end, status, attributes, and child spans.
- **Trace context propagation:** a `trace_id` + `span_id` + flags are pushed through HTTP headers (W3C `traceparent`), message queues, or in the thread-local context, so every hop can log the same `trace_id`.
- **Sampling:** store only a fraction (e.g., 1-5%) of traces at scale — "this trace cost money, so sample head-of-Trace vs rate-limit in-transit" (live), or tail-based sampling (collect all, only store/emit the interesting/slow ones).

## 3. Architecture (the classic diagram)

```
[Client] -> [Gateway] -> [Service A] -> [Service B] -> [DB]
                |              |            |
              trace_context propagated via headers
      Each service emits spans to a Collector (sidecar/agent)
                                     |
                             [Trace Collector / Buffer]
                                     |
                   [Trace Storage + Query backend]  ->  [UI / Dashboard]
```

- **Collection:** OpenTelemetry agent (sidecar) captures spans locally, batches them, sends async. Avoids slowing the hot path.
- **Storage:** sampled traces in a trace DB (e.g., Jaeger/Cassandra-compatible, ClickHouse, or a ClickHouse-based store); metrics in a time-series DB (e.g., Prometheus) with low cardinality.
- **Correlation:** alert on metrics; when an alert fires (latency+error), pivot to the matching trace one (filter by timestamp + labels).

## 4. Design decisions you must justify

1. **Sampling rate:** 100% for errors/critical; 1-5% for normal traffic. Tail-based sampling = keep what you care about.
2. **Downstream overhead:** propagate context, keep trace-header latency < 1ms by using in-process and UDP transport.
3. **Cardinality problem:** metrics cardinality explodes with unique user IDs → keep metric labels to small sets; traces handle the per-request detail.
4. **Storage cost:** this is the reason sampling + TTL exist. 1e6 spans/day x 500 B = 500 MB/day — grows fast.
5. **SLO/SLI tie-in:** p95 latency SLI comes from this exact data.

## 5. The interview-ready pattern summary

- **"How would you debug a slow API?"**: start at metrics (which service is slow?) → open that trace → find the specific span (DB vs external call) → look at attributes (cache hit/miss, timeout). 
- **"How to know if we meet SLAs?"**: aggregate traces into latency distributions (p50/p95/p99) per service + per endpoint + SLO error budget.

## Diagram for this chapter

[`diagrams/distributed-tracing.excalidraw`](diagrams/distributed-tracing.excalidraw)

# Failure Handling and Degradation Playbook

> A fault-tolerance reference: what breaks, how to detect it, and how the system keeps serving when a component fails. Complements the Reliability chapter and the "Bottlenecks & follow-ups" sections of every case study.

## 1. Failure taxonomy (know your species)

| Failure type | Example | Detection |
|---|---|---|
| Crash / process death | node down, OOM | heartbeats, LB health checks |
| Network partition | 2 nodes can't talk (split-brain) | timeouts, quorum demands |
| Latency spike / partial failure | hangs, corrupted partial write | timeouts + latency budgets |
| Straggler | slow node stalls a fan-out | tail-latency bounding (hedged requests) |
| Hot spot / skew | one shard takes 90% load | per-shard QPS metrics |
| Dependency outage | DB/queue/cache dies | circuit breaker |
| Slow client | connection hogging | max-conns, timeouts |

## 2. Detection fundamentals

- **Health checks / heartbeats** (TCP, HTTP /healthz): nodes scale-front.
- **Timeouts everywhere** — external calls always bounded (e.g., 100ms-3s) and fail fast.
- **Retry + idempotency:** retries only safe when the operation is idempotent; protect the downstream.
- **Circuit breaker:** after N consecutive failures, open the circuit (fail fast) for a probe period (half-open) — protects a struggling dependency.
- **Backpressure:** when consumers can't keep up, buffer (queue) or reject slowing the producer.

## 3. Degradation playbook by scenario

| Scenario | What you allow degradation |
|---|---|
| Cache dies | DB still answers (slower); alert; don't retry storm |
| One DB replica down | reads route to healthy; primary writes fine |
| Kafka/queue down | producers buffer to "outbox"/files; replay later |
| Feature store down | serve last-known features + default model, no recall |
| Search down | fall back to widened DB scan or show cached results |
| Media registry down | degrade to best-effort path; log miss, replay later |

The consistent sentence: **"degraded fetches, no hard failure; log the miss."**

## 4. The two most-asked failures in interviews

### (a) Crash of a stateful database node (with replication)

- One primary DB dies. Steps: keep a standby with synchronous replication (synchronous has a durability benefit but slower writes; async has a small loss window on failover). Automated failover promotes the replica, reprovisions from the newest log, keeps replicas up. Then recovery: replication catches up, DNS/LB flips traffic to the new primary, monitor.
- **Tradeoff to mention:** synchronous (durable, slower writes) vs asynchronous (fast, small loss window on failover) — and "quorum" (e.g., N=3 W=2).

### (b) A microservice failure
- Logic in Service B crashes / hangs. Retry only a limited number of times (2-3) with backoffs; expose a circuit breaker; fall back to cached data; inform the load balancer to drain the instance.
- Typical throughput falls but availability is preserved — other services see graceful degradation, not failure.

## 5. The anti-patterns (explicitly avoid — interview points)

- **Retry storm:** all clients retry at once after outage → equal amplification. Mitigate: jitter, exponential backoff, global retry budgets (e.g., 1% of capacity reserved).
- **Thundering herd on a cold cache:** thousands refill the same key → use `stale-while-revalidate` or a single waiter (entry mutex).
- **Fail without timeout:** connection that never terminates → thread leak / stuck stack. Always set limits.
- **Dogpile on DB after cache invalidate** — resource deadlock.

## 6. Rules checklist (memorize for every design)

1. Name the failure you're protecting against (crash, network, burst).
2. Give the detection (timeout/heartbeat/circuit).
3. Describe graceful fallback (cache/read-replica/decrease QoS) —*no hard failure*.
4. Give recovery/rollback (health recheck, drained node re-add).
5. Mention decimals: ~x3 RF, p95 target, SLO budget.

> Same content as the "Bottlenecks & follow-ups" + "How to say it" sections of every case study — use it as the universal template.

## Diagram for this chapter

[`diagrams/disaster-recovery.excalidraw`](diagrams/disaster-recovery.excalidraw) (base failure diagram) + [`diagrams/circuit-breaker.excalidraw`](diagrams/circuit-breaker.excalidraw).

# Interview Day: The 1-Page Cheat-Sheet

> Print this page. Everything an interviewer will evaluate in a 45-minute design round, reduced to a single working order. Review it the night before and literally one hour before the interview.

## The first 3 minutes (memorize this opening)

```
"Before I design anything — four questions:
1. What problem exactly?  (scope & users)
2. Scale?                 (# users, DAU, QPS, retention)
3. Expectations? (latency p99, availability, consistency)
4. What's explicitly out of scope?"
```

Then: "Let me state my requirements back so we're aligned." — **talk, don't code.**

## The 45-minute clock (suggested split)

| Min | Phase | Deliverable |
|---|---|---|
| 0-3 | Clarify (4 questions) | one line: what/scale/expectations |
| 3-7 | Estimation | QPS, storage, bandwidth, nodes in 3x3 grid of numbers |
| 7-15 | High-level design | boxes: &lt;clients&gt; → LB → services → DB/cache/queue (312) |
| 15-30 | Deep dive ×2 | sharding, caching, replication, consistency per box |
| 30-38 | Bottlenecks | top 3: hot key, DB growth, partial failure |
| 38-45 | Wrap | SLOs, monitoring, DR, next steps |

## What to draw at each step (the DICT checklist)

- **D**ata flow arrows — show writes in, reads out (two colors).
- **I**nterfaces — name each API (feed.get, post.create).
- **C**hoose storage per entity + justify (SQL vs KV vs blob).
- **T**radeoffs — "could improve A at the cost of B; I choose B because…"

Then wipe & redraw once: "Now let I walk through the user flow path-by-path" — draw a single request end-to-end.

## The 4 must-answer questions interviewers love

1. "What if we get 10x more traffic?" → scale path (more nodes, cache CR, sharding).
2. "That DB will get hot — how do you fix it?" → cache, read replicas, shard key.
3. "What happens if this service fails?" → degrade (cache/replica/fallback), circuit, retry w/ jitter.
4. "How do you know it's healthy?" → metrics p50/p95, SLO, logs, alerts.

## Phrases that upgrade your answer (steal these)

- "I want to **fail safely** — so I'd put a cache / replica here."
- "This is a **write-mostly** workload → Kafka + async consumers."
- "I'd cache the **hot-10%**; the tail served from storage."
- "Replication gives durability; **r+w>N** gives consistency."
- "Let me **bound these costs**: memory, bandwidth, and # nodes per request."

## The 3 death-traps (never do)

1. Design for a single user -> no one asks; always start with DAU/QPS.
2. Jump to write code before stating assumptions.
3. Leave a box on your diagram you can't explain — label every arrow.

## Night-before + D-day checklist

- [ ] Re-drill the Rate Limiter + a KV-store sketch from memory (fast win).
- [ ] Re-open Formula Cheat-Sheet; rewrite it once on paper.
- [ ] Sleep; arrive hydrated; the interviewer wants a calm person.
- [ ] 10 min before: recurse the "45-minute clock" on a post-it.

## One-liner to close the interview

"Happy to go deeper on [sharding / caching / consistency] — and here's my next step: add load testing + SLOs."

## Diagram for this chapter

[`diagrams/back-of-the-envelope.excalidraw`](diagrams/back-of-the-envelope.excalidraw) (the numbers you'll need on the board).

# Appendix: A Full Mock Interview Run-Through (URL Shortener)

A condensed 25-minute simulation to show *how* a real answer sounds. Read it out loud, then grade yourself with the rubric in `# How to Answer a System Design Interview`.

---

**Interviewer:** Design a URL shortener like bit.ly.

**Candidate:** *(2 min)* "Before I draw, a few things to pin down. Should we support custom aliases and expiry? Rough traffic scale — a bitly does tens of billions of hits a year, so I'll design for ~100M URLs/month created and ~1B redirects/month. Any analytics requirement? … Great, I'll assume: 100M creates/month, 30:1 reads, ≤15ms redirect, no analytics-of-things, expiry optional."

**Candidate (estimates):** 
- "100M creates/month ≈ 3.3M/day ≈ 3.4M/86.4k ≈ 39 writes/sec, peak ~120/s.
- Reads = 30x writes ≈ 1.2k/sec avg, ~4k peak.
- 8-char base62 key = 62^8 ≈ 2.18e14 keys — plenty.
- Storage: (key + longUrl + metadata) ≈ 500 bytes; 3.3M/day ≈ 1.7 GB/day original → ~1.2 TB over 2 years with replication. Redis cache for hot keys: 20% of reads ≈ few GB."

**Candidate (data model):**
- `urls(short_key varchar(8) PK, long_url, user_id, created_at, expires_at? , click_count)`
- SQL fine at this scale (writes tiny), sharded later by short_key hash.

**Candidate (API):**
```http
POST /shorten  { longUrl } → 201 { shortKey }   # idempotent on same user+longUrl
GET  /{shortKey} → 302 Redirect Location: longUrl
```

**Candidate (high-level):**
- "LB → stateless shortener service (writes key + row; reads hit Redis first). Redis miss → DB hit → populate cache. The key generator is the fun part: base62-encode a sequential id (Snowflake-style) or batch pre-generated keys from a key service so lookup stays constant-time. Lifetimes TTL'd for expired URLs."

**Candidate (deep dive — the "why"):**
- "Read path is cache-first (90% hit), write-through so a redirect never reads stale data. To keep keys from colliding under scale I shard by key-hash; one oddity — a sequential id is a write hotspot, so the key is generated by a small KGS or Snowflake node, then base62-encoded, deciding key↔id. We can store both and decode on the read path."

**Candidate (bottlenecks):**
- "Hot key (a viral link) → cache with per-key TTL jitter + one-shot refresh (single flight). A crash → DB is RPO-safe (Redis only fastest path; WAL needed vs plain). Deleted links = tombstone + cache invalidation event. Analytics can be a stream on the redirect side."

**Candidate (wrap):**
- "So: stateless service, base62/snowflake keys, Redis-first then sharded SQL, write-through, lazy-expiry sweeps, single-flight for hot keys, and a redirect event fires analytics. With more time I'd add click analytics pipeline (Kafka), graph/BI."

---

### Why this scores well
- Numbers first, from assumptions, in a table-style phrase.
- Every decision has a "because/tradeoff".
- Cache consistency + hot key + crash safety covered in the deep-dive, exactly the failure checklist.

Now do the same aloud for each question in the Question Bank twice, 24h apart.

# Question Bank (Master List)

Every classic system design question you will meet in FAANG / top-MNC interviews, mapped to **where its full solution lives in this course**. "Solved here" = a worked Case Study above. "Practice" = use the same skeleton (Requirements → Estimation → Data → API → HLD → Detailed → Bottlenecks) on a whiteboard.

## Solved in this course (with full solutions)

| # | Question | Difficulty | Companies | Solved at |
|---|----------|-----------|-----------|-----------|
| 1 | Design a URL Shortener | Easy | Google, Amazon, Meta | [Chapter V — URL Shortener](#url-shortener) |
| 2 | Design a Rate Limiter | Easy | Amazon, Stripe, Cloudflare | [Case Study: Rate Limiter](#case-study-rate-limiter) |
| 3 | Design a Key-Value Store | Medium | Amazon (Dynamo), LinkedIn | [Case Study: Key-Value Store](#case-study-key-value-store-dynamo) |
| 4 | Design a Notification System | Medium | Amazon, Apple, Meta | [Case Study: Notification System](#case-study-notification-system) |
| 5 | Design a Chat App (WhatsApp) | Medium | Meta, Amazon (Chime) | [Chapter V — WhatsApp](#whatsapp) |
| 6 | Design a Social News Feed (Twitter) | Medium | Meta, LinkedIn | [Chapter V — Twitter](#twitter) + [Case Study: Social Feed](#case-study-social-news-feed) |
| 7 | Design a Photo App (Instagram) | Medium | Meta, Snap | [Case Study: Photo Sharing App](#case-study-photo-app-instagram) |
| 8 | Design a Web Crawler | Medium | Google, Bing, Amazon | [Case Study: Web Crawler](#case-study-web-crawler) |
| 9 | Design Search Autocomplete | Medium | Google, Amazon | [Case Study: Search Autocomplete](#case-study-search-autocomplete) |
| 10 | Design a Distributed File Storage (Dropbox) | Hard | Dropbox, Google Drive | [Case Study: Distributed File Storage](#case-study-distributed-file-storage-dropbox) |
| 11 | Design a Proximity / Geo service (Yelp) | Medium | Uber, Yelp | [Case Study: Proximity Service](#case-study-proximity-service-yelp) |
| 12 | Design a Ticket Booking (BookMyShow) | Hard | BookMyShow, Ticketmaster | [Case Study: Ticket Booking](#case-study-ticket-booking-system) |
| 13 | Design a Payment / Checkout | Hard | Stripe, Amazon, Razorpay | [Case Study: Payment](#case-study-payment-and-checkout-system) |
| 14 | Design a Metrics / Monitoring (Datadog) | Hard | Datadog, Amazon | [Case Study: Metrics / Monitoring](#case-study-metrics-and-monitoring) |
| 15 | Design a Distributed Message Queue (Kafka) | Hard | Bloomberg, Amazon | [Case Study: Message Queue](#case-study-distributed-message-queue) |
| 16 | Design a Video Streaming Platform (Netflix) | Hard | Netflix, YouTube | [Chapter V — Netflix](#netflix) |
| 17 | Design a Ride-Sharing Service (Uber) | Hard | Uber, Lyft | [Chapter V — Uber](#uber) |
| 18 | Design a Search Engine | Hard | Google, Amazon | [Case Study: Search Engine](#case-study-search-engine) |
| 19 | Design a Distributed Cache | Medium | Meta, Amazon | [Case Study: Distributed Cache](#case-study-distributed-cache) |
| 20 | Design an API Gateway (auth + rate limiting + routing) | Medium | Amazon, Kong, Netflix | [Case Study: API Gateway](#case-study-api-gateway) |
| 21 | Design an Event-Driven Order Pipeline (outbox + SAGA) | Hard | Uber, Amazon, Shopify | [Case Study: Event-Driven Order Pipeline](#case-study-event-driven-order-pipeline-outbox-saga) |
| 22 | Design a Time-Series Database | Hard | Datadog, Prometheus, Amazon | [Case Study: Time-Series Database](#case-study-time-series-database) |
| 23 | Design a Real-Time Analytics Dashboard | Hard | Meta, Datadog, Snowflake | [Case Study: Real-Time Analytics Dashboard](#case-study-real-time-analytics-dashboard) |
| 24 | Design a Collaborative Editor (Google Docs) | Hard | Google, Notion, Figma | [Case Study: Collaborative Editor](#case-study-collaborative-editor-google-docs) |
| 25 | Design a Hotel / Room Booking (Airbnb) | Hard | Airbnb, Booking.com, Amazon | [Case Study: Hotel / Room Booking](#case-study-hotel-room-booking-airbnb-bookingcom) |
| 26 | Design a Food Delivery System | Hard | UberEats, DoorDash, Zomato | [Case Study: Food Delivery](#case-study-food-delivery-ola-zomato-doordash) |
| 27 | Design a Social Graph Service | Hard | Meta, LinkedIn, Twitter | [Case Study: Social Graph Service](#case-study-social-graph-service) |
| 28 | Design a Realtime Presence System | Medium | Meta, Discord, Slack | [Case Study: Realtime Presence](#case-study-realtime-presence-who-is-online-now) |
| 29 | Design a Live Streaming Chat | Medium | Twitch, YouTube Live | [Case Study: Live Streaming Chat](#case-study-live-streaming-chat-real-time-polls-twitchyoutube) |
| 30 | Design a Digital Wallet / UPI | Hard | Google Pay, PhonePe, Amazon | [Case Study: Payment / Digital Wallet](#case-study-payment-digital-wallet-upi) |
| 31 | Design an E-Commerce Platform | Hard | Amazon, Shopify, eBay | [Case Study: E-Commerce Platform](#case-study-e-commerce-platform-amazon-shopify-style) |
| 32 | Design a Pastebin | Easy | Amazon, Google | [Case Study: Pastebin](#case-study-pastebin-snippet-code-sharing) |
| 33 | Design a Video Sharing feed + stories | Medium | Meta | [Case Study: Video Sharing](#case-study-video-sharing-feed-stories) |

## Practice on your own (same skeleton)

Most questions above are now **fully solved** in the Case Studies. The remaining drill-only items (reuse the same skeleton — Requirements → Estimation → Data → API → HLD → Detailed → Bottlenecks — on a whiteboard):

- Design a Distributed Message Broker (solved as [Message Queue](#case-study-distributed-message-queue) — try from memory)
- Design a News Feed with fan-out on read AND on write both stated (solved in [Social News Feed](#case-study-social-news-feed) — state both options verbally)
- Design a Content Delivery / Pre-warm system (CDN + edge — see [CDN](#content-delivery-network-cdn))
- Design a Logistics / Supply route optimizer (combine [Uber](#uber) + [Proximity](#case-study-proximity-service-yelp))
- Design a Distributed Tracing platform (see [Tracing chapter](#distributed-tracing-and-observability) as the template)
- Do a full back-of-the-envelope drill on a product (see [Formula Cheat-Sheet](#system-design-formula-cheat-sheet) + [Estimation Drills](#estimation-drills-fully-worked-practice-problems)) — this is required in almost every round
- Explain TCP three-way handshake + congestion control on a whiteboard (see [TCP deep dive](#deep-dive-tcp-congestion-and-flow-control))

## Company-to-question cheat-sheet (from 2026 reports)

- **Google:** autocomplete, search, maps/geo, docs-collab, ads.
- **Meta:** news feed, messenger/chat, photo, stories, notification.
- **Amazon:** rate limiter, KV store, payment, recommendation.
- **Microsoft:** over-the-air update, teams/chat, docs.
- **Apple:** iMessage/push, media pipeline, device sync.
- **Uber/Lyft:** ride matching (geo + matching), ETA, dispatch.
- **Netflix:** video streaming, recommendations.
- **Stripe/Fintech:** payment, ledger, reconciliation, identity.
- **Airbnb:** search + calendar + payment (uses ticketing + proximity + payment).

## How to practice (repeatable drill)
1. Pick a question, set a 40-min timer, draw on paper/whiteboard.
2. Follow the 5-phase framework (How-to-Answer chapter).
3. Grade yourself with the L4/L5 rubric table.
4. Re-drill the same question 24h later — fluency beats breadth.

# Diagram Index

All diagrams live as both an **editable source** (`.excalidraw` files in `diagrams/`) and a **rendered image** (`diagrams/png/`). Every case study above already embeds its rendered diagram inline, and the table below links each topic to both the image and the source. To edit any diagram, open https://excalidraw.com and drag the `.excalidraw` file into the canvas. 85+ diagrams exist; the following table is the map.

| # | Topic | File | Preview |
|---|-------|------|---------|
| 1 | OSI model | [`diagrams/osi.excalidraw`](diagrams/osi.excalidraw) | [Preview](diagrams/png/osi.png) |
| 2 | TCP vs UDP | [`diagrams/tcp-udp.excalidraw`](diagrams/tcp-udp.excalidraw) | [Preview](diagrams/png/tcp-udp.png) |
| 3 | DNS | [`diagrams/domain-name-system.excalidraw`](diagrams/domain-name-system.excalidraw) | [Preview](diagrams/png/domain-name-system.png) |
| 4 | Load balancing | [`diagrams/load-balancing.excalidraw`](diagrams/load-balancing.excalidraw) | [Preview](diagrams/png/load-balancing.png) |
| 5 | Caching | [`diagrams/caching.excalidraw`](diagrams/caching.excalidraw) | [Preview](diagrams/png/caching.png) |
| 6 | CDN | [`diagrams/cdn.excalidraw`](diagrams/cdn.excalidraw) | [Preview](diagrams/png/cdn.png) |
| 7 | Proxy | [`diagrams/proxy.excalidraw`](diagrams/proxy.excalidraw) | [Preview](diagrams/png/proxy.png) |
| 8 | Cluster (active-active / passive) | [`diagrams/clustering.excalidraw`](diagrams/clustering.excalidraw) | [Preview](diagrams/png/clustering.png) |
| 9 | Scalability & scaling | [`diagrams/scaling.excalidraw`](diagrams/scaling.excalidraw) | [Preview](diagrams/png/scaling.png) |
| 10 | DBMS & replication | [`diagrams/db-dbms.excalidraw`](diagrams/db-dbms.excalidraw), [`diagrams/database-replication.excalidraw`](diagrams/database-replication.excalidraw) | [Preview](diagrams/png/db-dbms.png) |
| 11 | Sharding / partitioning | [`diagrams/sharding.excalidraw`](diagrams/sharding.excalidraw) | [Preview](diagrams/png/sharding.png) |
| 12 | Consistent hashing | [`diagrams/consistent-hashing.excalidraw`](diagrams/consistent-hashing.excalidraw) | [Preview](diagrams/png/consistent-hashing.png) |
| 13 | CAP theorem | [`diagrams/cap.excalidraw`](diagrams/cap.excalidraw) | [Preview](diagrams/png/cap.png) |
| 14 | Distributed transactions (2PC/3PC) | [`diagrams/distributed-transactions.excalidraw`](diagrams/distributed-transactions.excalidraw) | [Preview](diagrams/png/distributed-transactions.png) |
| 15 | Transactions | [`diagrams/transactions.excalidraw`](diagrams/transactions.excalidraw) | [Preview](diagrams/png/transactions.png) |
| 16 | N-tier | [`diagrams/n-tier-architecture.excalidraw`](diagrams/n-tier-architecture.excalidraw) | [Preview](diagrams/png/n-tier-architecture.png) |
| 17 | Message brokers / queues / pubsub | [`diagrams/message-brokers.excalidraw`](diagrams/message-brokers.excalidraw), [`diagrams/message-queues.excalidraw`](diagrams/message-queues.excalidraw), [`diagrams/pubsub.excalidraw`](diagrams/pubsub.excalidraw) | [Preview](diagrams/png/message-brokers.png) |
| 18 | Monolith vs microservices | [`diagrams/monoliths-microservices.excalidraw`](diagrams/monoliths-microservices.excalidraw) | [Preview](diagrams/png/monoliths-microservices.png) |
| 19 | Event-driven + event sourcing + CQRS | [`diagrams/event-driven-architecture.excalidraw`](diagrams/event-driven-architecture.excalidraw), [`diagrams/event-sourcing.excalidraw`](diagrams/event-sourcing.excalidraw), [`diagrams/cqrs.excalidraw`](diagrams/cqrs.excalidraw) | [Preview](diagrams/png/event-driven-architecture.png) |
| 20 | API gateway / BFF | [`diagrams/api-gateway.excalidraw`](diagrams/api-gateway.excalidraw) | [Preview](diagrams/png/api-gateway.png) |
| 21 | Long-polling / WebSocket / SSE | [`diagrams/lp-ws-sse.excalidraw`](diagrams/lp-ws-sse.excalidraw) | [Preview](diagrams/png/lp-ws-sse.png) |
| 22 | Geohash & quadtree | `diagrams/geomapping` (see Proximity case) |
| 23 | Circuit breaker | [`diagrams/circuit-breaker.excalidraw`](diagrams/circuit-breaker.excalidraw) | [Preview](diagrams/png/circuit-breaker.png) |
| 24 | Rate limiting | [`diagrams/rate-limiting.excalidraw`](diagrams/rate-limiting.excalidraw) | [Preview](diagrams/png/rate-limiting.png) |
| 25 | Service discovery | [`diagrams/service-discovery.excalidraw`](diagrams/service-discovery.excalidraw) | [Preview](diagrams/png/service-discovery.png) |
| 26 | SLA/SLO/SLI | (sections cover formulas) |
| 27 | Disaster recovery | [`diagrams/disaster-recovery.excalidraw`](diagrams/disaster-recovery.excalidraw) | [Preview](diagrams/png/disaster-recovery.png) |
| 28 | VM / containers | [`diagrams/virtualization-containerization.excalidraw`](diagrams/virtualization-containerization.excalidraw) | [Preview](diagrams/png/virtualization-containerization.png) |
| 29 | OAuth/OIDC / SSO | [`diagrams/oauth-openid-connect.excalidraw`](diagrams/oauth-openid-connect.excalidraw), [`diagrams/sso.excalidraw`](diagrams/sso.excalidraw) | [Preview](diagrams/png/oauth-openid-connect.png) |
| 30 | TLS/mTLS | [`diagrams/tls-mtls.excalidraw`](diagrams/tls-mtls.excalidraw) (covered in chapter) | [Preview](diagrams/png/tls-mtls.png) |
| 31 | URL Shortener | [`diagrams/url-shortener.excalidraw`](diagrams/url-shortener.excalidraw) | [Preview](diagrams/png/url-shortener.png) |
| 32 | WhatsApp | [`diagrams/whatsapp.excalidraw`](diagrams/whatsapp.excalidraw) | [Preview](diagrams/png/whatsapp.png) |
| 33 | Twitter | [`diagrams/twitter.excalidraw`](diagrams/twitter.excalidraw) | [Preview](diagrams/png/twitter.png) |
| 34 | Netflix | [`diagrams/netflix.excalidraw`](diagrams/netflix.excalidraw) | [Preview](diagrams/png/netflix.png) |
| 35 | Uber | [`diagrams/uber.excalidraw`](diagrams/uber.excalidraw) | [Preview](diagrams/png/uber.png) |
| 36 | Federation | [`diagrams/federated-database.excalidraw`](diagrams/federated-database.excalidraw) | [Preview](diagrams/png/federated-database.png) |
| 37 | ESB | [`diagrams/enterprise-service-bus.excalidraw`](diagrams/enterprise-service-bus.excalidraw) | [Preview](diagrams/png/enterprise-service-bus.png) |
| 38 | Back-of-the-envelope estimation | [`diagrams/back-of-the-envelope.excalidraw`](diagrams/back-of-the-envelope.excalidraw) | [Preview](diagrams/png/back-of-the-envelope.png) |
| 39 | Unique ID generation (Snowflake) | [`diagrams/unique-id.excalidraw`](diagrams/unique-id.excalidraw) | [Preview](diagrams/png/unique-id.png) |
| 40 | Bloom filters (probabilistic) | [`diagrams/bloom-filter.excalidraw`](diagrams/bloom-filter.excalidraw) | [Preview](diagrams/png/bloom-filter.png) |
| 41 | Consensus / leader election / distributed locks | [`diagrams/leader-election.excalidraw`](diagrams/leader-election.excalidraw), [`diagrams/distributed-consensus.excalidraw`](diagrams/distributed-consensus.excalidraw) | [Preview](diagrams/png/leader-election.png) |
| 42 | Data pipelines (batch & stream) | [`diagrams/pipelines.excalidraw`](diagrams/pipelines.excalidraw) | [Preview](diagrams/png/pipelines.png) |
| 43 | Multi-region deployment | [`diagrams/multi-region.excalidraw`](diagrams/multi-region.excalidraw) | [Preview](diagrams/png/multi-region.png) |
| 44 | Notification system | [`diagrams/notification-service.excalidraw`](diagrams/notification-service.excalidraw) | [Preview](diagrams/png/notification-service.png) |
| 45 | Web crawler | [`diagrams/crawler.excalidraw`](diagrams/crawler.excalidraw) | [Preview](diagrams/png/crawler.png) |
| 46 | Search autocomplete | [`diagrams/autocomplete.excalidraw`](diagrams/autocomplete.excalidraw) | [Preview](diagrams/png/autocomplete.png) |
| 47 | Dropbox / file sync | [`diagrams/dropbox.excalidraw`](diagrams/dropbox.excalidraw) | [Preview](diagrams/png/dropbox.png) |
| 48 | Geohash & quadtree | [`diagrams/geohash-quadtree.excalidraw`](diagrams/geohash-quadtree.excalidraw) | [Preview](diagrams/png/geohash-quadtree.png) |
| 49 | Ticket booking | [`diagrams/ticketing.excalidraw`](diagrams/ticketing.excalidraw) | [Preview](diagrams/png/ticketing.png) |
| 50 | Payment flow | [`diagrams/payment-flow.excalidraw`](diagrams/payment-flow.excalidraw) | [Preview](diagrams/png/payment-flow.png) |
| 51 | Metrics / monitoring | [`diagrams/monitoring.excalidraw`](diagrams/monitoring.excalidraw) | [Preview](diagrams/png/monitoring.png) |
| 52 | Instagram / photo feed | [`diagrams/instagram.excalidraw`](diagrams/instagram.excalidraw) | [Preview](diagrams/png/instagram.png) |
| 53 | Search engine | [`diagrams/search-engine.excalidraw`](diagrams/search-engine.excalidraw) | [Preview](diagrams/png/search-engine.png) |
| 54 | Distributed cache | [`diagrams/distributed-cache.excalidraw`](diagrams/distributed-cache.excalidraw), [`diagrams/caching.excalidraw`](diagrams/caching.excalidraw) | [Preview](diagrams/png/distributed-cache.png) |
| 55 | TLS / mTLS | [`diagrams/tls-mtls.excalidraw`](diagrams/tls-mtls.excalidraw) | [Preview](diagrams/png/tls-mtls.png) |
| 56 | ML system design (offline+online) | [`diagrams/ml-system-design.excalidraw`](diagrams/ml-system-design.excalidraw) | [Preview](diagrams/png/ml-system-design.png) |
| 57 | Recommendation system | [`diagrams/recommendation-system.excalidraw`](diagrams/recommendation-system.excalidraw) | [Preview](diagrams/png/recommendation-system.png) |
| 58 | RAG / LLM system | [`diagrams/rag-system.excalidraw`](diagrams/rag-system.excalidraw) | [Preview](diagrams/png/rag-system.png) |
| 59 | Feature store | [`diagrams/feature-store.excalidraw`](diagrams/feature-store.excalidraw) | [Preview](diagrams/png/feature-store.png) |
| 60 | Video conferencing (WebRTC SFU) | [`diagrams/webrtc-sfu.excalidraw`](diagrams/webrtc-sfu.excalidraw) | [Preview](diagrams/png/webrtc-sfu.png) |
| 61 | Leaderboard / Top-K | [`diagrams/leaderboard.excalidraw`](diagrams/leaderboard.excalidraw) | [Preview](diagrams/png/leaderboard.png) |
| 62 | Job scheduler / DAG | [`diagrams/job-scheduler.excalidraw`](diagrams/job-scheduler.excalidraw) | [Preview](diagrams/png/job-scheduler.png) |
| 63 | Object storage (S3) | [`diagrams/object-storage.excalidraw`](diagrams/object-storage.excalidraw) | [Preview](diagrams/png/object-storage.png) |
| 64 | Ad serving / auction | [`diagrams/ads-system.excalidraw`](diagrams/ads-system.excalidraw) | [Preview](diagrams/png/ads-system.png) |
| 65 | TCP deep dive (3-way handshake, congestion) | [`diagrams/tcp-congestion-control.excalidraw`](diagrams/tcp-congestion-control.excalidraw), [`diagrams/tcp-udp.excalidraw`](diagrams/tcp-udp.excalidraw) | [Preview](diagrams/png/tcp-congestion-control.png) |
| 66 | Distributed tracing | [`diagrams/distributed-tracing.excalidraw`](diagrams/distributed-tracing.excalidraw) | [Preview](diagrams/png/distributed-tracing.png) |
| 67 | API gateway / BFF (case study) | [`diagrams/api-gateway.excalidraw`](diagrams/api-gateway.excalidraw) | [Preview](diagrams/png/api-gateway.png) |
| 68 | Event-driven order (outbox + SAGA) | [`diagrams/event-order.excalidraw`](diagrams/event-order.excalidraw) | [Preview](diagrams/png/event-order.png) |
| 69 | Time-series database | [`diagrams/time-series.excalidraw`](diagrams/time-series.excalidraw) | [Preview](diagrams/png/time-series.png) |
| 70 | Real-time analytics dashboard | [`diagrams/analytics.excalidraw`](diagrams/analytics.excalidraw) | [Preview](diagrams/png/analytics.png) |
| 71 | Collaborative editor (OT/CRDT) | [`diagrams/collab-editor.excalidraw`](diagrams/collab-editor.excalidraw) | [Preview](diagrams/png/collab-editor.png) |
| 72 | Hotel / room booking | [`diagrams/hotel-booking.excalidraw`](diagrams/hotel-booking.excalidraw) | [Preview](diagrams/png/hotel-booking.png) |
| 73 | Food delivery | [`diagrams/food-delivery.excalidraw`](diagrams/food-delivery.excalidraw) | [Preview](diagrams/png/food-delivery.png) |
| 74 | Social graph | [`diagrams/social-graph.excalidraw`](diagrams/social-graph.excalidraw) | [Preview](diagrams/png/social-graph.png) |
| 75 | Realtime presence | [`diagrams/presence.excalidraw`](diagrams/presence.excalidraw) | [Preview](diagrams/png/presence.png) |
| 76 | Live streaming chat | [`diagrams/live-chat.excalidraw`](diagrams/live-chat.excalidraw) | [Preview](diagrams/png/live-chat.png) |
| 77 | Digital wallet / UPI | [`diagrams/wallet.excalidraw`](diagrams/wallet.excalidraw) | [Preview](diagrams/png/wallet.png) |
| 78 | E-commerce platform | [`diagrams/ecommerce.excalidraw`](diagrams/ecommerce.excalidraw) | [Preview](diagrams/png/ecommerce.png) |
| 79 | CI/CD pipeline | [`diagrams/ci-cd.excalidraw`](diagrams/ci-cd.excalidraw) | [Preview](diagrams/png/ci-cd.png) |
| 80 | Pastebin / code sharing | [`diagrams/url-shortener.excalidraw`](diagrams/url-shortener.excalidraw) (TLD approach) + object storage | [Preview](diagrams/png/url-shortener.png) |
| 81 | Video sharing feed + stories | [`diagrams/instagram.excalidraw`](diagrams/instagram.excalidraw) (feed fan-out) + object storage | [Preview](diagrams/png/instagram.png) |


To extend the gallery: export any new diagram to `diagrams/<topic>.excalidraw` and add a row here.

> **Note on embedded images in this README:** the concept chapters embed PNG diagrams hosted from the reference course, and the case-study chapters embed locally-rendered PNGs from `diagrams/png/`. To edit any diagram, open the matching `.excalidraw` file in Excalidraw — it contains the same drawing as structured JSON you can re-render.

# About the Author

Hi, I'm [Aditya Shirsatrao](https://github.com/adityashirsatrao007).

This repository is my complete, self-paced **system design study vault** — everything I've gathered and organized to prepare for FAANG / top-MNC system design interviews. I turned it into a course so I could review it anywhere, add to it continuously, and (hopefully) help anyone else going through the same prep.

**What I used to build it:**
- The excellent [System Design Course](https://github.com/karanpratapsingh/system-design) by Karan Pratap Singh as the **foundation** (I keep it as the base and build on it).
- My own notes and study drills layered on top — advanced building blocks, 23 worked case studies, AI/ML & modern systems (recommendation, RAG/LLM, feature store, WebRTC, leaderboard, job scheduler, object storage, ads), a formula cheat-sheet, estimation drills, a TCP deep-dive, distributed tracing, a failure playbook — plus an interview-day cheat-sheet.
- Every diagram is an editable [Excalidraw](https://excalidraw.com) file in [`diagrams/`](https://github.com/adityashirsatrao007/system-design/tree/main/diagrams).

**Why it's structured this way:** interviews reward *understanding, not memorization*. So every case study follows the same skeleton (Requirements → Estimation → Data model → API → HLD → Detailed → Bottlenecks → "How to say it"), and the reference chapters give you the numbers and reproducibility instead of just a read-through.

If you find this useful (or find an error), open an issue or PR — I actually read them.

— Aditya


# Next Steps

Congratulations, you've finished the course!

Now that you know the fundamentals of System Design, here are some additional resources:

- [Distributed Systems](https://www.youtube.com/watch?v=UEAMfLPZZhE&list=PLeKd45zvjcDFUEv_ohr_HdUFe97RItdiB) (by Dr. Martin Kleppmann)
- [System Design Interview: An Insider's Guide](https://www.amazon.in/System-Design-Interview-insiders-Second/dp/B08CMF2CQF)
- [Microservices](https://microservices.io) (by Chris Richardson)
- [Serverless computing](https://en.wikipedia.org/wiki/Serverless_computing)
- [Kubernetes](https://kubernetes.io)

It is also recommended to actively follow engineering blogs of companies putting what we learned in the course into practice at scale:

- [Microsoft Engineering](https://engineering.microsoft.com)
- [Google Research Blog](http://googleresearch.blogspot.com)
- [Netflix Tech Blog](https://netflix.github.io/)
- [AWS Blog](https://aws.amazon.com/blogs/aws)
- [Facebook Engineering](https://www.facebook.com/Engineering)
- [Uber Engineering Blog](http://eng.uber.com)
- [Airbnb Engineering](https://medium.com/airbnb-engineering)
- [GitHub Engineering Blog](https://github.blog/category/engineering)
- [Intel Software Blog](https://software.intel.com/en-us/blogs)
- [LinkedIn Engineering](https://engineering.linkedin.com/)
- [Paypal Developer Blog](https://medium.com/paypal-engineering)
- [Twitter Engineering](https://blog.twitter.com/engineering)

Last but not least, volunteer for new projects at your company, and learn from senior engineers and architects to further improve your system design skills.

I built this vault while preparing for system design interviews, and I keep improving it as I learn. If something here helped you, or if you've spotted an error, feel free to open an issue or PR — feedback genuinely makes this better for everyone.

Practice deliberately, stay curious, and all the best for your interviews!

# References

Here are the resources that were referenced while creating this course.

- [Cloudflare learning center](https://www.cloudflare.com/learning)
- [IBM Blogs](https://www.ibm.com/blogs)
- [Fastly Blogs](https://www.fastly.com/blog)
- [NS1 Blogs](https://ns1.com/blog)
- [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview)
- [Grokking Microservices Design Patterns](https://www.designgurus.io/course/grokking-microservices-design-patterns)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [AWS Blogs](https://aws.amazon.com/blogs)
- [Architecture Patterns by Microsoft](https://learn.microsoft.com/en-us/azure/architecture/patterns)
- [Martin Fowler](https://martinfowler.com)
- [PagerDuty resources](https://www.pagerduty.com/resources)
- [VMWare Blogs](https://blogs.vmware.com/learning)

_All the diagrams were made using [Excalidraw](https://excalidraw.com) and are available [here](https://github.com/adityashirsatrao007/system-design/tree/main/diagrams)._

---

# System Design Interview Guide (FAANG)

This section is your comprehensive FAANG interview preparation resource. It covers the interview framework, all commonly asked questions organized by difficulty, and curated resources.

## Interview Framework

Use this repeatable structure for **every** system design question:

### Step 1: Clarify Requirements (3-5 min)
- Ask about **functional requirements**: What should the system do?
- Ask about **non-functional requirements**: Scale, latency, availability, consistency
- Clarify **scope**: What's in and what's out?
- Estimate **scale**: Users, QPS, storage, bandwidth

### Step 2: High-Level Design (10-15 min)
- Draw the **main components** (clients, load balancers, services, databases, caches, queues)
- Define **API contracts** (REST, GraphQL, gRPC)
- Choose **database type** (SQL vs NoSQL) and justify
- Identify **read vs write heavy** patterns

### Step 3: Deep Dive (15-20 min)
- Scale specific components (database sharding, caching, CDN)
- Handle **bottlenecks** (single points of failure, hot spots)
- Discuss **data models** and storage schemas
- Address **consistency** vs **availability** trade-offs

### Step 4: Wrap Up (3-5 min)
- Summarize the design
- Discuss **trade-offs** and alternatives
- Mention **monitoring**, **deployment**, and **failure handling**

---

## Commonly Asked Questions by Difficulty

### Beginner (L4/E3 Level)
| Question | Key Concepts | Companies | Solved at |
|----------|-------------|-----------|-----------|
| Design a URL Shortener | Hashing, Base62, Database, Cache, Analytics | Google, Amazon, Meta | [Chapter V](#url-shortener) |
| Design a Rate Limiter | Token Bucket, Sliding Window, Redis, Middleware | Amazon, Stripe, Cloudflare | [Case Study](#case-study-rate-limiter) |
| Design a Key-Value Store | Consistent Hashing, Replication, CAP Theorem | Amazon (DynamoDB), LinkedIn | [Case Study](#case-study-key-value-store-dynamo) |
| Design a Notification System | Push/SMS/Email, Message Queue, Priority, Dedup | Amazon, Apple, Meta | [Case Study](#case-study-notification-system) |
| Design a Web Crawler | BFS/DFS, URL Frontier, Politeness, Dedup | Google, Bing, Amazon | [Case Study](#case-study-web-crawler) |
| Design a Search Autocomplete | Trie, Prefix Matching, Ranking, Caching | Google, Amazon, Netflix | [Case Study](#case-study-search-autocomplete) |
| Design a Pastebin | Object Storage, Hashing, TTL, Cache | Amazon, Google | [Case Study](#case-study-pastebin-snippet-code-sharing) |

### Intermediate (L5/E4 Level)
| Question | Key Concepts | Companies | Solved at |
|----------|-------------|-----------|-----------|
| Design a Chat System | WebSocket, Message Queue, Presence, Storage | Meta (WhatsApp), Amazon (Chime) | [Chapter V](#whatsapp) + [Presence](#case-study-realtime-presence-who-is-online-now) |
| Design a Social Media Feed | Fan-out on Write/Read, Cache, Ranking, Graph | Meta (Facebook/X), LinkedIn | [Chapter V](#twitter) + [Case Study](#case-study-social-news-feed) |
| Design a Photo/Video Sharing App | Object Storage, CDN, Feed, Stories, Search | Meta (Instagram), Snap | [Case Study](#case-study-photo-app-instagram) |
| Design a Video Streaming Platform | Transcoding, Adaptive Bitrate, CDN, Recommendation | Netflix, YouTube, Amazon | [Chapter V](#netflix) |
| Design a Ride-Sharing Service | Geospatial Indexing, Matching, ETA, Surge Pricing | Uber, Lyft, Grab | [Chapter V](#uber) |
| Design a Food Delivery System | Real-time Tracking, Restaurant Matching, Routing | UberEats, DoorDash, Swiggy | [Case Study](#case-study-food-delivery-ola-zomato-doordash) |
| Design a Ticket Booking System | Inventory, Concurrency, Payment, Seat Selection | BookMyShow, Ticketmaster | [Case Study](#case-study-ticket-booking-system) |
| Design a Metrics/Monitoring System | Time-Series DB, Aggregation, Alerting, Dashboard | Datadog, Prometheus, Amazon | [Case Study](#case-study-metrics-and-monitoring) |

### Advanced (L6+/Staff Level)
| Question | Key Concepts | Companies | Solved at |
|----------|-------------|-----------|-----------|
| Design a Distributed Cache | Eviction, Consistency, Cache Stampede, warming | Meta (Memcached), Amazon (ElastiCache) | [Case Study](#case-study-distributed-cache) |
| Design a Distributed File Storage | Chunking, Dedup, Sync, Versioning, Metadata | Dropbox, Google Drive, Amazon S3 | [Case Study](#case-study-distributed-file-storage-dropbox) |
| Design a Search Engine | Indexing, Ranking, Inverted Index, Crawling, ML | Google, Bing, Amazon | [Case Study](#case-study-search-engine) |
| Design a Collaborative Editor | CRDT vs OT, Real-time Sync, Conflict Resolution | Google (Docs), Figma, Notion | [Case Study](#case-study-collaborative-editor-google-docs) |
| Design a Payment System | Idempotency, Ledger, Reconciliation, PCI Compliance | Stripe, PayPal, Amazon Pay | [Case Study](#case-study-payment-and-checkout-system) |
| Design a Distributed Message Queue | Partitioning, Ordering, Consumer Groups, Durability | LinkedIn (Kafka), Amazon (SQS) | [Case Study](#case-study-distributed-message-queue) |
| Design a Ad Serving Platform | Real-time Bidding, ML Inference, Targeting, Billing | Google (AdSense), Meta, Amazon | [Case Study](#case-study-ad-serving-system) |
| Design a Social Graph Service | Graph DB, Friend Recommendations, Privacy | Meta, LinkedIn, Twitter | [Case Study](#case-study-social-graph-service) |
| Design a Real-Time Gaming Leaderboard | Sorted Sets, Redis, Partitioning, Consistency | Amazon, Google, Epic | [Case Study](#case-study-leaderboard-and-top-k-ranking-gaming) |
| Design a Distributed Locking Service | Leader Election, Consensus, Lease, fencing tokens | ZooKeeper, Chubby, etcd | [Coordination chapter](#distributed-coordination-consensus-leader-election-and-distributed-locks) |
| Design a Hotel/Airbnb Booking System | Calendar, Availability, Pricing, Search, Reviews | Airbnb, Booking.com, Amazon | [Case Study](#case-study-hotel-room-booking-airbnb-bookingcom) |
| Design a Digital Wallet / UPI | Fund Transfer, Ledger, Settlement, Fraud Detection | Google Pay, PhonePe, Amazon Pay | [Case Study](#case-study-payment-digital-wallet-upi) |
| Design a Code Deployment Pipeline | Blue-Green, Canary, Feature Flags, Rollback | Amazon (CodeDeploy), Google | [Case Study: CI/CD](#case-study-ci-cd-pipeline) |
| Design an E-Commerce Platform | Catalog, Cart, Checkout, Search, Recommendations | Amazon, Shopify, eBay | [Case Study](#case-study-e-commerce-platform-amazon-shopify-style) |
| Design a Location-Based Service | GeoHash, S2, QuadTree, Nearby Search | Uber, Yelp, Tinder | [Case Study](#case-study-proximity-service-yelp) |
| Design a Live Streaming Chat | WebSocket, Fan-out, Moderation, Emojis at Scale | YouTube Live, Twitch, Disney+ Hotstar | [Case Study](#case-study-live-streaming-chat-real-time-polls-twitchyoutube) |

---

## System Design Building Blocks (Reusable Patterns)

Master these patterns and apply them across all questions:

| Pattern | When to Use | Example |
|---------|------------|---------|
| **Load Balancing** | Distribute traffic across servers | Nginx, HAProxy, AWS ALB |
| **Caching** | Reduce DB reads, improve latency | Redis, Memcached, CDN edge cache |
| **Database Sharding** | Horizontal scaling of data | Hash-based, range-based, geo-based |
| **Consistent Hashing** | Distribute data with minimal redistribution | DynamoDB, Cassandra, CDN |
| **Message Queue** | Async processing, decoupling | Kafka, RabbitMQ, SQS |
| **Pub/Sub** | Event-driven, real-time notifications | Kafka, Redis Pub/Sub, SNS |
| **CDN** | Serve static content close to users | CloudFront, Cloudflare, Akamai |
| **Rate Limiting** | Protect against abuse, throttle requests | Token bucket, sliding window |
| **Circuit Breaker** | Prevent cascade failures | Hystrix, Resilience4j |
| **API Gateway** | Single entry point, auth, routing | Kong, AWS API Gateway, Envoy |
| **Database Replication** | Read scaling, high availability | Primary-replica, multi-master |
| **Write-Ahead Log** | Durability, crash recovery | Kafka, PostgreSQL WAL |
| **Bloom Filter** | Probabilistic membership testing | Web crawler dedup, cache check |
| **GeoHash / QuadTree** | Location-based queries | Uber, Yelp, Tinder |
| **CRDT / OT** | Collaborative editing | Google Docs, Figma |
| **Idempotency** | Safe retries, exactly-once semantics | Payment APIs, webhooks |

---

## Company-Specific Interview Tips

### Google / Alphabet
- Focus on **scalability** and **distributed systems** depth
- Expect questions on: Search, Ads, Maps, YouTube, GCS
- They value **proper abstractions** and **clean design**
- Common: Design a web crawler, distributed counter, Google Docs

### Meta / Facebook
- Heavy focus on **social features**: news feed, chat, stories
- Expect questions on: Facebook, Instagram, WhatsApp, Messenger
- They value **practical trade-offs** and **real-world constraints**
- Common: Design Facebook news feed, Instagram stories, Messenger

### Amazon
- Focus on **distributed systems**, **databases**, and **AWS services**
- Expect questions on: E-commerce, payments, logistics, AWS
- They value **customer obsession** and **operational excellence**
- Common: Design a warehouse system, recommendation engine, payment system

### Apple
- Focus on **privacy**, **security**, and **user experience**
- Expect questions on: iCloud, Siri, App Store, Apple Pay
- They value **attention to detail** and **system-level thinking**
- Common: Design AirDrop, Apple Maps, iMessage

### Microsoft / LinkedIn
- Focus on **enterprise systems**, **developer tools**, and **productivity**
- Expect questions on: Office 365, Azure, LinkedIn, GitHub
- They value **breadth of knowledge** and **communication**
- Common: Design a URL shortener, distributed cache, notification system

### Netflix
- Focus on **streaming**, **CDN**, **personalization**, and **microservices**
- They value **chaos engineering** and **resilience patterns**
- Common: Design video streaming, recommendation system, A/B testing platform

### Uber / Lyft
- Focus on **real-time systems**, **geospatial**, **matching algorithms**
- They value **low latency** and **high throughput** under uncertainty
- Common: Design ride matching, ETA calculation, surge pricing

---

## Study Plan

### 2-Week Crash Course
- **Days 1-3**: Read Chapters I-II (networking, databases fundamentals)
- **Days 4-6**: Read Chapter III (architecture patterns, messaging)
- **Days 7-9**: Read Chapter IV (advanced patterns, security)
- **Days 10-12**: Read Chapter V (case studies: URL Shortener, WhatsApp, Twitter, Netflix, Uber)
- **Days 13-14**: Practice 5 questions from the list above using the interview framework

### 1-Month Deep Dive
- **Week 1**: All fundamentals (Chapters I-II) + practice explaining each concept aloud
- **Week 2**: Architecture patterns (Chapter III) + practice drawing diagrams
- **Week 3**: Advanced topics (Chapter IV) + 3 case studies
- **Week 4**: 10+ practice questions + mock interviews

### 3-Month Comprehensive Prep
- **Month 1**: Fundamentals + 5 beginner questions
- **Month 2**: Intermediate patterns + 5 intermediate questions
- **Month 3**: Advanced topics + 5 advanced questions + mock interviews

---

## Top GitHub Repos for System Design

| Repository | Stars | Best For |
|-----------|-------|----------|
| [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) | 362k | Fundamentals, study plans, Anki flashcards |
| [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) | 82k | Visual diagrams, cheat sheets |
| [binhnguyennus/awesome-scalability](https://github.com/binhnguyennus/awesome-scalability) | 72k | Scalability deep dives, engineering blogs |
| [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) | 45k | Structured course, case study walkthroughs |
| [ashishps1/awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) | 40k | Broadest catalog of design problems |
| [systemdesign42/system-design-academy](https://github.com/systemdesign42/system-design-academy) | 27k | Real-world company case studies |
| [checkcheckzz/system-design-interview](https://github.com/checkcheckzz/system-design-interview) | 23k | Classic question list, company blog index |
| [InterviewReady/system-design-resources](https://github.com/InterviewReady/system-design-resources) | 18k | Curated video resources by Gaurav Sen |

---

## Books & Courses

| Resource | Author | Best For |
|----------|--------|----------|
| [Designing Data-Intensive Applications](https://www.amazon.com/Designing-Data-Intensive-Applications-dp-1449373321/dp/1449373321) | Martin Kleppmann | Deep understanding of distributed systems |
| [System Design Interview Vol 1 & 2](https://www.amazon.com/System-Design-Interview-insiders-Second/dp/B08CMF2CQF) | Alex Xu | Interview-specific patterns and examples |
| [Grokking the System Design Interview](https://www.educative.io/courses/grokking-the-system-design-interview) | Design Gurus | Pattern-based interview prep |
| [Web Scalability for Startup Engineers](https://www.amazon.com/Web-Scalability-Startup-Engineers-Techniques/dp/1593275994) | Artur Ejsmont | Practical scaling patterns |

---

## Engineering Blogs (Learn How Real Systems Scale)

- [Netflix Tech Blog](https://netflixtechblog.com/)
- [Uber Engineering](https://www.uber.com/blog/engineering/)
- [Meta Engineering](https://engineering.fb.com/)
- [Google Cloud Blog](https://cloud.google.com/blog)
- [Amazon Science](https://www.amazon.science/)
- [Twitter Engineering](https://blog.twitter.com/engineering)
- [LinkedIn Engineering](https://engineering.linkedin.com/blog)
- [Stripe Engineering](https://stripe.com/blog/engineering)
- [High Scalability](http://highscalability.com/)
- [Martin Fowler](https://martinfowler.com)

---

_All diagrams were made using [Excalidraw](https://excalidraw.com) and are available [here](https://github.com/adityashirsatrao007/system-design/tree/main/diagrams)._
