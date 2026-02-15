# Design Document

## Overview

Viva Vaani is a voice-based AI interview/viva prototype designed as a web application that simulates realistic oral examination experiences. The system integrates multiple AI technologies to create an end-to-end voice interaction pipeline: PDF content processing, intelligent question generation, text-to-speech delivery, speech-to-text capture, AI-powered evaluation, and comprehensive reporting.

The architecture follows a modular design with clear separation of concerns, enabling independent development and testing of each component while maintaining seamless integration. The system prioritizes real-time performance, user experience, and accuracy to deliver a professional-grade educational tool suitable for hackathon demonstration and potential production deployment.

## Architecture

The system follows a client-server architecture with the following high-level components:

```mermaid
graph TB
    subgraph "Frontend (React/Vue.js)"
        UI[User Interface]
        AudioCapture[Audio Capture Module]
        AudioPlayback[Audio Playback Module]
        FileUpload[File Upload Component]
    end
    
    subgraph "Backend Services (Node.js/Python)"
        API[REST API Gateway]
        PDFProcessor[PDF Processing Service]
        QuestionGen[Question Generation Service]
        TTSService[Text-to-Speech Service]
        STTService[Speech-to-Text Service]
        Evaluator[Answer Evaluation Service]
        SessionMgr[Session Management]
    end
    
    subgraph "External APIs"
        OpenAI[OpenAI GPT API]
        TTSProvider[TTS Provider API]
        STTProvider[STT Provider API]
    end
    
    subgraph "Storage"
        FileStore[File Storage]
        SessionDB[Session Database]
        UserData[User Data Store]
    end
    
    UI --> API
    AudioCapture --> STTService
    AudioPlayback --> TTSService
    FileUpload --> PDFProcessor
    
    API --> PDFProcessor
    API --> QuestionGen
    API --> TTSService
    API --> STTService
    API --> Evaluator
    API --> SessionMgr
    
    QuestionGen --> OpenAI
    TTSService --> TTSProvider
    STTService --> STTProvider
    Evaluator --> OpenAI
    
    PDFProcessor --> FileStore
    SessionMgr --> SessionDB
    SessionMgr --> UserData
```

The architecture emphasizes:
- **Modularity**: Each service handles a specific domain responsibility
- **Scalability**: Services can be scaled independently based on load
- **Reliability**: External API failures are handled gracefully with fallbacks
- **Performance**: Real-time audio processing with minimal latency
- **Maintainability**: Clear interfaces between components for easy testing and updates

## Components and Interfaces

### Frontend Components

**User Interface (React/Vue.js)**
- Responsive web application supporting desktop and tablet devices
- Material Design or similar modern UI framework for professional appearance
- Real-time status indicators for recording, processing, and evaluation states
- Progress tracking for session completion and scoring visualization

**Audio Capture Module**
- Browser-based microphone access using Web Audio API
- Real-time audio recording with noise reduction capabilities
- Visual feedback for recording status and audio levels
- Automatic silence detection for natural conversation flow

**Audio Playback Module**
- High-quality audio playback for TTS-generated questions
- Playback controls (play, pause, replay) for user convenience
- Volume control and audio quality adjustment
- Support for multiple audio formats (MP3, WAV, OGG)

**File Upload Component**
- Drag-and-drop PDF upload interface with progress indicators
- File validation (size limits, format verification, corruption detection)
- Preview functionality showing PDF content before processing
- Batch upload support for multiple study materials

### Backend Services

**REST API Gateway (Node.js/Express or Python/FastAPI)**
- Centralized request routing and authentication
- Rate limiting and request validation
- Error handling and response standardization
- CORS configuration for cross-origin requests
- API documentation with OpenAPI/Swagger specification

**PDF Processing Service**
- **Technology Choice**: PDF.js for JavaScript implementation or PyMuPDF for Python
- Text extraction with formatting preservation
- Handling of complex layouts, tables, and multi-column content
- Image and non-text element filtering
- Content chunking for optimal question generation
- Error handling for corrupted or password-protected files

**Question Generation Service**
- **AI Integration**: OpenAI GPT-4 API for intelligent question creation
- Content analysis to identify key concepts and topics
- Question difficulty classification (basic, intermediate, advanced)
- Question type diversification (conceptual, analytical, factual, application-based)
- Context preservation for follow-up question generation
- Prompt engineering for educational content optimization

**Text-to-Speech Service**
- **Technology Options**: 
  - Web Speech API (browser-native, free but limited)
  - Google Cloud Text-to-Speech (high quality, good pricing)
  - Amazon Polly (excellent voice variety)
  - ElevenLabs (premium quality for demos)
- Natural voice synthesis with educational tone
- Pronunciation optimization for technical terms
- Multiple voice options for user preference
- Audio format optimization for web delivery

**Speech-to-Text Service**
- **Technology Options**:
  - Web Speech API (browser-native, real-time)
  - Google Cloud Speech-to-Text (high accuracy)
  - AssemblyAI (excellent for real-time streaming)
  - OpenAI Whisper (open-source, very accurate)
- Real-time transcription with low latency (<500ms)
- Noise reduction and audio enhancement
- Confidence scoring for transcription quality
- Support for various accents and speaking styles

**Answer Evaluation Service**
- **AI Integration**: OpenAI GPT-4 API for intelligent answer assessment
- Content-aware scoring based on uploaded study materials
- Multi-criteria evaluation (accuracy, completeness, relevance, clarity)
- Partial credit assignment for incomplete but correct answers
- Detailed feedback generation with improvement suggestions
- Consistency in scoring across similar answers

**Session Management Service**
- User session lifecycle management
- Progress tracking and state persistence
- Session timeout handling and recovery
- Data cleanup and privacy compliance
- Performance metrics collection

### External API Integrations

**OpenAI GPT API Integration**
- Structured prompts for question generation and answer evaluation
- Token usage optimization for cost management
- Error handling and fallback strategies
- Response parsing and validation
- Rate limiting compliance

**TTS/STT Provider Integration**
- API key management and rotation
- Request/response format standardization
- Quality monitoring and provider switching
- Cost tracking and usage optimization
- Latency monitoring and performance tuning

## Data Models

### Core Data Structures

**User Session**
```typescript
interface UserSession {
  sessionId: string;
  userId?: string; // Optional for anonymous sessions
  startTime: Date;
  endTime?: Date;
  status: 'active' | 'paused' | 'completed' | 'abandoned';
  studyMaterials: StudyMaterial[];
  questions: Question[];
  responses: UserResponse[];
  overallScore?: number;
  duration: number; // in seconds
  metadata: SessionMetadata;
}
```

**Study Material**
```typescript
interface StudyMaterial {
  materialId: string;
  filename: string;
  uploadTime: Date;
  fileSize: number;
  contentHash: string;
  extractedText: string;
  processingStatus: 'pending' | 'processing' | 'completed' | 'failed';
  topics: string[]; // Extracted key topics
  pageCount: number;
  errorMessage?: string;
}
```

**Question**
```typescript
interface Question {
  questionId: string;
  sessionId: string;
  questionText: string;
  questionType: 'conceptual' | 'analytical' | 'factual' | 'application';
  difficultyLevel: 'basic' | 'intermediate' | 'advanced';
  sourceTopics: string[];
  expectedKeywords: string[];
  audioUrl?: string; // TTS-generated audio
  isFollowUp: boolean;
  parentQuestionId?: string;
  orderIndex: number;
  timeAllocated: number; // in seconds
}
```

**User Response**
```typescript
interface UserResponse {
  responseId: string;
  questionId: string;
  sessionId: string;
  audioData?: Blob; // Original audio recording
  transcribedText: string;
  transcriptionConfidence: number;
  responseTime: Date;
  duration: number; // in seconds
  evaluation: ResponseEvaluation;
}
```

**Response Evaluation**
```typescript
interface ResponseEvaluation {
  evaluationId: string;
  responseId: string;
  overallScore: number; // 0-100
  criteriaScores: {
    accuracy: number;
    completeness: number;
    relevance: number;
    clarity: number;
  };
  feedback: string;
  strengths: string[];
  improvements: string[];
  suggestedTopics: string[];
  evaluationTime: Date;
  evaluatorVersion: string; // AI model version used
}
```

**Session Report**
```typescript
interface SessionReport {
  reportId: string;
  sessionId: string;
  generatedTime: Date;
  overallPerformance: {
    totalScore: number;
    averageScore: number;
    questionsAnswered: number;
    totalQuestions: number;
    timeSpent: number;
  };
  topicPerformance: TopicScore[];
  difficultyAnalysis: DifficultyScore[];
  recommendations: string[];
  nextSteps: string[];
  reportFormat: 'summary' | 'detailed';
}
```

**Topic and Difficulty Scoring**
```typescript
interface TopicScore {
  topic: string;
  questionsCount: number;
  averageScore: number;
  strengths: string[];
  weaknesses: string[];
}

interface DifficultyScore {
  level: 'basic' | 'intermediate' | 'advanced';
  questionsCount: number;
  averageScore: number;
  successRate: number;
}
```

### Data Flow and Relationships

The data model supports the complete user journey:

1. **Upload Phase**: StudyMaterial entities are created and processed
2. **Question Generation**: Question entities are generated from processed materials
3. **Interaction Phase**: UserResponse entities capture voice interactions
4. **Evaluation Phase**: ResponseEvaluation entities provide detailed assessments
5. **Reporting Phase**: SessionReport entities aggregate performance data

Key relationships:
- One UserSession contains multiple StudyMaterials
- One StudyMaterial generates multiple Questions
- Each Question receives one UserResponse
- Each UserResponse has one ResponseEvaluation
- One UserSession produces one SessionReport

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, I need to analyze the acceptance criteria from the requirements document to determine which ones can be tested as properties.

### Property 1: PDF Processing Completeness
*For any* valid PDF file uploaded to the system, the PDF_Processor should successfully extract all text content while skipping non-text elements, and store the extracted content for question generation.
**Validates: Requirements 1.1, 1.2**

### Property 2: PDF Error Handling
*For any* invalid, corrupted, or oversized PDF file, the PDF_Processor should return appropriate error messages without crashing the system.
**Validates: Requirements 1.4, 1.5**

### Property 3: Question Generation Quality
*For any* processed PDF content with sufficient material, the Question_Generator should create at least 10 questions with balanced distribution across topics and varying difficulty levels suitable for oral examination.
**Validates: Requirements 2.1, 2.2, 2.3, 2.4**

### Property 4: Content Sufficiency Handling
*For any* processed content that is insufficient for question generation, the system should inform the user and request additional materials rather than generating poor-quality questions.
**Validates: Requirements 2.5**

### Property 5: TTS Functionality
*For any* valid question text, the TTS_Engine should convert it to audio format and support replay functionality with multiple voice options.
**Validates: Requirements 3.1, 3.3, 3.4**

### Property 6: STT Processing Pipeline
*For any* audio input during question response, the STT_Engine should activate recording, convert speech to text, handle pauses appropriately, and provide visual feedback throughout the process.
**Validates: Requirements 4.1, 4.2, 4.4, 4.5**

### Property 7: Answer Evaluation Completeness
*For any* transcribed user response, the Answer_Evaluator should assess it against source content, assign scores within the 0-100 range across all criteria, provide detailed feedback, and award partial credit appropriately.
**Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5**

### Property 8: Adaptive Follow-up Generation
*For any* user response that is incomplete or demonstrates good understanding, the Question_Generator should create appropriate follow-up questions while maintaining context and respecting the maximum limit of 3 follow-ups per original question.
**Validates: Requirements 6.1, 6.2, 6.3, 6.4**

### Property 9: Session Lifecycle Management
*For any* user session, the system should properly initialize all components, track progress metrics, support pause/resume functionality, enforce time limits, and compile data for reporting upon completion.
**Validates: Requirements 7.1, 7.2, 7.3, 7.4, 7.5**

### Property 10: Comprehensive Report Generation
*For any* completed session, the system should generate detailed performance reports containing all required elements (overall scores, individual question scores, strengths, weaknesses, suggestions) in both display and downloadable formats.
**Validates: Requirements 8.1, 8.2, 8.3, 8.4, 8.5**

### Property 11: User Interface Feedback
*For any* long-running operation or error condition, the system should provide appropriate progress indicators, status updates, and helpful error messages to maintain user awareness.
**Validates: Requirements 9.2, 9.3**

### Property 12: Data Security and Privacy
*For any* user data (PDF files, voice recordings, session information), the system should implement proper security controls, encryption for sensitive data, and provide user control over data retention and deletion.
**Validates: Requirements 10.1, 10.2, 10.3, 10.5**

## Error Handling

The system implements comprehensive error handling across all components to ensure graceful degradation and user-friendly error reporting:

### PDF Processing Errors
- **File Format Errors**: Invalid or corrupted PDF files trigger descriptive error messages with suggestions for file repair or alternative formats
- **Size Limit Errors**: Files exceeding 10MB are rejected with clear size limit information and compression suggestions
- **Content Extraction Errors**: PDFs with complex layouts or password protection receive specific error messages with workaround suggestions
- **Storage Errors**: File system or database storage failures are handled with retry mechanisms and user notification

### AI Service Errors
- **API Rate Limiting**: OpenAI API rate limits trigger automatic retry with exponential backoff and user notification of delays
- **API Failures**: Service unavailability is handled with fallback mechanisms and cached responses where possible
- **Content Filtering**: AI service content filtering triggers alternative question generation approaches
- **Token Limits**: Requests exceeding token limits are automatically chunked or summarized

### Audio Processing Errors
- **Microphone Access**: Browser microphone permission denials trigger clear instructions for enabling access
- **Audio Quality**: Poor audio quality or background noise triggers user guidance for better recording conditions
- **TTS Failures**: Text-to-speech service failures fall back to text display with audio retry options
- **STT Failures**: Speech-to-text failures provide manual text input alternatives

### Session Management Errors
- **Timeout Handling**: Session timeouts preserve user progress and offer resumption options
- **State Corruption**: Invalid session states trigger automatic recovery or clean session restart
- **Concurrent Access**: Multiple session attempts are handled with proper state synchronization
- **Data Loss Prevention**: Critical user data is automatically saved with recovery mechanisms

### Network and Infrastructure Errors
- **Connectivity Issues**: Network failures trigger offline mode with local caching and sync upon reconnection
- **Server Overload**: High server load triggers request queuing with user progress indicators
- **Database Errors**: Database connectivity issues use local storage fallbacks where possible
- **External Service Failures**: Third-party service failures activate backup providers or degraded functionality modes

## Testing Strategy

The testing strategy employs a dual approach combining unit testing for specific scenarios and property-based testing for comprehensive coverage:

### Unit Testing Approach
Unit tests focus on specific examples, edge cases, and integration points:

**Component-Specific Tests**:
- PDF processing with various file formats and sizes
- Question generation with different content types and lengths
- Audio processing with known input/output pairs
- User interface interactions and state management
- API integration with mocked external services

**Edge Case Testing**:
- Empty or minimal PDF content
- Extremely long or short user responses
- Network interruptions during critical operations
- Concurrent user sessions and resource conflicts
- Browser compatibility and permission handling

**Integration Testing**:
- End-to-end user workflows from upload to report generation
- Cross-component data flow and state synchronization
- External API integration with real service endpoints
- Performance testing under various load conditions
- Security testing for data protection and access controls

### Property-Based Testing Configuration

Property-based testing validates universal properties across randomized inputs using **fast-check** for JavaScript or **Hypothesis** for Python implementations:

**Test Configuration**:
- Minimum 100 iterations per property test to ensure statistical significance
- Custom generators for domain-specific data (PDF content, audio samples, user responses)
- Shrinking strategies to identify minimal failing cases
- Timeout configurations appropriate for AI service response times

**Property Test Implementation**:
Each correctness property is implemented as a single property-based test with the following tag format:

- **Feature: viva-vaani, Property 1**: PDF Processing Completeness
- **Feature: viva-vaani, Property 2**: PDF Error Handling
- **Feature: viva-vaani, Property 3**: Question Generation Quality
- **Feature: viva-vaani, Property 4**: Content Sufficiency Handling
- **Feature: viva-vaani, Property 5**: TTS Functionality
- **Feature: viva-vaani, Property 6**: STT Processing Pipeline
- **Feature: viva-vaani, Property 7**: Answer Evaluation Completeness
- **Feature: viva-vaani, Property 8**: Adaptive Follow-up Generation
- **Feature: viva-vaani, Property 9**: Session Lifecycle Management
- **Feature: viva-vaani, Property 10**: Comprehensive Report Generation
- **Feature: viva-vaani, Property 11**: User Interface Feedback
- **Feature: viva-vaani, Property 12**: Data Security and Privacy

**Generator Strategies**:
- **PDF Content Generators**: Create valid PDFs with varying text content, layouts, and complexity
- **Audio Generators**: Generate speech samples with different accents, speeds, and quality levels
- **Session Generators**: Create realistic user session patterns with various interaction sequences
- **Error Condition Generators**: Systematically generate failure scenarios for robustness testing

**Test Environment Setup**:
- Isolated test environments with mocked external APIs for consistent testing
- Real API integration tests in staging environment with rate limiting considerations
- Performance benchmarking with realistic data volumes and user loads
- Security testing with penetration testing tools and vulnerability scanners

### Continuous Integration and Quality Assurance

**Automated Testing Pipeline**:
- Pre-commit hooks running unit tests and linting
- Continuous integration with full test suite execution on every commit
- Nightly property-based testing with extended iteration counts
- Performance regression testing with baseline comparisons
- Security scanning with automated vulnerability detection

**Quality Metrics and Monitoring**:
- Code coverage targets (minimum 80% for critical components)
- Property test success rates and failure analysis
- Performance metrics tracking (response times, throughput, resource usage)
- User experience metrics (session completion rates, error frequencies)
- External API usage and cost monitoring

This comprehensive testing strategy ensures both correctness and reliability while maintaining development velocity appropriate for hackathon timelines and potential production deployment.