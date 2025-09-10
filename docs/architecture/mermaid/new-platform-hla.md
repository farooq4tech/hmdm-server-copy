# New Target Platform - High Level Architecture

```mermaid
graph TB
    %% External Clients
    Admin[Admin User<br/>Browser/React App]
    Device[Android Device<br/>MDM Agent]
    Mobile[Mobile App<br/>React Native]
    
    %% Load Balancer & Security
    LB[Load Balancer<br/>TLS Termination<br/>Rate Limiting]
    
    %% Frontend Layer
    CDN[CDN<br/>Static Assets<br/>React Bundle]
    
    %% API Gateway & Security
    Gateway[API Gateway<br/>OAuth2/JWT<br/>Rate Limiting]
    
    %% Backend Services
    subgraph "Spring Boot Application"
        Auth[Auth Service<br/>OAuth2/JWT<br/>Tenant Context]
        DeviceMgmt[Device Management<br/>Enrollment<br/>Commands]
        ConfigMgmt[Configuration<br/>Policies<br/>Settings]
        AppMgmt[Application Mgmt<br/>APK Analysis<br/>Deployment]
        UserMgmt[User Management<br/>Roles<br/>Permissions]
        PluginMgmt[Plugin System<br/>Extensions<br/>Custom Logic]
    end
    
    %% Data Layer
    subgraph "Data & Storage"
        PostgreSQL[(PostgreSQL<br/>Multi-tenant<br/>MyBatis + Liquibase)]
        S3[S3-compatible Storage<br/>APKs, Files<br/>MinIO/AWS]
        Redis[(Redis<br/>Session Cache<br/>Rate Limiting)]
    end
    
    %% Messaging & Realtime
    subgraph "Messaging Infrastructure"
        MQTT[MQTT Broker<br/>EMQX/Mosquitto<br/>Device Commands]
        WS[WebSocket Broker<br/>STOMP<br/>Real-time UI Updates]
    end
    
    %% External Services
    OIDC[OIDC Provider<br/>Keycloak/Auth0<br/>User Authentication]
    
    %% Observability
    subgraph "Monitoring & Observability"
        Prometheus[Prometheus<br/>Metrics Collection]
        Grafana[Grafana<br/>Dashboards]
        ELK[ELK Stack<br/>Centralized Logging]
    end
    
    %% Connections with Flow Numbers
    Admin -->|1| LB
    Device -->|1| LB
    Mobile -->|1| LB
    
    LB -->|2| Gateway
    LB -->|2| CDN
    
    Gateway -->|3| Auth
    Gateway -->|3| DeviceMgmt
    Gateway -->|3| ConfigMgmt
    Gateway -->|3| AppMgmt
    Gateway -->|3| UserMgmt
    Gateway -->|3| PluginMgmt
    
    Auth -->|4| OIDC
    Auth -->|4| Redis
    
    DeviceMgmt -->|5| MQTT
    DeviceMgmt -->|5| WS
    ConfigMgmt -->|5| WS
    AppMgmt -->|5| S3
    AppMgmt -->|5| WS
    
    DeviceMgmt -->|6| PostgreSQL
    ConfigMgmt -->|6| PostgreSQL
    AppMgmt -->|6| PostgreSQL
    UserMgmt -->|6| PostgreSQL
    PluginMgmt -->|6| PostgreSQL
    
    MQTT -->|7| Device
    WS -->|7| Admin
    WS -->|7| Mobile
    
    %% Observability connections
    Auth -->|8| Prometheus
    DeviceMgmt -->|8| Prometheus
    ConfigMgmt -->|8| Prometheus
    AppMgmt -->|8| Prometheus
    UserMgmt -->|8| Prometheus
    PluginMgmt -->|8| Prometheus
    
    Prometheus -->|9| Grafana
    Prometheus -->|9| ELK
    
    %% Styling
    classDef external fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef service fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef data fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    classDef messaging fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef monitoring fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    
    class Admin,Device,Mobile external
    class Auth,DeviceMgmt,ConfigMgmt,AppMgmt,UserMgmt,PluginMgmt service
    class PostgreSQL,S3,Redis data
    class MQTT,WS messaging
    class Prometheus,Grafana,ELK monitoring
```

## **Request Flow Sequence (Numbered Order)**

### **Flow 1: Initial Request**
- **Admin User** (browser/React app) makes HTTP request
- **Android Device** (MDM agent) makes API call
- **Mobile App** (React Native) makes request

### **Flow 2: Load Balancer & CDN**
- **Load Balancer** receives request and routes appropriately
- **CDN** serves static assets (React bundle, images, etc.)

### **Flow 3: API Gateway & Security**
- **API Gateway** validates OAuth2/JWT tokens
- **Rate Limiting** applied
- Request routed to appropriate **Spring Boot Service**

### **Flow 4: Authentication & Caching**
- **Auth Service** validates JWT with **OIDC Provider**
- **Redis** used for session caching and rate limiting

### **Flow 5: Business Logic & Messaging**
- **Spring Boot Services** execute business logic
- **MQTT Broker** sends commands to devices
- **WebSocket Broker** sends real-time updates to UI

### **Flow 6: Data Persistence**
- **PostgreSQL** stores all business data
- **MyBatis** executes SQL queries
- **Liquibase** manages database schema

### **Flow 7: Real-time Communication**
- **MQTT** delivers commands to **Android Devices**
- **WebSockets** push updates to **Admin UI** and **Mobile App**

### **Flow 8: Metrics Collection**
- All services send metrics to **Prometheus**
- Performance and health data collected

### **Flow 9: Monitoring & Visualization**
- **Prometheus** feeds data to **Grafana** for dashboards
- **ELK Stack** receives logs for centralized analysis

## **Typical Request Flow Example:**

**Admin wants to deploy an app to devices:**

1. **Admin** (React UI) → **Load Balancer** (Flow 1)
2. **Load Balancer** → **API Gateway** (Flow 2)
3. **API Gateway** → **Auth Service** → **OIDC** (Flow 3-4)
4. **API Gateway** → **AppMgmt Service** (Flow 3)
5. **AppMgmt Service** → **S3** (store APK) + **PostgreSQL** (metadata) (Flow 5-6)
6. **AppMgmt Service** → **MQTT Broker** (send install command) (Flow 5)
7. **MQTT Broker** → **Android Devices** (Flow 7)
8. **AppMgmt Service** → **WebSocket Broker** → **Admin UI** (real-time status) (Flow 5,7)
9. **All Services** → **Prometheus** (metrics) (Flow 8)
10. **Prometheus** → **Grafana** (monitoring dashboards) (Flow 9)

This numbered flow shows the **sequential order** of how requests travel through the system, making it easier to understand the architecture and troubleshoot issues at specific points in the flow.
