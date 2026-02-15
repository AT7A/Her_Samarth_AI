# Design Document: Her Samarth AI

## Overview

Her Samarth AI is a voice-first livelihood platform designed for low-literacy women in rural India. The system architecture follows a serverless approach using AWS services, with two primary user-facing applications: a React Native mobile app for beneficiaries and a React.js web portal for administrators.

The design emphasizes offline-first capabilities, voice-centric interactions, and AI-powered skill extraction and matching. The system integrates with Bhashini (AI for Bharat) for speech recognition and translation, and Amazon Bedrock for advanced AI capabilities including skill extraction, RAG-based recommendations, and agentic form filling.

### Key Design Principles

1. **Offline-First**: Mobile app functions without connectivity, syncing when available
2. **Voice-Centric**: Primary interaction mode is voice, not text
3. **Low-Literacy Optimized**: Icon-heavy UI with minimal text requirements
4. **Serverless**: Zero idle costs, automatic scaling
5. **Privacy-Preserving**: Anonymization for admin views, encryption at rest and in transit
6. **Multi-Language**: Support for Hindi and Tamil with extensibility for more languages

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        MA[Mobile App<br/>React Native]
        WP[Web Portal<br/>React.js]
    end
    
    subgraph "API Layer"
        AG[API Gateway]
    end
    
    subgraph "Compute Layer"
        L1[Voice Processing<br/>Lambda]
        L2[Skill Extraction<br/>Lambda]
        L3[RAG Workflow<br/>Lambda]
        L4[Form Filling<br/>Lambda]
        L5[Job Matching<br/>Lambda]
        L6[Admin API<br/>Lambda]
    end
    
    subgraph "AI Services"
        BH[Bhashini API<br/>ASR + Translation]
        BR[Amazon Bedrock<br/>Claude 3 Sonnet]
        BA[Bedrock Agent<br/>Form Filler]
    end
    
    subgraph "Data Layer"
        DB[(DynamoDB<br/>User Profiles)]
        S3[S3<br/>Audio + PDFs]
        OS[OpenSearch<br/>Vector DB]
    end
    
    subgraph "Messaging"
        SNS[Amazon SNS<br/>Notifications]
    end
    
    MA -->|REST| AG
    WP -->|REST| AG
    AG --> L1
    AG --> L2
    AG --> L3
    AG --> L4
    AG --> L5
    AG --> L6
    
    L1 --> BH
    L1 --> S3
    L2 --> BR
    L2 --> DB
    L3 --> BR
    L3 --> OS
    L4 --> BA
    L4 --> DB
    L5 --> DB
    L5 --> SNS
    L6 --> DB
    L6 --> OS
```


### Component Responsibilities

**Mobile App (React Native)**
- Voice recording and local storage
- Offline data queue management
- Icon-based navigation UI
- Local caching of job listings
- Sync orchestration

**Web Portal (React.js)**
- Admin authentication and authorization
- Dashboard visualizations (skill heatmaps, trends)
- Job posting and management
- Knowledge base document upload
- Anonymized data export

**API Gateway**
- Request routing and validation
- Authentication/authorization enforcement
- Rate limiting and throttling
- CORS configuration

**Lambda Functions**
- Stateless request processing
- Service orchestration
- Business logic execution
- Error handling and retry logic

**Bhashini Service**
- Automatic Speech Recognition (ASR)
- Language translation (Hindi/Tamil → English)
- Text-to-Speech for voice responses

**Amazon Bedrock**
- Skill extraction from conversational text
- RAG-based recommendation generation
- Agentic form filling via Bedrock Agents

**DynamoDB**
- User profile storage
- Job listings and applications
- Notification logs
- Sync queue metadata

**S3**
- Voice audio file storage
- Government scheme PDF storage
- Static asset hosting

**OpenSearch**
- Vector embeddings for RAG
- Similarity search for skill matching
- Document indexing

**SNS**
- WhatsApp/SMS notification delivery
- Admin alert distribution

## Components and Interfaces

### 1. Mobile App Components

#### Voice Recorder Module
```typescript
interface VoiceRecorder {
  startRecording(language: 'hi' | 'ta'): Promise<void>
  stopRecording(): Promise<AudioFile>
  getRecordingStatus(): RecordingStatus
}

interface AudioFile {
  id: string
  filePath: string
  duration: number
  language: 'hi' | 'ta'
  timestamp: Date
  synced: boolean
}

enum RecordingStatus {
  IDLE,
  RECORDING,
  PROCESSING,
  ERROR
}
```

#### Offline Sync Manager
```typescript
interface SyncManager {
  queueItem(item: SyncItem): void
  syncAll(): Promise<SyncResult>
  getSyncStatus(): SyncStatus
  retryFailed(): Promise<void>
}

interface SyncItem {
  id: string
  type: 'VOICE_RECORDING' | 'PROFILE_UPDATE' | 'APPLICATION'
  data: any
  timestamp: Date
  retryCount: number
  status: 'PENDING' | 'IN_PROGRESS' | 'COMPLETED' | 'FAILED'
}

interface SyncResult {
  successful: number
  failed: number
  errors: SyncError[]
}

interface SyncStatus {
  queueSize: number
  lastSyncTime: Date | null
  isOnline: boolean
}
```

#### Profile Manager
```typescript
interface ProfileManager {
  createProfile(voiceInputs: AudioFile[]): Promise<UserProfile>
  updateProfile(updates: Partial<UserProfile>): Promise<UserProfile>
  getProfile(): Promise<UserProfile>
  deleteProfile(): Promise<void>
}

interface UserProfile {
  id: string
  language: 'hi' | 'ta'
  skills: Skill[]
  experience: Experience[]
  location: Location
  contactPreferences: ContactPreferences
  createdAt: Date
  updatedAt: Date
}

interface Skill {
  name: string
  category: string
  confidence: number
  source: 'EXTRACTED' | 'MANUAL'
}

interface Experience {
  description: string
  duration?: string
  extractedSkills: string[]
}

interface Location {
  district: string
  state: string
  pincode?: string
}

interface ContactPreferences {
  whatsapp: boolean
  sms: boolean
  preferredLanguage: 'hi' | 'ta'
}
```

### 2. Backend API Interfaces

#### Voice Processing API
```typescript
interface VoiceProcessingAPI {
  POST /api/voice/upload
  Request: {
    audioFile: File
    language: 'hi' | 'ta'
    userId: string
  }
  Response: {
    transcription: string
    translation: string
    audioUrl: string
  }
}
```

#### Skill Extraction API
```typescript
interface SkillExtractionAPI {
  POST /api/skills/extract
  Request: {
    text: string
    userId: string
    context?: string
  }
  Response: {
    skills: Skill[]
    resume: StructuredResume
  }
}

interface StructuredResume {
  summary: string
  skills: Skill[]
  experience: Experience[]
  recommendations: string[]
}
```

#### RAG Recommendation API
```typescript
interface RecommendationAPI {
  POST /api/recommendations/upskilling
  Request: {
    userId: string
    currentSkills: string[]
    targetJobs?: string[]
  }
  Response: {
    recommendations: UpskillingRecommendation[]
    matchedSchemes: GovernmentScheme[]
  }
}

interface UpskillingRecommendation {
  skillGap: string[]
  trainingProgram: string
  schemeId: string
  schemeName: string
  duration: string
  eligibility: string[]
  benefits: string[]
  relevanceScore: number
}

interface GovernmentScheme {
  id: string
  name: string
  description: string
  eligibility: string[]
  benefits: string[]
  applicationUrl: string
  documentUrl: string
}
```

#### Form Filling API
```typescript
interface FormFillingAPI {
  POST /api/forms/autofill
  Request: {
    userId: string
    formType: 'JOB_APPLICATION' | 'SCHEME_APPLICATION'
    formSchema: FormSchema
  }
  Response: {
    filledForm: FilledForm
    missingFields: string[]
    confidence: number
  }
}

interface FormSchema {
  fields: FormField[]
  requiredFields: string[]
}

interface FormField {
  name: string
  type: 'TEXT' | 'DATE' | 'SELECT' | 'CHECKBOX'
  label: string
  options?: string[]
  validation?: ValidationRule[]
}

interface FilledForm {
  fields: { [key: string]: any }
  completeness: number
}
```

#### Job Matching API
```typescript
interface JobMatchingAPI {
  POST /api/jobs/match
  Request: {
    jobId: string
    filters?: MatchFilters
  }
  Response: {
    matches: UserMatch[]
    totalMatches: number
  }
  
  POST /api/jobs/notify
  Request: {
    jobId: string
    userIds: string[]
  }
  Response: {
    notificationsSent: number
    failures: NotificationFailure[]
  }
}

interface MatchFilters {
  minSkillMatch: number
  location?: string
  availability?: string
}

interface UserMatch {
  userId: string
  skillMatchScore: number
  matchedSkills: string[]
  location: Location
}

interface NotificationFailure {
  userId: string
  reason: string
}
```

#### Admin Dashboard API
```typescript
interface AdminDashboardAPI {
  GET /api/admin/dashboard/stats
  Response: {
    totalUsers: number
    activeUsers: number
    totalJobs: number
    placementRate: number
    topSkills: SkillStat[]
  }
  
  GET /api/admin/dashboard/heatmap
  Request: {
    skillCategory?: string
    dateRange?: DateRange
  }
  Response: {
    districts: DistrictData[]
  }
}

interface SkillStat {
  skill: string
  count: number
  trend: 'UP' | 'DOWN' | 'STABLE'
}

interface DistrictData {
  district: string
  state: string
  userCount: number
  topSkills: string[]
  skillDistribution: { [skill: string]: number }
}

interface DateRange {
  startDate: Date
  endDate: Date
}
```

### 3. External Service Interfaces

#### Bhashini Integration
```typescript
interface BhashiniClient {
  transcribe(audio: Buffer, language: 'hi' | 'ta'): Promise<string>
  translate(text: string, from: 'hi' | 'ta', to: 'en'): Promise<string>
  synthesize(text: string, language: 'hi' | 'ta'): Promise<Buffer>
}
```

#### Amazon Bedrock Integration
```typescript
interface BedrockClient {
  extractSkills(text: string, context?: string): Promise<SkillExtractionResult>
  generateRecommendations(query: string, context: string[]): Promise<string>
  invokeAgent(agentId: string, input: AgentInput): Promise<AgentOutput>
}

interface SkillExtractionResult {
  skills: Skill[]
  confidence: number
  reasoning: string
}

interface AgentInput {
  sessionId: string
  inputText: string
  sessionState?: any
}

interface AgentOutput {
  completion: string
  sessionState: any
  citations?: Citation[]
}

interface Citation {
  text: string
  source: string
}
```


## Data Models

### DynamoDB Table Structures

#### Users Table
```typescript
interface UserRecord {
  PK: string              // USER#<userId>
  SK: string              // PROFILE
  userId: string
  language: 'hi' | 'ta'
  phoneNumber?: string    // Encrypted
  location: {
    district: string
    state: string
    pincode?: string
  }
  skills: Skill[]
  experience: Experience[]
  contactPreferences: ContactPreferences
  createdAt: string       // ISO 8601
  updatedAt: string       // ISO 8601
  version: number
}

// GSI: GSI1PK-GSI1SK-index
// GSI1PK: DISTRICT#<district>
// GSI1SK: STATE#<state>
// Purpose: Query users by location
```

#### Jobs Table
```typescript
interface JobRecord {
  PK: string              // JOB#<jobId>
  SK: string              // METADATA
  jobId: string
  title: string
  description: string
  requiredSkills: string[]
  location: {
    district: string
    state: string
  }
  salary?: {
    min: number
    max: number
    currency: 'INR'
  }
  postedBy: string        // Admin user ID
  status: 'ACTIVE' | 'FILLED' | 'CLOSED'
  createdAt: string
  expiresAt: string
}

// GSI: GSI1PK-GSI1SK-index
// GSI1PK: STATUS#<status>
// GSI1SK: CREATED#<timestamp>
// Purpose: Query active jobs
```

#### Applications Table
```typescript
interface ApplicationRecord {
  PK: string              // USER#<userId>
  SK: string              // APPLICATION#<jobId>#<timestamp>
  applicationId: string
  userId: string
  jobId: string
  status: 'PENDING' | 'REVIEWED' | 'ACCEPTED' | 'REJECTED'
  formData: any
  submittedAt: string
  reviewedAt?: string
  reviewedBy?: string
}

// GSI: GSI1PK-GSI1SK-index
// GSI1PK: JOB#<jobId>
// GSI1SK: STATUS#<status>#<timestamp>
// Purpose: Query applications by job
```

#### Notifications Table
```typescript
interface NotificationRecord {
  PK: string              // USER#<userId>
  SK: string              // NOTIFICATION#<timestamp>
  notificationId: string
  userId: string
  type: 'JOB_MATCH' | 'SCHEME_RECOMMENDATION' | 'APPLICATION_UPDATE'
  channel: 'WHATSAPP' | 'SMS'
  content: {
    title: string
    body: string
    language: 'hi' | 'ta'
  }
  jobId?: string
  status: 'SENT' | 'DELIVERED' | 'FAILED'
  sentAt: string
  deliveredAt?: string
  error?: string
}
```

#### Schemes Table
```typescript
interface SchemeRecord {
  PK: string              // SCHEME#<schemeId>
  SK: string              // METADATA
  schemeId: string
  name: string
  description: string
  eligibility: string[]
  benefits: string[]
  targetSkills: string[]
  documentUrl: string     // S3 URL
  applicationUrl: string
  status: 'ACTIVE' | 'INACTIVE'
  createdAt: string
  updatedAt: string
}
```

#### Sync Queue Table
```typescript
interface SyncQueueRecord {
  PK: string              // USER#<userId>
  SK: string              // SYNC#<timestamp>#<itemId>
  itemId: string
  userId: string
  type: 'VOICE_RECORDING' | 'PROFILE_UPDATE' | 'APPLICATION'
  data: any
  status: 'PENDING' | 'IN_PROGRESS' | 'COMPLETED' | 'FAILED'
  retryCount: number
  createdAt: string
  processedAt?: string
  error?: string
  ttl: number             // Auto-delete after 7 days
}
```

### S3 Bucket Structure

```
her-samarth-audio/
  ├── recordings/
  │   ├── <userId>/
  │   │   ├── <recordingId>.mp3
  │   │   └── <recordingId>.json (metadata)
  │
her-samarth-documents/
  ├── schemes/
  │   ├── <schemeId>.pdf
  │   └── <schemeId>_metadata.json
  │
her-samarth-static/
  ├── icons/
  ├── translations/
  └── assets/
```

### OpenSearch Index Structure

#### Skills Index
```json
{
  "mappings": {
    "properties": {
      "skill_id": { "type": "keyword" },
      "skill_name": { "type": "text" },
      "category": { "type": "keyword" },
      "embedding": {
        "type": "knn_vector",
        "dimension": 1536
      },
      "related_jobs": { "type": "keyword" },
      "training_programs": { "type": "keyword" }
    }
  }
}
```

#### Schemes Index
```json
{
  "mappings": {
    "properties": {
      "scheme_id": { "type": "keyword" },
      "scheme_name": { "type": "text" },
      "description": { "type": "text" },
      "content_embedding": {
        "type": "knn_vector",
        "dimension": 1536
      },
      "target_skills": { "type": "keyword" },
      "eligibility": { "type": "text" },
      "benefits": { "type": "text" }
    }
  }
}
```

## Workflows

### Voice Profile Creation Workflow

```mermaid
sequenceDiagram
    participant User
    participant MobileApp
    participant SyncQueue
    participant API
    participant Bhashini
    participant Bedrock
    participant DynamoDB
    participant S3

    User->>MobileApp: Speak profile info
    MobileApp->>MobileApp: Record audio locally
    MobileApp->>SyncQueue: Queue audio file
    
    alt Online
        MobileApp->>API: Upload audio
        API->>S3: Store audio file
        API->>Bhashini: Transcribe (ASR)
        Bhashini-->>API: Text in original language
        API->>Bhashini: Translate to English
        Bhashini-->>API: English text
        API->>Bedrock: Extract skills
        Bedrock-->>API: Structured skills
        API->>DynamoDB: Save profile
        API-->>MobileApp: Profile created
        MobileApp->>SyncQueue: Mark as synced
    else Offline
        MobileApp->>User: Saved locally, will sync
        Note over MobileApp,SyncQueue: Waits for connectivity
    end
```

### RAG-Based Recommendation Workflow

```mermaid
sequenceDiagram
    participant MobileApp
    participant API
    participant Bedrock
    participant OpenSearch
    participant DynamoDB

    MobileApp->>API: Request recommendations
    API->>DynamoDB: Get user profile
    DynamoDB-->>API: User skills
    API->>Bedrock: Generate query embedding
    Bedrock-->>API: Query vector
    API->>OpenSearch: Vector similarity search
    OpenSearch-->>API: Relevant schemes
    API->>Bedrock: Generate recommendations (RAG)
    Note over API,Bedrock: Context: user skills + scheme docs
    Bedrock-->>API: Personalized recommendations
    API->>Bedrock: Translate to user language
    Bedrock-->>API: Translated recommendations
    API-->>MobileApp: Display recommendations
```

### Agentic Form Filling Workflow

```mermaid
sequenceDiagram
    participant User
    participant MobileApp
    participant API
    participant BedrockAgent
    participant DynamoDB
    participant Lambda

    User->>MobileApp: Select job application
    MobileApp->>API: Request form autofill
    API->>BedrockAgent: Invoke agent with form schema
    BedrockAgent->>Lambda: Get user profile
    Lambda->>DynamoDB: Query user data
    DynamoDB-->>Lambda: Profile data
    Lambda-->>BedrockAgent: User information
    BedrockAgent->>BedrockAgent: Map data to form fields
    
    alt Missing required fields
        BedrockAgent-->>API: Request additional info
        API-->>MobileApp: Voice prompt for missing data
        User->>MobileApp: Provide missing info
        MobileApp->>API: Submit additional data
        API->>BedrockAgent: Continue with new data
    end
    
    BedrockAgent-->>API: Completed form
    API-->>MobileApp: Display filled form
    User->>MobileApp: Confirm and submit
    MobileApp->>API: Submit application
    API->>DynamoDB: Save application
```

### Job Matching and Notification Workflow

```mermaid
sequenceDiagram
    participant Admin
    participant WebPortal
    participant API
    participant DynamoDB
    participant Lambda
    participant SNS
    participant User

    Admin->>WebPortal: Post new job
    WebPortal->>API: Create job listing
    API->>DynamoDB: Save job
    API->>Lambda: Trigger matching
    Lambda->>DynamoDB: Query users by skills
    DynamoDB-->>Lambda: Matching users
    Lambda->>Lambda: Rank by relevance
    Lambda->>SNS: Send notifications
    SNS->>User: WhatsApp/SMS (translated)
    SNS-->>Lambda: Delivery status
    Lambda->>DynamoDB: Log notifications
```

### Offline Sync Workflow

```mermaid
sequenceDiagram
    participant MobileApp
    participant SyncQueue
    participant NetworkMonitor
    participant API
    participant Backend

    MobileApp->>SyncQueue: Queue offline actions
    NetworkMonitor->>NetworkMonitor: Detect connectivity
    NetworkMonitor->>MobileApp: Network available
    MobileApp->>SyncQueue: Get pending items
    SyncQueue-->>MobileApp: Pending items list
    
    loop For each pending item
        MobileApp->>API: Sync item
        alt Success
            API->>Backend: Process item
            Backend-->>API: Success
            API-->>MobileApp: Synced
            MobileApp->>SyncQueue: Mark completed
        else Failure
            API-->>MobileApp: Error
            MobileApp->>SyncQueue: Increment retry count
            alt Max retries exceeded
                MobileApp->>MobileApp: Alert user
            end
        end
    end
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property Reflection

After analyzing all acceptance criteria, several redundancies were identified:
- Properties 1.2, 1.6, and 5.3 all test sync behavior when connectivity is available - combined into Property 1
- Properties 6.2 and 11.3 both test PII removal in admin portal - combined into Property 15
- Properties 2.7, 4.6, and 13.4 all test data persistence - covered by individual properties
- Properties 14.2 and 14.3 test API parameter specification - combined into Property 24

### Voice Profile and Recording Properties

**Property 1: Offline-to-online sync consistency**
*For any* voice recording or profile data created offline, when network connectivity is restored, the data should be successfully synced to the backend and marked as completed in the sync queue.
**Validates: Requirements 1.2, 1.6, 5.3**

**Property 2: Voice recording metadata completeness**
*For any* voice recording stored locally or in S3, the recording should have complete metadata including unique ID, language, duration, timestamp, and processing status.
**Validates: Requirements 1.1, 13.7**

**Property 3: Offline queue persistence**
*For any* action performed while offline (voice recording, profile update, application), the action should be stored in the sync queue with a timestamp and status of PENDING.
**Validates: Requirements 1.5, 5.2**

**Property 4: Sync retry with exponential backoff**
*For any* sync operation that fails, the system should retry with exponentially increasing delays, and the retry count should increment with each attempt.
**Validates: Requirements 5.4, 14.4**

**Property 5: Voice processing error recovery**
*For any* voice processing failure, the user should be able to re-record their response, and the failed recording should not block subsequent recordings.
**Validates: Requirements 1.8**

### Skill Extraction Properties

**Property 6: Skill extraction output format**
*For any* skill extraction result, the output should be valid JSON containing a structured resume with skills array, experience array, and each skill having name, category, and confidence fields.
**Validates: Requirements 2.4**

**Property 7: Skill deduplication in profile merging**
*For any* set of skill lists extracted from multiple voice inputs, merging them should produce a unified list where duplicate skills (same name and category) appear only once with the highest confidence score.
**Validates: Requirements 2.6**

**Property 8: Skill extraction from conversational text**
*For any* conversational description of work experience, the skill extraction should identify at least one structured skill category, even from informal language.
**Validates: Requirements 2.2**

**Property 9: Profile storage with user identification**
*For any* extracted profile, when stored in DynamoDB, it should be associated with the correct user ID and retrievable using that ID.
**Validates: Requirements 2.7**

### RAG and Recommendation Properties

**Property 10: Vector similarity search relevance**
*For any* skill query to the Knowledge Base, the returned documents should have vector similarity scores above a minimum threshold, and results should be ordered by descending similarity.
**Validates: Requirements 3.2, 12.7**

**Property 11: Skill gap recommendation generation**
*For any* user profile with identified skill gaps relative to target jobs, the RAG workflow should generate at least one upskilling recommendation from available government schemes.
**Validates: Requirements 3.3**

**Property 12: Recommendation prioritization by job relevance**
*For any* set of recommendations, when high-paying jobs require specific skills, recommendations that teach those skills should be ranked higher than other recommendations.
**Validates: Requirements 3.4**

**Property 13: Recommendation language consistency**
*For any* recommendation generated by the RAG workflow, it should initially be in English, and when translated to the user's preferred language, the translation should be stored with the correct language tag.
**Validates: Requirements 3.5, 3.6**

### Form Filling Properties

**Property 14: Form field mapping completeness**
*For any* form schema and user profile, the agentic form filler should attempt to map every form field, and fields that cannot be mapped should be included in the missingFields array.
**Validates: Requirements 4.2**

**Property 15: Missing field prompt generation**
*For any* required form field that lacks corresponding profile data, the system should generate a voice prompt requesting that specific information from the user.
**Validates: Requirements 4.3**

**Property 16: Form completion condition**
*For any* form, when all required fields have non-empty values, the form completeness score should be 100% and the form should be marked as ready for submission.
**Validates: Requirements 4.4**

**Property 17: Multi-type field handling**
*For any* form containing fields of different types (text, date, select, checkbox), the form filler should correctly populate each field type with appropriately formatted data.
**Validates: Requirements 4.5**

**Property 18: Form submission persistence**
*For any* successfully submitted form, a corresponding application record should exist in DynamoDB with the submission timestamp, user ID, and form data.
**Validates: Requirements 4.6**

**Property 19: Submission confirmation delivery**
*For any* successful form submission, a voice confirmation message should be generated in the user's preferred language and delivered to the mobile app.
**Validates: Requirements 4.7**

### Offline-First Architecture Properties

**Property 20: Offline cache availability**
*For any* previously loaded job listing or recommendation, when the app is offline, that content should be retrievable from local cache without network access.
**Validates: Requirements 5.5**

**Property 21: Interrupted upload resumption**
*For any* file upload that is interrupted due to connectivity loss, when connectivity is restored, the upload should resume from the last successful chunk rather than restarting from the beginning.
**Validates: Requirements 5.6**

### Admin Dashboard and Privacy Properties

**Property 22: PII removal in admin views**
*For any* user data displayed in the Admin Portal, the data should contain no personally identifiable information including names, phone numbers, email addresses, or exact locations beyond district level.
**Validates: Requirements 6.2, 11.3**

**Property 23: Skill heatmap aggregation**
*For any* geographic query, the skill heatmap should aggregate user skills by district, and each district should show skill counts without revealing individual user identities.
**Validates: Requirements 6.3**

**Property 24: Dashboard date range filtering**
*For any* selected date range, all dashboard visualizations and statistics should reflect only data within that range, excluding data outside the specified dates.
**Validates: Requirements 6.4**

**Property 25: Labor trend calculation**
*For any* time period, the dashboard should calculate and display trends (UP, DOWN, STABLE) for skill demand, supply gaps, and employment rates based on historical data comparison.
**Validates: Requirements 6.5**

**Property 26: Export data anonymization**
*For any* data export (CSV or PDF), the exported file should contain only anonymized aggregated data with no PII, and should be in the requested format.
**Validates: Requirements 6.6**

**Property 27: Dashboard authentication enforcement**
*For any* request to dashboard endpoints, if the request lacks valid authentication credentials, it should be rejected with a 401 Unauthorized response.
**Validates: Requirements 6.7, 11.4**

### Job Matching and Notification Properties

**Property 28: User ranking by skill relevance**
*For any* set of users matching a job's required skills, the users should be ranked in descending order by skill match score, where score is calculated based on number and quality of matching skills.
**Validates: Requirements 7.2**

**Property 29: Notification language translation**
*For any* job notification sent to a user, the notification content should be translated to the user's preferred language (Hindi or Tamil) before delivery.
**Validates: Requirements 7.4**

**Property 30: Notification delivery logging**
*For any* notification sent via SNS, a log entry should be created in DynamoDB with the notification ID, user ID, delivery status, timestamp, and channel (WhatsApp/SMS).
**Validates: Requirements 7.5**

**Property 31: User response tracking**
*For any* user response to a job notification, the application status should be updated in DynamoDB to reflect the user's interest level.
**Validates: Requirements 7.6**

**Property 32: Notification frequency limits**
*For any* user, the number of notifications sent within a 24-hour period should not exceed the user's configured frequency limit.
**Validates: Requirements 7.7**

### Language and Localization Properties

**Property 33: Language preference persistence**
*For any* language selection made by a user, the preference should be stored in local storage and retrieved on subsequent app launches to maintain consistency.
**Validates: Requirements 9.2**

**Property 34: Content localization**
*For any* text content displayed in the mobile app, the content should be shown in the user's preferred language as stored in their profile or local preferences.
**Validates: Requirements 9.3**

**Property 35: Voice response localization**
*For any* system-generated voice response, the text-to-speech should use the user's preferred language for audio generation.
**Validates: Requirements 9.4**

### User Experience Properties

**Property 36: Audio feedback for major actions**
*For any* major user action (profile creation, form submission, application sent), audio confirmation should be provided in the user's language.
**Validates: Requirements 10.4**

**Property 37: Error communication multimodal**
*For any* error condition, the app should provide both voice message and visual alert to communicate the issue to the user.
**Validates: Requirements 10.6**

### Security and Privacy Properties

**Property 38: User consent recording**
*For any* user who creates a profile, explicit consent for data usage and sharing should be recorded in DynamoDB with timestamp and consent version.
**Validates: Requirements 11.5**

**Property 39: Data deletion completeness**
*For any* user data deletion request, all associated records (profile, voice recordings, applications, notifications) should be permanently removed from all storage systems within 30 days.
**Validates: Requirements 11.7**

**Property 40: Audit logging for data access**
*For any* access to user profile data or voice recordings, an audit log entry should be created with timestamp, accessor ID, resource accessed, and action performed.
**Validates: Requirements 11.8**

### Knowledge Base Properties

**Property 41: Document upload and ingestion workflow**
*For any* PDF document uploaded to the Admin Portal, the document should be stored in S3 and trigger an ingestion process that generates vector embeddings and indexes them in OpenSearch.
**Validates: Requirements 12.2**

**Property 42: Document embedding generation**
*For any* government scheme document ingested, vector embeddings should be generated for the document content with dimension matching the configured embedding model (1536 for text-embedding-ada-002).
**Validates: Requirements 12.3**

**Property 43: Embedding indexing in OpenSearch**
*For any* generated embedding, it should be indexed in OpenSearch with associated metadata (scheme ID, name, description) and be retrievable via vector similarity search.
**Validates: Requirements 12.4**

**Property 44: Document update re-processing**
*For any* existing document that is updated, the system should delete old embeddings, generate new embeddings from the updated content, and re-index them in OpenSearch.
**Validates: Requirements 12.5**

### Audio Storage Properties

**Property 45: Unique identifier assignment**
*For any* voice recording uploaded to S3, it should be assigned a globally unique identifier (UUID) that is used consistently across all references to that recording.
**Validates: Requirements 13.1**

**Property 46: Audio compression before upload**
*For any* voice recording uploaded from the mobile app, the audio file should be compressed to reduce size, and the compression should not degrade quality below acceptable thresholds for ASR processing.
**Validates: Requirements 13.5**

**Property 47: Transcription linkage**
*For any* voice recording that has been processed by Bhashini, the extracted text transcription should be stored with a reference to the original audio file's S3 URL.
**Validates: Requirements 13.4**

**Property 48: Recording age-based deletion**
*For any* voice recording older than 365 days that is not flagged for retention, the recording should be automatically deleted from S3 by lifecycle policies.
**Validates: Requirements 13.3**

### External API Integration Properties

**Property 49: Bhashini API language specification**
*For any* call to Bhashini ASR or translation APIs, the request should include the correct source language parameter (hi for Hindi, ta for Tamil) matching the audio or text language.
**Validates: Requirements 14.2, 14.3**

**Property 50: API rate limit handling**
*For any* API call to Bhashini that receives a rate limit error (429), the request should be queued for retry, and subsequent requests should be throttled to stay within limits.
**Validates: Requirements 14.5**

**Property 51: Service unavailability error handling**
*For any* Bhashini API call that fails due to service unavailability (5xx errors), the system should log the error with full context and send an alert notification to administrators via SNS.
**Validates: Requirements 14.6**

**Property 52: API performance monitoring**
*For any* call to Bhashini APIs, response time and success/failure status should be recorded as metrics for monitoring and alerting purposes.
**Validates: Requirements 14.7**

### Bedrock Agent Properties

**Property 53: Agent data access via Lambda**
*For any* Bedrock Agent invocation that requires user profile data, the agent should retrieve the data by calling the designated Lambda function with the user ID, not by direct DynamoDB access.
**Validates: Requirements 15.3**

**Property 54: Agent error logging**
*For any* Bedrock Agent invocation that fails or throws an error, detailed error information including session ID, input, and error message should be logged to CloudWatch for debugging.
**Validates: Requirements 15.7**


## Error Handling

### Error Categories and Strategies

#### 1. Network Errors

**Offline Connectivity**
- Strategy: Queue operations locally, sync when online
- User Feedback: Visual offline indicator, voice message confirming local save
- Recovery: Automatic sync with exponential backoff retry

**Intermittent Connectivity**
- Strategy: Implement resumable uploads, chunk large files
- User Feedback: Progress indicator, retry notification
- Recovery: Resume from last successful chunk

**API Timeouts**
- Strategy: Set reasonable timeouts (30s for ASR, 60s for Bedrock), retry with backoff
- User Feedback: "Processing is taking longer than usual" voice message
- Recovery: Retry up to 3 times, then queue for later

#### 2. External Service Errors

**Bhashini API Failures**
- Rate Limiting (429): Queue requests, throttle to stay within limits
- Service Unavailable (5xx): Retry with exponential backoff, alert admins after 3 failures
- Invalid Audio Format (4xx): Provide user feedback to re-record, log for debugging
- Translation Errors: Fall back to original language, log for manual review

**Amazon Bedrock Errors**
- Model Throttling: Implement request queuing and rate limiting
- Invalid Input: Sanitize and validate input before sending, provide user feedback
- Context Length Exceeded: Truncate context intelligently, prioritize recent data
- Model Errors: Log full context, retry once, fall back to simpler extraction if available

**Amazon OpenSearch Errors**
- Index Not Found: Initialize index if missing, alert admins
- Query Timeout: Simplify query, reduce result size, implement pagination
- Cluster Unavailable: Cache recent results, retry with backoff, alert admins

#### 3. Data Validation Errors

**Invalid Voice Input**
- Empty or too short audio: Prompt user to speak longer
- Unsupported language detected: Prompt user to select correct language
- Background noise too high: Suggest quieter environment, allow retry

**Incomplete Profile Data**
- Missing required fields: Voice prompt for specific missing information
- Invalid data format: Provide examples, allow correction
- Conflicting information: Ask user to clarify, show both options

**Form Validation Errors**
- Required field missing: Highlight field, voice prompt for information
- Invalid format (date, phone): Provide format example, allow correction
- Out of range values: Specify valid range, allow correction

#### 4. Storage Errors

**S3 Upload Failures**
- Insufficient permissions: Log error, alert admins, retry with correct credentials
- Storage quota exceeded: Alert admins, implement cleanup of old files
- Corrupted file: Validate file before upload, prompt user to re-record if corrupted

**DynamoDB Errors**
- Conditional check failed: Implement optimistic locking with version numbers, retry
- Provisioned throughput exceeded: Implement exponential backoff, consider on-demand mode
- Item size too large: Compress data, split into multiple items if necessary

#### 5. Authentication and Authorization Errors

**Mobile App**
- Expired session: Silently refresh token, retry operation
- Invalid credentials: Prompt for re-authentication
- Insufficient permissions: Log error, show user-friendly message

**Admin Portal**
- Unauthorized access: Redirect to login, log attempt
- Insufficient role permissions: Show "Access Denied" message, log attempt
- Session timeout: Redirect to login with return URL

#### 6. AI Processing Errors

**Skill Extraction Failures**
- No skills identified: Prompt user with guiding questions, try alternative extraction
- Low confidence results: Ask user to confirm or provide more details
- Ambiguous skills: Present options to user for selection

**RAG Recommendation Failures**
- No matching schemes: Broaden search criteria, suggest general training
- Low relevance scores: Explain to user, offer manual search
- Embedding generation failure: Fall back to keyword search, alert admins

**Form Filling Failures**
- Cannot map fields: Prompt user for each unmapped field
- Agent timeout: Fall back to manual form filling, save partial progress
- Invalid form schema: Log error, alert admins, allow manual entry

### Error Response Format

All API errors should follow a consistent format:

```typescript
interface ErrorResponse {
  error: {
    code: string           // Machine-readable error code
    message: string        // Human-readable error message
    details?: any          // Additional error context
    retryable: boolean     // Whether client should retry
    retryAfter?: number    // Seconds to wait before retry
  }
  requestId: string        // For tracking and debugging
  timestamp: string        // ISO 8601 timestamp
}
```

### Error Logging Strategy

**CloudWatch Logs Structure**
- Separate log groups for each Lambda function
- Structured JSON logging for easy querying
- Include correlation IDs for request tracing
- Log levels: ERROR, WARN, INFO, DEBUG

**Critical Error Alerts**
- Bhashini API unavailable for >5 minutes
- Bedrock throttling rate >10% of requests
- DynamoDB errors >5% of operations
- S3 upload failures >10% of attempts
- User data access without proper authorization

**Error Metrics**
- Error rate by API endpoint
- Error rate by error type
- Mean time to recovery
- User impact (number of affected users)

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing as complementary approaches:

- **Unit Tests**: Verify specific examples, edge cases, and error conditions
- **Property Tests**: Verify universal properties across all inputs
- Together they provide comprehensive coverage: unit tests catch concrete bugs, property tests verify general correctness

### Property-Based Testing Configuration

**Framework Selection by Language**
- TypeScript/JavaScript: fast-check
- Python: Hypothesis
- Java: jqwik
- Go: gopter

**Test Configuration**
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `Feature: her-samarth-ai, Property {number}: {property_text}`
- Each correctness property must be implemented by a SINGLE property-based test

### Testing Layers

#### 1. Unit Tests

**Mobile App (React Native)**
- Voice recorder component: recording start/stop, file creation
- Sync manager: queue operations, sync status tracking
- Profile manager: CRUD operations, data validation
- Offline cache: storage and retrieval
- UI components: rendering, user interactions

**Lambda Functions**
- Voice processing: Bhashini API integration, S3 storage
- Skill extraction: Bedrock API calls, JSON parsing
- RAG workflow: OpenSearch queries, recommendation generation
- Form filling: Agent invocation, field mapping
- Job matching: DynamoDB queries, ranking algorithm
- Admin API: Data aggregation, anonymization

**Integration Points**
- API Gateway request/response transformation
- DynamoDB data access patterns
- S3 file operations
- SNS notification delivery

#### 2. Property-Based Tests

**Voice and Sync Properties (Properties 1-5)**
- Generate random voice recordings with various metadata
- Test sync behavior across different connectivity scenarios
- Verify queue persistence and retry logic
- Test error recovery mechanisms

**Skill Extraction Properties (Properties 6-9)**
- Generate random conversational text descriptions
- Verify JSON output format validity
- Test skill deduplication across multiple inputs
- Verify profile storage and retrieval

**RAG Properties (Properties 10-13)**
- Generate random skill queries and document sets
- Verify vector similarity ranking
- Test recommendation generation with various skill gaps
- Verify language consistency in recommendations

**Form Filling Properties (Properties 14-19)**
- Generate random form schemas and user profiles
- Test field mapping completeness
- Verify missing field detection
- Test multi-type field handling
- Verify submission persistence

**Offline Architecture Properties (Properties 20-21)**
- Generate random cache scenarios
- Test interrupted upload resumption
- Verify offline data availability

**Admin Dashboard Properties (Properties 22-27)**
- Generate random user datasets
- Verify PII removal in all views
- Test aggregation and anonymization
- Verify authentication enforcement

**Job Matching Properties (Properties 28-32)**
- Generate random user and job datasets
- Test ranking algorithms
- Verify notification translation and delivery
- Test frequency limits

**Language Properties (Properties 33-35)**
- Generate random language preferences
- Test content localization
- Verify voice response language matching

**UX Properties (Properties 36-37)**
- Test audio feedback generation
- Verify multimodal error communication

**Security Properties (Properties 38-40)**
- Test consent recording
- Verify complete data deletion
- Test audit logging

**Knowledge Base Properties (Properties 41-44)**
- Generate random PDF documents
- Test embedding generation and indexing
- Verify update re-processing

**Audio Storage Properties (Properties 45-48)**
- Generate random audio files
- Test unique ID assignment
- Verify compression and transcription linkage
- Test age-based deletion

**API Integration Properties (Properties 49-52)**
- Test API parameter specification
- Verify rate limit handling
- Test error handling and monitoring

**Bedrock Agent Properties (Properties 53-54)**
- Test agent data access patterns
- Verify error logging

### Test Data Generation

**Generators for Property Tests**

```typescript
// Voice recording generator
const voiceRecordingGen = fc.record({
  id: fc.uuid(),
  language: fc.constantFrom('hi', 'ta'),
  duration: fc.integer({ min: 1, max: 300 }),
  timestamp: fc.date(),
  synced: fc.boolean()
})

// User profile generator
const userProfileGen = fc.record({
  id: fc.uuid(),
  language: fc.constantFrom('hi', 'ta'),
  skills: fc.array(skillGen, { minLength: 1, maxLength: 20 }),
  location: locationGen,
  contactPreferences: contactPreferencesGen
})

// Skill generator
const skillGen = fc.record({
  name: fc.constantFrom('Agricultural Harvesting', 'Manual Labor', 'Textile Weaving', 'Food Processing'),
  category: fc.constantFrom('Agriculture', 'Manufacturing', 'Services'),
  confidence: fc.float({ min: 0.5, max: 1.0 })
})

// Form schema generator
const formSchemaGen = fc.record({
  fields: fc.array(formFieldGen, { minLength: 1, maxLength: 20 }),
  requiredFields: fc.array(fc.string())
})

// Conversational text generator (for skill extraction)
const conversationalTextGen = fc.constantFrom(
  'I worked in paddy fields for 5 years',
  'I used to weave sarees in my village',
  'I helped my family with farming and harvesting',
  'I worked in a garment factory making clothes'
)
```

### Integration Testing

**API Integration Tests**
- Test complete workflows end-to-end
- Use test doubles for external services (Bhashini, Bedrock)
- Verify data flow through all layers
- Test error propagation and handling

**External Service Integration**
- Bhashini API: Test with sample audio files in Hindi and Tamil
- Amazon Bedrock: Test skill extraction with known examples
- Amazon OpenSearch: Test vector search with sample embeddings
- Amazon SNS: Test notification delivery with test phone numbers

### Performance Testing

**Load Testing**
- Simulate concurrent users creating profiles
- Test API Gateway and Lambda scaling
- Verify DynamoDB throughput handling
- Test S3 upload concurrency

**Stress Testing**
- Test system behavior under extreme load
- Verify graceful degradation
- Test recovery after overload

**Latency Testing**
- Measure end-to-end latency for key workflows
- Voice processing: target <10 seconds
- Skill extraction: target <5 seconds
- RAG recommendations: target <3 seconds
- Form filling: target <2 seconds

### Security Testing

**Authentication Testing**
- Test token expiration and refresh
- Verify unauthorized access prevention
- Test role-based access control

**Data Privacy Testing**
- Verify PII removal in admin views
- Test data encryption at rest and in transit
- Verify audit logging completeness

**Penetration Testing**
- Test for common vulnerabilities (OWASP Top 10)
- Test API security (injection, broken auth, etc.)
- Test data exposure risks

### Accessibility Testing

**Voice Interface Testing**
- Test with users of varying literacy levels
- Verify voice prompts are clear and understandable
- Test with background noise conditions

**Visual Interface Testing**
- Test icon clarity and recognizability
- Verify color contrast for visibility
- Test with users who have visual impairments

### User Acceptance Testing

**Field Testing**
- Test with actual rural women users
- Gather feedback on voice interaction quality
- Verify icon comprehension
- Test in real network conditions

**Usability Testing**
- Measure task completion rates
- Measure time to complete key workflows
- Gather qualitative feedback on user experience

### Continuous Testing

**CI/CD Pipeline**
- Run unit tests on every commit
- Run property tests on every pull request
- Run integration tests before deployment
- Run smoke tests after deployment

**Monitoring and Alerting**
- Monitor error rates in production
- Alert on property violations detected in logs
- Track key metrics (success rates, latencies)
- Implement canary deployments for gradual rollout

### Test Coverage Goals

- Unit test coverage: >80% of code
- Property test coverage: 100% of correctness properties
- Integration test coverage: All critical workflows
- API endpoint coverage: 100% of endpoints
- Error path coverage: All error handling code paths

