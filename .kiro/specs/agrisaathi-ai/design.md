# Design Document: AgriSaathi AI – Voice-First Farmer Assistance System

## 1. High-Level Architecture Overview

AgriSaathi AI follows a serverless, cloud-native architecture built on AWS services to ensure scalability, cost-efficiency, and low-latency access for rural users. The system comprises:

- **Frontend Layer**: Progressive Web App (PWA) built with React for offline-first capabilities
- **API Layer**: AWS API Gateway with Lambda functions for serverless compute
- **AI/ML Layer**: Amazon Bedrock (NLP), Transcribe (STT), Polly (TTS), and SageMaker (image classification)
- **Data Layer**: DynamoDB for structured data, S3 for image storage
- **Integration Layer**: External APIs for mandi prices and government schemes

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend (React PWA)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Voice Input  │  │ Image Upload │  │ Text Display │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└────────────────────────────┬────────────────────────────────┘
                             │ HTTPS
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                    AWS API Gateway                           │
└────────────────────────────┬────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Lambda:    │    │   Lambda:    │    │   Lambda:    │
│ Voice Query  │    │ Image Upload │    │ User Mgmt    │
└──────┬───────┘    └──────┬───────┘    └──────┬───────┘
       │                   │                   │
       ▼                   ▼                   ▼
┌─────────────────────────────────────────────────────────────┐
│                      AI/ML Services                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Bedrock  │  │Transcribe│  │  Polly   │  │SageMaker │   │
│  │  (NLP)   │  │  (STT)   │  │  (TTS)   │  │  (CV)    │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
       │                   │
       ▼                   ▼
┌──────────────┐    ┌──────────────┐
│  DynamoDB    │    │   S3 Bucket  │
│ (User Data,  │    │   (Images)   │
│  Queries)    │    │              │
└──────────────┘    └──────────────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────┐
│              External APIs (Mandi, Gov Schemes)              │
└─────────────────────────────────────────────────────────────┘
```

## 2. System Components and Responsibilities

### 2.1 Frontend (React PWA)

**Responsibilities:**
- Capture voice input via browser Web Speech API or microphone
- Display text responses and play audio responses
- Upload crop images for disease detection
- Provide offline-first experience with service workers
- Implement low-bandwidth optimizations (lazy loading, compression)
- Support responsive design for mobile and desktop

**Key Technologies:**
- React 18+ with hooks
- Service Workers for offline caching
- IndexedDB for local data persistence
- Axios for API communication
- Web Audio API for audio playback

### 2.2 API Gateway

**Responsibilities:**
- Route incoming requests to appropriate Lambda functions
- Handle authentication and authorization (API keys, JWT)
- Rate limiting and throttling
- Request/response transformation
- CORS configuration

**Endpoints:**
- `POST /voice/query` - Process voice-based queries
- `POST /image/upload` - Upload crop images for disease detection
- `GET /mandi/prices` - Fetch real-time mandi prices
- `GET /schemes` - Get government scheme recommendations
- `POST /user/register` - User registration
- `POST /user/login` - User authentication

### 2.3 Lambda Functions

#### Voice Query Handler
**Responsibilities:**
- Receive audio file or text query
- Invoke Amazon Transcribe for speech-to-text conversion
- Send text to Amazon Bedrock for NLP processing
- Determine intent (mandi prices, disease info, schemes)
- Fetch relevant data from DynamoDB or external APIs
- Generate response text
- Invoke Amazon Polly for text-to-speech conversion
- Return audio and text response

#### Image Upload Handler
**Responsibilities:**
- Receive crop image from frontend
- Validate image format and size
- Upload image to S3 bucket
- Invoke SageMaker endpoint for disease classification
- Retrieve disease information and treatment recommendations
- Store query in DynamoDB
- Return disease diagnosis and recommendations

#### User Management Handler
**Responsibilities:**
- Handle user registration and authentication
- Store user profiles in DynamoDB
- Manage user preferences (language, location)
- Track user query history

### 2.4 AI/ML Services

#### Amazon Transcribe
- Convert voice audio to text in regional languages (Hindi, Tamil, Telugu, etc.)
- Support for low-quality audio from rural areas

#### Amazon Bedrock
- Process natural language queries
- Intent classification (price inquiry, disease query, scheme eligibility)
- Entity extraction (crop name, location, disease symptoms)
- Generate contextual responses

#### Amazon Polly
- Convert text responses to natural-sounding speech
- Support for regional language voices
- Optimize audio format for low bandwidth (MP3, 32kbps)

#### Amazon SageMaker
- Host pre-trained crop disease detection model
- Real-time inference endpoint
- Support for common crop diseases (blight, rust, leaf spot, etc.)

### 2.5 Data Layer

#### DynamoDB Tables
- Store user profiles, query history, and cached responses
- Low-latency access for frequently requested data

#### S3 Buckets
- Store uploaded crop images
- Host static assets for PWA
- Store audio files temporarily

### 2.6 External Integrations

#### Mandi Price APIs
- Fetch real-time agricultural commodity prices
- Government data portals (data.gov.in, Agmarknet)

#### Government Scheme APIs
- Retrieve scheme eligibility criteria
- Provide application links and documentation

## 3. Data Flow Description

### 3.1 Voice Query Flow

1. User speaks query in regional language via PWA
2. Frontend captures audio and sends to API Gateway
3. API Gateway routes to Voice Query Lambda
4. Lambda invokes Transcribe to convert speech to text
5. Text sent to Bedrock for intent classification and entity extraction
6. Based on intent:
   - **Mandi Prices**: Query external mandi API or DynamoDB cache
   - **Disease Info**: Retrieve from knowledge base
   - **Schemes**: Query government scheme API with user profile
7. Generate response text
8. Invoke Polly to convert text to speech
9. Return both text and audio to frontend
10. Frontend plays audio and displays text
11. Store query and response in DynamoDB for analytics

### 3.2 Image Upload Flow

1. User captures/uploads crop image via PWA
2. Frontend compresses image and sends to API Gateway
3. API Gateway routes to Image Upload Lambda
4. Lambda uploads image to S3 bucket
5. Lambda invokes SageMaker endpoint with S3 image URL
6. SageMaker model classifies disease and returns confidence score
7. Lambda retrieves disease information and treatment from DynamoDB
8. Response sent back to frontend with diagnosis and recommendations
9. Store query metadata in DynamoDB

## 4. Sequence of Operations

### 4.1 Voice Query Sequence Diagram

```
User -> PWA: Speak query
PWA -> API Gateway: POST /voice/query (audio)
API Gateway -> Lambda: Invoke VoiceQueryHandler
Lambda -> Transcribe: Convert audio to text
Transcribe -> Lambda: Return text
Lambda -> Bedrock: Process NLP (intent + entities)
Bedrock -> Lambda: Return intent and entities
Lambda -> External API/DynamoDB: Fetch data
External API/DynamoDB -> Lambda: Return data
Lambda -> Bedrock: Generate response text
Bedrock -> Lambda: Return response text
Lambda -> Polly: Convert text to speech
Polly -> Lambda: Return audio file
Lambda -> DynamoDB: Store query log
Lambda -> API Gateway: Return response (text + audio)
API Gateway -> PWA: Response payload
PWA -> User: Play audio + display text
```

### 4.2 Image Upload Sequence Diagram

```
User -> PWA: Upload crop image
PWA -> API Gateway: POST /image/upload (image)
API Gateway -> Lambda: Invoke ImageUploadHandler
Lambda -> S3: Upload image
S3 -> Lambda: Return S3 URL
Lambda -> SageMaker: Invoke endpoint (S3 URL)
SageMaker -> Lambda: Return disease classification
Lambda -> DynamoDB: Fetch disease info
DynamoDB -> Lambda: Return treatment recommendations
Lambda -> DynamoDB: Store query metadata
Lambda -> API Gateway: Return diagnosis + recommendations
API Gateway -> PWA: Response payload
PWA -> User: Display diagnosis and treatment
```

## 5. Database Design

### 5.1 DynamoDB Tables

#### Users Table
```
Table: Users
Partition Key: userId (String)
Attributes:
- userId: String (UUID)
- phoneNumber: String
- name: String
- language: String (hi, ta, te, etc.)
- location: Object { state, district, village }
- registeredAt: Number (timestamp)
- lastLoginAt: Number (timestamp)
```

#### QueryHistory Table
```
Table: QueryHistory
Partition Key: userId (String)
Sort Key: timestamp (Number)
Attributes:
- queryId: String (UUID)
- userId: String
- timestamp: Number
- queryType: String (voice, image)
- queryText: String
- intent: String (mandi_price, disease, scheme)
- responseText: String
- audioUrl: String (S3 URL)
- imageUrl: String (S3 URL, if applicable)
- diseaseDetected: String (if applicable)
- confidence: Number (if applicable)
```

#### MandiPriceCache Table
```
Table: MandiPriceCache
Partition Key: location (String)
Sort Key: commodity (String)
Attributes:
- location: String (state-district)
- commodity: String
- price: Number
- unit: String (quintal, kg)
- lastUpdated: Number (timestamp)
- source: String (API source)
TTL: 24 hours
```

#### DiseaseKnowledge Table
```
Table: DiseaseKnowledge
Partition Key: diseaseId (String)
Attributes:
- diseaseId: String
- diseaseName: String
- cropType: String
- symptoms: List<String>
- causes: String
- treatment: String
- preventiveMeasures: List<String>
- imageExamples: List<String> (S3 URLs)
```

#### GovernmentSchemes Table
```
Table: GovernmentSchemes
Partition Key: schemeId (String)
Attributes:
- schemeId: String
- schemeName: String
- description: String
- eligibilityCriteria: Object
- benefits: String
- applicationLink: String
- state: String (or "national")
- lastUpdated: Number (timestamp)
```

## 6. API Design Overview

### 6.1 Voice Query API

**Endpoint:** `POST /voice/query`

**Request:**
```json
{
  "userId": "string",
  "audio": "base64-encoded-audio",
  "language": "hi",
  "format": "wav"
}
```

**Response:**
```json
{
  "queryId": "string",
  "queryText": "string",
  "intent": "mandi_price",
  "responseText": "string",
  "audioUrl": "string",
  "data": {
    "commodity": "wheat",
    "price": 2100,
    "unit": "quintal",
    "location": "Delhi"
  }
}
```

### 6.2 Image Upload API

**Endpoint:** `POST /image/upload`

**Request:**
```json
{
  "userId": "string",
  "image": "base64-encoded-image",
  "cropType": "wheat"
}
```

**Response:**
```json
{
  "queryId": "string",
  "imageUrl": "string",
  "disease": "Leaf Rust",
  "confidence": 0.92,
  "symptoms": ["Yellow-orange pustules", "Leaf discoloration"],
  "treatment": "Apply fungicide...",
  "preventiveMeasures": ["Crop rotation", "Resistant varieties"]
}
```

### 6.3 Mandi Prices API

**Endpoint:** `GET /mandi/prices?location={state-district}&commodity={crop}`

**Response:**
```json
{
  "location": "Punjab-Ludhiana",
  "commodity": "wheat",
  "price": 2150,
  "unit": "quintal",
  "lastUpdated": "2026-02-13T10:30:00Z"
}
```

### 6.4 Government Schemes API

**Endpoint:** `GET /schemes?userId={userId}`

**Response:**
```json
{
  "schemes": [
    {
      "schemeId": "string",
      "schemeName": "PM-KISAN",
      "description": "Direct income support...",
      "eligible": true,
      "benefits": "₹6000 per year",
      "applicationLink": "https://..."
    }
  ]
}
```

## 7. Security Considerations

### 7.1 Authentication & Authorization
- JWT-based authentication for API requests
- API Gateway with API keys for rate limiting
- User phone number verification via OTP
- Role-based access control (RBAC) for admin functions

### 7.2 Data Protection
- Encryption at rest for DynamoDB and S3 (AWS KMS)
- Encryption in transit (TLS 1.3)
- PII data anonymization in logs
- Secure storage of user credentials (hashed passwords)

### 7.3 Input Validation
- Validate audio file format and size limits
- Image format validation (JPEG, PNG) and size limits (max 5MB)
- Sanitize text inputs to prevent injection attacks
- Rate limiting on API endpoints to prevent abuse

### 7.4 Compliance
- GDPR-compliant data handling (user consent, data deletion)
- Compliance with Indian data protection regulations
- Audit logging for all data access

## 8. Scalability Considerations

### 8.1 Serverless Architecture
- Auto-scaling Lambda functions based on request volume
- DynamoDB on-demand capacity mode for unpredictable traffic
- CloudFront CDN for static asset delivery

### 8.2 Caching Strategy
- API Gateway caching for frequently requested data
- DynamoDB caching for mandi prices (24-hour TTL)
- Browser caching for PWA assets
- CloudFront edge caching for audio responses

### 8.3 Asynchronous Processing
- SQS queues for batch image processing
- EventBridge for scheduled tasks (price updates)
- Step Functions for complex workflows

### 8.4 Performance Optimization
- Lambda function warm-up to reduce cold starts
- Provisioned concurrency for critical functions
- Image compression before upload
- Audio compression (32kbps MP3) for low bandwidth

## 9. Deployment Strategy

### 9.1 Infrastructure as Code
- AWS CDK or Terraform for infrastructure provisioning
- Separate environments: dev, staging, production
- Version-controlled infrastructure code

### 9.2 CI/CD Pipeline
- GitHub Actions or AWS CodePipeline
- Automated testing (unit, integration, e2e)
- Automated deployment to Lambda and S3
- Blue-green deployment for zero-downtime updates

### 9.3 Monitoring & Logging
- CloudWatch for Lambda logs and metrics
- X-Ray for distributed tracing
- Custom dashboards for key metrics (latency, error rates)
- Alarms for critical failures

### 9.4 Disaster Recovery
- Multi-region DynamoDB replication
- S3 cross-region replication for images
- Automated backups with point-in-time recovery
- Documented rollback procedures

## 10. Technology Stack Summary

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Service Workers, IndexedDB |
| API Gateway | AWS API Gateway |
| Compute | AWS Lambda (Python 3.11) |
| NLP | Amazon Bedrock |
| Speech-to-Text | Amazon Transcribe |
| Text-to-Speech | Amazon Polly |
| Image Classification | Amazon SageMaker |
| Database | Amazon DynamoDB |
| Storage | Amazon S3 |
| CDN | Amazon CloudFront |
| Monitoring | CloudWatch, X-Ray |
| IaC | AWS CDK / Terraform |
| CI/CD | GitHub Actions / CodePipeline |

## 11. Development Phases

### Phase 1: MVP (Hackathon Scope)
- Voice query with Hindi support
- Basic crop disease detection (5-10 common diseases)
- Mandi price integration for 3-5 major crops
- Simple user registration

### Phase 2: Enhancement
- Multi-language support (Tamil, Telugu, Marathi)
- Expanded disease database (50+ diseases)
- Government scheme recommendations
- Offline mode with sync

### Phase 3: Scale
- Advanced analytics and insights
- Personalized recommendations
- Community features (farmer forums)
- Integration with IoT sensors

---

**Document Version:** 1.0  
**Last Updated:** February 13, 2026  
**Status:** Draft for Hackathon Submission
