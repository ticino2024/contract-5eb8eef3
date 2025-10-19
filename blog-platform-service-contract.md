# Blog Platform Service Contract

## 1. Service Overview

### 1.1 Service Name
**ArticleHub** - A Modern Blog Platform

### 1.2 Service Description
ArticleHub is a full-featured blog platform that enables users to create, edit, publish, and share articles with markdown support. The platform includes robust user authentication, article management capabilities, and an interactive commenting system to foster community engagement.

### 1.3 Business Objectives
- Provide a seamless writing and publishing experience for content creators
- Enable community engagement through comments and interactions
- Support rich content formatting through markdown
- Ensure secure and scalable platform operations
- Deliver fast page load times and responsive user experience

### 1.4 Target Audience
- **Content Creators**: Bloggers, technical writers, journalists
- **Readers**: General audience seeking quality content
- **Community Members**: Users who engage through comments and discussions

### 1.5 Key Features
- User registration and authentication with JWT tokens
- Article creation, editing, and publishing with markdown support
- Draft and published article states
- Real-time markdown preview
- Hierarchical commenting system with nested replies
- User profile management
- Article search and filtering
- Tagging and categorization
- Like/reaction system for articles and comments
- Responsive design for mobile and desktop

---

## 2. System Architecture

### 2.1 High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WebApp[Web Application<br/>React + TypeScript]
    end
    
    subgraph "API Gateway"
        Gateway[API Gateway<br/>Rate Limiting & Auth]
    end
    
    subgraph "Application Layer"
        Backend[Backend API<br/>FastAPI + Python]
        AuthService[Auth Service<br/>JWT Handler]
        CacheLayer[Cache Layer<br/>Redis]
    end
    
    subgraph "Data Layer"
        Database[(PostgreSQL<br/>Primary Database)]
        SearchDB[(Elasticsearch<br/>Search Index)]
        FileStorage[Object Storage<br/>S3/MinIO]
    end
    
    subgraph "Background Jobs"
        Worker[Celery Workers<br/>Async Tasks]
        Queue[Message Queue<br/>RabbitMQ]
    end
    
    WebApp --> Gateway
    Gateway --> Backend
    Backend --> AuthService
    Backend --> CacheLayer
    Backend --> Database
    Backend --> SearchDB
    Backend --> FileStorage
    Backend --> Queue
    Queue --> Worker
    Worker --> Database
    Worker --> SearchDB
```

### 2.2 Component Breakdown

#### Frontend Components
- **Web Application**: React 18+ with TypeScript
- **State Management**: Redux Toolkit with RTK Query
- **Routing**: React Router v6
- **UI Framework**: Material-UI v5 or Tailwind CSS
- **Markdown Editor**: React-Markdown-Editor-Lite
- **Form Management**: React Hook Form with Zod validation

#### Backend Components
- **API Server**: FastAPI 0.104+ (Python 3.11+)
- **ORM**: SQLAlchemy 2.0 with Alembic migrations
- **Authentication**: JWT tokens with refresh token rotation
- **Validation**: Pydantic v2 models
- **Background Tasks**: Celery 5.3+ with RabbitMQ
- **Caching**: Redis 7.0+
- **Search**: Elasticsearch 8.x

#### Infrastructure Components
- **Database**: PostgreSQL 15+
- **Cache**: Redis 7.0+ (Sentinel for HA)
- **Message Queue**: RabbitMQ 3.12+
- **Object Storage**: AWS S3 or MinIO
- **Reverse Proxy**: Nginx 1.24+
- **Container Orchestration**: Docker Compose (dev) / Kubernetes (prod)

### 2.3 Technology Stack

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| Frontend | React | 18.2+ | UI Framework |
| Frontend | TypeScript | 5.0+ | Type Safety |
| Frontend | Redux Toolkit | 1.9+ | State Management |
| Frontend | Material-UI | 5.14+ | Component Library |
| Backend | FastAPI | 0.104+ | API Framework |
| Backend | Python | 3.11+ | Runtime |
| Backend | SQLAlchemy | 2.0+ | ORM |
| Backend | Pydantic | 2.0+ | Data Validation |
| Database | PostgreSQL | 15+ | Primary Database |
| Cache | Redis | 7.0+ | Caching Layer |
| Search | Elasticsearch | 8.x | Full-text Search |
| Queue | RabbitMQ | 3.12+ | Message Broker |
| Task Queue | Celery | 5.3+ | Background Jobs |
| Storage | S3/MinIO | Latest | Object Storage |

### 2.4 Data Flow Architecture

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant APIGateway
    participant Backend
    participant Cache
    participant Database
    participant Queue
    
    User->>Frontend: Create Article
    Frontend->>APIGateway: POST /api/v1/articles
    APIGateway->>Backend: Validate & Forward
    Backend->>Database: Save Article
    Database-->>Backend: Article Created
    Backend->>Queue: Index Article Task
    Backend->>Cache: Invalidate Cache
    Backend-->>Frontend: Article Response
    Frontend-->>User: Show Success
    
    Note over Queue: Async Processing
    Queue->>Elasticsearch: Index Article
```

---

## 3. Frontend Specifications

### 3.1 UI/UX Requirements

#### Design Principles
- Clean, minimalist interface focused on content
- Responsive design (mobile-first approach)
- Accessibility compliance (WCAG 2.1 Level AA)
- Dark mode support
- Smooth transitions and micro-interactions
- Loading states for all async operations
- Optimistic UI updates where appropriate

#### Performance Targets
- First Contentful Paint (FCP): < 1.5s
- Largest Contentful Paint (LCP): < 2.5s
- Time to Interactive (TTI): < 3.5s
- Cumulative Layout Shift (CLS): < 0.1

### 3.2 Page Structure and Routes

| Route | Component | Description | Auth Required |
|-------|-----------|-------------|---------------|
| `/` | HomePage | Landing page with featured articles | No |
| `/login` | LoginPage | User login | No |
| `/register` | RegisterPage | User registration | No |
| `/articles` | ArticleListPage | Browse all articles | No |
| `/articles/:slug` | ArticleDetailPage | View single article | No |
| `/articles/new` | ArticleEditorPage | Create new article | Yes |
| `/articles/:slug/edit` | ArticleEditorPage | Edit article | Yes (Owner) |
| `/profile/:username` | ProfilePage | User profile | No |
| `/profile/settings` | SettingsPage | User settings | Yes (Own) |
| `/dashboard` | DashboardPage | User dashboard | Yes |
| `/tags/:tag` | TaggedArticlesPage | Articles by tag | No |
| `/search` | SearchPage | Search results | No |

### 3.3 Component Hierarchy

```
App
├── Layout
│   ├── Header
│   │   ├── Logo
│   │   ├── Navigation
│   │   ├── SearchBar
│   │   └── UserMenu
│   ├── Main
│   │   └── [Page Components]
│   └── Footer
│
├── Pages
│   ├── HomePage
│   │   ├── HeroSection
│   │   ├── FeaturedArticles
│   │   └── TrendingTags
│   ├── ArticleListPage
│   │   ├── FilterBar
│   │   └── ArticleGrid
│   ├── ArticleDetailPage
│   │   ├── ArticleHeader
│   │   ├── ArticleContent
│   │   ├── ArticleFooter
│   │   └── CommentSection
│   ├── ArticleEditorPage
│   │   ├── EditorToolbar
│   │   ├── MarkdownEditor
│   │   └── PreviewPane
│   └── ProfilePage
│       ├── ProfileHeader
│       ├── UserStats
│       └── UserArticles
│
└── Shared Components
    ├── ArticleCard
    ├── CommentThread
    ├── Comment
    ├── TagChip
    ├── Pagination
    ├── LoadingSpinner
    ├── ErrorBoundary
    └── Toast/Notifications
```

### 3.4 State Management

#### Global State (Redux Store)
```typescript
interface RootState {
  auth: {
    user: User | null;
    token: string | null;
    refreshToken: string | null;
    isAuthenticated: boolean;
    loading: boolean;
  };
  articles: {
    items: Article[];
    currentArticle: Article | null;
    loading: boolean;
    error: string | null;
    pagination: PaginationState;
  };
  comments: {
    byArticle: Record<string, Comment[]>;
    loading: boolean;
    error: string | null;
  };
  ui: {
    theme: 'light' | 'dark';
    sidebarOpen: boolean;
    notifications: Notification[];
  };
}
```

#### RTK Query API Slices
- `authApi`: Authentication endpoints
- `articlesApi`: Article CRUD operations
- `commentsApi`: Comment operations
- `usersApi`: User profile operations
- `tagsApi`: Tag operations

### 3.5 API Integration Patterns

#### API Client Configuration
```typescript
// Base API configuration
const baseQuery = fetchBaseQuery({
  baseUrl: process.env.REACT_APP_API_URL || 'http://localhost:8000/api/v1',
  prepareHeaders: (headers, { getState }) => {
    const token = (getState() as RootState).auth.token;
    if (token) {
      headers.set('Authorization', `Bearer ${token}`);
    }
    return headers;
  },
});

// API client with auto-retry and token refresh
const baseQueryWithReauth = async (args, api, extraOptions) => {
  let result = await baseQuery(args, api, extraOptions);
  
  if (result.error && result.error.status === 401) {
    // Attempt to refresh token
    const refreshResult = await baseQuery(
      { url: '/auth/refresh', method: 'POST' },
      api,
      extraOptions
    );
    
    if (refreshResult.data) {
      // Store new token and retry original request
      api.dispatch(setCredentials(refreshResult.data));
      result = await baseQuery(args, api, extraOptions);
    } else {
      // Refresh failed, logout user
      api.dispatch(logout());
    }
  }
  
  return result;
};
```

#### Error Handling Strategy
- Display user-friendly error messages via toast notifications
- Implement retry logic for transient failures
- Graceful degradation for non-critical features
- Error boundaries for component-level errors
- Logging errors to monitoring service

---

## 4. Backend Specifications

### 4.1 API Architecture

#### Framework: FastAPI
- Automatic OpenAPI documentation
- Built-in data validation with Pydantic
- Async/await support for high concurrency
- Dependency injection for clean architecture
- Middleware for cross-cutting concerns

#### Project Structure
```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI application
│   ├── config.py               # Configuration management
│   ├── dependencies.py         # Shared dependencies
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── v1/
│   │   │   ├── __init__.py
│   │   │   ├── endpoints/
│   │   │   │   ├── auth.py
│   │   │   │   ├── articles.py
│   │   │   │   ├── comments.py
│   │   │   │   ├── users.py
│   │   │   │   └── tags.py
│   │   │   └── router.py
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── security.py         # Auth & security utils
│   │   ├── config.py           # Core configuration
│   │   └── exceptions.py       # Custom exceptions
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── article.py
│   │   ├── comment.py
│   │   └── tag.py
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── article.py
│   │   ├── comment.py
│   │   └── tag.py
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── article_service.py
│   │   ├── comment_service.py
│   │   ├── user_service.py
│   │   └── search_service.py
│   │
│   ├── repositories/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── article_repository.py
│   │   ├── comment_repository.py
│   │   └── user_repository.py
│   │
│   ├── db/
│   │   ├── __init__.py
│   │   ├── session.py          # Database session
│   │   └── base.py             # Base model
│   │
│   ├── tasks/
│   │   ├── __init__.py
│   │   ├── celery_app.py
│   │   ├── article_tasks.py
│   │   └── notification_tasks.py
│   │
│   └── utils/
│       ├── __init__.py
│       ├── cache.py
│       ├── pagination.py
│       └── slug.py
│
├── alembic/                    # Database migrations
├── tests/
├── requirements.txt
└── docker-compose.yml
```

### 4.2 Database Schema Design

#### PostgreSQL Schema

```sql
-- Users Table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    hashed_password VARCHAR(255) NOT NULL,
    full_name VARCHAR(255),
    bio TEXT,
    avatar_url VARCHAR(500),
    is_active BOOLEAN DEFAULT TRUE,
    is_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT username_length CHECK (char_length(username) >= 3),
    CONSTRAINT email_format CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$')
);

CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at DESC);

-- Articles Table
CREATE TABLE articles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    slug VARCHAR(255) UNIQUE NOT NULL,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    content TEXT NOT NULL,
    author_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    status VARCHAR(20) DEFAULT 'draft' CHECK (status IN ('draft', 'published', 'archived')),
    published_at TIMESTAMP WITH TIME ZONE,
    view_count INTEGER DEFAULT 0,
    like_count INTEGER DEFAULT 0,
    comment_count INTEGER DEFAULT 0,
    reading_time_minutes INTEGER,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT title_not_empty CHECK (char_length(title) > 0),
    CONSTRAINT content_not_empty CHECK (char_length(content) > 0)
);

CREATE INDEX idx_articles_slug ON articles(slug);
CREATE INDEX idx_articles_author_id ON articles(author_id);
CREATE INDEX idx_articles_status ON articles(status);
CREATE INDEX idx_articles_published_at ON articles(published_at DESC);
CREATE INDEX idx_articles_created_at ON articles(created_at DESC);
CREATE INDEX idx_articles_author_status ON articles(author_id, status);

-- Tags Table
CREATE TABLE tags (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(50) UNIQUE NOT NULL,
    slug VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    article_count INTEGER DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_tags_name ON tags(name);
CREATE INDEX idx_tags_slug ON tags(slug);

-- Article Tags (Many-to-Many)
CREATE TABLE article_tags (
    article_id UUID REFERENCES articles(id) ON DELETE CASCADE,
    tag_id UUID REFERENCES tags(id) ON DELETE CASCADE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    PRIMARY KEY (article_id, tag_id)
);

CREATE INDEX idx_article_tags_article_id ON article_tags(article_id);
CREATE INDEX idx_article_tags_tag_id ON article_tags(tag_id);

-- Comments Table
CREATE TABLE comments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    article_id UUID NOT NULL REFERENCES articles(id) ON DELETE CASCADE,
    author_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    parent_id UUID REFERENCES comments(id) ON DELETE CASCADE,
    content TEXT NOT NULL,
    like_count INTEGER DEFAULT 0,
    is_edited BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT content_not_empty CHECK (char_length(content) > 0),
    CONSTRAINT content_max_length CHECK (char_length(content) <= 10000)
);

CREATE INDEX idx_comments_article_id ON comments(article_id);
CREATE INDEX idx_comments_author_id ON comments(author_id);
CREATE INDEX idx_comments_parent_id ON comments(parent_id);
CREATE INDEX idx_comments_created_at ON comments(created_at DESC);

-- Article Likes Table
CREATE TABLE article_likes (
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    article_id UUID REFERENCES articles(id) ON DELETE CASCADE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    PRIMARY KEY (user_id, article_id)
);

CREATE INDEX idx_article_likes_article_id ON article_likes(article_id);
CREATE INDEX idx_article_likes_user_id ON article_likes(user_id);

-- Comment Likes Table
CREATE TABLE comment_likes (
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    comment_id UUID REFERENCES comments(id) ON DELETE CASCADE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    PRIMARY KEY (user_id, comment_id)
);

CREATE INDEX idx_comment_likes_comment_id ON comment_likes(comment_id);
CREATE INDEX idx_comment_likes_user_id ON comment_likes(user_id);

-- Followers Table (User relationships)
CREATE TABLE followers (
    follower_id UUID REFERENCES users(id) ON DELETE CASCADE,
    following_id UUID REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    
    PRIMARY KEY (follower_id, following_id),
    CONSTRAINT no_self_follow CHECK (follower_id != following_id)
);

CREATE INDEX idx_followers_follower_id ON followers(follower_id);
CREATE INDEX idx_followers_following_id ON followers(following_id);

-- Refresh Tokens Table (for JWT refresh)
CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token VARCHAR(500) UNIQUE NOT NULL,
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    revoked BOOLEAN DEFAULT FALSE
);

CREATE INDEX idx_refresh_tokens_user_id ON refresh_tokens(user_id);
CREATE INDEX idx_refresh_tokens_token ON refresh_tokens(token);
CREATE INDEX idx_refresh_tokens_expires_at ON refresh_tokens(expires_at);
```

### 4.3 Authentication and Authorization

#### JWT Token Strategy
```python
# Token Configuration
ACCESS_TOKEN_EXPIRE_MINUTES = 30
REFRESH_TOKEN_EXPIRE_DAYS = 30
ALGORITHM = "HS256"
SECRET_KEY = "your-secret-key"  # From environment variable

# Token Payload Structure
{
    "sub": "user_id",  # Subject (user ID)
    "username": "john_doe",
    "email": "john@example.com",
    "exp": 1234567890,  # Expiration time
    "iat": 1234567890,  # Issued at
    "type": "access"  # or "refresh"
}
```

#### Authentication Flow
1. User submits credentials (username/email + password)
2. Backend validates credentials
3. Generate access token (30 min expiry) and refresh token (30 days expiry)
4. Return both tokens to client
5. Client stores tokens (access in memory, refresh in httpOnly cookie)
6. Client includes access token in Authorization header
7. When access token expires, use refresh token to get new access token
8. Refresh tokens can be revoked for logout

#### Authorization Levels
- **Public**: No authentication required (read articles, view profiles)
- **Authenticated**: Valid JWT required (create articles, comment)
- **Owner**: Resource owner only (edit own articles, delete own comments)
- **Admin**: Administrative privileges (moderation, user management)

#### Permission Matrix

| Action | Public | Authenticated | Owner | Admin |
|--------|--------|---------------|-------|-------|
| View published articles | ✓ | ✓ | ✓ | ✓ |
| View draft articles | ✗ | ✗ | ✓ | ✓ |
| Create article | ✗ | ✓ | ✓ | ✓ |
| Edit article | ✗ | ✗ | ✓ | ✓ |
| Delete article | ✗ | ✗ | ✓ | ✓ |
| Create comment | ✗ | ✓ | ✓ | ✓ |
| Edit comment | ✗ | ✗ | ✓ | ✓ |
| Delete comment | ✗ | ✗ | ✓ | ✓ |
| Like article/comment | ✗ | ✓ | ✓ | ✓ |
| Follow user | ✗ | ✓ | ✓ | ✓ |

### 4.4 Business Logic Requirements

#### Article Management
- **Slug Generation**: Auto-generate unique URL-friendly slugs from titles
- **Draft Auto-save**: Auto-save drafts every 30 seconds
- **Reading Time Calculation**: Estimate reading time based on word count (200 words/min)
- **View Counting**: Increment view count with rate limiting (1 view per user per hour)
- **Content Sanitization**: Sanitize markdown to prevent XSS attacks
- **Tag Limits**: Maximum 5 tags per article

#### Comment Management
- **Nested Comments**: Support up to 3 levels of nesting
- **Comment Threading**: Maintain parent-child relationships
- **Edit History**: Track if comment has been edited
- **Soft Delete**: Mark as deleted but retain in database for moderation

#### User Management
- **Password Requirements**: 
  - Minimum 8 characters
  - At least one uppercase, one lowercase, one number
  - Optional special character
- **Email Verification**: Send verification email on registration
- **Username Uniqueness**: Case-insensitive unique usernames
- **Profile Completion**: Track profile completion percentage

#### Search and Discovery
- **Full-text Search**: Search in article titles, descriptions, and content
- **Tag-based Filtering**: Filter articles by tags
- **Author Filtering**: View articles by specific author
- **Trending Algorithm**: Rank by combination of views, likes, and recency
- **Personalized Feed**: Show articles from followed authors (authenticated users)

### 4.5 Caching Strategy

#### Redis Cache Layers

```python
# Cache Keys Pattern
CACHE_KEYS = {
    "article_detail": "article:{slug}",
    "article_list": "articles:page:{page}:status:{status}",
    "user_profile": "user:{username}",
    "article_comments": "article:{article_id}:comments",
    "trending_tags": "tags:trending",
    "user_feed": "user:{user_id}:feed:page:{page}"
}

# TTL Configuration
CACHE_TTL = {
    "article_detail": 3600,      # 1 hour
    "article_list": 300,         # 5 minutes
    "user_profile": 1800,        # 30 minutes
    "article_comments": 600,     # 10 minutes
    "trending_tags": 7200,       # 2 hours
    "user_feed": 300            # 5 minutes
}
```

#### Cache Invalidation Strategy
- **Article Created/Updated**: Invalidate article detail, article lists, author profile
- **Comment Created**: Invalidate article comments, article detail (comment count)
- **Like Added/Removed**: Invalidate article detail (like count)
- **User Profile Updated**: Invalidate user profile cache
- **Tag Added to Article**: Invalidate tag-related caches

#### Cache-Aside Pattern
1. Check cache for data
2. If cache hit, return cached data
3. If cache miss, fetch from database
4. Store in cache with TTL
5. Return data

---

## 5. Data Models

### 5.1 Entity Definitions

#### User Entity
```python
from datetime import datetime
from typing import Optional
from pydantic import BaseModel, EmailStr, Field, validator

class UserBase(BaseModel):
    username: str = Field(..., min_length=3, max_length=50, pattern="^[a-zA-Z0-9_-]+$")
    email: EmailStr
    full_name: Optional[str] = Field(None, max_length=255)
    bio: Optional[str] = Field(None, max_length=1000)
    avatar_url: Optional[str] = None

class UserCreate(UserBase):
    password: str = Field(..., min_length=8, max_length=100)
    
    @validator('password')
    def validate_password(cls, v):
        if not any(c.isupper() for c in v):
            raise ValueError('Password must contain at least one uppercase letter')
        if not any(c.islower() for c in v):
            raise ValueError('Password must contain at least one lowercase letter')
        if not any(c.isdigit() for c in v):
            raise ValueError('Password must contain at least one digit')
        return v

class UserUpdate(BaseModel):
    full_name: Optional[str] = Field(None, max_length=255)
    bio: Optional[str] = Field(None, max_length=1000)
    avatar_url: Optional[str] = None

class UserInDB(UserBase):
    id: str
    is_active: bool = True
    is_verified: bool = False
    created_at: datetime
    updated_at: datetime
    
    class Config:
        from_attributes = True

class UserPublic(BaseModel):
    id: str
    username: str
    full_name: Optional[str]
    bio: Optional[str]
    avatar_url: Optional[str]
    created_at: datetime
    
    # Computed fields
    article_count: int = 0
    follower_count: int = 0
    following_count: int = 0
```

#### Article Entity
```python
from datetime import datetime
from typing import Optional, List
from pydantic import BaseModel, Field, validator
from enum import Enum

class ArticleStatus(str, Enum):
    DRAFT = "draft"
    PUBLISHED = "published"
    ARCHIVED = "archived"

class ArticleBase(BaseModel):
    title: str = Field(..., min_length=1, max_length=255)
    description: Optional[str] = Field(None, max_length=500)
    content: str = Field(..., min_length=1)
    tags: List[str] = Field(default_factory=list, max_items=5)
    
    @validator('tags')
    def validate_tags(cls, v):
        # Ensure each tag is valid
        for tag in v:
            if not tag or len(tag) > 50:
                raise ValueError('Tag must be between 1 and 50 characters')
        return v

class ArticleCreate(ArticleBase):
    status: ArticleStatus = ArticleStatus.DRAFT

class ArticleUpdate(BaseModel):
    title: Optional[str] = Field(None, min_length=1, max_length=255)
    description: Optional[str] = Field(None, max_length=500)
    content: Optional[str] = Field(None, min_length=1)
    tags: Optional[List[str]] = Field(None, max_items=5)
    status: Optional[ArticleStatus] = None

class ArticleInDB(ArticleBase):
    id: str
    slug: str
    author_id: str
    status: ArticleStatus
    published_at: Optional[datetime]
    view_count: int = 0
    like_count: int = 0
    comment_count: int = 0
    reading_time_minutes: Optional[int]
    created_at: datetime
    updated_at: datetime
    
    class Config:
        from_attributes = True

class ArticlePublic(ArticleInDB):
    author: UserPublic
    is_liked: bool = False  # Whether current user has liked
    
class ArticleListItem(BaseModel):
    id: str
    slug: str
    title: str
    description: Optional[str]
    author: UserPublic
    tags: List[str]
    status: ArticleStatus
    published_at: Optional[datetime]
    view_count: int
    like_count: int
    comment_count: int
    reading_time_minutes: Optional[int]
    created_at: datetime
```

#### Comment Entity
```python
from datetime import datetime
from typing import Optional, List
from pydantic import BaseModel, Field

class CommentBase(BaseModel):
    content: str = Field(..., min_length=1, max_length=10000)

class CommentCreate(CommentBase):
    article_id: str
    parent_id: Optional[str] = None

class CommentUpdate(BaseModel):
    content: str = Field(..., min_length=1, max_length=10000)

class CommentInDB(CommentBase):
    id: str
    article_id: str
    author_id: str
    parent_id: Optional[str]
    like_count: int = 0
    is_edited: bool = False
    created_at: datetime
    updated_at: datetime
    
    class Config:
        from_attributes = True

class CommentPublic(CommentInDB):
    author: UserPublic
    is_liked: bool = False
    replies: List['CommentPublic'] = []

# Enable forward references
CommentPublic.model_rebuild()
```

#### Tag Entity
```python
from datetime import datetime
from pydantic import BaseModel, Field

class TagBase(BaseModel):
    name: str = Field(..., min_length=1, max_length=50)
    description: Optional[str] = Field(None, max_length=200)

class TagCreate(TagBase):
    pass

class TagInDB(TagBase):
    id: str
    slug: str
    article_count: int = 0
    created_at: datetime
    
    class Config:
        from_attributes = True

class TagPublic(TagInDB):
    pass
```

### 5.2 Relationships

```mermaid
erDiagram
    USERS ||--o{ ARTICLES : creates
    USERS ||--o{ COMMENTS : writes
    USERS ||--o{ ARTICLE_LIKES : likes
    USERS ||--o{ COMMENT_LIKES : likes
    USERS ||--o{ FOLLOWERS : follows
    USERS ||--o{ FOLLOWERS : followed_by
    USERS ||--o{ REFRESH_TOKENS : has
    
    ARTICLES ||--o{ COMMENTS : has
    ARTICLES ||--o{ ARTICLE_TAGS : has
    ARTICLES ||--o{ ARTICLE_LIKES : receives
    
    TAGS ||--o{ ARTICLE_TAGS : tagged_in
    
    COMMENTS ||--o{ COMMENTS : replies_to
    COMMENTS ||--o{ COMMENT_LIKES : receives
    
    USERS {
        uuid id PK
        string username UK
        string email UK
        string hashed_password
        string full_name
        text bio
        string avatar_url
        boolean is_active
        boolean is_verified
        timestamp created_at
        timestamp updated_at
    }
    
    ARTICLES {
        uuid id PK
        string slug UK
        string title
        text description
        text content
        uuid author_id FK
        string status
        timestamp published_at
        int view_count
        int like_count
        int comment_count
        int reading_time_minutes
        timestamp created_at
        timestamp updated_at
    }
    
    COMMENTS {
        uuid id PK
        uuid article_id FK
        uuid author_id FK
        uuid parent_id FK
        text content
        int like_count
        boolean is_edited
        timestamp created_at
        timestamp updated_at
    }
    
    TAGS {
        uuid id PK
        string name UK
        string slug UK
        text description
        int article_count
        timestamp created_at
    }
```

### 5.3 Validation Rules

#### User Validation
- Username: 3-50 characters, alphanumeric, underscore, hyphen only
- Email: Valid email format (RFC 5322)
- Password: Minimum 8 characters, must contain uppercase, lowercase, and digit
- Bio: Maximum 1000 characters
- Avatar URL: Valid URL format

#### Article Validation
- Title: 1-255 characters, required
- Description: 0-500 characters, optional
- Content: Minimum 1 character, required
- Tags: 0-5 tags per article, each tag 1-50 characters
- Status: Must be one of: draft, published, archived
- Slug: Auto-generated, unique, URL-safe

#### Comment Validation
- Content: 1-10,000 characters, required
- Nesting: Maximum 3 levels deep
- Parent comment must exist and belong to same article

#### Tag Validation
- Name: 1-50 characters, unique (case-insensitive)
- Slug: Auto-generated from name, URL-safe
- Description: 0-200 characters, optional

### 5.4 Index Requirements

#### Performance Indexes
```sql
-- User indexes
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at DESC);

-- Article indexes
CREATE INDEX idx_articles_slug ON articles(slug);
CREATE INDEX idx_articles_author_id ON articles(author_id);
CREATE INDEX idx_articles_status ON articles(status);
CREATE INDEX idx_articles_published_at ON articles(published_at DESC);
CREATE INDEX idx_articles_created_at ON articles(created_at DESC);
CREATE INDEX idx_articles_author_status ON articles(author_id, status);

-- Comment indexes
CREATE INDEX idx_comments_article_id ON comments(article_id);
CREATE INDEX idx_comments_author_id ON comments(author_id);
CREATE INDEX idx_comments_parent_id ON comments(parent_id);
CREATE INDEX idx_comments_created_at ON comments(created_at DESC);

-- Tag indexes
CREATE INDEX idx_tags_name ON tags(name);
CREATE INDEX idx_tags_slug ON tags(slug);

-- Junction table indexes
CREATE INDEX idx_article_tags_article_id ON article_tags(article_id);
CREATE INDEX idx_article_tags_tag_id ON article_tags(tag_id);
CREATE INDEX idx_article_likes_article_id ON article_likes(article_id);
CREATE INDEX idx_comment_likes_comment_id ON comment_likes(comment_id);
CREATE INDEX idx_followers_follower_id ON followers(follower_id);
CREATE INDEX idx_followers_following_id ON followers(following_id);
```

---

## 6. API Specifications

### 6.1 RESTful Endpoint Definitions

#### Base URL
```
Production: https://api.articlehub.com/api/v1
Development: http://localhost:8000/api/v1
```

#### Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/auth/register` | Register new user | No |
| POST | `/auth/login` | User login | No |
| POST | `/auth/refresh` | Refresh access token | Yes (Refresh Token) |
| POST | `/auth/logout` | Logout user | Yes |
| POST | `/auth/verify-email` | Verify email address | No |
| POST | `/auth/forgot-password` | Request password reset | No |
| POST | `/auth/reset-password` | Reset password | No |

#### User Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/users/me` | Get current user profile | Yes |
| PUT | `/users/me` | Update current user profile | Yes |
| GET | `/users/{username}` | Get user by username | No |
| GET | `/users/{username}/articles` | Get user's articles | No |
| POST | `/users/{username}/follow` | Follow user | Yes |
| DELETE | `/users/{username}/follow` | Unfollow user | Yes |
| GET | `/users/{username}/followers` | Get user's followers | No |
| GET | `/users/{username}/following` | Get users being followed | No |

#### Article Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/articles` | List articles (paginated) | No |
| POST | `/articles` | Create new article | Yes |
| GET | `/articles/{slug}` | Get article by slug | No* |
| PUT | `/articles/{slug}` | Update article | Yes (Owner) |
| DELETE | `/articles/{slug}` | Delete article | Yes (Owner) |
| POST | `/articles/{slug}/like` | Like article | Yes |
| DELETE | `/articles/{slug}/like` | Unlike article | Yes |
| GET | `/articles/{slug}/likes` | Get article likes | No |
| GET | `/articles/feed` | Get personalized feed | Yes |
| GET | `/articles/trending` | Get trending articles | No |

*Draft articles require owner authentication

#### Comment Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/articles/{slug}/comments` | Get article comments | No |
| POST | `/articles/{slug}/comments` | Create comment | Yes |
| PUT | `/comments/{id}` | Update comment | Yes (Owner) |
| DELETE | `/comments/{id}` | Delete comment | Yes (Owner) |
| POST | `/comments/{id}/like` | Like comment | Yes |
| DELETE | `/comments/{id}/like` | Unlike comment | Yes |
| GET | `/comments/{id}/replies` | Get comment replies | No |

#### Tag Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/tags` | List all tags | No |
| GET | `/tags/{slug}` | Get tag details | No |
| GET | `/tags/{slug}/articles` | Get articles by tag | No |
| GET | `/tags/trending` | Get trending tags | No |

#### Search Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/search/articles` | Search articles | No |
| GET | `/search/users` | Search users | No |
| GET | `/search/tags` | Search tags | No |

### 6.2 Request/Response Schemas

#### Authentication

**POST /auth/register**
```json
// Request
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "SecurePass123",
  "full_name": "John Doe"
}

// Response (201 Created)
{
  "user": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "username": "johndoe",
    "email": "john@example.com",
    "full_name": "John Doe",
    "bio": null,
    "avatar_url": null,
    "is_active": true,
    "is_verified": false,
    "created_at": "2025-10-19T10:30:00Z"
  },
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

**POST /auth/login**
```json
// Request
{
  "username": "johndoe",  // or email
  "password": "SecurePass123"
}

// Response (200 OK)
{
  "user": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "username": "johndoe",
    "email": "john@example.com",
    "full_name": "John Doe"
  },
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

#### Articles

**POST /articles**
```json
// Request
{
  "title": "Getting Started with FastAPI",
  "description": "A comprehensive guide to building APIs with FastAPI",
  "content": "# Introduction\n\nFastAPI is a modern, fast web framework...",
  "tags": ["python", "fastapi", "tutorial"],
  "status": "published"
}

// Response (201 Created)
{
  "id": "456e7890-e89b-12d3-a456-426614174111",
  "slug": "getting-started-with-fastapi",
  "title": "Getting Started with FastAPI",
  "description": "A comprehensive guide to building APIs with FastAPI",
  "content": "# Introduction\n\nFastAPI is a modern, fast web framework...",
  "author": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "username": "johndoe",
    "full_name": "John Doe",
    "avatar_url": null
  },
  "tags": ["python", "fastapi", "tutorial"],
  "status": "published",
  "published_at": "2025-10-19T10:45:00Z",
  "view_count": 0,
  "like_count": 0,
  "comment_count": 0,
  "reading_time_minutes": 8,
  "created_at": "2025-10-19T10:45:00Z",
  "updated_at": "2025-10-19T10:45:00Z",
  "is_liked": false
}
```

**GET /articles?page=1&limit=20&status=published&tag=python**
```json
// Response (200 OK)
{
  "items": [
    {
      "id": "456e7890-e89b-12d3-a456-426614174111",
      "slug": "getting-started-with-fastapi",
      "title": "Getting Started with FastAPI",
      "description": "A comprehensive guide to building APIs with FastAPI",
      "author": {
        "id": "123e4567-e89b-12d3-a456-426614174000",
        "username": "johndoe",
        "full_name": "John Doe",
        "avatar_url": null
      },
      "tags": ["python", "fastapi", "tutorial"],
      "status": "published",
      "published_at": "2025-10-19T10:45:00Z",
      "view_count": 150,
      "like_count": 23,
      "comment_count": 5,
      "reading_time_minutes": 8,
      "created_at": "2025-10-19T10:45:00Z"
    }
    // ... more articles
  ],
  "total": 127,
  "page": 1,
  "limit": 20,
  "pages": 7
}
```

**GET /articles/{slug}**
```json
// Response (200 OK)
{
  "id": "456e7890-e89b-12d3-a456-426614174111",
  "slug": "getting-started-with-fastapi",
  "title": "Getting Started with FastAPI",
  "description": "A comprehensive guide to building APIs with FastAPI",
  "content": "# Introduction\n\nFastAPI is a modern, fast web framework...",
  "author": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "username": "johndoe",
    "full_name": "John Doe",
    "bio": "Software Engineer",
    "avatar_url": "https://example.com/avatar.jpg",
    "created_at": "2025-01-15T08:00:00Z",
    "article_count": 15,
    "follower_count": 234,
    "following_count": 89
  },
  "tags": ["python", "fastapi", "tutorial"],
  "status": "published",
  "published_at": "2025-10-19T10:45:00Z",
  "view_count": 150,
  "like_count": 23,
  "comment_count": 5,
  "reading_time_minutes": 8,
  "created_at": "2025-10-19T10:45:00Z",
  "updated_at": "2025-10-19T10:45:00Z",
  "is_liked": true
}
```

#### Comments

**POST /articles/{slug}/comments**
```json
// Request
{
  "content": "Great article! Very helpful for beginners.",
  "parent_id": null  // null for top-level comment, or comment ID for reply
}

// Response (201 Created)
{
  "id": "789e0123-e89b-12d3-a456-426614174222",
  "article_id": "456e7890-e89b-12d3-a456-426614174111",
  "author": {
    "id": "234e5678-e89b-12d3-a456-426614174333",
    "username": "janedoe",
    "full_name": "Jane Doe",
    "avatar_url": null
  },
  "parent_id": null,
  "content": "Great article! Very helpful for beginners.",
  "like_count": 0,
  "is_edited": false,
  "created_at": "2025-10-19T11:00:00Z",
  "updated_at": "2025-10-19T11:00:00Z",
  "is_liked": false,
  "replies": []
}
```

**GET /articles/{slug}/comments**
```json
// Response (200 OK)
{
  "items": [
    {
      "id": "789e0123-e89b-12d3-a456-426614174222",
      "article_id": "456e7890-e89b-12d3-a456-426614174111",
      "author": {
        "id": "234e5678-e89b-12d3-a456-426614174333",
        "username": "janedoe",
        "full_name": "Jane Doe",
        "avatar_url": null
      },
      "parent_id": null,
      "content": "Great article! Very helpful for beginners.",
      "like_count": 5,
      "is_edited": false,
      "created_at": "2025-10-19T11:00:00Z",
      "updated_at": "2025-10-19T11:00:00Z",
      "is_liked": true,
      "replies": [
        {
          "id": "890e1234-e89b-12d3-a456-426614174444",
          "article_id": "456e7890-e89b-12d3-a456-426614174111",
          "author": {
            "id": "123e4567-e89b-12d3-a456-426614174000",
            "username": "johndoe",
            "full_name": "John Doe",
            "avatar_url": null
          },
          "parent_id": "789e0123-e89b-12d3-a456-426614174222",
          "content": "Thank you! Glad it helped.",
          "like_count": 2,
          "is_edited": false,
          "created_at": "2025-10-19T11:15:00Z",
          "updated_at": "2025-10-19T11:15:00Z",
          "is_liked": false,
          "replies": []
        }
      ]
    }
  ],
  "total": 5,
  "page": 1,
  "limit": 20
}
```

### 6.3 Error Handling

#### Error Response Schema
```json
{
  "detail": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "field": "field_name",  // Optional, for validation errors
    "timestamp": "2025-10-19T11:30:00Z"
  }
}
```

#### Common Error Codes

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | INVALID_REQUEST | Malformed request or validation error |
| 401 | UNAUTHORIZED | Missing or invalid authentication token |
| 403 | FORBIDDEN | Authenticated but lacks permission |
| 404 | NOT_FOUND | Requested resource doesn't exist |
| 409 | CONFLICT | Resource conflict (e.g., duplicate username) |
| 422 | VALIDATION_ERROR | Request validation failed |
| 429 | RATE_LIMIT_EXCEEDED | Too many requests |
| 500 | INTERNAL_ERROR | Unexpected server error |
| 503 | SERVICE_UNAVAILABLE | Service temporarily unavailable |

#### Error Examples

**400 Bad Request - Validation Error**
```json
{
  "detail": {
    "code": "VALIDATION_ERROR",
    "message": "Password must contain at least one uppercase letter",
    "field": "password",
    "timestamp": "2025-10-19T11:30:00Z"
  }
}
```

**401 Unauthorized**
```json
{
  "detail": {
    "code": "UNAUTHORIZED",
    "message": "Invalid or expired token",
    "timestamp": "2025-10-19T11:30:00Z"
  }
}
```

**403 Forbidden**
```json
{
  "detail": {
    "code": "FORBIDDEN",
    "message": "You don't have permission to edit this article",
    "timestamp": "2025-10-19T11:30:00Z"
  }
}
```

**404 Not Found**
```json
{
  "detail": {
    "code": "NOT_FOUND",
    "message": "Article with slug 'non-existent-article' not found",
    "timestamp": "2025-10-19T11:30:00Z"
  }
}
```

**409 Conflict**
```json
{
  "detail": {
    "code": "CONFLICT",
    "message": "Username 'johndoe' is already taken",
    "field": "username",
    "timestamp": "2025-10-19T11:30:00Z"
  }
}
```

**429 Rate Limit Exceeded**
```json
{
  "detail": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please try again in 60 seconds",
    "retry_after": 60,
    "timestamp": "2025-10-19T11:30:00Z"
  }
}
```

### 6.4 Rate Limiting

#### Rate Limit Tiers

| Endpoint Category | Authenticated | Unauthenticated |
|------------------|---------------|-----------------|
| Authentication | 5 req/min | 5 req/min |
| Read Operations | 100 req/min | 30 req/min |
| Write Operations | 30 req/min | N/A |
| Search | 20 req/min | 10 req/min |

#### Rate Limit Headers
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1697714400
```

---

## 7. Non-Functional Requirements

### 7.1 Performance Requirements

#### Response Time Targets

| Operation Type | Target Response Time | Maximum |
|---------------|---------------------|---------|
| API Read (Cached) | < 50ms | 100ms |
| API Read (Uncached) | < 200ms | 500ms |
| API Write | < 300ms | 1000ms |
| Full-text Search | < 500ms | 1500ms |
| File Upload | < 2s | 5s |

#### Throughput Targets
- **Concurrent Users**: Support 10,000 concurrent users
- **Requests Per Second**: Handle 5,000 RPS (read-heavy workload)
- **Database Connections**: Pool size 100 connections
- **Cache Hit Ratio**: Maintain >80% cache hit ratio

#### Database Performance
- **Query Execution**: 95% of queries < 100ms
- **Transaction Time**: 99% of transactions < 500ms
- **Index Usage**: All queries must use indexes for large tables

### 7.2 Security Requirements

#### Authentication & Authorization
- **Token Encryption**: All JWT tokens must use HS256 or RS256
- **Token Expiry**: Access tokens expire after 30 minutes
- **Refresh Token Rotation**: Refresh tokens are single-use and rotate on each refresh
- **Password Storage**: Bcrypt with cost factor 12
- **Session Management**: Support token revocation for logout

#### Data Security
- **HTTPS Only**: All API traffic must use TLS 1.3
- **CORS Policy**: Whitelist specific origins only
- **SQL Injection**: Use parameterized queries exclusively
- **XSS Prevention**: Sanitize all user-generated content
- **CSRF Protection**: Implement CSRF tokens for state-changing operations
- **Rate Limiting**: Prevent brute-force and DDoS attacks

#### Content Security
- **Input Validation**: Validate all inputs server-side
- **Output Encoding**: Encode all outputs to prevent XSS
- **File Upload**: Validate file types, size limits (5MB max)
- **Markdown Sanitization**: Strip dangerous HTML/JavaScript from markdown

#### Privacy & Compliance
- **Data Encryption**: Encrypt sensitive data at rest
- **Password Policy**: Enforce strong password requirements
- **Email Verification**: Require email verification for registration
- **Data Deletion**: Support user data deletion (GDPR compliance)
- **Audit Logging**: Log all authentication and authorization events

### 7.3 Scalability Requirements

#### Horizontal Scalability
- **Stateless API**: All API servers must be stateless
- **Load Balancing**: Support multiple API server instances
- **Database Sharding**: Plan for horizontal database scaling
- **Cache Distribution**: Redis cluster for distributed caching
- **CDN Integration**: Serve static assets via CDN

#### Vertical Scalability
- **Resource Limits**: Optimize memory usage per request
- **Connection Pooling**: Efficient database connection management
- **Async Operations**: Use async/await for I/O operations
- **Background Jobs**: Offload heavy tasks to background workers

#### Scaling Targets
- **Phase 1**: Support up to 10,000 users, 100,000 articles
- **Phase 2**: Support up to 100,000 users, 1M articles
- **Phase 3**: Support up to 1M users, 10M articles

### 7.4 Availability & Reliability

#### Uptime Targets
- **SLA**: 99.9% uptime (43.8 minutes downtime/month)
- **Maintenance Windows**: Scheduled maintenance during low-traffic hours
- **Zero-Downtime Deployment**: Use blue-green or rolling deployments

#### Fault Tolerance
- **Database Replication**: Master-slave replication for PostgreSQL
- **Redis Sentinel**: HA for Redis cache
- **Graceful Degradation**: Service continues with degraded functionality
- **Circuit Breaker**: Prevent cascade failures
- **Health Checks**: Implement /health and /readiness endpoints

#### Disaster Recovery
- **Backup Strategy**: Daily full backups, hourly incremental
- **Backup Retention**: Keep backups for 30 days
- **Recovery Time Objective (RTO)**: < 4 hours
- **Recovery Point Objective (RPO)**: < 1 hour
- **Backup Testing**: Quarterly restore tests

### 7.5 Monitoring & Logging

#### Application Monitoring
- **Metrics to Track**:
  - Request rate, response time, error rate
  - Cache hit/miss ratio
  - Database query performance
  - Background job queue length
  - Memory and CPU usage

#### Logging Strategy
```python
# Log Levels
- ERROR: System errors, exceptions
- WARN: Potential issues, deprecated usage
- INFO: Important business events (login, article published)
- DEBUG: Detailed diagnostic information

# Log Format
{
  "timestamp": "2025-10-19T11:30:00Z",
  "level": "INFO",
  "service": "api",
  "trace_id": "abc123",
  "user_id": "user-123",
  "message": "Article published",
  "context": {
    "article_id": "article-456",
    "slug": "my-article"
  }
}
```

#### Monitoring Tools
- **APM**: Application Performance Monitoring (e.g., New Relic, Datadog)
- **Error Tracking**: Sentry for error tracking and alerting
- **Log Aggregation**: ELK Stack (Elasticsearch, Logstash, Kibana)
- **Metrics**: Prometheus + Grafana for metrics visualization
- **Uptime Monitoring**: External uptime monitoring service

#### Alerting Rules
- **Critical**: P1 alerts for service down, >5% error rate
- **High**: P2 alerts for >1% error rate, slow response times
- **Medium**: P3 alerts for elevated queue lengths, cache misses
- **Low**: P4 alerts for warnings, deprecation notices

### 7.6 Testing Requirements

#### Unit Testing
- **Coverage**: Minimum 80% code coverage
- **Scope**: All business logic, utilities, helpers
- **Framework**: pytest for Python, Jest for TypeScript
- **Mocking**: Mock external dependencies (database, cache, APIs)

#### Integration Testing
- **Database**: Test actual database operations
- **API**: Test API endpoints end-to-end
- **Authentication**: Test JWT token flow
- **Background Jobs**: Test Celery task execution

#### End-to-End Testing
- **User Flows**: Test complete user journeys
- **Tools**: Playwright or Cypress for browser automation
- **Scenarios**:
  - User registration → login → create article → publish
  - Read article → add comment → reply to comment
  - Search → filter → view results

#### Performance Testing
- **Load Testing**: Simulate expected load (5,000 RPS)
- **Stress Testing**: Find breaking point
- **Soak Testing**: Run at sustained load for 24+ hours
- **Tools**: k6, Locust, or JMeter

#### Security Testing
- **Penetration Testing**: Annual third-party security audit
- **Vulnerability Scanning**: Automated dependency scanning
- **OWASP Top 10**: Test for common vulnerabilities
- **Tools**: OWASP ZAP, Snyk, Dependabot

### 7.7 Deployment & DevOps

#### Continuous Integration
- **Build Pipeline**: Automated build on every commit
- **Tests**: Run all tests in CI pipeline
- **Code Quality**: Linting, formatting, type checking
- **Security Scan**: Dependency vulnerability scanning

#### Continuous Deployment
- **Deployment Strategy**: Blue-green deployment
- **Rollback**: Automatic rollback on health check failure
- **Feature Flags**: Gradual feature rollout
- **Database Migrations**: Automated, backward-compatible migrations

#### Infrastructure as Code
- **Containerization**: Docker for all services
- **Orchestration**: Kubernetes or Docker Swarm
- **Configuration**: Helm charts for Kubernetes
- **Secrets**: Use secret management (AWS Secrets Manager, Vault)

#### Environments
- **Development**: Local Docker Compose
- **Staging**: Production-like environment for testing
- **Production**: High-availability production cluster

---

## 8. Implementation Plan

### 8.1 Development Phases

#### Phase 1: Foundation (Weeks 1-2)
- Set up project structure and development environment
- Implement database schema and migrations
- Create user authentication system
- Build basic CRUD operations for users

#### Phase 2: Core Features (Weeks 3-5)
- Implement article creation, editing, and publishing
- Add markdown support with preview
- Build article listing and detail pages
- Implement tagging system
- Add basic search functionality

#### Phase 3: Community Features (Weeks 6-7)
- Implement commenting system
- Add like/reaction functionality
- Build user following system
- Create personalized feed

#### Phase 4: Performance & Polish (Week 8)
- Implement caching layer
- Add full-text search with Elasticsearch
- Optimize database queries
- Implement rate limiting

#### Phase 5: Testing & Deployment (Week 9-10)
- Comprehensive testing (unit, integration, e2e)
- Performance testing and optimization
- Security audit
- Production deployment setup
- Monitoring and logging setup

### 8.2 Success Criteria

#### Technical Metrics
- ✅ 80%+ test coverage
- ✅ API response time < 200ms (95th percentile)
- ✅ Database query time < 100ms (95th percentile)
- ✅ Cache hit ratio > 80%
- ✅ Zero critical security vulnerabilities
- ✅ 99.9% uptime

#### Feature Completeness
- ✅ User registration and authentication
- ✅ Article CRUD operations
- ✅ Markdown editor with preview
- ✅ Commenting system with nested replies
- ✅ Like/reaction system
- ✅ Tagging and categorization
- ✅ Full-text search
- ✅ User profiles and following
- ✅ Responsive design

#### User Experience
- ✅ Intuitive and clean UI
- ✅ Fast page loads (< 3s)
- ✅ Mobile-responsive
- ✅ Accessible (WCAG 2.1 AA)
- ✅ Real-time feedback for user actions

### 8.3 Technical Constraints

#### Technology Constraints
- Python 3.11+ required for backend
- Node.js 18+ required for frontend build
- PostgreSQL 15+ required
- Redis 7.0+ required
- Minimum 4GB RAM for development environment

#### Resource Constraints
- Database storage: Plan for 100GB initial capacity
- Object storage: Plan for 500GB for user uploads
- Bandwidth: Estimate 1TB/month for moderate traffic

#### Operational Constraints
- Deployment must support rollback within 5 minutes
- Database migrations must be backward-compatible
- API must maintain backward compatibility for 6 months
- Maximum API response payload: 10MB

### 8.4 Assumptions

#### User Behavior
- Average article length: 1,000-2,000 words
- Average comments per article: 5-10
- Peak traffic: 3x average during business hours
- Read:Write ratio: 90:10

#### Technical Assumptions
- Users have modern browsers (last 2 years)
- Average network latency: < 100ms
- CDN availability: 99.99%
- External service availability: 99.9%

#### Business Assumptions
- English language only for MVP
- No mobile apps (web only)
- No real-time collaboration features
- No payment processing required

---

## 9. Appendix

### 9.1 Glossary

| Term | Definition |
|------|------------|
| Article | A blog post created by a user |
| Slug | URL-friendly unique identifier for articles |
| Draft | Unpublished article visible only to author |
| Published | Article visible to all users |
| Markdown | Lightweight markup language for formatting text |
| JWT | JSON Web Token for authentication |
| RPS | Requests Per Second |
| TTL | Time To Live (cache expiration) |
| CRUD | Create, Read, Update, Delete operations |
| ORM | Object-Relational Mapping |

### 9.2 References

#### Documentation
- FastAPI: https://fastapi.tiangolo.com/
- React: https://react.dev/
- PostgreSQL: https://www.postgresql.org/docs/
- Redis: https://redis.io/docs/
- Elasticsearch: https://www.elastic.co/guide/

#### Best Practices
- REST API Design: https://restfulapi.net/
- JWT Best Practices: https://tools.ietf.org/html/rfc8725
- OWASP Security: https://owasp.org/www-project-top-ten/
- Database Indexing: https://use-the-index-luke.com/

### 9.3 Open Questions

1. **Image Handling**: Do we support image uploads in articles? If yes, what are size/format restrictions?
2. **Email Service**: Which email service provider for notifications (SendGrid, AWS SES, etc.)?
3. **Analytics**: Do we need built-in analytics or integrate with external service?
4. **Moderation**: Do we need content moderation tools for comments/articles?
5. **API Versioning**: When/how do we handle API version upgrades?
6. **Social Sharing**: Do we need Open Graph tags and social media preview cards?

### 9.4 Future Enhancements

#### Phase 2 Features
- Article series/collections
- Draft collaboration
- Advanced search filters
- Article bookmarks/save for later
- Email notifications for comments/replies
- RSS feed generation

#### Phase 3 Features
- Rich media embeds (YouTube, Twitter, etc.)
- Article templates
- Multi-language support (i18n)
- Mobile native apps
- Article recommendations algorithm
- Analytics dashboard for authors

#### Advanced Features
- Real-time collaborative editing
- Article monetization options
- Custom domains for authors
- API for third-party integrations
- WebSocket support for real-time updates
- GraphQL API alternative

---

## Document Version

**Version**: 1.0.0  
**Last Updated**: 2025-10-19  
**Status**: Draft  
**Authors**: AI Assistant  
**Reviewers**: Pending

---

## Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | TBD | | |
| Tech Lead | TBD | | |
| Security Lead | TBD | | |
| DevOps Lead | TBD | | |

---

**End of Service Contract**
