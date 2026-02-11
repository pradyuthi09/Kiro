# Design Document: AI-Powered Audience Insight Platform

## Overview

The AI-Powered Audience Insight Platform is a full-stack web application that processes social media comments through an AI/NLP pipeline to generate actionable audience insights. The system follows a microservices-inspired architecture with a React frontend, FastAPI backend, MongoDB database, and containerized AI models for sentiment analysis, emotion detection, toxicity filtering, and topic extraction.

The platform is designed for horizontal scalability, supporting concurrent users and large-scale comment processing through asynchronous task queues and caching layers. Security is enforced through JWT authentication, API rate limiting, and data encryption. The system provides RESTful APIs for integration with external tools and supports real-time progress tracking for long-running analysis jobs.

## High-Level Architecture

The system follows a three-tier architecture:

**Presentation Layer (Frontend)**
- React.js single-page application
- Responsive UI with Chart.js/Recharts for visualizations
- State management using React Context API or Redux
- Axios for HTTP client communication

**Application Layer (Backend)**
- FastAPI REST API server
- JWT-based authentication middleware
- Asynchronous task processing with Celery
- Redis for caching and session management
- Background workers for AI model inference

**Data Layer**
- MongoDB for document storage (comments, analysis results, user data)
- Redis for caching frequently accessed data
- S3-compatible object storage for exported files and visualizations

**AI/NLP Pipeline**
- Containerized transformer models (BERT/RoBERTa)
- Preprocessing pipeline (tokenization, cleaning)
- Post-processing for aggregation and insight generation
- Model serving via FastAPI endpoints or dedicated inference service

## System Components

### Frontend Components

**1. Authentication Module**
- Login/Register forms with validation
- JWT token management (storage, refresh)
- Protected route wrapper component

**2. Dashboard Module**
- Summary cards (total comments, sentiment breakdown, top topics)
- Navigation sidebar
- Recent analysis history list

**3. Comment Upload Module**
- File upload component (CSV/JSON)
- API integration form (platform selection, credentials)
- Upload progress indicator
- Validation and error display

**4. Analysis Results Module**
- Sentiment distribution pie chart
- Emotion distribution bar chart
- Topic frequency visualization (bar chart or treemap)
- Trend line graph (sentiment over time)
- Word cloud component
- Filtered comment list (genuine vs. toxic/spam)

**5. Comment Detail Module**
- Individual comment view with analysis metadata
- Smart reply suggestion display
- Reply editing and submission interface

**6. Settings Module**
- Toxicity sensitivity slider
- Emotion category selection
- Custom stop words input
- Notification preferences
- Theme toggle (light/dark)

**7. Export Module**
- Data export format selection (CSV/JSON)
- Visualization export (PNG/SVG)
- Download trigger and progress tracking

### Backend Components

**1. API Gateway (FastAPI Application)**
- Route handlers for all endpoints
- Request validation using Pydantic models
- Response serialization
- CORS middleware configuration
- Rate limiting middleware

**2. Authentication Service**
- User registration and login handlers
- JWT token generation and validation
- Password hashing (bcrypt)
- Session management
- Password reset flow

**3. Comment Ingestion Service**
- File parser (CSV/JSON)
- Data validation and cleaning
- Duplicate detection and removal
- Batch processing for large uploads
- Database persistence

**4. Analysis Orchestrator**
- Coordinates AI/NLP pipeline execution
- Manages asynchronous task queue (Celery)
- Tracks analysis job progress
- Aggregates results from multiple models
- Triggers notification service on completion

**5. Sentiment Analysis Service**
- Loads pre-trained BERT/RoBERTa model
- Tokenizes input text
- Performs inference
- Returns sentiment label (positive/negative/neutral) and confidence score

**6. Emotion Detection Service**
- Loads emotion classification model
- Performs multi-label classification
- Returns emotion labels with confidence scores
- Filters emotions below confidence threshold

**7. Toxicity Filtering Service**
- Loads toxicity detection model
- Identifies hate speech, harassment, profanity
- Detects spam patterns (repetitive text, links)
- Returns toxicity score and classification

**8. Topic Extraction Service**
- Preprocesses text (lowercasing, stop word removal)
- Applies TF-IDF or LDA for topic modeling
- Clusters semantically similar comments
- Extracts top keywords per topic
- Identifies trending topics over time

**9. Reply Suggestion Service**
- Loads conditional text generation model (GPT-2 or T5)
- Generates contextual replies based on comment sentiment and content
- Returns multiple reply options
- Applies tone matching

**10. Insight Generation Service**
- Aggregates analysis results
- Calculates statistics (percentages, averages)
- Generates visualization data structures
- Creates word clouds using WordCloud library
- Prepares data for frontend rendering

**11. Data Export Service**
- Queries database for filtered results
- Formats data as CSV or JSON
- Generates downloadable files
- Stores files temporarily in object storage
- Returns download URLs

**12. Notification Service**
- Sends email notifications (SMTP or SendGrid)
- Creates in-app notifications
- Checks user notification preferences
- Logs notification history

### Database Schema Design (MongoDB)

**Users Collection**
```json
{
  "_id": "ObjectId",
  "email": "string (unique, indexed)",
  "password_hash": "string",
  "created_at": "datetime",
  "updated_at": "datetime",
  "preferences": {
    "toxicity_sensitivity": "string (strict|moderate|lenient)",
    "emotion_categories": ["string"],
    "custom_stop_words": ["string"],
    "notifications_enabled": "boolean",
    "theme": "string (light|dark)"
  }
}
```

**Comments Collection**
```json
{
  "_id": "ObjectId",
  "user_id": "ObjectId (indexed)",
  "text": "string",
  "author": "string",
  "platform": "string",
  "timestamp": "datetime",
  "imported_at": "datetime",
  "analysis_id": "ObjectId (indexed)"
}
```

**Analysis_Results Collection**
```json
{
  "_id": "ObjectId",
  "user_id": "ObjectId (indexed)",
  "created_at": "datetime (indexed)",
  "status": "string (pending|processing|completed|failed)",
  "total_comments": "integer",
  "processed_comments": "integer",
  "sentiment_distribution": {
    "positive": "integer",
    "negative": "integer",
    "neutral": "integer"
  },
  "emotion_distribution": {
    "joy": "integer",
    "anger": "integer",
    "sadness": "integer",
    "fear": "integer",
    "surprise": "integer",
    "disgust": "integer"
  },
  "toxic_count": "integer",
  "spam_count": "integer",
  "top_topics": [
    {
      "name": "string",
      "frequency": "integer",
      "sentiment": "string",
      "keywords": ["string"]
    }
  ],
  "trends": [
    {
      "date": "datetime",
      "sentiment_score": "float"
    }
  ]
}
```

**Comment_Analysis Collection**
```json
{
  "_id": "ObjectId",
  "comment_id": "ObjectId (indexed)",
  "analysis_id": "ObjectId (indexed)",
  "sentiment": {
    "label": "string (positive|negative|neutral)",
    "confidence": "float"
  },
  "emotions": [
    {
      "label": "string",
      "confidence": "float"
    }
  ],
  "toxicity": {
    "is_toxic": "boolean",
    "score": "float",
    "categories": ["string"]
  },
  "topics": ["string"],
  "is_genuine": "boolean"
}
```

**Notifications Collection**
```json
{
  "_id": "ObjectId",
  "user_id": "ObjectId (indexed)",
  "type": "string (analysis_complete|toxic_alert|trending_topic)",
  "message": "string",
  "created_at": "datetime (indexed)",
  "read": "boolean"
}
```

## API Endpoints

### Authentication Endpoints

**POST /api/auth/register**
```json
Request:
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}

Response (201):
{
  "message": "User registered successfully",
  "user_id": "507f1f77bcf86cd799439011"
}
```

**POST /api/auth/login**
```json
Request:
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}

Response (200):
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "expires_in": 3600
}
```

**POST /api/auth/refresh**
```json
Request:
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}

Response (200):
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "expires_in": 3600
}
```

### Comment Management Endpoints

**POST /api/comments/upload**
```json
Request (multipart/form-data):
{
  "file": "comments.csv",
  "platform": "youtube"
}

Response (202):
{
  "message": "Upload initiated",
  "job_id": "507f1f77bcf86cd799439012",
  "total_comments": 5000
}
```

**GET /api/comments?analysis_id={id}&filter={genuine|toxic|spam}&limit={n}&offset={m}**
```json
Response (200):
{
  "comments": [
    {
      "id": "507f1f77bcf86cd799439013",
      "text": "Great video! Very informative.",
      "author": "user123",
      "platform": "youtube",
      "timestamp": "2024-01-15T10:30:00Z",
      "sentiment": "positive",
      "emotions": ["joy"],
      "is_genuine": true
    }
  ],
  "total": 4500,
  "limit": 50,
  "offset": 0
}
```

### Analysis Endpoints

**POST /api/analysis/start**
```json
Request:
{
  "comment_ids": ["507f1f77bcf86cd799439013", "..."],
  "options": {
    "toxicity_sensitivity": "moderate",
    "emotion_categories": ["joy", "anger", "sadness"]
  }
}

Response (202):
{
  "analysis_id": "507f1f77bcf86cd799439014",
  "status": "processing",
  "estimated_time": 120
}
```

**GET /api/analysis/{analysis_id}/status**
```json
Response (200):
{
  "analysis_id": "507f1f77bcf86cd799439014",
  "status": "processing",
  "progress": 65,
  "processed_comments": 3250,
  "total_comments": 5000
}
```

**GET /api/analysis/{analysis_id}/results**
```json
Response (200):
{
  "analysis_id": "507f1f77bcf86cd799439014",
  "created_at": "2024-01-15T10:35:00Z",
  "total_comments": 5000,
  "sentiment_distribution": {
    "positive": 3200,
    "negative": 800,
    "neutral": 1000
  },
  "emotion_distribution": {
    "joy": 2800,
    "anger": 600,
    "sadness": 400,
    "fear": 100,
    "surprise": 500,
    "disgust": 200
  },
  "toxic_count": 150,
  "spam_count": 100,
  "top_topics": [
    {
      "name": "video_quality",
      "frequency": 450,
      "sentiment": "positive",
      "keywords": ["quality", "resolution", "clear"]
    }
  ]
}
```

### Insight Endpoints

**GET /api/insights/{analysis_id}/visualizations**
```json
Response (200):
{
  "sentiment_chart": {
    "type": "pie",
    "data": {
      "labels": ["Positive", "Negative", "Neutral"],
      "values": [3200, 800, 1000]
    }
  },
  "emotion_chart": {
    "type": "bar",
    "data": {
      "labels": ["Joy", "Anger", "Sadness", "Fear", "Surprise", "Disgust"],
      "values": [2800, 600, 400, 100, 500, 200]
    }
  },
  "word_cloud_url": "https://storage.example.com/wordclouds/507f1f77bcf86cd799439014.png"
}
```

**GET /api/insights/{analysis_id}/trends?start_date={date}&end_date={date}**
```json
Response (200):
{
  "trends": [
    {
      "date": "2024-01-01",
      "sentiment_score": 0.65,
      "comment_count": 450
    },
    {
      "date": "2024-01-02",
      "sentiment_score": 0.72,
      "comment_count": 520
    }
  ]
}
```

### Reply Suggestion Endpoints

**POST /api/replies/suggest**
```json
Request:
{
  "comment_id": "507f1f77bcf86cd799439013",
  "num_suggestions": 3
}

Response (200):
{
  "suggestions": [
    "Thank you so much! I'm glad you found it helpful.",
    "I appreciate your feedback! Stay tuned for more content.",
    "Thanks for watching! Let me know if you have any questions."
  ]
}
```

### Export Endpoints

**POST /api/export/data**
```json
Request:
{
  "analysis_id": "507f1f77bcf86cd799439014",
  "format": "csv",
  "filters": {
    "sentiment": "positive",
    "is_genuine": true
  }
}

Response (200):
{
  "download_url": "https://storage.example.com/exports/507f1f77bcf86cd799439015.csv",
  "expires_at": "2024-01-15T12:00:00Z"
}
```

**POST /api/export/visualization**
```json
Request:
{
  "analysis_id": "507f1f77bcf86cd799439014",
  "visualization_type": "sentiment_chart",
  "format": "png"
}

Response (200):
{
  "download_url": "https://storage.example.com/exports/sentiment_507f1f77bcf86cd799439014.png",
  "expires_at": "2024-01-15T12:00:00Z"
}
```

### User Settings Endpoints

**GET /api/users/preferences**
```json
Response (200):
{
  "toxicity_sensitivity": "moderate",
  "emotion_categories": ["joy", "anger", "sadness", "fear", "surprise", "disgust"],
  "custom_stop_words": ["the", "and", "or"],
  "notifications_enabled": true,
  "theme": "dark"
}
```

**PUT /api/users/preferences**
```json
Request:
{
  "toxicity_sensitivity": "strict",
  "notifications_enabled": false
}

Response (200):
{
  "message": "Preferences updated successfully"
}
```

### Notification Endpoints

**GET /api/notifications?limit={n}&offset={m}**
```json
Response (200):
{
  "notifications": [
    {
      "id": "507f1f77bcf86cd799439016",
      "type": "analysis_complete",
      "message": "Your analysis of 5000 comments is complete",
      "created_at": "2024-01-15T10:40:00Z",
      "read": false
    }
  ],
  "total": 15,
  "unread_count": 3
}
```

**PUT /api/notifications/{notification_id}/read**
```json
Response (200):
{
  "message": "Notification marked as read"
}
```

## Data Flow Description

### Comment Upload and Analysis Flow

1. User uploads CSV/JSON file via frontend
2. Frontend sends multipart request to `/api/comments/upload`
3. Backend validates file format and extracts comments
4. Backend removes duplicates and stores comments in MongoDB
5. Backend creates analysis job and returns job_id
6. Frontend polls `/api/analysis/{analysis_id}/status` for progress
7. Backend worker processes comments through AI/NLP pipeline:
   - Sentiment analysis (BERT model)
   - Emotion detection (RoBERTa model)
   - Toxicity filtering (toxicity classifier)
   - Topic extraction (TF-IDF + clustering)
8. Backend aggregates results and stores in Analysis_Results collection
9. Backend sends notification to user
10. Frontend fetches results from `/api/analysis/{analysis_id}/results`
11. Frontend renders visualizations using Chart.js

### AI/NLP Pipeline Processing Flow

1. Comment text enters preprocessing stage:
   - Lowercasing
   - Special character removal
   - Tokenization
2. Preprocessed text sent to sentiment model:
   - BERT tokenizer encodes text
   - Model inference returns logits
   - Softmax applied to get probabilities
   - Highest probability determines sentiment label
3. Same text sent to emotion model:
   - Multi-label classification
   - Sigmoid applied to get per-emotion probabilities
   - Emotions above threshold (0.3) are retained
4. Text sent to toxicity filter:
   - Binary classification for toxic/non-toxic
   - Pattern matching for spam detection
   - Toxicity score calculated
5. Text sent to topic extractor:
   - TF-IDF vectorization
   - K-means clustering or LDA
   - Top keywords extracted per cluster
6. All results combined and stored in Comment_Analysis collection

### Reply Suggestion Flow

1. User clicks on comment in frontend
2. Frontend sends comment_id to `/api/replies/suggest`
3. Backend retrieves comment text and analysis metadata
4. Backend constructs prompt for text generation model:
   - Includes comment text, sentiment, and context
5. Model generates 3 reply options
6. Backend applies post-processing (length limits, profanity filter)
7. Backend returns suggestions to frontend
8. User selects and optionally edits reply
9. User posts reply (external to platform)

## Deployment Architecture

### Containerization (Docker)

**Frontend Container**
- Base image: node:18-alpine
- Build React app for production
- Serve static files via Nginx
- Exposed port: 80

**Backend Container**
- Base image: python:3.11-slim
- Install FastAPI, dependencies
- Run Uvicorn ASGI server
- Exposed port: 8000

**Celery Worker Container**
- Base image: python:3.11-slim
- Install AI/NLP libraries (transformers, torch)
- Download pre-trained models
- Run Celery worker process

**Redis Container**
- Base image: redis:7-alpine
- Exposed port: 6379

**MongoDB Container**
- Base image: mongo:7
- Persistent volume for data
- Exposed port: 27017

### AWS Deployment Architecture

**Compute**
- ECS Fargate for container orchestration
- Auto-scaling groups for backend and worker containers
- Application Load Balancer for traffic distribution

**Storage**
- S3 for exported files and visualizations
- EBS volumes for MongoDB persistence

**Networking**
- VPC with public and private subnets
- Security groups for access control
- CloudFront CDN for frontend static assets

**Monitoring**
- CloudWatch for logs and metrics
- X-Ray for distributed tracing
- SNS for alerting

### CI/CD Pipeline

1. Code pushed to GitHub repository
2. GitHub Actions triggers build pipeline
3. Run unit tests and linting
4. Build Docker images
5. Push images to ECR (Elastic Container Registry)
6. Deploy to ECS using rolling update strategy
7. Run smoke tests
8. Notify team of deployment status

## Scalability Considerations

### Horizontal Scaling

**Backend API Servers**
- Stateless design allows multiple instances
- Load balancer distributes requests
- Auto-scaling based on CPU/memory metrics

**Celery Workers**
- Multiple worker instances process analysis jobs concurrently
- Task queue (Redis) coordinates work distribution
- Workers can be scaled independently of API servers

**Database Sharding**
- MongoDB supports horizontal scaling via sharding
- Shard key: user_id for even distribution
- Replica sets for high availability

### Caching Strategy

**Redis Caching**
- Cache frequently accessed analysis results (TTL: 1 hour)
- Cache user preferences (TTL: 24 hours)
- Cache aggregated statistics (TTL: 30 minutes)

**CDN Caching**
- Cache frontend static assets
- Cache exported visualizations
- Edge locations reduce latency

### Asynchronous Processing

**Celery Task Queue**
- Long-running analysis jobs processed asynchronously
- Prevents API timeout issues
- Allows progress tracking and cancellation

**Batch Processing**
- Process comments in batches of 100
- Reduces memory footprint
- Enables incremental progress updates

### Database Optimization

**Indexing**
- Index on user_id for fast user-specific queries
- Index on created_at for time-based queries
- Compound index on (user_id, created_at) for dashboard queries

**Query Optimization**
- Use projection to fetch only required fields
- Implement pagination for large result sets
- Use aggregation pipeline for complex analytics

## Security Considerations

### Authentication and Authorization

**JWT Tokens**
- Access tokens expire after 1 hour
- Refresh tokens expire after 7 days
- Tokens signed with HS256 algorithm
- Secret key stored in environment variables

**Password Security**
- Passwords hashed using bcrypt (cost factor: 12)
- Minimum password requirements enforced
- Password reset via secure email link (expires in 1 hour)

### API Security

**Rate Limiting**
- 100 requests per minute per user
- 1000 requests per hour per user
- Implemented using Redis-based sliding window

**CORS Configuration**
- Whitelist allowed origins
- Restrict HTTP methods
- Limit exposed headers

**Input Validation**
- Pydantic models validate all request bodies
- File upload size limited to 50MB
- Allowed file types: CSV, JSON only

### Data Security

**Encryption**
- TLS 1.3 for data in transit
- Database encryption at rest (MongoDB encryption)
- S3 bucket encryption for stored files

**Data Privacy**
- User data isolated by user_id
- No cross-user data access
- GDPR-compliant data deletion on request

**API Key Management**
- API keys hashed before storage
- Keys rotatable by users
- Keys scoped to specific permissions

### Infrastructure Security

**Network Security**
- Private subnets for database and workers
- Security groups restrict inbound traffic
- VPC peering for inter-service communication

**Secrets Management**
- AWS Secrets Manager for sensitive credentials
- Environment variables for configuration
- No hardcoded secrets in code

**Logging and Monitoring**
- Log all authentication attempts
- Log API access with user_id and IP
- Alert on suspicious activity patterns

## Error Handling Strategy

### API Error Responses

**Standard Error Format**
```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "The uploaded file format is not supported",
    "details": {
      "field": "file",
      "allowed_formats": ["csv", "json"]
    }
  }
}
```

**HTTP Status Codes**
- 400: Bad Request (invalid input)
- 401: Unauthorized (missing/invalid token)
- 403: Forbidden (insufficient permissions)
- 404: Not Found (resource doesn't exist)
- 429: Too Many Requests (rate limit exceeded)
- 500: Internal Server Error (unexpected error)
- 503: Service Unavailable (system overload)

### Error Handling Patterns

**Try-Catch Blocks**
- Wrap all external API calls
- Wrap all database operations
- Wrap all AI model inference calls

**Graceful Degradation**
- If sentiment model fails, continue with other analyses
- If topic extraction fails, return partial results
- If visualization generation fails, provide raw data

**Retry Logic**
- Retry transient failures (network timeouts) up to 3 times
- Exponential backoff between retries
- Log all retry attempts

**Circuit Breaker**
- Detect repeated failures in AI model inference
- Open circuit after 5 consecutive failures
- Prevent cascading failures

### Logging Strategy

**Log Levels**
- DEBUG: Detailed diagnostic information
- INFO: General informational messages
- WARNING: Unexpected but handled situations
- ERROR: Error events that allow continued operation
- CRITICAL: Severe errors requiring immediate attention

**Structured Logging**
```json
{
  "timestamp": "2024-01-15T10:35:00Z",
  "level": "ERROR",
  "service": "sentiment_analysis",
  "user_id": "507f1f77bcf86cd799439011",
  "analysis_id": "507f1f77bcf86cd799439014",
  "message": "Model inference failed",
  "error": "CUDA out of memory",
  "stack_trace": "..."
}
```

**Log Aggregation**
- Centralized logging using CloudWatch or ELK stack
- Searchable and filterable logs
- Retention policy: 30 days

### User-Facing Error Messages

**Friendly Error Messages**
- Avoid technical jargon
- Provide actionable guidance
- Include support contact information

**Examples**
- "We couldn't process your file. Please make sure it's in CSV or JSON format."
- "Analysis is taking longer than expected. We'll notify you when it's complete."
- "Something went wrong on our end. Please try again in a few minutes."


