# Simplified High-Level Architecture - Spring Boot + React Platform

```mermaid
graph TB
    %% External Clients
    Admin[Admin User<br/>Browser/React App]
    Device[Android Device<br/>MDM Agent]
    Mobile[Mobile App<br/>React Native]
    
    %% Infrastructure Layer
    LB[Load Balancer<br/>TLS + Rate Limiting]
    CDN[CDN<br/>Static Assets]
    Gateway[API Gateway<br/>OAuth2/JWT]
    
    %% Backend Application
    subgraph "Spring Boot Application"
        Services[Backend Services<br/>Auth, Devices, Apps, Config, Users, Plugins]
    end
    
    %% Data Layer
    subgraph "Data & Storage"
        DB[(PostgreSQL<br/>Multi-tenant)]
        S3[S3 Storage<br/>APKs & Files]
        Cache[(Redis<br/>Session Cache)]
    end
    
    %% External Services
    OIDC[OIDC Provider<br/>Keycloak/Auth0]
    
    %% Messaging
    subgraph "Real-time Communication"
        MQTT[MQTT Broker<br/>Device Commands]
        WS[WebSocket<br/>UI Updates]
    end
    
    %% Monitoring
    subgraph "Observability"
        Monitor[Prometheus + Grafana<br/>Metrics & Dashboards]
    end
    
    %% Simplified Flow
    Admin --> LB
    Device --> LB
    Mobile --> LB
    
    LB --> Gateway
    LB --> CDN
    
    Gateway --> Services
    Services --> DB
    Services --> S3
    Services --> Cache
    
    Services --> OIDC
    Services --> MQTT
    Services --> WS
    
    MQTT --> Device
    MQTT --> Mobile
    WS --> Admin
    
    Services --> Monitor
    
    %% Styling
    classDef client fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef infra fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef backend fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    classDef data fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef messaging fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    classDef monitoring fill:#f1f8e9,stroke:#33691e,stroke-width:2px
    
    class Admin,Device,Mobile client
    class LB,CDN,Gateway,OIDC infra
    class Services backend
    class DB,S3,Cache data
    class MQTT,WS messaging
    class Monitor monitoring
```

## **Simplified Request Flow (Bullet Points)**

### **1. Client Request Flow**
- **Admin User** (React app) makes HTTP request to Load Balancer
- **Android Device** (MDM agent) makes API call to Load Balancer  
- **Mobile App** (React Native) makes request to Load Balancer

### **2. Load Balancing & Routing**
- **Load Balancer** receives all requests and applies TLS termination + rate limiting
- **Static assets** (React bundle, images) served directly by CDN
- **API requests** forwarded to API Gateway

### **3. Authentication & Security**
- **API Gateway** validates OAuth2/JWT tokens
- **Auth Service** verifies user identity with OIDC Provider (Keycloak/Auth0)
- **Tenant context** established for multi-tenant isolation

### **4. Business Logic Processing**
- **Spring Boot Services** handle business logic:
  - **Device Management**: Device enrollment, commands, status
  - **Application Management**: APK analysis, deployment
  - **Configuration Management**: Policies and settings
  - **User Management**: Roles and permissions
  - **Plugin System**: Extensible functionality

### **5. Data Operations**
- **PostgreSQL**: Stores all business data (devices, users, configs) with tenant isolation
- **S3 Storage**: Stores APK files and other binary data
- **Redis**: Session caching and rate limiting

### **6. Real-time Communication**
- **Device Commands**: Services → MQTT Broker → Android Devices
- **UI Updates**: Services → WebSocket → React Admin UI
- **Live Status**: Device events → MQTT → WebSocket → Admin UI

### **7. Monitoring & Observability**
- **Prometheus**: Collects metrics from all services
- **Grafana**: Provides dashboards and visualization
- **Health Checks**: Continuous monitoring of system health

## **Key Benefits of Simplified Architecture**

### **1. Clear Separation of Concerns**
- **Frontend**: React SPA with real-time updates
- **Backend**: Spring Boot services with clear boundaries
- **Data**: Multi-tenant PostgreSQL + S3 storage
- **Messaging**: MQTT for devices, WebSocket for UI

### **2. Scalable Design**
- **Horizontal scaling**: Load balancer distributes traffic
- **Stateless services**: Easy to scale individual components
- **Container-ready**: Docker and Kubernetes deployment

### **3. Security & Compliance**
- **OAuth2/JWT**: Modern authentication
- **Tenant isolation**: Multi-tenant security
- **TLS encryption**: End-to-end security

### **4. Real-time Capabilities**
- **Device communication**: MQTT for reliable device commands
- **UI updates**: WebSocket for live admin interface
- **Event-driven**: Responsive and reactive system

This simplified architecture provides a clear, scalable foundation for the Headwind MDM migration while maintaining all essential functionality!





