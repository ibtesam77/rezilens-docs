# Platform Technical Update Plan

## Overview

This plan is designed to enhance the platform’s **architecture**, **performance**, and **development efficiency**. The key goals are to modernize the framework, improve scalability, enable microservice communication, and accelerate the delivery of new features.

## Step-by-Step Plan

### 1. Execution Mode Strategy (Step One)
- **Initial Phase:** Run the platform primarily in **CLI mode**, which is sufficient for low to medium traffic.
- **Future Phase:** Before NATS.IO integration and enable **concurrent execution**:
  1. Run on **FPM** mode at start for high-performance web requests
  2. Switch to **RoadRunner**, to make a better performance than **FPM**

---

### 2. Framework Upgrade
- **Action:** Upgrade the base framework from **Laminas MVC** to **Mezzio**.  
- **Goal:** Adopt a modern, middleware-based architecture for improved flexibility, maintainability, and performance.
- More information: https://getlaminas.org/blog/2025-06-06-laminas-mvc-is-retiring.html

---

### 3. Messaging Infrastructure
- **Action:** Establish a **NATS.IO-based messaging infrastructure** for communication between microservices.
- **Priority:** High — this should be a **top implementation priority**, ideally beginning in the **next sprint**.
- **Goal:** Enable efficient, decoupled communication between distributed components.

---

### 4. Event-Driven Updates
- **Action:** Utilize the **internal Event Management** system to handle data updates automatically.
- **Goal:** Refresh relevant caches and trigger dependent updates without manual intervention.

---

### 5. Unified Data Caching
- **Action:** Implement a **unified caching mechanism** that operates based on user roles and personas.  
- **Goal:** Reduce redundant data processing and improve response times by serving cached content tailored to user context.

---

### 6. Execution Mode Strategy (Step Two)
- **Initial Phase:** Run the platform primarily in **CLI mode**, which is sufficient for low to medium traffic.
- **Future Phase:**
    - Before NATS.IO integration and enable **concurrent execution**:
        1. Run on **FPM** mode at start for high-performance web requests
        2. Switch to **RoadRunner**, to make a better performance than **FPM**
    - After NATS.IO integration, enable **concurrent execution**:
        1. **CLI mode** for socket and real-time interactions
        2. Run on **RoadRunner** for high-performance web requests
        3. Switch to **Swoole** to make a better performance than **RoadRunner**
- **Goal:** Increase flexibility and throughput by running multiple modes concurrently.

---

### 7. Modularization and Containerization
- **Current State:** The system follows a module-based architecture, but all modules currently run together within a single core service.  
- **Future Plan:** Deploy each module—or logical group of modules (e.g., **User Management**, **Risk**, **Governance**)—as **separate containers**. This approach will:
    - Improve **scalability** and **security**
    - Increase **system reliability** by isolating failures  
    - Enable **better monitoring** and **performance analysis**  
    - Allow performance-critical components to be rewritten in **GoLang** or other optimized languages when needed

---

### 8. Performance Optimization
- **Action:** Combine CLI and FPM/RoadRunner/Swoole execution modes with an active **Redis-based cache manager**.  
- **Goal:** Achieve significant improvements in overall platform performance, responsiveness, and speed.

---

### 9. Dashboard and Reporting Revamp
- **Action:** Review and potentially **rewrite the dashboard and reporting systems**.  
- **Goal:** Ensure full compatibility with the new architecture and performance objectives.

---

## Primary Priorities

During the first implementation phase, the main focus areas will be:

1. Run base of **FPM** and switch to **RoadRunner**
2. **Upgrading the framework** from Laminas MVC to Mezzio
3. **Implementing NATS.IO** as the messaging layer and that internal **Event-Driven**

---

## Summary

This technical update plan lays the foundation for a more **scalable**, **resilient**, and **high-performance** platform. By transitioning to Mezzio, adopting event-driven caching, and introducing NATS.IO-based communication, the system will be well-positioned for future growth and modernization.
