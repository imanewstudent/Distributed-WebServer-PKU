# High-Performance C++ Distributed Web Server

## 📌 Project Vision and Positioning

This project aims to design and implement an industrial-grade distributed web server in modern C++, grounded in the **Reactor architectural pattern** and **consistent hashing–based load distribution**.

The primary objective extends beyond implementing a basic HTTP protocol parser. Instead, the system focuses on:

* **High-concurrency request processing**, leveraging **Epoll in edge-triggered mode** for scalable event-driven networking.
* **Stateless service architecture**, enabling horizontal scalability and fault isolation across distributed nodes.
* **From-scratch implementation of core distributed infrastructure algorithms**, particularly load distribution mechanisms and session coordination.

Through this design, the project serves both as a **high-performance systems engineering exercise** and as a **reference implementation of key backend infrastructure concepts commonly employed in large-scale internet services**.

---

## 🛠 Technology Stack

* **Development Environment**
  Linux (Ubuntu running on WSL2), GCC toolchain, CMake-based build system.

* **Core Programming Language**
  C++14, emphasizing modern C++ design principles including:

  * RAII-based resource management
  * Smart pointers for memory safety
  * Standard library concurrency primitives

* **Networking and Concurrency Model**

  * Epoll (Edge Triggered mode)
  * Non-blocking I/O
  * Reactor architecture with **master–worker thread pool design**

* **Distributed Infrastructure Components**

  * Reverse proxy layer using Nginx
  * Centralized session persistence using Redis

---

## 🚀 Core Architecture and Evolution Roadmap (Phase 0 → Phase 4)

1. **High-Performance Reactor Core**
   Implementation of a multi-threaded, non-blocking I/O networking core built upon the Epoll event notification facility.

2. **Nginx-Based Load Balancing Layer**
   Integration with an Nginx reverse proxy to emulate a production-grade ingress layer responsible for request distribution.

3. **Stateless Session Architecture**
   Transition from single-node in-memory session management to a distributed session persistence layer using Redis, enabling horizontal scalability.

4. **Consistent Hashing Mechanism**
   Implementation of a custom consistent hashing algorithm with virtual nodes to mitigate:

   * cache avalanche scenarios
   * data skew and uneven node distribution

---

> **Current Status:**
> The project is currently in **Phase 0**, focusing on foundational infrastructure setup and development environment preparation.
