# Corrected High-Level Architecture - Spring Boot + React Platform

```mermaid
graph TB
    %% External Clients
    Admin[Admin User<br/>Browser/React App]
    Device[Android Device<br/>MDM Agent]
    Mobile[Mobile App<br/>React Native]
    
    %% Infrastructure Layer
    LB[Load Balancer<br/>TLS + Rate Limiting]
    CDN[CDN<br/>Static Assets]
    
    %% Backend Application
    subgraph "Spring Boot Application"
        Gateway[API Gateway<br/>Spring Security + OAuth2/JWT]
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
    
    %% Corrected Flow
    Admin --> LB
    Device --> LB
    Mobile --> LB
    
    LB --> Gateway
    LB --> CDN
    
    Gateway --> Services
    Gateway --> OIDC
    
    Services --> DB
    Services --> S3
    Services --> Cache
    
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
    class LB,CDN,OIDC infra
    class Gateway,Services backend
    class DB,S3,Cache data
    class MQTT,WS messaging
    class Monitor monitoring
```

## **How OIDC Provider (Keycloak/Auth0) Works:**

### **1. Authentication Flow**
```
1. User logs in → OIDC Provider (Keycloak/Auth0)
2. OIDC Provider → Issues JWT token with tenant claims
3. User → Sends JWT to Spring Boot Application
4. Spring Security → Validates JWT with OIDC Provider
5. Spring Security → Extracts tenant info and sets TenantContext
6. Application → Processes request with tenant isolation
```

### **2. JWT Token Structure**
```json
{
  "sub": "user123",
  "email": "admin@company.com",
  "tenant_id": "tenant-001",
  "roles": ["ADMIN", "DEVICE_MANAGER"],
  "iat": 1640995200,
  "exp": 1640998800
}
```

### **3. Spring Security Configuration**
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Value("${spring.security.oauth2.resourceserver.jwt.issuer-uri}")
    private String issuerUri;
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .issuerLocation(issuerUri)
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())
                )
            )
            .authorizeHttpRequests(authz -> authz
                .requestMatchers("/api/v1/auth/**", "/api/v1/public/**").permitAll()
                .requestMatchers("/api/v1/devices/**").hasRole("DEVICE_MANAGER")
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .addFilterBefore(tenantContextFilter(), UsernamePasswordAuthenticationFilter.class);
        
        return http.build();
    }
    
    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtGrantedAuthoritiesConverter grantedAuthoritiesConverter = new JwtGrantedAuthoritiesConverter();
        grantedAuthoritiesConverter.setAuthoritiesClaimName("roles");
        grantedAuthoritiesConverter.setAuthorityPrefix("ROLE_");
        
        JwtAuthenticationConverter jwtAuthenticationConverter = new JwtAuthenticationConverter();
        jwtAuthenticationConverter.setJwtGrantedAuthoritiesConverter(grantedAuthoritiesConverter);
        return jwtAuthenticationConverter;
    }
}
```

## **Benefits of This Approach:**

### **1. Simplified Architecture**
- **Single application** to deploy and manage
- **Spring Security** handles all authentication/authorization
- **Lower latency** (no external gateway hop)
- **Easier debugging** and monitoring

### **2. Better Integration**
- **Seamless OIDC integration** with Spring Security
- **Automatic JWT validation** and claim extraction
- **Built-in tenant context** management
- **Method-level security** with `@PreAuthorize`

### **3. Cost Effective**
- **No additional infrastructure** costs
- **Simpler deployment** and maintenance
- **Better resource utilization**

## **Migration Strategy:**

### **Phase 1: Spring Security Setup**
- Configure Spring Security with OAuth2 Resource Server
- Set up JWT validation with OIDC Provider
- Implement tenant context extraction

### **Phase 2: API Security**
- Add security annotations to controllers
- Implement role-based access control
- Set up tenant isolation filters

### **Phase 3: OIDC Integration**
- Configure OIDC Provider (Keycloak/Auth0)
- Set up JWT claims for tenant information
- Test authentication flows

## **Conclusion:**

**Move the API Gateway inside the Spring Boot Application** and use **Spring Security** for:
- **Simpler architecture** and deployment
- **Better integration** with OIDC Provider
- **Lower complexity** and cost
- **Easier maintenance** and debugging

The OIDC Provider (Keycloak/Auth0) will handle **user authentication** and issue **JWT tokens**, while **Spring Security** will handle **JWT validation** and **authorization** within your application! 🚀





