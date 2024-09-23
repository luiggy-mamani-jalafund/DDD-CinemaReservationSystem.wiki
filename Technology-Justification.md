# Technology Justification

## Backend
### 1. .NET:
   - **Maturity and Stability**: is a mature and widely used framework, **.NET** is reliable and scalable.
   - **Robust Ecosystem**: provides support for RESTful APIs, making it simple to build secure.

### 2. C#:
   - **Object-Oriented Language**: C# is a clean, object-oriented language that makes the project easier to maintain.
   - **Strong Typing**: C#’s static typing allows for compile-time error detection, reducing runtime errors.
---

## Frontend
### 1. Next.js:
   - **SSR and SSG by Default**: We could use pure React, but **Next.js** offers built-in (SSR) and (SSG), which can improve page load times and SEO—useful if the project grows in the future.
   - **Automatic Optimization**: Next.js optimizes code, and resources automatically.
   - **Simplified Routing**: With **file-based routing**, it’s quick and easy to define and organize pages like "Movies", "Schedules", and "Bookings" without additional configuration. In addition, it has tools that React doesn't have, which helps development to be faster.

### 2. Node.js (as the foundation of Next.js):
   - **Environment for Javascript**: open-source JavaScript runtime environment that can run on Windows, Linux, Unix, macOS, and more.

---

## Database & App Setup
### 1. MongoDb
- **JSON-Like Data Format**: MongoDB stores data in a BSON format, which closely resembles JSON. This aligns perfectly with the structure of our models and APIs, as they work naturally with JSON data. This minimizes the need for data transformation and makes integration with frontend and backend processes smoother.
- **High Performance for Read/Write Operations**: With the need to frequently access data like movie schedules and bookings, MongoDB’s optimized performance.

### 2. Docker:
   - **Consistency Across Environments**: **Docker** ensures that your application runs consistently.
   - **OS-level virtualization**: create containers that run different services such as a database, our web application and the API.