# Requirements Document: Vaidya.AI

## Introduction

Vaidya.AI is a multimodal medical triage application designed for rural India that enables patients to input symptoms through voice (vernacular languages), images (medical reports/physical symptoms), or text, and receive instant AI-generated triage assessments with clinical summaries. The system classifies patient conditions into Red (Emergency), Amber (Doctor Visit), or Green (Home Care) categories based on WHO guidelines, while providing doctors with structured SBAR-format summaries for efficient consultation.

## Glossary

- **Triage_Engine**: The AI-powered component that analyzes patient symptoms and assigns urgency classifications
- **Voice_Interface**: The speech-to-text and text-to-speech system supporting vernacular languages
- **Vision_Analyzer**: The image analysis component that processes medical reports and physical symptom photos
- **Patient_App**: The Flutter-based mobile application used by patients
- **Doctor_Dashboard**: The web-view interface displaying AI-generated patient summaries
- **Triage_Session**: A single interaction instance containing patient inputs and AI assessment
- **SBAR_Format**: Situation-Background-Assessment-Recommendation clinical communication format
- **PII**: Personally Identifiable Information that must be redacted before AI processing
- **Backend_API**: The Python FastAPI service handling all business logic and AI orchestration

## Requirements

### Requirement 1: Voice-Based Symptom Input

**User Story:** As a rural patient with limited literacy, I want to describe my symptoms using voice in my native language, so that I can receive medical guidance without needing to read or write.

#### Acceptance Criteria

1. WHEN a patient presses the push-to-talk button, THE Patient_App SHALL record audio until the button is released
2. WHEN audio recording completes, THE Backend_API SHALL transcribe the audio using Amazon Transcribe for Hindi and English
3. WHEN transcription completes, THE Triage_Engine SHALL process the transcribed text and generate a triage assessment
4. WHEN the triage assessment is generated, THE Backend_API SHALL convert the response text to speech using Amazon Polly
5. WHEN audio response is ready, THE Patient_App SHALL play the audio response to the patient
6. IF audio recording fails, THEN THE Patient_App SHALL display an error message and allow retry

### Requirement 2: Image-Based Medical Report Analysis

**User Story:** As a patient with existing medical reports, I want to upload photos of my prescriptions and test results, so that the AI can analyze them and check for medication conflicts or relevant medical history.

#### Acceptance Criteria

1. WHEN a patient uploads a photo of a medical document, THE Patient_App SHALL send the image to the Backend_API
2. WHEN the Backend_API receives a medical document image, THE Vision_Analyzer SHALL extract text using Amazon Textract or Bedrock Vision
3. WHEN text extraction completes, THE Vision_Analyzer SHALL identify medicine names, dosages, and test results
4. WHEN medicine names are identified, THE Triage_Engine SHALL check for potential drug interactions and conflicts
5. WHEN analysis completes, THE Backend_API SHALL include extracted information in the triage assessment
6. IF image quality is insufficient for analysis, THEN THE Backend_API SHALL request a clearer image

### Requirement 3: Text-Based Symptom Input

**User Story:** As a literate patient or healthcare worker, I want to type symptoms directly, so that I can quickly input information without using voice or images.

#### Acceptance Criteria

1. WHEN a patient enters text symptoms, THE Patient_App SHALL validate that the input is non-empty
2. WHEN text input is submitted, THE Patient_App SHALL send the text to the Backend_API
3. WHEN the Backend_API receives text input, THE Triage_Engine SHALL process it immediately without transcription
4. THE Patient_App SHALL support both English and Hindi text input
5. WHEN text input contains special characters or emojis, THE Backend_API SHALL sanitize the input before processing

### Requirement 4: AI-Powered Triage Classification

**User Story:** As a patient seeking medical guidance, I want to receive an urgency classification for my condition, so that I know whether I need immediate emergency care, a doctor visit, or home care.

#### Acceptance Criteria

1. WHEN the Triage_Engine analyzes symptoms, THE Triage_Engine SHALL classify the condition as Red, Amber, or Green based on WHO triage guidelines
2. WHEN classification is Red, THE Triage_Engine SHALL recommend immediate emergency care with specific warning signs
3. WHEN classification is Amber, THE Triage_Engine SHALL recommend scheduling a doctor visit within a specified timeframe
4. WHEN classification is Green, THE Triage_Engine SHALL provide home care recommendations and self-monitoring guidance
5. THE Triage_Engine SHALL use AWS Bedrock Claude 3.5 Sonnet for reasoning and classification
6. THE Triage_Engine SHALL provide a confidence score with each classification
7. WHEN symptoms are ambiguous or insufficient, THE Triage_Engine SHALL request additional information before classification

### Requirement 5: Clinical Summary Generation

**User Story:** As a doctor reviewing patient cases, I want to see AI-generated SBAR-format summaries, so that I can quickly understand the patient's condition before consultation.

#### Acceptance Criteria

1. WHEN a triage assessment completes, THE Triage_Engine SHALL generate a clinical summary in SBAR format
2. THE SBAR summary SHALL include Situation (chief complaint), Background (relevant history), Assessment (AI analysis), and Recommendation (suggested action)
3. WHEN the Doctor_Dashboard requests a patient summary, THE Backend_API SHALL retrieve the most recent Triage_Session
4. THE Doctor_Dashboard SHALL display the SBAR summary in a structured, readable format
5. WHEN multiple triage sessions exist for a patient, THE Doctor_Dashboard SHALL show a chronological history

### Requirement 6: Privacy and PII Protection

**User Story:** As a patient sharing sensitive health information, I want my personal data to be protected, so that my privacy is maintained and regulations are followed.

#### Acceptance Criteria

1. WHEN patient data is sent to AWS Bedrock, THE Backend_API SHALL strip all PII including names, addresses, phone numbers, and identification numbers
2. WHEN images are uploaded, THE Backend_API SHALL store them in S3 with encryption at rest
3. WHEN audio is recorded, THE Backend_API SHALL store it in S3 with encryption at rest
4. THE Backend_API SHALL redact PII from transcribed text before sending to the Triage_Engine
5. WHEN storing data in DynamoDB, THE Backend_API SHALL use patient pseudonyms instead of real identifiers
6. THE Backend_API SHALL implement data retention policies to delete old sessions after a specified period

### Requirement 7: Offline-First Mobile Experience

**User Story:** As a patient in an area with unreliable internet connectivity, I want the app to work offline when possible, so that I can still access basic features without constant connectivity.

#### Acceptance Criteria

1. WHEN the Patient_App launches without internet, THE Patient_App SHALL display previously cached triage results
2. WHEN a patient records symptoms offline, THE Patient_App SHALL queue the data for upload when connectivity returns
3. THE Patient_App SHALL cache the disclaimer and basic UI elements for offline access
4. WHEN connectivity is restored, THE Patient_App SHALL automatically sync queued data with the Backend_API
5. THE Patient_App SHALL display a clear connectivity status indicator
6. WHEN critical features require internet, THE Patient_App SHALL inform the user and suggest retry

### Requirement 8: Safety Disclaimer and User Consent

**User Story:** As a healthcare application provider, I want to clearly communicate that AI assessments are not medical diagnoses, so that users understand the limitations and seek appropriate professional care.

#### Acceptance Criteria

1. WHEN a user first launches the Patient_App, THE Patient_App SHALL display a disclaimer stating "AI generation is not a medical diagnosis"
2. THE Patient_App SHALL require explicit user consent before proceeding to use the app
3. WHEN displaying triage results, THE Patient_App SHALL include a visible disclaimer on every results screen
4. THE disclaimer SHALL be available in both English and Hindi
5. WHEN a Red classification is shown, THE Patient_App SHALL emphasize the need for immediate professional medical attention

### Requirement 9: Multimodal Session Management

**User Story:** As a patient describing complex symptoms, I want to combine voice, text, and images in a single session, so that I can provide comprehensive information about my condition.

#### Acceptance Criteria

1. WHEN a patient starts a new triage session, THE Patient_App SHALL allow multiple input types within the same session
2. WHEN multiple inputs are provided, THE Triage_Engine SHALL analyze all inputs together for a comprehensive assessment
3. THE Backend_API SHALL maintain session state across multiple API calls
4. WHEN a session is completed, THE Backend_API SHALL store the complete Triage_Session with all inputs and outputs
5. THE Patient_App SHALL allow patients to review and edit inputs before final submission

### Requirement 10: API Endpoint Implementation

**User Story:** As a backend developer, I want well-defined API endpoints, so that the mobile app can reliably communicate with the backend services.

#### Acceptance Criteria

1. THE Backend_API SHALL expose a POST /triage endpoint that accepts multimodal input and returns triage assessment
2. THE Backend_API SHALL expose a POST /voice-chat endpoint that handles voice interaction with streaming response
3. THE Backend_API SHALL expose a POST /analyze-report endpoint that processes medical document images
4. WHEN any endpoint receives invalid input, THE Backend_API SHALL return appropriate HTTP error codes with descriptive messages
5. THE Backend_API SHALL implement request validation for all endpoints
6. THE Backend_API SHALL implement rate limiting to prevent abuse
7. WHEN endpoints are called, THE Backend_API SHALL log requests for monitoring and debugging

### Requirement 11: Data Persistence and Retrieval

**User Story:** As a system administrator, I want patient interactions to be stored reliably, so that doctors can review history and the system can learn from past cases.

#### Acceptance Criteria

1. WHEN a Triage_Session completes, THE Backend_API SHALL store the session data in DynamoDB
2. THE Backend_API SHALL store patient audio files in S3 with unique identifiers
3. THE Backend_API SHALL store patient image files in S3 with unique identifiers
4. WHEN the Doctor_Dashboard requests patient history, THE Backend_API SHALL retrieve all Triage_Sessions for that patient
5. THE Backend_API SHALL implement efficient querying using DynamoDB partition and sort keys
6. WHEN storage operations fail, THE Backend_API SHALL retry with exponential backoff

### Requirement 12: AWS Infrastructure Deployment

**User Story:** As a DevOps engineer, I want the application to be deployed on AWS serverless infrastructure, so that it scales automatically and minimizes operational overhead.

#### Acceptance Criteria

1. THE Backend_API SHALL be containerized using Docker
2. THE Backend_API SHALL be deployed on AWS App Runner or ECS Fargate
3. THE Backend_API SHALL integrate with AWS Bedrock for AI capabilities
4. THE Backend_API SHALL integrate with Amazon Transcribe for speech-to-text
5. THE Backend_API SHALL integrate with Amazon Polly for text-to-speech
6. THE Backend_API SHALL use DynamoDB for data storage
7. THE Backend_API SHALL use S3 for media file storage
8. WHEN the Backend_API scales, THE infrastructure SHALL handle increased load automatically
