# Requirements Document: Her Samarth AI

## Introduction

Her Samarth AI is a voice-first livelihood application designed to empower low-literacy women in rural India by connecting them with employment opportunities and government schemes. The system consists of two components: a mobile application for beneficiaries and a web portal for administrators (government officials and NGOs). The application leverages AI technologies to extract skills from conversational voice inputs, recommend upskilling pathways, and simplify complex form-filling processes.

## Glossary

- **Beneficiary_App**: The React Native mobile application used by rural women to create profiles and find work
- **Admin_Portal**: The React.js web application used by government officials and NGOs to view labor insights
- **Bhashini_Service**: The AI for Bharat API service providing Automatic Speech Recognition (ASR) and translation
- **Bedrock_Service**: Amazon Bedrock service providing foundation models (Claude 3 Sonnet) for AI processing
- **Knowledge_Base**: Amazon OpenSearch vector database containing government scheme PDFs and job information
- **Voice_Profile**: User profile created through voice inputs in Hindi or Tamil
- **Skill_Extraction**: AI process that identifies structured skills from conversational voice descriptions
- **RAG_Workflow**: Retrieval Augmented Generation workflow for matching skills to opportunities
- **Agentic_Form_Filler**: AI agent that automatically populates application forms using user profile data
- **Sync_Queue**: Local storage mechanism for offline data that syncs when connectivity is restored
- **Skill_Heatmap**: Visual representation of skill distribution across geographic districts
- **Outreach_System**: Notification system that matches jobs to users and sends alerts via WhatsApp/SMS

## Requirements

### Requirement 1: Voice Profile Creation

**User Story:** As a low-literacy rural woman, I want to create my profile by speaking in my native language, so that I can access employment opportunities without needing to read or write.

#### Acceptance Criteria

1. WHEN a user speaks in Hindi or Tamil, THE Beneficiary_App SHALL record the audio and store it locally
2. WHEN network connectivity is available, THE Beneficiary_App SHALL send the audio file to Bhashini_Service for processing
3. WHEN Bhashini_Service receives audio, THE Bhashini_Service SHALL convert speech to text in the original language
4. WHEN speech-to-text conversion completes, THE Bhashini_Service SHALL translate the text to English
5. WHEN the user is offline, THE Beneficiary_App SHALL queue voice recordings in Sync_Queue for later transmission
6. WHEN connectivity is restored, THE Beneficiary_App SHALL automatically sync queued voice recordings with the backend
7. THE Beneficiary_App SHALL provide visual feedback (icons/animations) during recording without requiring text comprehension
8. WHEN voice processing fails, THE Beneficiary_App SHALL allow the user to re-record their response

### Requirement 2: AI-Powered Skill Extraction

**User Story:** As a rural woman describing my work experience conversationally, I want the system to identify my professional skills, so that I can be matched with appropriate job opportunities.

#### Acceptance Criteria

1. WHEN translated English text is received, THE Bedrock_Service SHALL analyze the conversational content using Claude 3 Sonnet
2. WHEN analyzing conversational text, THE Bedrock_Service SHALL extract structured skill categories from informal descriptions
3. WHEN a user says "I worked in paddy fields", THE Bedrock_Service SHALL identify skills such as "Agricultural Harvesting" and "Manual Labor"
4. WHEN skill extraction completes, THE Bedrock_Service SHALL generate a structured JSON resume format containing identified skills
5. THE Bedrock_Service SHALL handle ambiguous or incomplete descriptions by inferring likely skills based on context
6. WHEN multiple voice inputs are provided, THE Bedrock_Service SHALL merge and deduplicate extracted skills into a unified profile
7. THE Bedrock_Service SHALL store the structured profile in DynamoDB with user identification

### Requirement 3: Gap Analysis and Upskilling Recommendations

**User Story:** As a user with limited skills, I want to receive recommendations for training programs, so that I can qualify for higher-paying jobs.

#### Acceptance Criteria

1. WHEN a user profile is created, THE RAG_Workflow SHALL query Knowledge_Base with the user's current skills
2. WHEN querying Knowledge_Base, THE RAG_Workflow SHALL perform vector similarity search against government scheme documents
3. WHEN skill gaps are identified, THE RAG_Workflow SHALL recommend relevant upskilling pathways from schemes like PM Vishwakarma
4. WHEN high-paying job opportunities require skills the user lacks, THE RAG_Workflow SHALL prioritize training recommendations that bridge those gaps
5. THE RAG_Workflow SHALL return recommendations in English for backend processing
6. WHEN recommendations are generated, THE Beneficiary_App SHALL translate recommendations to the user's preferred language
7. THE Beneficiary_App SHALL present recommendations using icons and minimal text for low-literacy comprehension

### Requirement 4: Agentic Form Filling

**User Story:** As a user applying for jobs or government schemes, I want the system to automatically fill complex forms, so that I don't struggle with lengthy applications.

#### Acceptance Criteria

1. WHEN a user selects a job or scheme application, THE Agentic_Form_Filler SHALL retrieve the user's profile data from DynamoDB
2. WHEN form fields are identified, THE Agentic_Form_Filler SHALL map profile data to corresponding form fields intelligently
3. WHEN profile data is incomplete for required fields, THE Agentic_Form_Filler SHALL prompt the user via voice to provide missing information
4. WHEN all required fields are populated, THE Agentic_Form_Filler SHALL present the completed form for user confirmation
5. THE Agentic_Form_Filler SHALL handle various form formats and field types (text, date, dropdown, checkbox)
6. WHEN form submission is successful, THE Agentic_Form_Filler SHALL store the submission record in DynamoDB
7. THE Beneficiary_App SHALL provide voice confirmation of successful form submission in the user's language

### Requirement 5: Offline-First Mobile Architecture

**User Story:** As a user in a rural area with poor connectivity, I want to use the app offline, so that network issues don't prevent me from accessing the service.

#### Acceptance Criteria

1. WHEN the Beneficiary_App launches without network connectivity, THE Beneficiary_App SHALL allow users to record voice inputs locally
2. WHEN data is created offline, THE Beneficiary_App SHALL store it in Sync_Queue with timestamps
3. WHEN network connectivity is detected, THE Beneficiary_App SHALL automatically sync queued data to the backend
4. WHEN syncing fails, THE Beneficiary_App SHALL retry with exponential backoff until successful
5. THE Beneficiary_App SHALL cache previously loaded job listings and recommendations for offline viewing
6. WHEN connectivity is intermittent, THE Beneficiary_App SHALL gracefully handle partial data transfers and resume interrupted uploads
7. THE Beneficiary_App SHALL display clear visual indicators (icons) showing online/offline status without requiring text reading

### Requirement 6: Labor Market Dashboard

**User Story:** As a government official, I want to view aggregated labor market data, so that I can make informed policy decisions about workforce development.

#### Acceptance Criteria

1. WHEN an administrator accesses the Admin_Portal, THE Admin_Portal SHALL display anonymized aggregated labor statistics
2. WHEN displaying user data, THE Admin_Portal SHALL ensure no personally identifiable information is visible
3. WHEN viewing geographic data, THE Admin_Portal SHALL present Skill_Heatmap visualizations showing skill distribution by district
4. WHEN filtering by time period, THE Admin_Portal SHALL update visualizations to reflect the selected date range
5. THE Admin_Portal SHALL display labor market trends including skill demand, supply gaps, and employment rates
6. WHEN exporting data, THE Admin_Portal SHALL generate reports in CSV or PDF format with anonymized data only
7. THE Admin_Portal SHALL require authentication and authorization before displaying any dashboard data

### Requirement 7: Job Matching and Outreach

**User Story:** As a government official, I want to match available jobs with qualified users and notify them, so that employment opportunities reach the right candidates.

#### Acceptance Criteria

1. WHEN a new job is posted, THE Outreach_System SHALL query DynamoDB for users with matching skills
2. WHEN matching users are identified, THE Outreach_System SHALL rank them by skill relevance and availability
3. WHEN sending notifications, THE Outreach_System SHALL trigger Amazon SNS to deliver messages via WhatsApp and SMS
4. WHEN composing notifications, THE Outreach_System SHALL translate job details to the user's preferred language (Hindi or Tamil)
5. WHEN a notification is sent, THE Outreach_System SHALL log delivery status and track user engagement
6. WHEN users respond to notifications, THE Outreach_System SHALL record their interest and update job application status
7. THE Outreach_System SHALL respect user notification preferences and frequency limits to avoid spam

### Requirement 8: Serverless Backend Architecture

**User Story:** As a system administrator, I want the backend to scale automatically and minimize idle costs, so that the system remains cost-effective while handling variable load.

#### Acceptance Criteria

1. THE system SHALL use AWS Lambda functions for all compute operations
2. THE system SHALL use Amazon API Gateway to expose RESTful APIs for mobile and web clients
3. THE system SHALL store user profiles and application data in Amazon DynamoDB
4. THE system SHALL store voice audio files in Amazon S3 with lifecycle policies for cost optimization
5. THE system SHALL store government scheme PDFs in Amazon S3 for Knowledge_Base ingestion
6. THE system SHALL use Amazon OpenSearch for vector similarity search in RAG_Workflow
7. THE system SHALL implement proper IAM roles and policies to secure access between AWS services
8. WHEN Lambda functions are idle, THE system SHALL incur no compute costs
9. WHEN API requests spike, THE system SHALL automatically scale Lambda concurrency to handle load

### Requirement 9: Multi-Language Support

**User Story:** As a user speaking Hindi or Tamil, I want to interact with the app in my native language, so that I can use the service comfortably.

#### Acceptance Criteria

1. THE Beneficiary_App SHALL support Hindi and Tamil as input languages for voice recording
2. WHEN a user selects their preferred language, THE Beneficiary_App SHALL persist this preference in local storage
3. WHEN displaying text content, THE Beneficiary_App SHALL show content in the user's preferred language
4. WHEN voice responses are provided by the system, THE Beneficiary_App SHALL use text-to-speech in the user's language
5. THE Admin_Portal SHALL display all content in English for government officials
6. WHEN translating between languages, THE system SHALL maintain semantic accuracy of skill descriptions and job details
7. THE Beneficiary_App SHALL use culturally appropriate icons and visual metaphors that transcend language barriers

### Requirement 10: Low-Literacy User Interface Design

**User Story:** As a low-literacy user, I want the app interface to use icons and minimal text, so that I can navigate the app without reading ability.

#### Acceptance Criteria

1. THE Beneficiary_App SHALL use large, clear icons for all primary navigation actions
2. THE Beneficiary_App SHALL minimize text labels and use visual indicators for status and feedback
3. WHEN displaying lists or options, THE Beneficiary_App SHALL use pictorial representations alongside minimal text
4. THE Beneficiary_App SHALL provide audio instructions and confirmations for all major actions
5. THE Beneficiary_App SHALL use color coding and visual patterns to indicate different types of content (jobs, training, applications)
6. WHEN errors occur, THE Beneficiary_App SHALL communicate issues through voice messages and simple visual alerts
7. THE Beneficiary_App SHALL maintain consistent icon meanings throughout the application to build user familiarity

### Requirement 11: Data Privacy and Security

**User Story:** As a user sharing personal information, I want my data to be protected and anonymized when shared with administrators, so that my privacy is maintained.

#### Acceptance Criteria

1. THE system SHALL encrypt all voice recordings and profile data at rest in S3 and DynamoDB
2. THE system SHALL encrypt all data in transit using TLS 1.2 or higher
3. WHEN displaying data in Admin_Portal, THE system SHALL remove all personally identifiable information including names, phone numbers, and addresses
4. THE system SHALL implement role-based access control (RBAC) for Admin_Portal users
5. WHEN storing user consent, THE system SHALL record explicit permission for data usage and sharing
6. THE system SHALL comply with Indian data protection regulations and guidelines
7. WHEN users request data deletion, THE system SHALL permanently remove their profile and associated data within 30 days
8. THE system SHALL log all access to user data for audit purposes

### Requirement 12: Knowledge Base Management

**User Story:** As a system administrator, I want to upload and manage government scheme documents, so that the RAG system can provide accurate recommendations.

#### Acceptance Criteria

1. THE Admin_Portal SHALL provide an interface for uploading PDF documents of government schemes
2. WHEN a PDF is uploaded, THE system SHALL store it in Amazon S3 and trigger ingestion into Knowledge_Base
3. WHEN ingesting documents, THE Knowledge_Base SHALL extract text content and generate vector embeddings
4. THE Knowledge_Base SHALL index document embeddings in Amazon OpenSearch for similarity search
5. WHEN documents are updated, THE system SHALL re-process and update the corresponding embeddings
6. THE Admin_Portal SHALL allow administrators to view, search, and delete documents from Knowledge_Base
7. WHEN querying Knowledge_Base, THE RAG_Workflow SHALL retrieve the most relevant document sections based on vector similarity

### Requirement 13: Voice Audio Storage and Management

**User Story:** As a system operator, I want voice recordings to be stored efficiently with appropriate lifecycle policies, so that storage costs remain manageable.

#### Acceptance Criteria

1. WHEN voice recordings are uploaded, THE system SHALL store them in Amazon S3 with unique identifiers
2. THE system SHALL implement S3 lifecycle policies to transition old recordings to cheaper storage tiers after 90 days
3. THE system SHALL delete voice recordings older than 365 days unless flagged for retention
4. WHEN voice recordings are processed, THE system SHALL store the extracted text alongside the audio file reference
5. THE system SHALL compress audio files before upload to minimize bandwidth usage
6. WHEN storage quotas are approached, THE system SHALL alert administrators via Amazon SNS
7. THE system SHALL maintain metadata about each recording including language, duration, and processing status

### Requirement 14: API Integration with Bhashini

**User Story:** As a developer, I want seamless integration with Bhashini APIs, so that voice processing works reliably across supported languages.

#### Acceptance Criteria

1. THE system SHALL authenticate with Bhashini_Service using API keys stored in AWS Secrets Manager
2. WHEN calling Bhashini ASR API, THE system SHALL specify the source language (Hindi or Tamil)
3. WHEN calling Bhashini translation API, THE system SHALL request translation from source language to English
4. WHEN Bhashini_Service returns errors, THE system SHALL implement retry logic with exponential backoff
5. THE system SHALL handle Bhashini API rate limits gracefully by queuing requests when limits are reached
6. WHEN Bhashini_Service is unavailable, THE system SHALL log errors and notify administrators
7. THE system SHALL monitor Bhashini API response times and success rates for performance tracking

### Requirement 15: Amazon Bedrock Agent Configuration

**User Story:** As a developer, I want to configure Amazon Bedrock Agents for form filling, so that the agentic workflow operates correctly.

#### Acceptance Criteria

1. THE system SHALL create an Amazon Bedrock Agent with access to user profile data in DynamoDB
2. THE Bedrock Agent SHALL be configured with action groups for form field mapping and data retrieval
3. WHEN the agent needs user data, THE Bedrock Agent SHALL query DynamoDB using provided Lambda functions
4. THE Bedrock Agent SHALL use Claude 3 Sonnet as the foundation model for reasoning about form fields
5. WHEN the agent encounters ambiguous form fields, THE Bedrock Agent SHALL use context to make intelligent mapping decisions
6. THE system SHALL configure the agent with appropriate IAM permissions to access required AWS services
7. WHEN agent invocations fail, THE system SHALL log detailed error information for debugging
