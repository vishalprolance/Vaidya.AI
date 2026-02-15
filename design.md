# Design Document: Vaidya.AI

## Overview

Vaidya.AI is a multimodal medical triage system consisting of three main layers:

1. **Mobile Application Layer** (Flutter/Dart): Offline-first mobile app for Android/iOS with voice, image, and text input capabilities
2. **Backend API Layer** (Python FastAPI): Dockerized REST API orchestrating AI services, data persistence, and business logic
3. **AWS Infrastructure Layer**: Serverless components including Bedrock (AI), Transcribe (STT), Polly (TTS), DynamoDB (data), and S3 (media storage)

The system follows a request-response pattern for triage assessments, with special handling for streaming voice interactions. All PII is stripped before AI processing, and results are classified into Red/Amber/Green urgency levels following WHO triage guidelines.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Mobile Layer"
        PA[Patient App - Flutter]
        DD[Doctor Dashboard - Flutter Web]
    end
    
    subgraph "API Layer - FastAPI"
        API[FastAPI Backend]
        PII[PII Redaction Service]
        TRIAGE[Triage Orchestrator]
    end
    
    subgraph "AWS Services"
        BEDROCK[AWS Bedrock - Claude 3.5]
        TRANSCRIBE[Amazon Transcribe]
        POLLY[Amazon Polly]
        TEXTRACT[Amazon Textract]
        DYNAMO[(DynamoDB)]
        S3[(S3 Storage)]
    end
    
    PA -->|REST API| API
    DD -->|REST API| API
    API --> PII
    PII --> TRIAGE
    TRIAGE --> BEDROCK
    TRIAGE --> TRANSCRIBE
    TRIAGE --> POLLY
    TRIAGE --> TEXTRACT
    API --> DYNAMO
    API --> S3
```

### Data Flow - Voice Triage

```mermaid
sequenceDiagram
    participant Patient
    participant App
    participant API
    participant S3
    participant Transcribe
    participant Bedrock
    participant Polly
    
    Patient->>App: Press & Hold PTT Button
    Patient->>App: Speak Symptoms
    Patient->>App: Release PTT Button
    App->>API: POST /voice-chat (audio file)
    API->>S3: Store audio file
    API->>Transcribe: Transcribe audio (Hindi/English)
    Transcribe-->>API: Transcribed text
    API->>API: Redact PII
    API->>Bedrock: Analyze symptoms + classify
    Bedrock-->>API: Triage result (Red/Amber/Green) + Summary
    API->>Polly: Convert response to speech
    Polly-->>API: Audio response
    API->>S3: Store response audio
    API-->>App: Triage result + audio URL
    App->>Patient: Play audio response
    App->>Patient: Display visual triage result
```

### Data Flow - Image Analysis

```mermaid
sequenceDiagram
    participant Patient
    participant App
    participant API
    participant S3
    participant Textract
    participant Bedrock
    
    Patient->>App: Capture/Upload medical report photo
    App->>API: POST /analyze-report (image)
    API->>S3: Store image
    API->>Textract: Extract text from image
    Textract-->>API: Extracted text (medicines, dosages)
    API->>API: Redact PII from extracted text
    API->>Bedrock: Analyze medicines + check conflicts
    Bedrock-->>API: Medicine analysis + warnings
    API-->>App: Analysis result
    App->>Patient: Display extracted info + warnings
```

## Components and Interfaces

### 1. Mobile Application (Flutter)

#### 1.1 Patient App Module

**Responsibilities:**
- Capture voice, image, and text inputs
- Manage offline queue for pending requests
- Display triage results with color-coded urgency
- Play audio responses
- Cache previous results for offline viewing

**Key Classes:**

```dart
class TriageInputScreen {
  VoiceRecorder voiceRecorder;
  ImagePicker imagePicker;
  TextInputController textController;
  
  Future<void> recordVoice();
  Future<void> captureImage();
  Future<void> submitText();
  Future<TriageResult> submitToBackend();
}

class TriageResultScreen {
  TriageResult result;
  AudioPlayer audioPlayer;
  
  void displayUrgencyLevel();
  void displaySummary();
  void playAudioResponse();
}

class OfflineQueueManager {
  LocalDatabase db;
  
  Future<void> queueRequest(TriageRequest request);
  Future<void> syncWhenOnline();
  bool isOnline();
}
```

#### 1.2 Doctor Dashboard Module

**Responsibilities:**
- Display patient triage history
- Show SBAR-formatted summaries
- Filter and search patient records

**Key Classes:**

```dart
class DoctorDashboard {
  PatientListView patientList;
  PatientDetailView patientDetail;
  
  Future<List<Patient>> fetchPatients();
  Future<PatientHistory> fetchPatientHistory(String patientId);
}

class SBARSummaryView {
  SBARData sbarData;
  
  void displaySituation();
  void displayBackground();
  void displayAssessment();
  void displayRecommendation();
}
```

### 2. Backend API (Python FastAPI)

#### 2.1 API Endpoints

**POST /triage**
```python
class TriageRequest(BaseModel):
    session_id: Optional[str]
    text_input: Optional[str]
    image_url: Optional[str]
    audio_url: Optional[str]
    patient_id: str
    language: str  # "en" or "hi"

class TriageResponse(BaseModel):
    session_id: str
    urgency_level: str  # "RED", "AMBER", "GREEN"
    confidence_score: float
    summary: str
    sbar_summary: SBARSummary
    recommendations: List[str]
    audio_response_url: Optional[str]
    timestamp: datetime
```

**POST /voice-chat**
```python
class VoiceChatRequest(BaseModel):
    audio_file: UploadFile
    patient_id: str
    language: str

class VoiceChatResponse(BaseModel):
    session_id: str
    transcribed_text: str
    triage_result: TriageResponse
    audio_response_url: str
```

**POST /analyze-report**
```python
class ReportAnalysisRequest(BaseModel):
    image_file: UploadFile
    patient_id: str

class ReportAnalysisResponse(BaseModel):
    extracted_text: str
    medicines: List[Medicine]
    drug_interactions: List[DrugInteraction]
    warnings: List[str]
```

#### 2.2 Core Services

**PIIRedactionService**
```python
class PIIRedactionService:
    def __init__(self):
        self.patterns = self._load_pii_patterns()
    
    def redact_text(self, text: str) -> str:
        """Remove names, phone numbers, addresses, IDs"""
        pass
    
    def redact_from_image_text(self, text: str) -> str:
        """Redact PII from OCR extracted text"""
        pass
    
    def _load_pii_patterns(self) -> Dict[str, Pattern]:
        """Load regex patterns for Indian PII (Aadhaar, phone, etc.)"""
        pass
```

**TriageOrchestrator**
```python
class TriageOrchestrator:
    def __init__(self, bedrock_client, pii_service):
        self.bedrock = bedrock_client
        self.pii_service = pii_service
        self.prompt_template = self._load_triage_prompt()
    
    async def analyze_symptoms(
        self, 
        symptoms: str, 
        medical_history: Optional[str],
        medicines: Optional[List[str]]
    ) -> TriageResult:
        """Main triage logic using Bedrock"""
        pass
    
    def _classify_urgency(self, bedrock_response: dict) -> str:
        """Extract RED/AMBER/GREEN from AI response"""
        pass
    
    def _generate_sbar(self, symptoms: str, analysis: dict) -> SBARSummary:
        """Generate SBAR format summary"""
        pass
```

**VoiceService**
```python
class VoiceService:
    def __init__(self, transcribe_client, polly_client, s3_client):
        self.transcribe = transcribe_client
        self.polly = polly_client
        self.s3 = s3_client
    
    async def transcribe_audio(
        self, 
        audio_file: bytes, 
        language: str
    ) -> str:
        """Convert speech to text using Amazon Transcribe"""
        pass
    
    async def synthesize_speech(
        self, 
        text: str, 
        language: str
    ) -> str:
        """Convert text to speech using Amazon Polly, return S3 URL"""
        pass
```

**VisionService**
```python
class VisionService:
    def __init__(self, textract_client, bedrock_client):
        self.textract = textract_client
        self.bedrock = bedrock_client
    
    async def extract_text_from_image(self, image_bytes: bytes) -> str:
        """Extract text using Textract"""
        pass
    
    async def analyze_medical_document(
        self, 
        image_bytes: bytes
    ) -> MedicalDocumentAnalysis:
        """Use Bedrock Vision to analyze medical images"""
        pass
    
    def _parse_medicines(self, extracted_text: str) -> List[Medicine]:
        """Parse medicine names and dosages from text"""
        pass
```

#### 2.3 Data Access Layer

**TriageSessionRepository**
```python
class TriageSessionRepository:
    def __init__(self, dynamodb_client):
        self.table_name = "triage_sessions"
        self.dynamodb = dynamodb_client
    
    async def create_session(self, session: TriageSession) -> str:
        """Create new triage session"""
        pass
    
    async def get_session(self, session_id: str) -> TriageSession:
        """Retrieve session by ID"""
        pass
    
    async def get_patient_history(
        self, 
        patient_id: str, 
        limit: int = 10
    ) -> List[TriageSession]:
        """Get patient's triage history"""
        pass
    
    async def update_session(
        self, 
        session_id: str, 
        updates: dict
    ) -> None:
        """Update existing session"""
        pass
```

**MediaStorageService**
```python
class MediaStorageService:
    def __init__(self, s3_client):
        self.bucket_name = "vaidya-ai-media"
        self.s3 = s3_client
    
    async def upload_audio(
        self, 
        audio_bytes: bytes, 
        session_id: str
    ) -> str:
        """Upload audio to S3, return URL"""
        pass
    
    async def upload_image(
        self, 
        image_bytes: bytes, 
        session_id: str
    ) -> str:
        """Upload image to S3, return URL"""
        pass
    
    async def get_presigned_url(self, object_key: str) -> str:
        """Generate presigned URL for secure access"""
        pass
```

### 3. AWS Integration Layer

#### 3.1 Bedrock Client Wrapper

```python
class BedrockTriageClient:
    def __init__(self):
        self.client = boto3.client('bedrock-runtime')
        self.model_id = "anthropic.claude-3-5-sonnet-20241022-v2:0"
    
    async def invoke_triage_analysis(
        self, 
        symptoms: str, 
        context: dict
    ) -> dict:
        """Invoke Claude for triage analysis"""
        prompt = self._build_triage_prompt(symptoms, context)
        response = self.client.invoke_model(
            modelId=self.model_id,
            body=json.dumps({
                "anthropic_version": "bedrock-2023-05-31",
                "max_tokens": 2000,
                "messages": [{
                    "role": "user",
                    "content": prompt
                }]
            })
        )
        return json.loads(response['body'].read())
    
    def _build_triage_prompt(self, symptoms: str, context: dict) -> str:
        """Build WHO guideline-based triage prompt"""
        return f"""You are a medical triage AI assistant following WHO triage guidelines.

Patient Symptoms: {symptoms}

Medical Context: {json.dumps(context)}

Classify the urgency as RED (Emergency), AMBER (Doctor Visit), or GREEN (Home Care).

Provide:
1. Urgency Level (RED/AMBER/GREEN)
2. Confidence Score (0-1)
3. Clinical Summary
4. SBAR Format:
   - Situation: Chief complaint
   - Background: Relevant history
   - Assessment: Your analysis
   - Recommendation: Suggested action
5. Specific recommendations

Respond in JSON format."""
```

## Data Models

### DynamoDB Schema

**Table: triage_sessions**
```python
class TriageSession:
    session_id: str  # Partition Key (UUID)
    patient_id: str  # Sort Key (pseudonymized)
    timestamp: int  # Unix timestamp
    
    # Input data
    text_input: Optional[str]
    audio_url: Optional[str]
    image_urls: Optional[List[str]]
    transcribed_text: Optional[str]
    extracted_document_text: Optional[str]
    
    # Analysis results
    urgency_level: str  # RED, AMBER, GREEN
    confidence_score: float
    summary: str
    sbar_situation: str
    sbar_background: str
    sbar_assessment: str
    sbar_recommendation: str
    recommendations: List[str]
    
    # Response data
    audio_response_url: Optional[str]
    
    # Metadata
    language: str
    input_types: List[str]  # ["voice", "text", "image"]
    processing_time_ms: int
    
    # GSI for patient history queries
    gsi_patient_timestamp: str  # patient_id#timestamp
```

**Table: patients** (Optional - for future enhancements)
```python
class Patient:
    patient_id: str  # Partition Key (pseudonymized)
    created_at: int
    last_triage_at: int
    total_sessions: int
    language_preference: str
```

### Application Models

**Medicine**
```python
class Medicine(BaseModel):
    name: str
    dosage: Optional[str]
    frequency: Optional[str]
    extracted_from: str  # "prescription", "patient_report"
```

**DrugInteraction**
```python
class DrugInteraction(BaseModel):
    medicine_a: str
    medicine_b: str
    severity: str  # "MINOR", "MODERATE", "SEVERE"
    description: str
```

**SBARSummary**
```python
class SBARSummary(BaseModel):
    situation: str  # Chief complaint
    background: str  # Relevant medical history
    assessment: str  # AI analysis of condition
    recommendation: str  # Suggested action
```

**TriageResult**
```python
class TriageResult(BaseModel):
    urgency_level: str  # RED, AMBER, GREEN
    confidence_score: float
    summary: str
    sbar: SBARSummary
    recommendations: List[str]
    warning_signs: Optional[List[str]]  # For RED cases
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property Reflection

After analyzing all acceptance criteria, I've identified several areas where properties can be consolidated:

**Consolidations:**
1. Properties 6.1 and 6.4 (PII redaction) can be combined into a single comprehensive PII redaction property
2. Properties 6.2 and 6.3 (S3 encryption) can be combined into a single media encryption property
3. Properties 11.2 and 11.3 (S3 storage with unique IDs) can be combined into a single media storage property
4. Properties 4.2, 4.3, and 4.4 (classification-specific recommendations) can be combined into a single property that validates recommendations exist for all classification types
5. Properties 10.1, 10.2, and 10.3 (API endpoint contracts) can be combined into a single API contract property
6. Properties 7.1, 7.2, 7.3, 7.4 (offline functionality) can be consolidated into fewer properties about offline queue management

**Unique Value Properties:**
Each remaining property provides distinct validation:
- Input validation properties (text, audio, image)
- Triage classification properties
- SBAR generation properties
- Session management properties
- Security and privacy properties
- API contract properties

### Correctness Properties

#### Property 1: Voice Recording Lifecycle
*For any* push-to-talk button press and release sequence, the audio recording should start when pressed and stop when released, producing a valid audio file.
**Validates: Requirements 1.1**

#### Property 2: Audio Transcription Completeness
*For any* valid audio file in Hindi or English, transcription should produce non-empty text output.
**Validates: Requirements 1.2**

#### Property 3: Triage Processing Universality
*For any* symptom input (text, transcribed audio, or extracted image text), the Triage Engine should produce a triage assessment with urgency classification.
**Validates: Requirements 1.3, 3.3**

#### Property 4: Text-to-Speech Generation
*For any* triage response text, the system should generate a corresponding audio file accessible via URL.
**Validates: Requirements 1.4**

#### Property 5: Multimodal Input Transmission
*For any* valid input (text, audio file, or image), the Patient App should successfully transmit it to the Backend API.
**Validates: Requirements 2.1, 3.2**

#### Property 6: Medical Document Text Extraction
*For any* medical document image, the Vision Analyzer should attempt text extraction and return extracted content or an error.
**Validates: Requirements 2.2**

#### Property 7: Medicine Information Parsing
*For any* extracted text containing medicine-related keywords, the system should identify medicine names, dosages, and frequencies.
**Validates: Requirements 2.3**

#### Property 8: Drug Interaction Detection
*For any* list of two or more medicines, the Triage Engine should check for and report potential drug interactions.
**Validates: Requirements 2.4**

#### Property 9: Analysis Data Inclusion
*For any* triage assessment with extracted medical document data, the assessment should include the extracted information in the response.
**Validates: Requirements 2.5**

#### Property 10: Empty Input Rejection
*For any* text input consisting only of whitespace characters, the Patient App should reject the input and maintain current state.
**Validates: Requirements 3.1**

#### Property 11: Language Support Validation
*For any* text input in English or Hindi, the system should accept and process it without language-based rejection.
**Validates: Requirements 3.4**

#### Property 12: Input Sanitization
*For any* text input containing special characters or emojis, the Backend API should sanitize the input before processing.
**Validates: Requirements 3.5**

#### Property 13: Triage Classification Completeness
*For any* symptom analysis, the Triage Engine should classify the condition as exactly one of RED, AMBER, or GREEN.
**Validates: Requirements 4.1**

#### Property 14: Classification-Specific Recommendations
*For any* triage result, the recommendations should be appropriate to the urgency level (emergency care for RED, doctor visit timeframe for AMBER, home care guidance for GREEN).
**Validates: Requirements 4.2, 4.3, 4.4**

#### Property 15: Confidence Score Presence
*For any* triage classification, the result should include a confidence score between 0 and 1.
**Validates: Requirements 4.6**

#### Property 16: Insufficient Information Handling
*For any* symptom input that lacks sufficient detail for classification, the Triage Engine should request additional information rather than providing a classification.
**Validates: Requirements 4.7**

#### Property 17: SBAR Generation Universality
*For any* completed triage assessment, the system should generate a clinical summary in SBAR format.
**Validates: Requirements 5.1**

#### Property 18: SBAR Completeness
*For any* SBAR summary, all four components (Situation, Background, Assessment, Recommendation) should be present and non-empty.
**Validates: Requirements 5.2**

#### Property 19: Most Recent Session Retrieval
*For any* patient with one or more triage sessions, requesting patient summary should return the session with the most recent timestamp.
**Validates: Requirements 5.3**

#### Property 20: Chronological History Ordering
*For any* patient with multiple triage sessions, the history should be ordered by timestamp in descending order (most recent first).
**Validates: Requirements 5.5**

#### Property 21: PII Redaction Completeness
*For any* text containing PII patterns (names, phone numbers, addresses, Aadhaar numbers), the redacted version sent to AI services should not contain identifiable PII.
**Validates: Requirements 6.1, 6.4**

#### Property 22: Media Encryption at Rest
*For any* audio or image file uploaded to S3, the stored object should have encryption-at-rest enabled.
**Validates: Requirements 6.2, 6.3**

#### Property 23: Patient Pseudonymization
*For any* patient record stored in DynamoDB, the patient identifier should be a pseudonymized value, not a real identifier.
**Validates: Requirements 6.5**

#### Property 24: Data Retention Enforcement
*For any* triage session older than the retention period, the session should be automatically deleted from storage.
**Validates: Requirements 6.6**

#### Property 25: Offline Cache Display
*For any* app launch without internet connectivity, the Patient App should display previously cached triage results if they exist.
**Validates: Requirements 7.1**

#### Property 26: Offline Queue Management
*For any* data created while offline, the Patient App should queue it locally and automatically sync when connectivity is restored.
**Validates: Requirements 7.2, 7.4**

#### Property 27: Offline UI Element Availability
*For any* offline app launch, the disclaimer and basic UI elements should be accessible without network requests.
**Validates: Requirements 7.3**

#### Property 28: Connectivity Status Accuracy
*For any* app state, the connectivity status indicator should accurately reflect the current network state (online/offline).
**Validates: Requirements 7.5**

#### Property 29: Offline Feature Error Messaging
*For any* attempt to use a network-dependent feature while offline, the Patient App should display an informative error message with retry suggestion.
**Validates: Requirements 7.6**

#### Property 30: User Consent Requirement
*For any* first app launch, the Patient App should block access to features until explicit user consent is provided.
**Validates: Requirements 8.2**

#### Property 31: Result Screen Disclaimer Presence
*For any* triage result display, the screen should include a visible disclaimer stating that AI generation is not a medical diagnosis.
**Validates: Requirements 8.3**

#### Property 32: Multilingual Disclaimer Support
*For any* language setting (English or Hindi), the disclaimer should be displayed in the corresponding language.
**Validates: Requirements 8.4**

#### Property 33: RED Classification Emphasis
*For any* RED classification display, the UI should include emphasized warnings about the need for immediate professional medical attention.
**Validates: Requirements 8.5**

#### Property 34: Multimodal Session Support
*For any* triage session, the system should accept and process multiple input types (voice, text, image) within the same session.
**Validates: Requirements 9.1**

#### Property 35: Comprehensive Multimodal Analysis
*For any* triage session with multiple input types, the final assessment should reflect analysis of all provided inputs.
**Validates: Requirements 9.2**

#### Property 36: Session State Persistence
*For any* triage session with multiple API calls, the session state should be maintained across all calls.
**Validates: Requirements 9.3**

#### Property 37: Complete Session Storage
*For any* completed triage session, all inputs (text, audio URLs, image URLs) and outputs (assessment, SBAR, recommendations) should be stored in DynamoDB.
**Validates: Requirements 9.4**

#### Property 38: Input Review and Edit Capability
*For any* input provided to the Patient App, the user should be able to review and edit it before final submission.
**Validates: Requirements 9.5**

#### Property 39: API Endpoint Contract Compliance
*For any* valid request to /triage, /voice-chat, or /analyze-report endpoints, the response should match the defined response schema for that endpoint.
**Validates: Requirements 10.1, 10.2, 10.3**

#### Property 40: Invalid Input Error Handling
*For any* invalid request to an API endpoint, the Backend API should return an appropriate HTTP error code (4xx) with a descriptive error message.
**Validates: Requirements 10.4**

#### Property 41: Request Validation Enforcement
*For any* API request, validation should be performed before processing, rejecting requests that don't meet schema requirements.
**Validates: Requirements 10.5**

#### Property 42: Rate Limiting Protection
*For any* client making requests at a rate exceeding the configured limit, subsequent requests should be rejected with HTTP 429 status.
**Validates: Requirements 10.6**

#### Property 43: Request Logging Completeness
*For any* API endpoint invocation, a log entry should be created containing request metadata, timestamp, and response status.
**Validates: Requirements 10.7**

#### Property 44: Session Data Persistence
*For any* completed triage session, the session data should be successfully stored in DynamoDB and retrievable by session ID.
**Validates: Requirements 11.1**

#### Property 45: Media File Unique Storage
*For any* audio or image file uploaded, the file should be stored in S3 with a unique identifier and be retrievable via that identifier.
**Validates: Requirements 11.2, 11.3**

#### Property 46: Patient History Retrieval Completeness
*For any* patient with N triage sessions, requesting patient history should return all N sessions.
**Validates: Requirements 11.4**

#### Property 47: Storage Retry with Backoff
*For any* failed storage operation, the system should retry the operation with exponentially increasing delays between attempts.
**Validates: Requirements 11.6**

## Error Handling

### Error Categories and Strategies

#### 1. Input Validation Errors (4xx)
**Scenarios:**
- Empty or whitespace-only text input
- Invalid audio format or corrupted audio file
- Image file too large or unsupported format
- Missing required fields in API requests

**Handling:**
- Return HTTP 400 Bad Request with specific error message
- Log validation failure with request details
- Do not retry automatically
- Provide user-friendly error message in app

#### 2. External Service Errors (5xx)
**Scenarios:**
- AWS Bedrock API timeout or rate limit
- Amazon Transcribe service unavailable
- Amazon Polly synthesis failure
- Textract extraction failure

**Handling:**
- Return HTTP 503 Service Unavailable
- Implement exponential backoff retry (max 3 attempts)
- Log error with service name and error code
- Fallback: Queue request for later processing if possible
- User message: "Service temporarily unavailable, please try again"

#### 3. Data Storage Errors
**Scenarios:**
- DynamoDB write failure
- S3 upload failure
- Network timeout during storage operation

**Handling:**
- Retry with exponential backoff (max 5 attempts)
- Log error with operation details
- If all retries fail, return HTTP 500 Internal Server Error
- For critical data, implement dead letter queue for manual recovery

#### 4. PII Redaction Failures
**Scenarios:**
- Redaction service unavailable
- Unexpected PII pattern not caught by regex

**Handling:**
- Fail-safe: Block request if redaction cannot be verified
- Return HTTP 500 with generic error (don't expose PII in error message)
- Alert monitoring system for manual review
- Never send unredacted data to AI services

#### 5. Offline Mode Errors (Mobile App)
**Scenarios:**
- Network unavailable during critical operation
- Local storage full (cannot queue offline requests)
- Sync failure when connectivity restored

**Handling:**
- Display clear offline indicator
- Queue requests in local SQLite database
- Notify user when queue is full
- Retry sync automatically when online
- Allow manual sync trigger

#### 6. Triage Classification Errors
**Scenarios:**
- AI returns malformed response
- AI refuses to classify (ethical concerns)
- Confidence score below threshold

**Handling:**
- Parse AI response with error handling
- If malformed, retry with simplified prompt
- If AI refuses, return AMBER classification with disclaimer
- If confidence too low, request additional information from user
- Always include disclaimer about AI limitations

### Error Response Format

```python
class ErrorResponse(BaseModel):
    error_code: str  # Machine-readable code
    message: str  # Human-readable message
    details: Optional[dict]  # Additional context
    retry_after: Optional[int]  # Seconds to wait before retry
    request_id: str  # For support/debugging
```

### Circuit Breaker Pattern

For external service calls (Bedrock, Transcribe, Polly):
- Track failure rate over sliding window (1 minute)
- If failure rate > 50%, open circuit for 30 seconds
- During open circuit, return cached responses or fail fast
- After 30 seconds, allow one test request (half-open state)
- If test succeeds, close circuit; if fails, reopen for 60 seconds

## Testing Strategy

### Dual Testing Approach

This system requires both unit tests and property-based tests for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of triage classifications (e.g., "fever and cough" → AMBER)
- Edge cases like empty inputs, malformed data, service timeouts
- Integration points between components
- Error handling scenarios
- Mock responses from AWS services

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Invariants that must always be true
- Round-trip properties (e.g., data storage and retrieval)

Both approaches are complementary and necessary. Unit tests catch concrete bugs and validate specific behaviors, while property tests verify general correctness across a wide input space.

### Property-Based Testing Configuration

**Framework Selection:**
- **Python Backend**: Use `hypothesis` library for property-based testing
- **Flutter/Dart Frontend**: Use `test` package with custom property test helpers or `fast_check` equivalent

**Test Configuration:**
- Each property test MUST run minimum 100 iterations
- Use deterministic random seed for reproducibility
- Each test MUST reference its design document property in a comment

**Tag Format:**
```python
# Feature: vaidya-ai, Property 21: PII Redaction Completeness
def test_pii_redaction_completeness():
    ...
```

### Test Coverage Requirements

#### Backend API Tests

**Unit Tests:**
1. Test /triage endpoint with sample symptom inputs
2. Test /voice-chat endpoint with mock audio file
3. Test /analyze-report endpoint with sample medical image
4. Test PII redaction with known PII patterns
5. Test SBAR generation with sample triage results
6. Test error responses for invalid inputs
7. Test rate limiting behavior
8. Test session state management
9. Test DynamoDB storage and retrieval
10. Test S3 upload and presigned URL generation

**Property Tests:**
1. Property 21: PII redaction for all text inputs
2. Property 13: Triage classification completeness
3. Property 18: SBAR completeness
4. Property 39: API contract compliance
5. Property 40: Error handling for invalid inputs
6. Property 44: Session data persistence round-trip
7. Property 45: Media file storage uniqueness
8. Property 47: Retry with exponential backoff

#### Mobile App Tests

**Unit Tests:**
1. Test voice recording start/stop
2. Test image picker integration
3. Test text input validation
4. Test offline queue storage
5. Test sync when connectivity restored
6. Test disclaimer display on first launch
7. Test triage result rendering
8. Test SBAR summary display

**Property Tests:**
1. Property 10: Empty input rejection
2. Property 25: Offline cache display
3. Property 26: Offline queue management
4. Property 28: Connectivity status accuracy
5. Property 31: Result screen disclaimer presence
6. Property 38: Input review and edit capability

### Integration Testing

**End-to-End Scenarios:**
1. Complete voice triage flow (record → transcribe → classify → TTS → play)
2. Complete image analysis flow (upload → extract → analyze → display)
3. Multimodal session (voice + image + text → comprehensive assessment)
4. Offline-to-online sync flow
5. Doctor dashboard patient history retrieval

**AWS Service Integration:**
- Use AWS SDK mocks for unit tests
- Use LocalStack for local integration testing
- Use AWS dev environment for staging integration tests
- Monitor actual service quotas and limits

### Performance Testing

**Load Testing Scenarios:**
1. Concurrent triage requests (target: 100 requests/second)
2. Large audio file uploads (target: < 5 seconds for 1MB file)
3. Large image uploads (target: < 3 seconds for 5MB image)
4. DynamoDB query performance (target: < 100ms for patient history)
5. Bedrock API latency (target: < 3 seconds for triage classification)

**Stress Testing:**
- Test rate limiting under sustained high load
- Test circuit breaker behavior during service outages
- Test offline queue with 1000+ pending requests
- Test S3 storage with 10,000+ files

### Security Testing

**PII Protection Tests:**
1. Verify no PII in Bedrock API calls (audit logs)
2. Verify S3 encryption for all uploaded files
3. Verify DynamoDB encryption at rest
4. Verify pseudonymization in stored records
5. Penetration testing for API endpoints

**Compliance Tests:**
1. Data retention policy enforcement
2. User consent tracking
3. Disclaimer display verification
4. Audit log completeness

### Monitoring and Observability

**Metrics to Track:**
- API endpoint latency (p50, p95, p99)
- Triage classification distribution (RED/AMBER/GREEN percentages)
- Error rates by error type
- AWS service call success rates
- Offline queue size and sync success rate
- User consent acceptance rate

**Alerts:**
- Error rate > 5% for any endpoint
- Bedrock API latency > 5 seconds
- PII redaction failures (any occurrence)
- Storage operation failures > 1% rate
- Circuit breaker open state

**Logging:**
- Structured JSON logs with request IDs
- Log levels: DEBUG, INFO, WARNING, ERROR, CRITICAL
- PII-free logs (redact before logging)
- Correlation IDs across service boundaries
