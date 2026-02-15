# Her-Samarth AI - AWS Architecture Diagram

## Architecture Overview

This document provides a detailed AWS architecture diagram for the Her-Samarth AI application, showing all components, services, and data flows.

## High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌──────────────────────────┐              ┌──────────────────────────┐    │
│  │   Mobile App             │              │   Admin Web Portal       │    │
│  │   (React Native)         │              │   (React.js)             │    │
│  │                          │              │                          │    │
│  │  • Voice Recording       │              │  • Dashboard             │    │
│  │  • Offline Sync          │              │  • Job Management        │    │
│  │  • Profile Management    │              │  • Knowledge Base        │    │
│  │  • Job Applications      │              │  • Analytics             │    │
│  └──────────┬───────────────┘              └──────────┬───────────────┘    │
│             │                                           │                    │
└─────────────┼───────────────────────────────────────────┼────────────────────┘
              │                                           │
              │ HTTPS                                     │ HTTPS
              │                                           │
┌─────────────┼───────────────────────────────────────────┼────────────────────┐
│             │              API GATEWAY LAYER            │                    │
├─────────────┴───────────────────────────────────────────┴────────────────────┤
│                                                                               │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                     Amazon API Gateway                                 │  │
│  │                                                                         │  │
│  │  • REST API Endpoints                                                  │  │
│  │  • Authentication & Authorization                                      │  │
│  │  • Rate Limiting & Throttling                                          │  │
│  │  • Request Validation                                                  │  │
│  │  • CORS Configuration                                                  │  │
│  └───────────────────────────┬───────────────────────────────────────────┘  │
│                              │                                               │
└──────────────────────────────┼───────────────────────────────────────────────┘
                               │
┌──────────────────────────────┼───────────────────────────────────────────────┐
│                              │         COMPUTE LAYER (AWS Lambda)            │
├──────────────────────────────┴───────────────────────────────────────────────┤
│                                                                               │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐            │
│  │ Voice Processing│  │ Skill Extraction│  │ RAG Workflow    │            │
│  │ Lambda          │  │ Lambda          │  │ Lambda          │            │
│  │                 │  │                 │  │                 │            │
│  │ • Upload Audio  │  │ • Extract Skills│  │ • Query Vector  │            │
│  │ • Call Bhashini │  │ • Call Bedrock  │  │ • Generate Recs │            │
│  │ • Store S3      │  │ • Store Profile │  │ • Translate     │            │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘            │
│           │                    │                     │                      │
│  ┌────────┴────────┐  ┌────────┴────────┐  ┌────────┴────────┐            │
│  │ Form Filling    │  │ Job Matching    │  │ Admin API       │            │
│  │ Lambda          │  │ Lambda          │  │ Lambda          │            │
│  │                 │  │                 │  │                 │            │
│  │ • Bedrock Agent │  │ • Match Skills  │  │ • Dashboard     │            │
│  │ • Auto-fill     │  │ • Rank Users    │  │ • Analytics     │            │
│  │ • Validate      │  │ • Send Notifs   │  │ • Export Data   │            │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘            │
│                                                                               │
└───────────────────────────────────────────────────────────────────────────────┘
                               │
┌──────────────────────────────┼───────────────────────────────────────────────┐
│                              │         AI SERVICES LAYER                     │
├──────────────────────────────┴───────────────────────────────────────────────┤
│                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Amazon Bedrock                                    │    │
│  │                                                                       │    │
│  │  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐  │    │
│  │  │ Claude 3 Sonnet  │  │ Bedrock Agents   │  │ Embeddings       │  │    │
│  │  │                  │  │                  │  │                  │  │    │
│  │  │ • Skill Extract  │  │ • Form Filling   │  │ • Vector Gen     │  │    │
│  │  │ • RAG Generation │  │ • Field Mapping  │  │ • Similarity     │  │    │
│  │  │ • Translation    │  │ • Data Retrieval │  │ • Search         │  │    │
│  │  └──────────────────┘  └──────────────────┘  └──────────────────┘  │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Bhashini API (External)                           │    │
│  │                                                                       │    │
│  │  • Automatic Speech Recognition (ASR)                                │    │
│  │  • Hindi/Tamil → English Translation                                 │    │
│  │  • Text-to-Speech (TTS)                                              │    │
│  │  • Language Detection                                                │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                               │
└───────────────────────────────────────────────────────────────────────────────┘
                               │
┌──────────────────────────────┼───────────────────────────────────────────────┐
│                              │         DATA LAYER                            │
├──────────────────────────────┴───────────────────────────────────────────────┤
│                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Amazon DynamoDB                                   │    │
│  │                                                                       │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │    │
│  │  │ Users Table  │  │ Jobs Table   │  │ Applications │             │    │
│  │  │              │  │              │  │ Table        │             │    │
│  │  │ • Profiles   │  │ • Listings   │  │ • Submissions│             │    │
│  │  │ • Skills     │  │ • Status     │  │ • Status     │             │    │
│  │  │ • Location   │  │ • Skills Req │  │ • Form Data  │             │    │
│  │  └──────────────┘  └──────────────┘  └──────────────┘             │    │
│  │                                                                       │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │    │
│  │  │ Notifications│  │ Schemes      │  │ Sync Queue   │             │    │
│  │  │ Table        │  │ Table        │  │ Table        │             │    │
│  │  │              │  │              │  │              │             │    │
│  │  │ • Delivery   │  │ • Programs   │  │ • Offline    │             │    │
│  │  │ • Status     │  │ • Eligibility│  │ • Pending    │             │    │
│  │  │ • Tracking   │  │ • Benefits   │  │ • Retry      │             │    │
│  │  └──────────────┘  └──────────────┘  └──────────────┘             │    │
│  │                                                                       │    │
│  │  GSI Indexes:                                                        │    │
│  │  • Location-based queries (District/State)                          │    │
│  │  • Status-based queries (Active Jobs)                               │    │
│  │  • Time-based queries (Applications by Job)                         │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Amazon S3                                         │    │
│  │                                                                       │    │
│  │  ┌──────────────────────────────────────────────────────────────┐   │    │
│  │  │ her-samarth-audio/                                           │   │    │
│  │  │  └── recordings/<userId>/<recordingId>.mp3                   │   │    │
│  │  │      └── <recordingId>.json (metadata)                       │   │    │
│  │  └──────────────────────────────────────────────────────────────┘   │    │
│  │                                                                       │    │
│  │  ┌──────────────────────────────────────────────────────────────┐   │    │
│  │  │ her-samarth-documents/                                       │   │    │
│  │  │  └── schemes/<schemeId>.pdf                                  │   │    │
│  │  │      └── <schemeId>_metadata.json                            │   │    │
│  │  └──────────────────────────────────────────────────────────────┘   │    │
│  │                                                                       │    │
│  │  Lifecycle Policies:                                                 │    │
│  │  • Transition to IA after 90 days                                   │    │
│  │  • Delete after 365 days                                            │    │
│  │  • Server-side encryption (SSE-S3)                                  │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Amazon OpenSearch                                 │    │
│  │                                                                       │    │
│  │  ┌──────────────────┐              ┌──────────────────┐            │    │
│  │  │ Skills Index     │              │ Schemes Index    │            │    │
│  │  │                  │              │                  │            │    │
│  │  │ • Vector Embed   │              │ • Vector Embed   │            │    │
│  │  │ • Skill Names    │              │ • Scheme Docs    │            │    │
│  │  │ • Categories     │              │ • Eligibility    │            │    │
│  │  │ • Related Jobs   │              │ • Benefits       │            │    │
│  │  └──────────────────┘              └──────────────────┘            │    │
│  │                                                                       │    │
│  │  • KNN Vector Search (dimension: 1536)                              │    │
│  │  • Similarity Scoring                                               │    │
│  │  • Metadata Filtering                                               │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                               │
└───────────────────────────────────────────────────────────────────────────────┘
                               │
┌──────────────────────────────┼───────────────────────────────────────────────┐
│                              │         MESSAGING LAYER                       │
├──────────────────────────────┴───────────────────────────────────────────────┤
│                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    Amazon SNS                                        │    │
│  │                                                                       │    │
│  │  • WhatsApp Notifications                                            │    │
│  │  • SMS Notifications                                                 │    │
│  │  • Admin Alerts                                                      │    │
│  │  • Delivery Status Tracking                                          │    │
│  │  • Multi-language Support (Hindi/Tamil)                              │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                               │
└───────────────────────────────────────────────────────────────────────────────┘
                               │
┌──────────────────────────────┼───────────────────────────────────────────────┐
│                              │         SECURITY & MANAGEMENT                 │
├──────────────────────────────┴───────────────────────────────────────────────┤
│                                                                               │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐          │
│  │ AWS IAM          │  │ AWS Secrets      │  │ CloudWatch       │          │
│  │                  │  │ Manager          │  │                  │          │
│  │ • Roles          │  │                  │  │ • Logs           │          │
│  │ • Policies       │  │ • Bhashini Keys  │  │ • Metrics        │          │
│  │ • RBAC           │  │ • API Keys       │  │ • Alarms         │          │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘          │
│                                                                               │
└───────────────────────────────────────────────────────────────────────────────┘
```

## Data Flow Diagrams

### 1. Voice Profile Creation Flow

```
User (Mobile App)
    │
    │ 1. Record Voice (Hindi/Tamil)
    ▼
[Local Storage]
    │
    │ 2. Queue for Sync
    ▼
[Sync Queue]
    │
    │ 3. Upload when Online
    ▼
API Gateway
    │
    │ 4. Route Request
    ▼
Voice Processing Lambda
    │
    ├─── 5. Store Audio ──────► S3 (Audio Bucket)
    │
    ├─── 6. Transcribe ───────► Bhashini API (ASR)
    │                                │
    │                                ▼
    │                           Text (Hindi/Tamil)
    │
    ├─── 7. Translate ────────► Bhashini API (Translation)
    │                                │
    │                                ▼
    │                           Text (English)
    │
    ▼
Skill Extraction Lambda
    │
    ├─── 8. Extract Skills ───► Amazon Bedrock (Claude 3)
    │                                │
    │                                ▼
    │                           Structured Skills JSON
    │
    ├─── 9. Store Profile ────► DynamoDB (Users Table)
    │
    ▼
Response to Mobile App
```

### 2. RAG Recommendation Flow

```
User Profile Created
    │
    ▼
RAG Workflow Lambda
    │
    ├─── 1. Get User Skills ──► DynamoDB (Users Table)
    │
    ├─── 2. Generate Embedding ──► Amazon Bedrock (Embeddings)
    │                                    │
    │                                    ▼
    │                               Query Vector
    │
    ├─── 3. Vector Search ────────► OpenSearch (Schemes Index)
    │                                    │
    │                                    ▼
    │                               Relevant Schemes
    │
    ├─── 4. Generate Recommendations ──► Amazon Bedrock (Claude 3)
    │                                    │
    │                                    ▼
    │                               Personalized Recommendations
    │
    ├─── 5. Translate ────────────► Bhashini API (Translation)
    │                                    │
    │                                    ▼
    │                               Hindi/Tamil Recommendations
    │
    ▼
Response to Mobile App
```

### 3. Job Matching & Notification Flow

```
Admin Posts Job (Web Portal)
    │
    ▼
API Gateway
    │
    ▼
Job Matching Lambda
    │
    ├─── 1. Save Job ─────────► DynamoDB (Jobs Table)
    │
    ├─── 2. Query Users ──────► DynamoDB (Users Table)
    │                                │ (GSI: Location + Skills)
    │                                ▼
    │                           Matching Users
    │
    ├─── 3. Rank by Skills ───► Calculate Match Scores
    │                                │
    │                                ▼
    │                           Ranked User List
    │
    ▼
Notification Lambda
    │
    ├─── 4. Translate Job ────► Bhashini API (Translation)
    │                                │
    │                                ▼
    │                           Hindi/Tamil Job Details
    │
    ├─── 5. Send Notifications ──► Amazon SNS
    │                                │
    │                                ├──► WhatsApp
    │                                └──► SMS
    │
    ├─── 6. Log Delivery ─────► DynamoDB (Notifications Table)
    │
    ▼
Users Receive Notifications
```

### 4. Agentic Form Filling Flow

```
User Selects Job Application
    │
    ▼
API Gateway
    │
    ▼
Form Filling Lambda
    │
    ├─── 1. Invoke Agent ─────► Amazon Bedrock Agent
    │                                │
    │                                ├─── Get Profile ──► DynamoDB
    │                                │
    │                                ├─── Map Fields ───► Claude 3 Sonnet
    │                                │
    │                                ├─── Identify Missing ──► Field Analysis
    │                                │
    │                                ▼
    │                           Filled Form + Missing Fields
    │
    ├─── 2. If Missing Fields ──► Voice Prompt (via Mobile App)
    │                                │
    │                                ▼
    │                           User Provides Data
    │                                │
    │                                ▼
    │                           Re-invoke Agent
    │
    ├─── 3. Complete Form ────► Validation
    │
    ├─── 4. Submit ───────────► DynamoDB (Applications Table)
    │
    ├─── 5. Confirm ──────────► Bhashini API (TTS)
    │                                │
    │                                ▼
    │                           Voice Confirmation
    │
    ▼
Response to Mobile App
```

### 5. Offline Sync Flow

```
Mobile App (Offline)
    │
    ├─── Voice Recording ──► Local Storage
    ├─── Profile Update ───► Local Storage
    └─── Application ──────► Local Storage
                                │
                                ▼
                           Sync Queue
                                │
                                │ Network Detected
                                ▼
                           Network Monitor
                                │
                                ▼
                           Process Queue Items
                                │
                                ├─── Item 1 ──► API Gateway ──► Success ──► Mark Complete
                                │
                                ├─── Item 2 ──► API Gateway ──► Fail ──► Retry (Exponential Backoff)
                                │
                                └─── Item 3 ──► API Gateway ──► Success ──► Mark Complete
                                                                                │
                                                                                ▼
                                                                           Update Sync Status
```

## AWS Service Details

### Compute Services
- **AWS Lambda**: Serverless compute for all business logic
  - Voice Processing: Python 3.11, 512MB memory, 30s timeout
  - Skill Extraction: Python 3.11, 1024MB memory, 60s timeout
  - RAG Workflow: Python 3.11, 1024MB memory, 60s timeout
  - Form Filling: Python 3.11, 512MB memory, 30s timeout
  - Job Matching: Python 3.11, 512MB memory, 30s timeout
  - Admin API: Python 3.11, 512MB memory, 30s timeout

### API Layer
- **Amazon API Gateway**: REST API
  - Regional endpoint
  - API Key authentication
  - Request validation
  - Rate limiting: 1000 req/sec
  - Throttling: 2000 burst

### AI Services
- **Amazon Bedrock**:
  - Model: Claude 3 Sonnet (anthropic.claude-3-sonnet-20240229-v1:0)
  - Bedrock Agents for form filling
  - Embeddings: Titan Embeddings G1 - Text
  
- **Bhashini API** (External):
  - ASR: Hindi, Tamil
  - Translation: Hindi→English, Tamil→English
  - TTS: Hindi, Tamil

### Data Services
- **Amazon DynamoDB**:
  - On-demand billing
  - Point-in-time recovery enabled
  - Encryption at rest
  - GSI indexes for queries
  
- **Amazon S3**:
  - Standard storage class
  - Lifecycle policies (IA after 90 days, delete after 365 days)
  - Server-side encryption (SSE-S3)
  - Versioning enabled
  
- **Amazon OpenSearch**:
  - Instance: t3.small.search (dev), r6g.large.search (prod)
  - Storage: 100GB EBS
  - KNN plugin enabled
  - Encryption at rest and in transit

### Messaging
- **Amazon SNS**:
  - SMS: Transactional messages
  - WhatsApp: via third-party integration
  - Topics for admin alerts

### Security & Management
- **AWS IAM**:
  - Lambda execution roles
  - Service-to-service permissions
  - Admin portal RBAC
  
- **AWS Secrets Manager**:
  - Bhashini API keys
  - Database credentials
  - Third-party API keys
  
- **Amazon CloudWatch**:
  - Lambda logs
  - API Gateway metrics
  - Custom metrics for business KPIs
  - Alarms for errors and latency

## Network Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         VPC (Optional)                       │
│                                                               │
│  ┌─────────────────────┐      ┌─────────────────────┐       │
│  │  Public Subnet      │      │  Private Subnet     │       │
│  │                     │      │                     │       │
│  │  • API Gateway      │      │  • Lambda Functions │       │
│  │  • NAT Gateway      │      │  • OpenSearch       │       │
│  └─────────────────────┘      └─────────────────────┘       │
│                                                               │
│  Security Groups:                                            │
│  • Lambda SG: Allow outbound to Bedrock, DynamoDB, S3       │
│  • OpenSearch SG: Allow inbound from Lambda SG              │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

## Cost Optimization

1. **Lambda**: Pay per invocation, no idle costs
2. **DynamoDB**: On-demand billing for variable workload
3. **S3**: Lifecycle policies to reduce storage costs
4. **API Gateway**: Caching enabled to reduce backend calls
5. **OpenSearch**: Right-sized instances, reserved capacity for prod

## Monitoring & Observability

```
CloudWatch Dashboard
├── API Gateway Metrics
│   ├── Request Count
│   ├── Latency (p50, p99)
│   ├── 4xx/5xx Errors
│   └── Cache Hit Rate
│
├── Lambda Metrics
│   ├── Invocations
│   ├── Duration
│   ├── Errors
│   ├── Throttles
│   └── Concurrent Executions
│
├── DynamoDB Metrics
│   ├── Read/Write Capacity
│   ├── Throttled Requests
│   └── Latency
│
├── S3 Metrics
│   ├── Storage Size
│   ├── Request Count
│   └── Data Transfer
│
├── OpenSearch Metrics
│   ├── Cluster Health
│   ├── Search Latency
│   ├── Indexing Rate
│   └── Storage Usage
│
└── Business Metrics
    ├── User Registrations
    ├── Job Applications
    ├── Notification Delivery Rate
    └── Skill Extraction Success Rate
```

## Deployment Architecture

```
Development Environment
├── AWS Account: Dev
├── Region: ap-south-1 (Mumbai)
├── Lambda: Latest code
├── DynamoDB: On-demand
└── OpenSearch: t3.small.search

Production Environment
├── AWS Account: Prod
├── Region: ap-south-1 (Mumbai)
├── Multi-AZ: Enabled
├── Lambda: Versioned with aliases
├── DynamoDB: On-demand with auto-scaling
├── OpenSearch: r6g.large.search (Multi-AZ)
└── CloudFront: CDN for static assets
```

## Security Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Security Layers                          │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  1. Network Security                                         │
│     • TLS 1.2+ for all connections                          │
│     • VPC endpoints for AWS services                        │
│     • Security groups and NACLs                             │
│                                                               │
│  2. Identity & Access                                        │
│     • IAM roles with least privilege                        │
│     • API Gateway authentication                            │
│     • Admin portal: Cognito or SAML                         │
│                                                               │
│  3. Data Protection                                          │
│     • Encryption at rest (S3, DynamoDB, OpenSearch)         │
│     • Encryption in transit (TLS)                           │
│     • PII anonymization for admin views                     │
│     • Data retention policies                               │
│                                                               │
│  4. Monitoring & Compliance                                  │
│     • CloudTrail for audit logs                             │
│     • CloudWatch for security events                        │
│     • GuardDuty for threat detection                        │
│     • Config for compliance checking                        │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

## Disaster Recovery

```
Backup Strategy
├── DynamoDB: Point-in-time recovery (35 days)
├── S3: Versioning enabled, cross-region replication
├── OpenSearch: Automated snapshots (daily)
└── Lambda: Code in version control (Git)

Recovery Objectives
├── RPO (Recovery Point Objective): 1 hour
├── RTO (Recovery Time Objective): 4 hours
└── Multi-region failover: Manual (future: automated)
```

## Scalability

```
Auto-Scaling Configuration
├── Lambda: Concurrent executions (1000 reserved)
├── DynamoDB: On-demand (auto-scales)
├── API Gateway: Throttling limits (adjustable)
├── OpenSearch: Data nodes (2-6 nodes based on load)
└── S3: Unlimited (managed by AWS)

Load Testing Targets
├── 10,000 concurrent users
├── 100 voice uploads/minute
├── 500 job matches/minute
└── 1,000 notifications/minute
```

---

## Notes

- All services are deployed in **ap-south-1 (Mumbai)** region for low latency to Indian users
- Bhashini API is an external service (AI for Bharat initiative)
- Mobile app uses offline-first architecture with local storage and sync queue
- Admin portal requires authentication via AWS Cognito or SAML
- All PII data is encrypted and anonymized for admin views
- Cost optimization through serverless architecture and lifecycle policies

