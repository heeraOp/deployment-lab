# 01. Domain Names & DNS Management

> Understanding how domain names work, how DNS resolves them, and how domains connect to internet services.

## Overview

This module explores the fundamentals of domain names and the Domain Name System (DNS), including domain registration, DNS architecture, record types, name resolution, and practical domain configuration.

The objective is to understand how internet resources are identified and accessed through human-readable domain names.

## Learning Objectives

By completing this module, you should be able to:

- Understand domain names and their hierarchy.
- Explain how DNS works internally.
- Understand DNS resolvers and authoritative nameservers.
- Identify and configure common DNS records.
- Understand domain registration and nameservers.
- Perform DNS lookups using command-line tools.
- Connect custom domains to hosting platforms.
- Troubleshoot common DNS configuration issues.

## Topics Covered

### 1. Domain Name Fundamentals
- What is a domain name?
- Domain name structure
- Top-Level Domains (TLDs)
- Subdomains and apex domains
- Domain registration and registrars

### 2. DNS Fundamentals
- What is DNS?
- Why DNS exists
- DNS hierarchy
- Root DNS servers
- TLD nameservers
- Authoritative nameservers
- Recursive DNS resolvers

### 3. DNS Resolution Process
- How DNS resolution works
- Recursive vs iterative queries
- DNS caching
- TTL (Time To Live)
- DNS propagation

### 4. DNS Record Types
- A Record
- AAAA Record
- CNAME Record
- TXT Record
- MX Record
- NS Record
- CAA Record
- SRV Record

### 5. DNS Management
- Domain registrars
- DNS hosting providers
- Nameserver configuration
- DNS zone management
- DNS record configuration

### 6. Practical Implementation
- Registering a domain
- Configuring DNS through Namecheap
- Connecting a custom domain to GitHub Pages
- Domain ownership verification
- Configuring A and CNAME records
- Testing DNS records using `dig` and `nslookup`

## Practical Projects

| Project | Status |
|---|---|
| Connect a custom domain to GitHub Pages | In Progress |
| Configure DNS records | In Progress |
| Verify domain ownership | Completed |
| Configure HTTPS | Pending |

## Tools Used

- Namecheap
- GitHub Pages
- Terminal
- `dig`
- `nslookup`
- `curl`

## Learning Resources

- [ICANN](https://www.icann.org/)
- [Cloudflare Learning Center - DNS](https://www.cloudflare.com/learning/dns/what-is-dns/)
- [Google Public DNS](https://developers.google.com/speed/public-dns)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)

---

**Next:** Understanding Domain Names and the DNS Architecture.
---

# Lesson 02: Understanding DNS (Domain Name System)

## 2.1 What is DNS?

DNS stands for **Domain Name System**.

DNS is a distributed, hierarchical naming system that translates domain names into information required to locate internet resources, most commonly IP addresses.

Computers communicate over IP networks using IP addresses. However, humans prefer memorable names such as:

```text
google.com
github.com
iamheera.me
```

DNS connects these human-readable names with the network information needed to reach the corresponding services.

**Example:**

When you enter:

```text
https://iamheera.me
```

Your computer needs to discover the appropriate IP address before establishing a connection to the hosting infrastructure.

DNS provides the name-resolution mechanism that makes this possible.

## 2.2 Why was DNS introduced?

Before DNS became widely used, the internet relied on a centralized HOSTS.TXT file that mapped hostnames to IP addresses.

As the network expanded, manually maintaining and distributing this file became increasingly difficult.

Problems included:

- Growing numbers of internet-connected computers.
- Frequent changes in IP addresses.
- Difficulties maintaining a centralized mapping file.
- Scalability and synchronization problems.

DNS was designed to solve these problems through a distributed and hierarchical architecture.

It allows different organizations to manage their own portions of the global namespace.

**Key idea:** DNS distributes the responsibility of managing domain names instead of relying on one centrally maintained hostname database.

## 2.3 DNS Architecture and Hierarchy

DNS follows a hierarchical structure.

At the highest level is the DNS root, followed by Top-Level Domains (TLDs), registered domains, and their subdomains.

The hierarchy can be represented as:

```text
                       ROOT (.)
                          |
              +-----------+-----------+
              |           |           |
             .com        .org        .in
              |           |           |
           google.com   wikipedia.org
              |
          mail.google.com
```

The actual DNS hierarchy is a tree structure.

### Main components of DNS hierarchy

**1. Root DNS Servers**

Root DNS servers are responsible for directing DNS queries towards the appropriate TLD nameservers.

They do not normally contain the IP addresses of every website.

**2. TLD Nameservers**

TLD nameservers manage information about domains under a particular top-level domain.

Examples:

- `.com`
- `.org`
- `.net`
- `.in`

They direct queries towards the authoritative nameservers responsible for individual domains.

**3. Authoritative Nameservers**

Authoritative nameservers contain DNS records for the domains they manage.

For example, the authoritative DNS servers for `iamheera.me` provide authoritative answers for its DNS records.

These records may include A, AAAA, MX, TXT and other record types.

## 2.4 What happens when you enter a domain in your browser?

Let's understand the complete DNS resolution process.

Suppose you enter:

```text
https://iamheera.me
```

Your computer needs to resolve the domain before it can establish a connection to the destination.

### Step-by-step DNS resolution

**Step 1: Browser DNS Cache**

The browser may check whether it already has a cached DNS response.

If a valid cached response exists, it may reuse that information.

**Step 2: Operating System Cache**

If the browser does not have a usable cached response, the operating system may check its DNS cache.

**Step 3: Recursive DNS Resolver**

If the answer is not available locally, the query is sent to a recursive DNS resolver.

This resolver performs the necessary DNS lookups on behalf of the client.

Examples of public DNS resolvers:

| Provider | IPv4 address |
|---|---|
| Google Public DNS | 8.8.8.8 |
| Cloudflare DNS | 1.1.1.1 |
| Quad9 | 9.9.9.9 |

**Step 4: Root DNS Server**

If the recursive resolver does not already have a cached answer, it queries a root DNS server.

The root server directs the resolver towards the appropriate TLD nameservers.

**Step 5: TLD Nameserver**

The resolver queries the relevant TLD nameserver.

For `iamheera.me`, this is the nameserver responsible for `.me`.

The TLD nameserver directs the resolver towards the authoritative nameservers for `iamheera.me`.

**Step 6: Authoritative Nameserver**

The resolver queries the authoritative nameserver.

It obtains the requested DNS record, such as an A record containing an IPv4 address.

**Step 7: Response to Client**

The recursive resolver returns the result to the requesting client and may cache the response according to its TTL.

The browser can then use the resolved address to connect to the destination.

### DNS resolution flow

```text
         USER ENTERS DOMAIN
                 |
                 v
          BROWSER CACHE
                 |
          Cache Miss?
                 |
                 v
          OS DNS CACHE
                 |
          Cache Miss?
                 |
                 v
       RECURSIVE DNS RESOLVER
                 |
                 v
           ROOT SERVER
                 |
                 v
          TLD NAMESERVER
                 |
                 v
       AUTHORITATIVE SERVER
                 |
                 v
           DNS RESPONSE
                 |
                 v
       RECURSIVE RESOLVER
                 |
                 v
           CLIENT / OS
                 |
                 v
       CONNECT TO DESTINATION
```

**Important:** This is a simplified resolution flow. In practice, caches at several levels can eliminate some or all of these queries.

## 2.5 Recursive DNS Query vs Iterative DNS Query

These are two important DNS query concepts.

### Recursive Query

In a recursive query, the client asks the resolver to obtain the final answer or return an error.

The client expects the resolver to do the work.

Example:

```text
Your Computer
      |
      | Recursive Query
      v
Recursive Resolver
      |
      | Finds the answer
      v
Your Computer
```

### Iterative Query

In an iterative query, a DNS server may respond with the best information it has, often referring the requester to another DNS server.

The requester then follows that referral.

Example:

```text
Recursive Resolver
       |
       v
   Root Server
       |
       v
   TLD Server
       |
       v
Authoritative Server
       |
       v
 Final DNS Answer
```

In ordinary DNS resolution, your device generally makes a recursive request to its configured resolver, while the resolver performs iterative queries to other DNS servers.

## 2.6 What is DNS Caching?

DNS caching is the process of temporarily storing DNS responses so that future queries can be answered faster.

For example:

The first time you access:

```text
iamheera.me
```

Your resolver may need to perform several DNS lookups.

When you access it again, the resolver may already have the answer cached.

Benefits of DNS caching:

- Faster DNS resolution.
- Reduced network traffic.
- Reduced load on DNS infrastructure.
- Improved efficiency.

### What is TTL?

TTL stands for **Time To Live**.

In DNS, TTL specifies how long a DNS record may be cached before it should be refreshed.

Example:

```text
iamheera.me.  3600  IN  A  185.199.108.153
```

Here:

```text
3600 seconds = 1 hour
```

A resolver can cache this record for the specified period.

A lower TTL allows changes to become visible sooner after caches expire, while a higher TTL can reduce DNS query traffic.

## 2.7 What are DNS Ports and Protocols?

DNS primarily uses port **53**.

It supports both UDP and TCP.

| Protocol | Port | Common purpose |
|---|---|---|
| UDP | 53 | Most conventional DNS queries |
| TCP | 53 | Large responses, zone transfers and other DNS operations |

DNS also has encrypted transport options:

- DNS over HTTPS (DoH)
- DNS over TLS (DoT)

These protect DNS queries in transit between the client and its resolver.

## 2.8 Practical DNS Investigation

Now let's investigate DNS using your MacBook terminal.

### Command 1: Basic DNS lookup

```bash
dig iamheera.me
```

Displays DNS response information.

### Command 2: Display only the resolved IPv4 addresses

```bash
dig iamheera.me A +short
```

### Command 3: Find authoritative nameservers

```bash
dig iamheera.me NS +short
```

### Command 4: Query Google's DNS resolver

```bash
dig @8.8.8.8 iamheera.me
```

### Command 5: Trace the DNS resolution hierarchy

```bash
dig +trace iamheera.me
```

This is particularly important because it allows you to observe the DNS delegation process, starting from the root.

### Command 6: Query Cloudflare DNS

```bash
dig @1.1.1.1 iamheera.me
```

## 2.9 Key Terminologies

| Term | Meaning |
|---|---|
| DNS | Domain Name System |
| Resolver | Component that obtains DNS answers |
| Recursive Resolver | Resolves queries on behalf of clients |
| Root Server | Directs queries towards TLD nameservers |
| TLD Server | Directs queries towards domain-authoritative servers |
| Authoritative Server | Provides authoritative DNS records |
| DNS Cache | Temporarily stored DNS responses |
| TTL | Time a DNS response can be cached |
| Recursive Query | Query expecting a final answer |
| Iterative Query | Query that can return a referral |
| DNS Resolution | Process of obtaining DNS information for a name |

## 2.10 Summary

DNS is a fundamental component of internet infrastructure.

It provides a distributed and hierarchical mechanism for resolving human-readable domain names into network information.

The main components involved in DNS resolution are:

1. Client
2. Recursive DNS Resolver
3. Root DNS Server
4. TLD Nameserver
5. Authoritative Nameserver

Understanding these components is essential before working with DNS records, domain configuration, hosting platforms, and production infrastructure.

## References

- [ICANN – DNS](https://www.icann.org/resources/pages/dns-2012-02-25-en)
- [Cloudflare – What is DNS?](https://www.cloudflare.com/learning/dns/what-is-dns/)
- [Google Public DNS](https://developers.google.com/speed/public-dns)
- [RFC 1034 – Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 – Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)

---

**Next Lesson:** DNS Record Types — A, AAAA, CNAME, TXT, MX, NS and more.
