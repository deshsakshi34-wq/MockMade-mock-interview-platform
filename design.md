# Design Document: MockMade AI Interview & Viva Practice Platform

## Overview

MockMade is a web and mobile platform that provides AI-powered interview and viva practice through realistic simulations. The system consists of a frontend application for user interaction, a backend API for business logic, an AI engine for question generation and feedback analysis, a speech processing pipeline for voice input, and an analytics module for performance tracking.

The platform follows a microservices-inspired architecture with clear separation between the presentation layer, business logic, AI processing, and data persistence. This design enables independent scaling of compute-intensive AI operations while maintaining responsive user interactions.

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer                             │
│  ┌──────────────────┐         ┌──────────────────┐         │
│  │   Web App        │         │   Mobile App     │         │
│  │  (React/Vue)     │         │  (React Native)  │         │
│  └──────────────────┘         └──────────────────┘         │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ HTTPS/REST API
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                     API Gateway                              │
│              (Authentication, Rate Limiting)                 │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   Backend Services                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Session    │  │   User       │  │  Analytics   │     │
│  │   Service    │  │   Service    │  │   Service    │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            │
                ┌───────────┴───────────┐
                ▼                       ▼
┌──────────────────────────┐  ┌──────────────────────────┐
│     AI Engine            │  │   Speech Processor       │
│  ┌────────────────┐      │  │  ┌────────────────┐     │
│  │ Question Gen   │      │  │  │ Speech-to-Text │     │
│  │ (LLM API)      │      │  │  │ (Whisper/Cloud)│     │
│  └────────────────┘      │  │  └────────────────┘     │
│  ┌────────────────┐      │  │  ┌────────────────┐     │
│  │ Feedback Gen   │      │  │  │ Voice Analysis │     │
│  │ (LLM + Rules)  │      │  │  │ (Prosody)      │     │
│  └────────────────┘      │  │  └────────────────┘     │
└──────────────────────────┘  └──────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   Data Layer                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │  PostgreSQL  │  │   Redis      │  │  S3/Blob     │     │
│  │  (Sessions,  │  │  (Cache)     │  │  (Audio)     │     │
│  │   Users)     │  │              │  │              │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### Design Principles

1. **Separation of Concerns**: Clear boundaries between UI, business logic, AI processing, and data storage
2. **Scalability**: AI-intensive operations can scale independently from user-facing services
3. **Responsiveness**: Asynchronous processing for AI operations with real-time progress updates
4. **Data Privacy**: Encryption at rest and in transit, minimal data retention policies
5. **Extensibility**: Modular design allows adding new Practice_Modes and feedback dimensions

## Components and Interfaces

### 1. Frontend Application

**Responsibilities:**
- Render user interface for practice sessions
- Capture user input (text and voice)
- Display questions, feedback, and analytics
- Manage client-side session state

**Key Interfaces:**
```typescript
interface PracticeSession {
  sessionId: string;
  userId: string;
  practiceMode: PracticeMode;
  questions: Question[];
  currentQuestionIndex: number;
  startTime: Date;
  status: 'active' | 'paused' | 'completed';
}

interface Question {
  questionId: string;
  text: string;
  category: 'technical' | 'behavioral' | 'situational';
  difficulty: 'easy' | 'medium' | 'hard';
  expectedDuration: number; // seconds
}

interface Answer {
  questionId: string;
  answerText: string;
  audioUrl?: string;
  duration: number;
  timestamp: Date;
}
```

### 2. API Gateway

**Responsibilities:**
- Route requests to appropriate backend services
- Authenticate and authorize users
- Rate limiting and request validation
- API versioning

**Key Endpoints:**
```
POST   /api/v1/sessions/start
POST   /api/v1/sessions/{sessionId}/pause
POST   /api/v1/sessions/{sessionId}/resume
POST   /api/v1/sessions/{sessionId}/complete
POST   /api/v1/sessions/{sessionId}/answers
GET    /api/v1/sessions/{sessionId}
GET    /api/v1/sessions/history
GET    /api/v1/analytics/dashboard
POST   /api/v1/speech/transcribe
POST   /api/v1/auth/login
POST   /api/v1/auth/register
```

### 3. Session Service

**Responsibilities:**
- Manage practice session lifecycle
- Coordinate question generation
- Store session state and answers
- Trigger feedback generation

**Key Operations:**
```typescript
interface SessionService {
  startSession(userId: string, config: SessionConfig): Promise<PracticeSession>;
  pauseSession(sessionId: string): Promise<void>;
  resumeSession(sessionId: string): Promise<PracticeSession>;
  submitAnswer(sessionId: string, answer: Answer): Promise<Feedback>;
  completeSession(sessionId: string): Promise<SessionSummary>;
  getSessionHistory(userId: string): Promise<PracticeSession[]>;
}

interface SessionConfig {
  practiceMode: PracticeMode;
  jobRole?: string;
  subjectArea?: string;
  duration?: number;
  focusAreas?: string[];
}
```

### 4. AI Engine

**Responsibilities:**
- Generate contextually relevant questions
- Analyze answer quality and content
- Generate personalized feedback
- Adapt to user performance patterns

**Question Generation:**
```typescript
interface QuestionGenerator {
  generateQuestions(
    practiceMode: PracticeMode,
    count: number,
    context: QuestionContext
  ): Promise<Question[]>;
}

interface QuestionContext {
  jobRole?: string;
  subjectArea?: string;
  weaknessAreas: string[];
  previousQuestions: string[];
  difficultyDistribution: DifficultyDistribution;
}
```

**Feedback Generation:**
```typescript
interface FeedbackGenerator {
  analyzAnswer(
    question: Question,
    answer: Answer,
    voiceMetrics?: VoiceMetrics
  ): Promise<Feedback>;
}

interface Feedback {
  answerId: string;
  scores: {
    clarity: number;      // 0-100
    confidence: number;   // 0-100
    structure: number;    // 0-100
    delivery: number;     // 0-100
    overall: number;      // 0-100
  };
  strengths: string[];
  improvements: string[];
  detailedAnalysis: string;
}
```

### 5. Speech Processor

**Responsibilities:**
- Convert speech to text
- Analyze vocal delivery metrics
- Detect filler words and speech patterns
- Assess pace and tone

**Key Operations:**
```typescript
interface SpeechProcessor {
  transcribe(audioData: Buffer): Promise<Transcription>;
  analyzeVoice(audioData: Buffer): Promise<VoiceMetrics>;
}

interface Transcription {
  text: string;
  confidence: number;
  duration: number;
  words: WordTimestamp[];
}

interface VoiceMetrics {
  pace: number;              // words per minute
  fillerWordCount: number;
  fillerWords: string[];
  pauseDuration: number;     // total pause time in seconds
  toneVariation: number;     // 0-100, higher = more varied
  volume: number;            // average volume level
  clarity: number;           // 0-100, speech clarity score
}
```

### 6. Analytics Module

**Responsibilities:**
- Calculate performance scores
- Track progress over time
- Identify weakness areas
- Generate insights and recommendations

**Key Operations:**
```typescript
interface AnalyticsService {
  calculateSessionScore(session: PracticeSession): Promise<PerformanceScore>;
  getPerformanceTrends(userId: string, timeRange: TimeRange): Promise<TrendData>;
  identifyWeaknesses(userId: string): Promise<WeaknessArea[]>;
  generateRecommendations(userId: string): Promise<Recommendation[]>;
}

interface PerformanceScore {
  sessionId: string;
  overallScore: number;
  dimensionScores: {
    clarity: number;
    confidence: number;
    structure: number;
    delivery: number;
  };
  questionScores: QuestionScore[];
  timestamp: Date;
}

interface WeaknessArea {
  category: string;
  averageScore: number;
  occurrences: number;
  trend: 'improving' | 'stable' | 'declining';
  priority: 'high' | 'medium' | 'low';
}
```

### 7. User Service

**Responsibilities:**
- Manage user accounts and authentication
- Store user preferences and settings
- Handle data privacy requests

**Key Operations:**
```typescript
interface UserService {
  register(credentials: UserCredentials): Promise<User>;
  authenticate(credentials: UserCredentials): Promise<AuthToken>;
  getUserProfile(userId: string): Promise<UserProfile>;
  updatePreferences(userId: string, preferences: UserPreferences): Promise<void>;
  deleteUserData(userId: string): Promise<void>;
}

interface UserProfile {
  userId: string;
  email: string;
  name: string;
  preferences: UserPreferences;
  createdAt: Date;
}

interface UserPreferences {
  defaultPracticeMode: PracticeMode;
  preferredInputMethod: 'voice' | 'text';
  sessionDuration: number;
  notificationsEnabled: boolean;
}
```

## Data Models

### Core Entities

**User**
```typescript
interface User {
  userId: string;           // UUID
  email: string;            // unique
  passwordHash: string;     // bcrypt hash
  name: string;
  preferences: UserPreferences;
  createdAt: Date;
  lastLoginAt: Date;
}
```

**PracticeSession**
```typescript
interface PracticeSession {
  sessionId: string;        // UUID
  userId: string;           // foreign key
  practiceMode: PracticeMode;
  jobRole?: string;
  subjectArea?: string;
  questions: Question[];
  answers: Answer[];
  status: SessionStatus;
  startTime: Date;
  endTime?: Date;
  pausedAt?: Date;
  totalDuration: number;    // seconds
}

type PracticeMode = 'technical_interview' | 'hr_interview' | 'viva' | 'presentation';
type SessionStatus = 'active' | 'paused' | 'completed' | 'abandoned';
```

**Question**
```typescript
interface Question {
  questionId: string;       // UUID
  sessionId: string;        // foreign key
  text: string;
  category: QuestionCategory;
  difficulty: Difficulty;
  expectedDuration: number;
  metadata: {
    topics: string[];
    generatedAt: Date;
    modelVersion: string;
  };
}

type QuestionCategory = 'technical' | 'behavioral' | 'situational' | 'domain_specific';
type Difficulty = 'easy' | 'medium' | 'hard';
```

**Answer**
```typescript
interface Answer {
  answerId: string;         // UUID
  questionId: string;       // foreign key
  sessionId: string;        // foreign key
  answerText: string;       // transcribed or typed
  audioUrl?: string;        // S3/blob storage URL
  inputMethod: 'voice' | 'text';
  duration: number;         // seconds
  submittedAt: Date;
  feedback?: Feedback;
}
```

**Feedback**
```typescript
interface Feedback {
  feedbackId: string;       // UUID
  answerId: string;         // foreign key
  scores: FeedbackScores;
  strengths: string[];
  improvements: string[];
  detailedAnalysis: string;
  generatedAt: Date;
}

interface FeedbackScores {
  clarity: number;          // 0-100
  confidence: number;       // 0-100
  structure: number;        // 0-100
  delivery: number;         // 0-100
  overall: number;          // 0-100
}
```

**PerformanceMetrics**
```typescript
interface PerformanceMetrics {
  metricId: string;         // UUID
  userId: string;           // foreign key
  sessionId: string;        // foreign key
  overallScore: number;
  dimensionScores: FeedbackScores;
  weaknessAreas: WeaknessArea[];
  calculatedAt: Date;
}
```

### Database Schema Considerations

- **Indexing**: Index on userId, sessionId, createdAt for efficient queries
- **Partitioning**: Partition sessions and answers by date for performance
- **Archival**: Archive completed sessions older than 1 year to cold storage
- **Encryption**: Encrypt sensitive fields (email, audioUrl) at rest

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property Reflection

After analyzing all acceptance criteria, I've identified several areas where properties can be consolidated:

**Consolidation Opportunities:**
1. Properties 2.1 and 2.2 (voice and text input acceptance) can be combined into a single property about input method support
2. Properties 3.2 and 3.4 (feedback dimensions and voice metrics) both test completeness of analysis - can be combined
3. Properties 6.3, 6.4, and 6.5 (data persistence and retrieval) all test round-trip data integrity - can be consolidated
4. Properties 8.2 and 8.4 (session data and audio encryption) both test data persistence - can be combined into a general persistence property

**Redundancy Elimination:**
- Property 4.5 (individual question scores) is implied by Property 4.1 (session scores for all dimensions)
- Property 5.5 (weakness area updates) is implied by Property 5.1 (weakness identification and recommendations)
- Property 9.2 (pattern identification) is too vague and is covered by more specific properties 9.1, 9.4, and 9.5

### Correctness Properties

Property 1: Question-Mode Alignment
*For any* practice session with a specified practice mode, all generated questions should be appropriate to that mode's category (technical, behavioral, or domain-specific).
**Validates: Requirements 1.1**

Property 2: Question Type Diversity
*For any* practice session, the generated questions should include multiple question categories when applicable to the practice mode.
**Validates: Requirements 1.2**

Property 3: Domain Relevance
*For any* practice session with a specified job role or subject area, all generated questions should be relevant to that domain.
**Validates: Requirements 1.3**

Property 4: Weakness Prioritization
*For any* user with identified weakness areas, the proportion of questions targeting those areas should be higher than in sessions without weakness targeting.
**Validates: Requirements 1.4**

Property 5: Difficulty Distribution
*For any* practice session with multiple questions, the questions should include at least two different difficulty levels.
**Validates: Requirements 1.5**

Property 6: Input Method Support
*For any* answer submission, the platform should successfully accept and process the input regardless of whether it's voice or text.
**Validates: Requirements 2.1, 2.2**

Property 7: Session State Preservation
*For any* practice session, switching input methods should preserve all session data including questions, answers, and progress.
**Validates: Requirements 2.4**

Property 8: Feedback Completeness
*For any* submitted answer, the generated feedback should include scores for all four evaluation dimensions (clarity, confidence, structure, delivery) and voice metrics when applicable.
**Validates: Requirements 3.2, 3.4**

Property 9: Feedback Balance
*For any* generated feedback, both the strengths array and improvements array should be non-empty.
**Validates: Requirements 3.5**

Property 10: Improvement Suggestions
*For any* generated feedback, the improvements array should contain at least one specific, actionable suggestion.
**Validates: Requirements 3.3**

Property 11: Score Dimension Completeness
*For any* completed practice session, performance scores should exist for all evaluation dimensions (clarity, confidence, structure, delivery, overall).
**Validates: Requirements 4.1**

Property 12: Score Range Validity
*For any* calculated score, the value should fall within the range [0, 100].
**Validates: Requirements 4.3**

Property 13: Trend Tracking
*For any* user with multiple completed sessions, performance trend data should be calculated showing score changes over time.
**Validates: Requirements 4.4**

Property 14: Weakness-Based Recommendations
*For any* user with identified weakness areas, the platform should generate practice recommendations that target at least one of those weakness areas.
**Validates: Requirements 5.1**

Property 15: Adaptive Question Generation
*For any* user whose performance score improves in a weakness area above a threshold, subsequent sessions should reduce the proportion of questions targeting that area.
**Validates: Requirements 5.2**

Property 16: History-Informed Recommendations
*For any* two users with different practice histories, their personalized recommendations should differ.
**Validates: Requirements 5.3**

Property 17: Session Option Availability
*For any* practice session request, the platform should offer both general and personalized session configuration options.
**Validates: Requirements 5.4**

Property 18: Session Initialization
*For any* set of session parameters, starting a session should create a new practice session with all specified parameters correctly set.
**Validates: Requirements 6.1**

Property 19: Pause-Resume Round Trip
*For any* active practice session, pausing then immediately resuming should preserve the session state including current question index, answers, and timing.
**Validates: Requirements 6.2**

Property 20: Session Data Persistence Round Trip
*For any* completed practice session, saving then retrieving the session should produce equivalent data including all answers, feedback, and scores.
**Validates: Requirements 6.3, 8.2**

Property 21: Session History Completeness
*For any* user with completed sessions, requesting session history should return all sessions with summary metrics for each.
**Validates: Requirements 6.4**

Property 22: Feedback Retrieval
*For any* past practice session with feedback, the detailed feedback should be retrievable and match the original feedback.
**Validates: Requirements 6.5**

Property 23: Cross-Device Data Synchronization
*For any* user data modified on one device, the same data should be accessible and consistent when accessed from a different device.
**Validates: Requirements 7.3**

Property 24: Password Security
*For any* stored user password, the stored value should be a cryptographic hash (not plaintext) using a secure hashing algorithm.
**Validates: Requirements 8.1**

Property 25: Authentication Enforcement
*For any* request to access user-specific data without valid authentication, the platform should deny access and return an authentication error.
**Validates: Requirements 8.3**

Property 26: Audio Encryption at Rest
*For any* stored audio recording, the data should be encrypted when persisted to storage.
**Validates: Requirements 8.4**

Property 27: Data Deletion Completeness
*For any* user data deletion request, all user-associated data (sessions, answers, audio, scores) should be removed from storage.
**Validates: Requirements 8.5**

Property 28: Multi-Session Trend Availability
*For any* user with multiple completed sessions, the analytics dashboard should display performance trends across those sessions.
**Validates: Requirements 9.1**

Property 29: Comparative Analysis Threshold
*For any* user with at least 5 completed sessions, the analytics module should provide comparative analysis against previous performance.
**Validates: Requirements 9.4**

Property 30: Improvement and Challenge Identification
*For any* user with sufficient practice history, the platform should identify both most improved areas and persistent challenges.
**Validates: Requirements 9.5**

Property 31: Question Uniqueness Window
*For any* sequence of 10 consecutive practice sessions for a user, no two questions should have identical text.
**Validates: Requirements 10.1**

Property 32: Topic Diversity
*For any* practice session with multiple questions, the questions should cover at least two distinct topics.
**Validates: Requirements 10.2**

Property 33: Question Flagging
*For any* user-reported question issue, the question should be marked with a review flag in the system.
**Validates: Requirements 10.4**

## Error Handling

### Error Categories

**1. User Input Errors**
- Invalid session parameters (missing required fields, invalid practice mode)
- Empty or malformed answer submissions
- Invalid authentication credentials

**Error Response:**
```typescript
interface ErrorResponse {
  error: {
    code: string;
    message: string;
    details?: Record<string, any>;
  };
  statusCode: number;
}
```

**Handling Strategy:**
- Validate all inputs at API gateway level
- Return 400 Bad Request with descriptive error messages
- Log validation failures for monitoring

**2. AI Service Errors**
- Question generation failures
- Feedback analysis timeouts
- LLM API rate limiting or unavailability

**Handling Strategy:**
- Implement retry logic with exponential backoff (max 3 retries)
- Fall back to cached questions if generation fails
- Return 503 Service Unavailable if AI services are down
- Queue feedback generation for async processing if real-time fails

**3. Speech Processing Errors**
- Audio transcription failures
- Poor audio quality
- Unsupported audio formats

**Handling Strategy:**
- Validate audio format and size before processing
- Return specific error codes for audio quality issues
- Provide user-friendly guidance for improving audio input
- Allow users to retry or switch to text input

**4. Data Persistence Errors**
- Database connection failures
- Storage quota exceeded
- Data corruption

**Handling Strategy:**
- Implement database connection pooling and retry logic
- Use transactions for multi-step operations
- Maintain data integrity with foreign key constraints
- Regular backups and point-in-time recovery

**5. Authentication and Authorization Errors**
- Invalid or expired tokens
- Insufficient permissions
- Account locked or suspended

**Handling Strategy:**
- Return 401 Unauthorized for authentication failures
- Return 403 Forbidden for authorization failures
- Implement token refresh mechanism
- Log security-related errors for audit

### Error Recovery Patterns

**Session Recovery:**
- Auto-save session state every 30 seconds
- Allow users to resume interrupted sessions
- Preserve partial answers and progress

**Graceful Degradation:**
- If AI feedback is unavailable, provide basic scoring
- If voice analysis fails, accept text transcription only
- If analytics are slow, show cached data with staleness indicator

**Circuit Breaker Pattern:**
- Monitor AI service health
- Open circuit after 5 consecutive failures
- Provide fallback responses during circuit open state
- Attempt recovery after cooldown period

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing as complementary approaches:

**Unit Tests:**
- Specific examples demonstrating correct behavior
- Edge cases and boundary conditions
- Error handling scenarios
- Integration points between components

**Property-Based Tests:**
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Validation of correctness properties defined in this document
- Minimum 100 iterations per property test

### Property-Based Testing Configuration

**Framework Selection:**
- **TypeScript/JavaScript**: fast-check
- **Python**: Hypothesis
- **Java**: jqwik
- **Go**: gopter

**Test Configuration:**
- Minimum 100 iterations per property test
- Each test must reference its design document property
- Tag format: `Feature: mock-interview-platform, Property {number}: {property_text}`

**Example Property Test Structure:**
```typescript
// Feature: mock-interview-platform, Property 1: Question-Mode Alignment
describe('Question Generation', () => {
  it('generates questions appropriate to practice mode', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.record({
          practiceMode: fc.constantFrom('technical_interview', 'hr_interview', 'viva'),
          count: fc.integer({ min: 1, max: 10 })
        }),
        async ({ practiceMode, count }) => {
          const questions = await questionGenerator.generateQuestions(
            practiceMode,
            count,
            {}
          );
          
          // All questions should match the practice mode
          questions.forEach(q => {
            expect(isAppropriateForMode(q, practiceMode)).toBe(true);
          });
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

### Test Coverage Requirements

**Backend Services:**
- Session Service: 90%+ coverage
- AI Engine interfaces: 85%+ coverage
- Analytics Module: 90%+ coverage
- User Service: 95%+ coverage (security-critical)

**Property Test Coverage:**
- Each correctness property must have at least one property-based test
- Properties marked as "edge-case" in prework should be covered by generators
- Round-trip properties (pause-resume, data persistence) are critical

**Integration Tests:**
- End-to-end session flow (start → answer → feedback → complete)
- Cross-service communication (Session → AI Engine → Analytics)
- Authentication and authorization flows
- Data synchronization across devices

**Performance Tests:**
- Feedback generation latency (target: <5 seconds)
- Concurrent session handling (target: 1000 concurrent users)
- Database query performance (target: <100ms for reads)
- API response times (target: <200ms for non-AI endpoints)

### Testing Best Practices

**Unit Test Balance:**
- Focus unit tests on specific examples and edge cases
- Avoid writing too many unit tests for scenarios covered by property tests
- Use unit tests for integration points and error conditions
- Property tests handle comprehensive input coverage

**Mock and Stub Strategy:**
- Mock external AI services (LLM APIs) in unit tests
- Use test doubles for speech-to-text services
- Stub database connections for fast unit tests
- Integration tests use real services in test environment

**Test Data Management:**
- Use factories for generating test entities
- Maintain separate test database with seed data
- Clean up test data after each test run
- Use realistic but anonymized data for testing

**Continuous Testing:**
- Run unit tests on every commit
- Run property tests in CI/CD pipeline
- Run integration tests before deployment
- Schedule performance tests weekly
