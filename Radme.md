# Lab 2 – API Flexibility Analysis

**REST vs GraphQL**

## Overview

This document analyzes the practical differences between REST and GraphQL APIs, focusing on flexibility, data fetching, caching, and developer experience. The goal is to evaluate their trade-offs and provide guidance on when to choose one over the other, based on long-term API strategy considerations.

---

## 1. The Over-fetching and Under-fetching Problem

In the context of REST APIs, **over-fetching** happens when a client receives more data than it actually needs. This is common because REST endpoints return fixed data structures. For example, requesting `/users/123` might return a full user object (name, email, address, preferences), even if the frontend only needs the user’s name.

**Under-fetching**, on the other hand, occurs when a single REST endpoint does not provide all the required data, forcing the client to make multiple requests. For instance, fetching a user and their posts may require two separate calls: `/users/123` and `/users/123/posts`. This increases network overhead and can negatively impact performance, especially on mobile networks.

GraphQL inherently solves both problems through its **query language**. The client specifies exactly which fields it needs and can fetch related data in a single request. The response shape always matches the query, meaning there is no extra data and no missing data. This client-driven approach makes data fetching more efficient and predictable.

---

## 2. Endpoint and Schema Philosophy

A typical REST API is built around **multiple endpoints**, each representing a resource (e.g., `/users`, `/posts`, `/comments`). Each endpoint has a predefined response structure. While this is simple and intuitive, it can become rigid as frontend requirements evolve, often leading to new endpoints or API versions.

GraphQL, by contrast, exposes a **single endpoint** backed by a **strongly-typed schema**. The schema defines all available types, fields, and relationships in the API. Frontend developers benefit greatly from this approach because the schema acts as a contract between frontend and backend. It enables strong tooling support such as auto-completion, validation, and code generation. Errors are often caught at development time rather than at runtime, improving productivity and confidence when consuming the API.

---

## 3. Caching and Complexity

Caching is simpler in REST because it aligns naturally with HTTP semantics. REST APIs can leverage standard mechanisms like browser caching, CDNs, ETags, and `Cache-Control` headers. Since endpoints are stable and predictable, caching responses is straightforward and highly effective.

GraphQL caching is more complex because all requests typically go through a single endpoint and each query can be different. This makes traditional HTTP caching less effective. Instead, GraphQL often requires more advanced strategies such as normalized client-side caches (e.g., Apollo Client), persisted queries, or field-level caching on the server.

Despite this complexity, GraphQL’s flexibility can outweigh caching concerns in applications with **complex, highly connected data** or **rapidly changing UIs**. Examples include dashboards, social platforms, or applications with multiple frontend clients (web, mobile, third-party). In these cases, reducing over-fetching, minimizing API changes, and improving frontend development speed provides more value than simple caching.

---

## Conclusion

REST is a strong choice for simple, stable APIs with well-defined data needs and heavy reliance on HTTP caching. GraphQL excels in complex, evolving systems where flexibility, efficient data fetching, and frontend productivity are priorities. In many real-world systems, a **hybrid approach** that combines REST for core business logic and GraphQL for data composition can offer the best balance.
