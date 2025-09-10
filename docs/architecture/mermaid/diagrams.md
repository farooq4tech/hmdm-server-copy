## Component/package layout

```mermaid
graph TD
  subgraph App["Spring Boot Application (Java 17)"]
    CFG["config/* (Security, Web, WebSocket, MyBatis, OpenAPI)"]
    SEC["security/* (JwtAuthConverter, TenantContext, EnrollmentSecretVerifier)"]
    COMMON["common/* (Errors, Events, Storage, Utils)"]

    subgraph Domain["domain/* (feature packages)"]
      DEV["device/*"]
      APPM["app/*"]
      CONF["config/*"]
      FILES["file/*"]
      USERS["user/*"]
      ROLES["role/*"]
      PLUG["plugin/*"]
      SETS["settings/*"]
    end

    MQTT["mqtt/* (ClientFactory, Publisher, Subscriber, AclService)"]
    WS["ws/* (WebSocketConfig, Interceptors, WsGateway)"]
    PERS["persistence/* (mapper, xml, typehandler)"]
    JOBS["jobs/* (ApkAnalysisJob, Cleanup, OfflineDetector)"]
  end

  React["React UI (TS)\nroutes, features, services"]
  OIDC["OAuth/OIDC Provider"]
  PG["PostgreSQL"]
  S3["S3-compatible storage"]
  BROKER["MQTT Broker"]

  React --> App
  App --> PG
  App --> S3
  App <--> BROKER
  App <--> OIDC
  PERS -. uses .-> PG
  DEV -. uses .-> MQTT
  APPM -. uses .-> S3
```

## Device feature class diagram

```mermaid
classDiagram
  direction LR
  class DeviceController {
    +getDevices(PageReq) : Page<DeviceDTO>
    +getDevice(id: long) : DeviceDTO
    +sendCommand(id: long, req: DeviceCommandRequest) : CommandResponse
  }
  class DeviceService {
    +findDevices(filter) : Page<Device>
    +getDevice(id) : Device
    +sendCommand(deviceId, req) : CommandResponse
    -publishCommand(cmd: DeviceCommand)
  }
  class DeviceMapper {
    +list(tenantId, filter, page) : List<Device>
    +get(tenantId, id) : Device
    +insertCommand(cmd: DeviceCommand) : int
    +updateCommandStatus(tenantId, cmdId, status, result) : int
  }
  class Device {
    +id: long
    +tenantId: long
    +deviceId: String
    +model: String
    +osVersion: String
    +status: DeviceStatus
  }
  class DeviceCommand {
    +id: String
    +tenantId: long
    +deviceId: long
    +type: CommandType
    +args: JsonNode
    +status: CmdStatus
  }
  class DeviceCommandRequest {
    +type: String
    +args: Map<String, Object>
  }
  class CommandResponse {
    +commandId: String
    +status: String
  }
  class MqttPublisher {
    +publishCommand(tenantId, deviceId, topic, payload)
  }
  class MqttSubscriber {
    +onDeviceResponse(message)
  }

  DeviceController --> DeviceService
  DeviceService --> DeviceMapper
  DeviceService --> MqttPublisher
  MqttSubscriber --> DeviceService : updates status
  DeviceMapper --> Device
  DeviceMapper --> DeviceCommand
```

## Security components

```mermaid
classDiagram
  direction LR
  class SecurityConfig {
    +filterChain(HttpSecurity) : SecurityFilterChain
  }
  class JwtAuthConverter {
    +convert(Jwt) : AbstractAuthenticationToken
    -mapRolesAndPerms(claims) : Collection<GrantedAuthority>
  }
  class TenantContext {
    <<static>>
    +set(String)
    +get() String
    +clear()
  }
  class EnrollmentSecretVerifier {
    +verify(tenantId, secret) : boolean
  }
  class JwtHandshakeInterceptor {
    +beforeHandshake(...) : boolean
  }
  class TenantChannelInterceptor {
    +preSend(message, channel)
  }

  SecurityConfig --> JwtAuthConverter
  JwtAuthConverter --> TenantContext
  JwtHandshakeInterceptor --> TenantContext
  TenantChannelInterceptor --> TenantContext
  EnrollmentSecretVerifier --> SecurityConfig
```

## Database ERD

```mermaid
erDiagram
  TENANT ||--o{ USER : has
  TENANT ||--o{ ROLE : has
  USER }o--o{ ROLE : has
  ROLE }o--o{ PERMISSION : grants

  TENANT ||--o{ DEVICE : owns
  DEVICE ||--o{ DEVICE_EVENT : emits
  DEVICE ||--o{ DEVICE_COMMAND : has
  DEVICE }o--o{ DEVICE_GROUP : member

  TENANT ||--o{ APPLICATION : owns
  APPLICATION ||--o{ APP_VERSION : has

  TENANT ||--o{ UPLOADED_FILE : owns
  TENANT ||--o{ CONFIGURATION : owns
  CONFIGURATION ||--o{ CONFIG_ASSIGNMENT : assigned_to

  TENANT ||--o{ SETTINGS : has
  TENANT ||--o{ PLUGIN_SETTING : has

  TENANT { bigint id PK, varchar name, varchar status }
  USER { bigint id PK, bigint tenant_id FK, varchar login, varchar email, varchar password_hash, boolean two_factor }
  ROLE { bigint id PK, bigint tenant_id FK, varchar name }
  PERMISSION { bigint id PK, varchar code }
  DEVICE { bigint id PK, bigint tenant_id FK, varchar device_id, varchar model, varchar os_version, varchar mqtt_user, varchar token, timestamptz last_seen_at }
  DEVICE_EVENT { bigint id PK, bigint tenant_id FK, bigint device_id FK, varchar type, jsonb payload, timestamptz ts }
  DEVICE_COMMAND { varchar id PK, bigint tenant_id FK, bigint device_id FK, varchar type, jsonb args, varchar status, jsonb result, timestamptz created_at, timestamptz updated_at }
  APPLICATION { bigint id PK, bigint tenant_id FK, varchar name, varchar pkg }
  APP_VERSION { bigint id PK, bigint tenant_id FK, bigint app_id FK, varchar status, varchar s3_key, jsonb metadata, bigint size, timestamptz created_at }
  CONFIGURATION { bigint id PK, bigint tenant_id FK, varchar name, jsonb payload }
  CONFIG_ASSIGNMENT { bigint id PK, bigint tenant_id FK, varchar target_type, bigint target_id }
  UPLOADED_FILE { bigint id PK, bigint tenant_id FK, varchar name, varchar content_type, bigint size, varchar s3_key, varchar checksum, timestamptz created_at }
  SETTINGS { bigint tenant_id PK, jsonb json }
  PLUGIN_SETTING { bigint id PK, bigint tenant_id FK, varchar plugin_key, jsonb json }
```

## WebSocket topology

```mermaid
graph TD
  subgraph WS["WebSocket/STOMP Destinations"]
    D1["/topic/devices/{id}"]
    D2["/topic/apps/{appId}"]
    D3["/topic/audit"]
  end

  UI["React Client (JWT)"]
  HUB["Spring STOMP Broker"]
  SVC["Domain Services (publish)"]

  UI <--> HUB
  SVC --> HUB
  HUB --> UI

  subgraph Security
    HS["JwtHandshakeInterceptor"]
    CH["TenantChannelInterceptor"]
  end

  HS -. guards .-> HUB
  CH -. guards .-> HUB

  SVC --> D1
  SVC --> D2
  SVC --> D3
```

## Deployment view

```mermaid
graph TD
  subgraph Deploy["Deployment View"]
    subgraph Edge["Ingress/Load Balancer"]
      TLS["TLS Termination (HTTPS/WSS)"]
    end

    subgraph Runtime["Runtime Services"]
      API["mdm-api (Spring Boot)"]
      UI["mdm-ui (React static via CDN)"]
      DB[(PostgreSQL)]
      OBJ[(S3/MinIO)]
      MQ[(MQTT Broker)]
      IDP[(OIDC Provider)]
    end
  end

  Client[Browser/Admin] --> TLS
  TLS --> API
  API --> DB
  API --> OBJ
  API <--> MQ
  API <--> IDP
  UI -. served via .- CDN[(CDN)]
  CDN --> Client
```

## Applications/Versions classes

```mermaid
classDiagram
  direction LR
  class ApplicationController {
    +listApps(PageReq) : Page<ApplicationDTO>
    +createApp(req: CreateAppRequest) : ApplicationDTO
  }
  class AppVersionController {
    +uploadVersion(appId: long, file: MultipartFile) : Accepted
    +listVersions(appId: long, page) : Page<AppVersionDTO>
  }
  class ApplicationService {
    +list(filter) : Page<Application>
    +create(req) : Application
  }
  class AppVersionService {
    +upload(appId, file) : VersionAccepted
    +completeAnalysis(versionId, metadata) : void
  }
  class ApplicationMapper { +list(...); +get(...); +insert(...) }
  class AppVersionMapper { +insert(...); +updateMetadata(...); +list(...) }
  class StorageService { +store(...); +getStream(...); +delete(...) }
  class ApkAnalyzer { +analyze(s3Key) : ApkMetadata }
  class ApkAnalysisJob { +process(appId, versionId, s3Key) }
  class Application { +id: long; +tenantId: long; +name: String; +pkg: String }
  class AppVersion { +id: long; +appId: long; +tenantId: long; +status: Status; +s3Key: String; +metadata: Json }

  ApplicationController --> ApplicationService
  AppVersionController --> AppVersionService
  ApplicationService --> ApplicationMapper
  AppVersionService --> AppVersionMapper
  AppVersionService --> StorageService
  ApkAnalysisJob --> ApkAnalyzer
  ApkAnalysisJob --> AppVersionMapper
  AppVersionService ..> ApkAnalysisJob
```

## Enrollment classes

```mermaid
classDiagram
  direction LR
  class EnrollmentController { +enroll(req: EnrollRequest) : EnrollResponse }
  class EnrollmentService {
    +enroll(req: EnrollRequest) : EnrollResponse
    -validateTenant(tenantId) : void
    -createOrUpdateDevice(data) : Device
  }
  class EnrollmentSecretVerifier { +verify(tenantId, secret) : boolean }
  class MqttAclService { +provisionDevice(tenantId, deviceId) : MqttCreds; +revokeDevice(...) }
  class DeviceService { +getByDeviceId(...): Device; +save(Device): Device }
  class DeviceMapper { +findByDeviceId(...): Device; +insert(...); +update(...) }
  class TokenGenerator { +newDeviceToken() : String }
  class TenantContext { <<static>> +set(String) +get() String +clear() }
  class EnrollRequest { +tenant; +deviceId; +sharedSecret; +model; +osVersion; +serial }
  class EnrollResponse { +deviceToken; +mqttHost; +mqttUser; +mqttPass; +topics }
  class Device { +id; +tenantId; +deviceId; +model; +osVersion; +serial; +mqttUser; +token; +status }
  class MqttCreds { +username; +password }

  EnrollmentController --> EnrollmentService
  EnrollmentService --> EnrollmentSecretVerifier
  EnrollmentService --> MqttAclService
  EnrollmentService --> DeviceService
  DeviceService --> DeviceMapper
  EnrollmentService --> TokenGenerator
  EnrollmentService --> TenantContext
  EnrollmentController ..> EnrollRequest
  EnrollmentController ..> EnrollResponse
  DeviceMapper --> Device
  MqttAclService ..> MqttCreds
```

## Device command processing internals

```mermaid
classDiagram
  direction LR
  class DeviceCommandController { +sendCommand(deviceId, req) : CommandResponse }
  class DeviceCommandService {
    +send(deviceId, req) : CommandResponse
    -persistPending(cmd) : void
    -publishMqtt(cmd) : void
    -awaitOrAsyncNotify(cmdId) : void
  }
  class CommandRouter { +route(message) : void }
  class CommandResultHandler {
    +handleResponse(resp) : void
    -updateStatus(cmdId, status, result) : void
    -notifyWebsocket(deviceId, payload) : void
  }
  class MqttPublisher { +publishCommand(topic, payload) : void }
  class MqttSubscriber { +onMessage(topic, payload) : void }
  class DeviceCommandMapper { +insert(cmd); +updateStatus(...); +findById(cmdId) }
  class DeviceMapper { +get(tenantId, id) : Device }
  class WsGateway { +sendDeviceUpdate(deviceId, message) : void }
  class DeviceCommandRequest { +type; +args }
  class DeviceCommandResponse { +commandId; +result; +details }
  class DeviceCommand { +id; +tenantId; +deviceId; +type; +args; +status }

  DeviceCommandController --> DeviceCommandService
  DeviceCommandService --> DeviceCommandMapper
  DeviceCommandService --> DeviceMapper
  DeviceCommandService --> MqttPublisher
  MqttSubscriber --> CommandRouter
  CommandRouter --> CommandResultHandler
  CommandResultHandler --> DeviceCommandMapper
  CommandResultHandler --> WsGateway
```



