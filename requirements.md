# Requirements Document

## Introduction

Viva Vaani is a voice-based AI interview/viva prototype designed to revolutionize the way students prepare for oral examinations and interviews. The system leverages artificial intelligence to create an interactive, personalized learning experience that simulates real-world viva scenarios through voice interaction.

Traditional viva examinations and interview preparations face several challenges: limited availability of examiners, inconsistent evaluation standards, lack of personalized feedback, and difficulty in accessing quality practice sessions. Viva Vaani addresses these pain points by providing an automated, intelligent, and accessible platform for voice-based assessments.

## Glossary

- **Viva_System**: The complete Viva Vaani application including all components
- **PDF_Processor**: Component responsible for extracting and processing content from uploaded PDF files
- **Question_Generator**: AI component that creates questions from processed content
- **TTS_Engine**: Text-to-Speech engine that converts text questions to audio
- **STT_Engine**: Speech-to-Text engine that converts user voice responses to text
- **Answer_Evaluator**: AI component that assesses and scores user responses
- **Session**: A complete viva interaction from start to final report
- **Cross_Question**: Follow-up questions generated based on user's previous answers
- **Study_Material**: PDF documents uploaded by users containing content for question generation
- **Voice_Response**: Audio input captured from user's microphone during answer delivery
- **Evaluation_Score**: Numerical assessment of user's answer quality and accuracy

## Requirements

### Requirement 1: PDF Content Processing

**User Story:** As a student, I want to upload PDF study materials, so that the system can generate relevant questions from my course content.

#### Acceptance Criteria

1. WHEN a user uploads a PDF file, THE PDF_Processor SHALL extract text content and store it for processing
2. WHEN the PDF contains images or non-text elements, THE PDF_Processor SHALL skip these elements and continue processing text content
3. WHEN PDF processing is complete, THE Viva_System SHALL notify the user that question generation can begin
4. WHEN an invalid or corrupted PDF is uploaded, THE PDF_Processor SHALL return a descriptive error message
5. THE PDF_Processor SHALL support PDF files up to 10MB in size

### Requirement 2: Intelligent Question Generation

**User Story:** As an educator, I want the system to automatically generate relevant questions from uploaded content, so that students receive comprehensive coverage of the material.

#### Acceptance Criteria

1. WHEN processed PDF content is available, THE Question_Generator SHALL create at least 10 questions covering different topics from the material
2. WHEN generating questions, THE Question_Generator SHALL create questions of varying difficulty levels (basic, intermediate, advanced)
3. WHEN content covers multiple topics, THE Question_Generator SHALL ensure balanced question distribution across all topics
4. THE Question_Generator SHALL create questions in formats suitable for oral examination (open-ended, analytical, conceptual)
5. WHEN insufficient content is available, THE Question_Generator SHALL inform the user and request additional study materials

### Requirement 3: Voice Question Delivery

**User Story:** As a student, I want to hear questions spoken aloud, so that I can experience a realistic viva examination environment.

#### Acceptance Criteria

1. WHEN a question is ready for delivery, THE TTS_Engine SHALL convert the text question to clear, natural-sounding speech
2. WHEN delivering questions, THE TTS_Engine SHALL use appropriate pacing and pronunciation for educational content
3. WHEN a user requests question repetition, THE TTS_Engine SHALL replay the current question
4. THE TTS_Engine SHALL support multiple voice options for user preference
5. WHEN technical terms or complex vocabulary are present, THE TTS_Engine SHALL pronounce them correctly

### Requirement 4: Voice Response Capture

**User Story:** As a student, I want to answer questions using my voice, so that I can practice speaking skills essential for oral examinations.

#### Acceptance Criteria

1. WHEN a question is delivered, THE STT_Engine SHALL activate microphone recording to capture user responses
2. WHEN recording user speech, THE STT_Engine SHALL convert voice input to accurate text transcription
3. WHEN background noise is detected, THE STT_Engine SHALL filter noise and focus on primary voice input
4. WHEN a user pauses during response, THE STT_Engine SHALL wait for continuation before processing
5. THE STT_Engine SHALL provide visual feedback indicating recording status (recording, processing, complete)

### Requirement 5: Answer Evaluation and Scoring

**User Story:** As a student, I want my answers to be evaluated and scored, so that I can understand my performance and identify areas for improvement.

#### Acceptance Criteria

1. WHEN a voice response is captured and transcribed, THE Answer_Evaluator SHALL assess the answer against the original content
2. WHEN evaluating answers, THE Answer_Evaluator SHALL assign scores based on accuracy, completeness, and relevance
3. WHEN scoring is complete, THE Answer_Evaluator SHALL provide detailed feedback explaining the score rationale
4. THE Answer_Evaluator SHALL use a consistent scoring scale from 0-100 for all evaluations
5. WHEN answers demonstrate partial understanding, THE Answer_Evaluator SHALL award partial credit appropriately

### Requirement 6: Cross-Questioning and Follow-ups

**User Story:** As an educator, I want the system to ask follow-up questions based on student responses, so that deeper understanding can be assessed.

#### Acceptance Criteria

1. WHEN a user provides an incomplete answer, THE Question_Generator SHALL create relevant follow-up questions
2. WHEN a user demonstrates good understanding, THE Question_Generator SHALL generate more challenging related questions
3. WHEN generating cross-questions, THE Viva_System SHALL maintain context from previous answers in the session
4. THE Question_Generator SHALL limit follow-up questions to maximum 3 per original question to maintain session flow
5. WHEN cross-questioning is complete, THE Viva_System SHALL proceed to the next main question

### Requirement 7: Session Management

**User Story:** As a student, I want to have structured viva sessions, so that I can track my progress and manage my practice time effectively.

#### Acceptance Criteria

1. WHEN a user starts a new session, THE Viva_System SHALL initialize all components and begin question delivery
2. WHEN a session is in progress, THE Viva_System SHALL track time spent and questions answered
3. WHEN a user requests session pause, THE Viva_System SHALL save current state and allow resumption
4. THE Viva_System SHALL limit session duration to maximum 30 minutes to maintain focus
5. WHEN a session ends, THE Viva_System SHALL compile all responses and scores for report generation

### Requirement 8: Final Report Generation

**User Story:** As a student, I want to receive a comprehensive report after my viva session, so that I can review my performance and plan further study.

#### Acceptance Criteria

1. WHEN a session is completed, THE Viva_System SHALL generate a detailed performance report
2. WHEN creating reports, THE Viva_System SHALL include overall score, individual question scores, and improvement suggestions
3. WHEN displaying results, THE Viva_System SHALL highlight strengths and areas needing attention
4. THE Viva_System SHALL provide the report in both on-screen display and downloadable PDF format
5. WHEN generating suggestions, THE Viva_System SHALL recommend specific topics for further study based on performance gaps

### Requirement 9: User Interface and Experience

**User Story:** As a user, I want an intuitive and responsive interface, so that I can focus on learning rather than navigating complex controls.

#### Acceptance Criteria

1. WHEN users access the application, THE Viva_System SHALL display a clean, professional interface with clear navigation
2. WHEN uploading files or starting sessions, THE Viva_System SHALL provide clear progress indicators and status updates
3. WHEN errors occur, THE Viva_System SHALL display helpful error messages with suggested solutions
4. THE Viva_System SHALL be responsive and work effectively on both desktop and tablet devices
5. WHEN users need help, THE Viva_System SHALL provide accessible help documentation and tooltips

### Requirement 10: Data Privacy and Security

**User Story:** As a user, I want my uploaded materials and responses to be secure, so that my academic information remains private and protected.

#### Acceptance Criteria

1. WHEN users upload PDF files, THE Viva_System SHALL store them securely with appropriate access controls
2. WHEN processing voice data, THE Viva_System SHALL handle audio recordings with privacy protection
3. WHEN sessions are complete, THE Viva_System SHALL provide options for data retention or deletion
4. THE Viva_System SHALL not share user data with third parties without explicit consent
5. WHEN storing user information, THE Viva_System SHALL use encryption for sensitive data protection