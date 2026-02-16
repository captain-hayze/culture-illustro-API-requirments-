# culture-illustro-API-requirments-
Loose guide on operable API for frontend according to Figma designs
**Version:** 1.0  
**Last Updated:** February 16, 2026

## Table of Contents
1. [Authentication](#authentication)
2. [Admin/Moderator APIs](#admin-moderator-apis)
3. [User Management](#user-management)
4. [Content Moderation](#content-moderation)
5. [Activity Logs](#activity-logs)
6. [Email Templates](#email-templates)
7. [Analytics & Dashboard](#analytics-dashboard)
8. [User Application APIs](#user-application-apis-pending)

---

## Authentication

### Admin Login
**Endpoint:** `POST /api/admin/auth/login`

**Point of Use:** Admin Portal Login Page (`/src/app/page.tsx`)

**Request:**
```json
{
  "email": "string",
  "password": "string"
}
```

**Current Mock Data:**
```javascript
const MOCK_ADMINS = [
  { 
    id: '1', 
    email: 'admin@cultureillustro.com', 
    password: 'admin123', 
    name: 'Super Admin', 
    role: 'superadmin' 
  },
  { 
    id: '2', 
    email: 'mod@cultureillustro.com', 
    password: 'mod123', 
    name: 'Moderator', 
    role: 'moderator' 
  }
]
```

**Expected Response (Success):**
```json
{
  "success": true,
  "data": {
    "admin": {
      "id": "string",
      "email": "string",
      "name": "string",
      "role": "superadmin | moderator",
      "avatar": "string (optional)"
    },
    "token": "string (JWT)",
    "expiresAt": "ISO 8601 timestamp"
  }
}
```

**Status Codes:**
- `200 OK` - Successful login
- `401 Unauthorized` - Invalid credentials
- `403 Forbidden` - Account suspended/banned
- `429 Too Many Requests` - Rate limit exceeded
- `500 Internal Server Error` - Server error

**Expected Response (Error):**
```json
{
  "success": false,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "Invalid email or password"
  }
}
```

---

### Admin Logout
**Endpoint:** `POST /api/admin/auth/logout`

**Point of Use:** Admin Layout Component (`/src/components/AdminLayout.tsx`)

**Request:**
```json
{
  "token": "string (JWT)"
}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

**Status Codes:**
- `200 OK` - Successful logout
- `401 Unauthorized` - Invalid or expired token

---

### Verify Admin Session
**Endpoint:** `GET /api/admin/auth/verify`

**Point of Use:** Admin Auth Context (`/src/contexts/AdminAuthContext.tsx`) - on app initialization

**Headers:**
```
Authorization: Bearer <token>
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "admin": {
      "id": "string",
      "email": "string",
      "name": "string",
      "role": "superadmin | moderator",
      "avatar": "string (optional)"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Valid session
- `401 Unauthorized` - Invalid or expired token

---

## User Management

### Get All Users
**Endpoint:** `GET /api/admin/users`

**Point of Use:** Users Management Page (`/src/app/users/page.tsx`)

**Query Parameters:**
- `page` (number, default: 1) - Page number
- `limit` (number, default: 10) - Items per page
- `status` (string, optional) - Filter by status: 'active' | 'suspended' | 'banned' | 'all'
- `type` (string, optional) - Filter by type: 'individual' | 'enterprise' | 'all'
- `search` (string, optional) - Search by name or email

**Current Mock Data:**
```javascript
const mockUsers = [
  {
    id: '1',
    name: 'Adebayo Johnson',
    email: 'adebayo@example.com',
    type: 'individual',
    status: 'active',
    plan: 'Pro',
    creditsUsed: 450,
    totalCredits: 500,
    joinedAt: '2024-08-15',
    lastActive: '2025-02-12',
    flaggedContent: 0
  },
  {
    id: '2',
    name: 'Chioma Okonkwo',
    email: 'chioma@techcorp.com',
    type: 'enterprise',
    status: 'active',
    plan: 'Enterprise',
    creditsUsed: 2500,
    totalCredits: 5000,
    joinedAt: '2024-06-01',
    lastActive: '2025-02-11',
    flaggedContent: 2
  }
  // ... more users
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "users": [
      {
        "id": "string",
        "name": "string",
        "email": "string",
        "type": "individual | enterprise",
        "status": "active | suspended | banned",
        "plan": "string",
        "creditsUsed": "number",
        "totalCredits": "number",
        "joinedAt": "ISO 8601 date",
        "lastActive": "ISO 8601 date",
        "flaggedContent": "number"
      }
    ],
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalUsers": "number",
      "hasNext": "boolean",
      "hasPrev": "boolean"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Successful retrieval
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `500 Internal Server Error` - Server error

---

### Update User Status
**Endpoint:** `PATCH /api/admin/users/{userId}/status`

**Point of Use:** Users Management Page (`/src/app/users/page.tsx`) - Suspend, Ban, Reactivate actions

**Request:**
```json
{
  "status": "active | suspended | banned",
  "reason": "string (optional)"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "string",
      "name": "string",
      "email": "string",
      "status": "active | suspended | banned",
      "updatedAt": "ISO 8601 timestamp"
    }
  },
  "message": "User status updated successfully"
}
```

**Status Codes:**
- `200 OK` - Status updated successfully
- `400 Bad Request` - Invalid status value
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions (moderators can't ban users, only superadmins)
- `404 Not Found` - User not found
- `500 Internal Server Error` - Server error

**Notes:**
- Only superadmins can set status to 'banned'
- Moderators can only suspend/reactivate users
- System should send email notification to user when status changes

---

### Bulk User Actions
**Endpoint:** `POST /api/admin/users/bulk`

**Point of Use:** Users Management Page (`/src/app/users/page.tsx`) - Bulk suspend/reactivate

**Request:**
```json
{
  "action": "suspend | reactivate",
  "userIds": ["string", "string", ...],
  "reason": "string (optional)"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "processed": "number",
    "failed": "number",
    "results": [
      {
        "userId": "string",
        "success": "boolean",
        "error": "string (if failed)"
      }
    ]
  },
  "message": "Bulk action completed"
}
```

**Status Codes:**
- `200 OK` - Bulk action completed (check individual results)
- `400 Bad Request` - Invalid action or empty userIds
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `500 Internal Server Error` - Server error

---

### Export Users
**Endpoint:** `POST /api/admin/users/export`

**Point of Use:** Users Management Page (`/src/app/users/page.tsx`) - Export to CSV

**Request:**
```json
{
  "userIds": ["string", "string", ...],
  "format": "csv | json"
}
```

**Expected Response:**
- For CSV: Returns CSV file download
- For JSON: Returns JSON file download

**Headers:**
```
Content-Type: text/csv (for CSV)
Content-Type: application/json (for JSON)
Content-Disposition: attachment; filename="users-{timestamp}.{format}"
```

**Status Codes:**
- `200 OK` - Export successful
- `400 Bad Request` - Invalid format or empty userIds
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `500 Internal Server Error` - Server error

---

## Content Moderation

### Get Moderation Tasks
**Endpoint:** `GET /api/admin/tasks`

**Point of Use:** Tasks Queue Page (`/src/app/tasks/page.tsx`)

**Query Parameters:**
- `page` (number, default: 1) - Page number
- `limit` (number, default: 10) - Items per page
- `status` (string, optional) - Filter: 'pending' | 'flagged' | 'approved' | 'edited' | 'all'
- `search` (string, optional) - Search by title or user email

**Current Mock Data:**
```javascript
const initialTasks = [
  { 
    id: 1, 
    title: 'Kuba Headrest Design', 
    user: 'john@email.com', 
    issue: 'Cultural accuracy review', 
    count: 3, 
    status: 'pending', 
    time: '2 min ago', 
    image: '/images/kuba-headrest.png' 
  },
  { 
    id: 2, 
    title: 'Yoruba Pattern Set', 
    user: 'sarah@email.com', 
    issue: 'Content flagged by user', 
    count: 1, 
    status: 'flagged', 
    time: '15 min ago', 
    image: '/images/card-1.png' 
  }
  // ... more tasks
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "tasks": [
      {
        "id": "number",
        "title": "string",
        "user": "string (email)",
        "issue": "string",
        "count": "number (report count)",
        "status": "pending | flagged | approved | edited",
        "time": "string (relative time)",
        "createdAt": "ISO 8601 timestamp",
        "image": "string (URL)"
      }
    ],
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalTasks": "number",
      "hasNext": "boolean",
      "hasPrev": "boolean"
    },
    "stats": {
      "pending": "number",
      "flagged": "number",
      "approved": "number",
      "edited": "number"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Successful retrieval
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `500 Internal Server Error` - Server error

---

### Get Task Details
**Endpoint:** `GET /api/admin/tasks/{taskId}`

**Point of Use:** Task Detail Page (`/src/app/tasks/[id]/page.tsx`)

**Current Mock Data:**
```javascript
const taskData = {
  '1': {
    id: 1,
    title: 'Kuba Headrest Design',
    user: 'John Doe',
    email: 'john@email.com',
    issue: 'Cultural accuracy review',
    status: 'pending',
    time: '2 min ago',
    image: '/images/kuba-headrest.png',
    prompt: 'Create an illustration of a traditional Kuba headrest with geometric patterns inspired by Congolese art',
    tags: ['African Art', 'Kuba', 'Traditional', 'Furniture'],
    reports: [
      { 
        user: 'reviewer1@email.com', 
        reason: 'Pattern may not be culturally accurate', 
        time: '5 min ago' 
      },
      { 
        user: 'expert@email.com', 
        reason: 'Needs verification from cultural consultant', 
        time: '10 min ago' 
      }
    ]
  }
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "task": {
      "id": "number",
      "title": "string",
      "user": "string (full name)",
      "email": "string",
      "userId": "string",
      "issue": "string",
      "status": "pending | flagged | approved | edited",
      "createdAt": "ISO 8601 timestamp",
      "image": "string (URL)",
      "prompt": "string",
      "tags": ["string"],
      "reports": [
        {
          "id": "string",
          "user": "string (email)",
          "userId": "string",
          "reason": "string",
          "createdAt": "ISO 8601 timestamp"
        }
      ],
      "metadata": {
        "generatedAt": "ISO 8601 timestamp",
        "model": "string",
        "resolution": "string"
      }
    }
  }
}
```

**Status Codes:**
- `200 OK` - Successful retrieval
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Task not found
- `500 Internal Server Error` - Server error

---

### Approve Content
**Endpoint:** `POST /api/admin/tasks/{taskId}/approve`

**Point of Use:** Task Detail Page (`/src/app/tasks/[id]/page.tsx`) - Approve button

**Request:**
```json
{
  "notes": "string (optional)",
  "moderatorId": "string"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "task": {
      "id": "number",
      "status": "approved",
      "approvedAt": "ISO 8601 timestamp",
      "approvedBy": "string (moderator ID)"
    }
  },
  "message": "Content approved successfully"
}
```

**Status Codes:**
- `200 OK` - Content approved
- `400 Bad Request` - Invalid task status (already processed)
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Task not found
- `500 Internal Server Error` - Server error

---

### Flag Content
**Endpoint:** `POST /api/admin/tasks/{taskId}/flag`

**Point of Use:** Task Detail Page (`/src/app/tasks/[id]/page.tsx`) - Flag button

**Request:**
```json
{
  "reason": "string",
  "moderatorId": "string",
  "severity": "low | medium | high"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "task": {
      "id": "number",
      "status": "flagged",
      "flaggedAt": "ISO 8601 timestamp",
      "flaggedBy": "string (moderator ID)",
      "flagReason": "string"
    }
  },
  "message": "Content flagged for review"
}
```

**Status Codes:**
- `200 OK` - Content flagged
- `400 Bad Request` - Missing reason or invalid severity
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Task not found
- `500 Internal Server Error` - Server error

---

### Request Edit
**Endpoint:** `POST /api/admin/tasks/{taskId}/request-edit`

**Point of Use:** Task Detail Page (`/src/app/tasks/[id]/page.tsx`) - Request Edit button

**Request:**
```json
{
  "suggestions": "string",
  "moderatorId": "string"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "task": {
      "id": "number",
      "status": "edited",
      "editRequestedAt": "ISO 8601 timestamp",
      "editRequestedBy": "string (moderator ID)",
      "suggestions": "string"
    }
  },
  "message": "Edit request sent to user"
}
```

**Status Codes:**
- `200 OK` - Edit requested
- `400 Bad Request` - Missing suggestions
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Task not found
- `500 Internal Server Error` - Server error

---

### Bulk Task Actions
**Endpoint:** `POST /api/admin/tasks/bulk`

**Point of Use:** Tasks Queue Page (`/src/app/tasks/page.tsx`) - Bulk approve/flag/delete

**Request:**
```json
{
  "action": "approve | flag | delete",
  "taskIds": ["number"],
  "reason": "string (required for flag/delete)",
  "moderatorId": "string"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "processed": "number",
    "failed": "number",
    "results": [
      {
        "taskId": "number",
        "success": "boolean",
        "error": "string (if failed)"
      }
    ]
  },
  "message": "Bulk action completed"
}
```

**Status Codes:**
- `200 OK` - Bulk action completed
- `400 Bad Request` - Invalid action or empty taskIds
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions (delete requires superadmin)
- `500 Internal Server Error` - Server error

**Notes:**
- Only superadmins can perform bulk delete
- Moderators can bulk approve and flag

---

## Activity Logs

### Get Activity Logs
**Endpoint:** `GET /api/admin/activity`

**Point of Use:** Activity Logs Page (`/src/app/activity/page.tsx`)

**Query Parameters:**
- `page` (number, default: 1) - Page number
- `limit` (number, default: 10) - Items per page
- `action` (string, optional) - Filter: 'approved' | 'flagged' | 'edited' | 'deleted' | 'all'
- `search` (string, optional) - Search by title, user, or moderator
- `startDate` (string, optional) - ISO 8601 date
- `endDate` (string, optional) - ISO 8601 date

**Current Mock Data:**
```javascript
const activityLogs = [
  { 
    id: 1, 
    title: 'Kuba Headrest Design', 
    user: 'john@email.com', 
    moderator: 'admin@cultureillustro.com', 
    action: 'approved', 
    issue: 'Cultural accuracy review', 
    time: '2 min ago', 
    image: '/images/kuba-headrest.png' 
  },
  { 
    id: 2, 
    title: 'Yoruba Pattern Set', 
    user: 'sarah@email.com', 
    moderator: 'mod1@cultureillustro.com', 
    action: 'flagged', 
    issue: 'Content flagged by user', 
    time: '15 min ago', 
    image: '/images/card-1.png' 
  }
  // ... more logs
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "logs": [
      {
        "id": "number",
        "title": "string",
        "user": "string (email)",
        "userId": "string",
        "moderator": "string (email)",
        "moderatorId": "string",
        "action": "approved | flagged | edited | deleted",
        "issue": "string",
        "createdAt": "ISO 8601 timestamp",
        "image": "string (URL)",
        "notes": "string (optional)"
      }
    ],
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalLogs": "number",
      "hasNext": "boolean",
      "hasPrev": "boolean"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Successful retrieval
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `500 Internal Server Error` - Server error

---

### Export Activity Logs
**Endpoint:** `POST /api/admin/activity/export`

**Point of Use:** Activity Logs Page (`/src/app/activity/page.tsx`) - Export CSV/JSON

**Request:**
```json
{
  "format": "csv | json",
  "filters": {
    "action": "string (optional)",
    "startDate": "ISO 8601 date (optional)",
    "endDate": "ISO 8601 date (optional)"
  }
}
```

**Expected Response:**
- Returns file download with appropriate Content-Type header

**Status Codes:**
- `200 OK` - Export successful
- `400 Bad Request` - Invalid format
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `500 Internal Server Error` - Server error

---

## Email Templates

### Get Email Templates
**Endpoint:** `GET /api/admin/email-templates`

**Point of Use:** Email Templates Page (`/src/app/email-templates/page.tsx`)

**Query Parameters:**
- `category` (string, optional) - Filter: 'transactional' | 'marketing' | 'notification' | 'all'
- `search` (string, optional) - Search by name or subject

**Current Mock Data:**
```javascript
const emailTemplates = [
  {
    id: '1',
    name: 'Welcome Email',
    subject: 'Welcome to Culture Illustro!',
    description: 'Sent to new users after registration',
    category: 'transactional',
    lastUpdated: '2025-02-10',
    html: '<div>...</div>'
  },
  {
    id: '2',
    name: 'Password Reset',
    subject: 'Reset Your Password',
    description: 'Sent when user requests password reset',
    category: 'transactional',
    lastUpdated: '2025-02-08',
    html: '<div>...</div>'
  },
  {
    id: '3',
    name: 'Generation Complete',
    subject: 'Your Illustration is Ready!',
    description: 'Sent when image generation completes',
    category: 'notification',
    lastUpdated: '2025-02-12',
    html: '<div>...</div>'
  },
  {
    id: '4',
    name: 'Low Credits Warning',
    subject: 'Your Credits are Running Low',
    description: 'Sent when user credits fall below threshold',
    category: 'notification',
    lastUpdated: '2025-02-05',
    html: '<div>...</div>'
  },
  {
    id: '5',
    name: 'Account Suspended',
    subject: 'Your Account Has Been Suspended',
    description: 'Sent when admin suspends a user account',
    category: 'transactional',
    lastUpdated: '2025-02-01',
    html: '<div>...</div>'
  },
  {
    id: '6',
    name: 'Monthly Newsletter',
    subject: 'Culture Illustro Monthly: New Features & Inspiration',
    description: 'Monthly marketing newsletter',
    category: 'marketing',
    lastUpdated: '2025-02-01',
    html: '<div>...</div>'
  }
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "templates": [
      {
        "id": "string",
        "name": "string",
        "subject": "string",
        "description": "string",
        "category": "transactional | marketing | notification",
        "lastUpdated": "ISO 8601 date",
        "html": "string (HTML content)",
        "variables": ["string"] // List of template variables like {{name}}, {{credits}}
      }
    ]
  }
}
```

**Template Variables Used:**
- `{{name}}` - User's name
- `{{email}}` - User's email
- `{{dashboard_url}}` - Dashboard URL
- `{{reset_url}}` - Password reset URL
- `{{prompt}}` - Generation prompt
- `{{image_url}}` - Generated image URL
- `{{view_url}}` - View creation URL
- `{{credits}}` - Credit amount
- `{{billing_url}}` - Billing/top-up URL
- `{{reason}}` - Suspension/action reason
- `{{explore_url}}` - Feature exploration URL
- `{{unsubscribe_url}}` - Newsletter unsubscribe URL

**Status Codes:**
- `200 OK` - Successful retrieval
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `500 Internal Server Error` - Server error

---

### Send Test Email
**Endpoint:** `POST /api/admin/email-templates/{templateId}/test`

**Point of Use:** Email Templates Page (`/src/app/email-templates/page.tsx`) - Send Test Email button

**Request:**
```json
{
  "recipientEmail": "string",
  "variables": {
    "name": "string",
    "credits": "number",
    // ... other template variables
  }
}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "Test email sent successfully to {email}"
}
```

**Status Codes:**
- `200 OK` - Test email sent
- `400 Bad Request` - Invalid email or missing required variables
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Template not found
- `500 Internal Server Error` - Server error

---

## Analytics & Dashboard

### Get Dashboard Stats
**Endpoint:** `GET /api/admin/dashboard/stats`

**Point of Use:** Dashboard Page (`/src/app/dashboard/page.tsx`)

**Current Mock Data:**
```javascript
const stats = [
  { 
    label: 'Total Posts', 
    value: '300', 
    change: '+12%', 
    trend: 'up', 
    color: 'bg-blue-500/20 text-blue-400' 
  },
  { 
    label: 'Approved', 
    value: '100', 
    change: '+8%', 
    trend: 'up', 
    color: 'bg-green-500/20 text-green-400' 
  },
  { 
    label: 'Edited', 
    value: '130', 
    change: '+15%', 
    trend: 'up', 
    color: 'bg-yellow-500/20 text-yellow-400' 
  },
  { 
    label: 'Flagged', 
    value: '5', 
    change: '-20%', 
    trend: 'down', 
    color: 'bg-red-500/20 text-red-400' 
  }
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "stats": {
      "totalPosts": {
        "value": "number",
        "change": "number (percentage)",
        "trend": "up | down",
        "previousPeriod": "number"
      },
      "approved": {
        "value": "number",
        "change": "number (percentage)",
        "trend": "up | down",
        "previousPeriod": "number"
      },
      "edited": {
        "value": "number",
        "change": "number (percentage)",
        "trend": "up | down",
        "previousPeriod": "number"
      },
      "flagged": {
        "value": "number",
        "change": "number (percentage)",
        "trend": "up | down",
        "previousPeriod": "number"
      }
    }
  }
}
```

**Status Codes:**
- `200 OK` - Successful retrieval
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `500 Internal Server Error` - Server error

---

### Get Weekly Trends
**Endpoint:** `GET /api/admin/dashboard/trends`

**Point of Use:** Dashboard Page (`/src/app/dashboard/page.tsx`) - Weekly trends chart

**Query Parameters:**
- `period` (string, default: 'week') - 'week' | 'month' | 'year'

**Current Mock Data:**
```javascript
const weeklyTrends = [
  { day: 'Mon', approved: 18, flagged: 2, pending: 5 },
  { day: 'Tue', approved: 22, flagged: 1, pending: 8 },
  { day: 'Wed', approved: 15, flagged: 3, pending: 12 },
  { day: 'Thu', approved: 28, flagged: 1, pending: 6 },
  { day: 'Fri', approved: 24, flagged: 2, pending: 4 },
  { day: 'Sat', approved: 12, flagged: 0, pending: 3 },
  { day: 'Sun', approved: 8, flagged: 1, pending: 2 }
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "period": "week | month | year",
    "trends": [
      {
        "label": "string (Mon, Tue, etc. for week; dates for month/year)",
        "approved": "number",
        "flagged": "number",
        "pending": "number",
        "timestamp": "ISO 8601 timestamp"
      }
    ],
    "summary": {
      "totalApproved": "number",
      "totalFlagged": "number",
      "totalPending": "number"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Successful retrieval
- `400 Bad Request` - Invalid period
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Insufficient permissions
- `500 Internal Server Error` - Server error

---

## User Application APIs

---

## User Authentication

### User Registration
**Endpoint:** `POST /api/auth/signup`

**Point of Use:** Signup Page (`/app/(auth)/signup/page.tsx`)

**Request:**
```json
{
  "email": "string",
  "fullName": "string",
  "password": "string",
  "dateOfBirth": "YYYY-MM-DD"
}
```

**Current Mock Logic:**
```javascript
// Validates email, password (min 6 chars), fullName
// Returns success if all fields valid
// Sets pendingEmail for OTP verification
```

**Expected Response (Success):**
```json
{
  "success": true,
  "data": {
    "message": "Account created successfully. Please verify your email.",
    "email": "string",
    "requiresVerification": true
  }
}
```

**Expected Response (Error):**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR | EMAIL_EXISTS | INVALID_PASSWORD",
    "message": "string"
  }
}
```

**Status Codes:**
- `201 Created` - Account created successfully
- `400 Bad Request` - Validation error
- `409 Conflict` - Email already exists
- `500 Internal Server Error` - Server error

---

### User Login
**Endpoint:** `POST /api/auth/login`

**Point of Use:** Login Page (`/app/(auth)/login/page.tsx`)

**Request:**
```json
{
  "email": "string",
  "password": "string"
}
```

**Current Mock Data:**
```javascript
// Any email + password (min 6 chars) creates mock user
// Role determined by email: 
// - Contains 'enterprise' → 'enterprise' role
// - Otherwise → 'user' role
const mockUser = {
  id: '1',
  email: email,
  fullName: email.split('@')[0],
  role: email.includes('enterprise') ? 'enterprise' : 'user'
}
```

**Expected Response (Success):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "string",
      "email": "string",
      "fullName": "string",
      "avatar": "string (optional)",
      "role": "user | enterprise | moderator | admin",
      "workspace": {
        "id": "string",
        "name": "string",
        "role": "string"
      } // Only for enterprise users
    },
    "token": "string (JWT)",
    "expiresAt": "ISO 8601 timestamp"
  }
}
```

**Status Codes:**
- `200 OK` - Login successful
- `401 Unauthorized` - Invalid credentials
- `403 Forbidden` - Account suspended/banned
- `500 Internal Server Error` - Server error

---

### Guest Login
**Endpoint:** `POST /api/auth/login/guest`

**Point of Use:** Login Page (`/app/(auth)/login/page.tsx`) - Continue as Guest

**Request:**
```json
{}
```

**Current Mock Data:**
```javascript
const guestUser = {
  id: 'guest',
  email: 'guest@illustro.com',
  fullName: 'Guest User',
  role: 'user'
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "guest",
      "email": "guest@illustro.com",
      "fullName": "Guest User",
      "role": "user"
    },
    "token": "string (temporary token)",
    "expiresAt": "ISO 8601 timestamp (shorter expiry)",
    "limitations": {
      "maxGenerations": 3,
      "canSaveCreations": false,
      "canAccessAPI": false
    }
  }
}
```

**Status Codes:**
- `200 OK` - Guest session created
- `500 Internal Server Error` - Server error

---

### Forgot Password
**Endpoint:** `POST /api/auth/forgot-password`

**Point of Use:** Forgot Password Page (`/app/(auth)/forgot-password/page.tsx`)

**Request:**
```json
{
  "email": "string"
}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "Password reset instructions sent to your email"
}
```

**Status Codes:**
- `200 OK` - Reset email sent (always return 200 even if email doesn't exist - security)
- `400 Bad Request` - Invalid email format
- `500 Internal Server Error` - Server error

**Notes:**
- Should send OTP email for verification
- Always return success to prevent email enumeration

---

### Verify OTP
**Endpoint:** `POST /api/auth/verify-otp`

**Point of Use:** OTP Verification Page (`/app/(auth)/verify-otp/page.tsx`)

**Request:**
```json
{
  "email": "string",
  "otp": "string (6 digits)"
}
```

**Current Mock Logic:**
```javascript
// Validates OTP is 6 characters
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "verified": true,
    "resetToken": "string (temporary token for password reset)"
  }
}
```

**Status Codes:**
- `200 OK` - OTP verified
- `400 Bad Request` - Invalid OTP format
- `401 Unauthorized` - Incorrect OTP
- `410 Gone` - OTP expired
- `500 Internal Server Error` - Server error

---

### Reset Password
**Endpoint:** `POST /api/auth/reset-password`

**Point of Use:** Reset Password Page (`/app/(auth)/reset-password/page.tsx`)

**Request:**
```json
{
  "resetToken": "string (from verify-otp)",
  "newPassword": "string (min 6 chars)"
}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "Password reset successfully"
}
```

**Status Codes:**
- `200 OK` - Password reset successful
- `400 Bad Request` - Invalid password (too short, etc.)
- `401 Unauthorized` - Invalid or expired reset token
- `500 Internal Server Error` - Server error

---

### Logout
**Endpoint:** `POST /api/auth/logout`

**Point of Use:** User Layout, Dashboard

**Headers:**
```
Authorization: Bearer <token>
```

**Expected Response:**
```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

**Status Codes:**
- `200 OK` - Logout successful
- `401 Unauthorized` - Invalid token

---

## Image Generation

### Generate Image
**Endpoint:** `POST /api/generate`

**Point of Use:** Generate Page (`/app/(user)/generate/page.tsx`)

**Request:**
```json
{
  "prompt": "string",
  "negativePrompt": "string (optional)",
  "style": "traditional | modern | minimalist | detailed | watercolor | digital",
  "region": "west | east | north | south | central",
  "aspectRatio": "1:1 | 4:3 | 3:4 | 16:9",
  "seed": "number (optional)",
  "steps": "number (optional, default: 50)",
  "guidance": "number (optional, default: 7.5)"
}
```

**Current Mock Data:**
```javascript
// Simulates 3 second generation time
// Returns placeholder image
```

**Expected Response (Success):**
```json
{
  "success": true,
  "data": {
    "generation": {
      "id": "string",
      "userId": "string",
      "prompt": "string",
      "negativePrompt": "string",
      "style": "string",
      "region": "string",
      "aspectRatio": "string",
      "seed": "number",
      "steps": "number",
      "guidance": "number",
      "imageUrl": "string (URL)",
      "thumbnailUrl": "string (URL)",
      "status": "completed",
      "dimensions": "string (e.g., 1024x1024)",
      "creditsUsed": 1,
      "createdAt": "ISO 8601 timestamp",
      "completedAt": "ISO 8601 timestamp"
    }
  }
}
```

**Status Codes:**
- `201 Created` - Generation started/completed
- `400 Bad Request` - Invalid parameters
- `402 Payment Required` - Insufficient credits
- `401 Unauthorized` - Not authenticated
- `429 Too Many Requests` - Rate limit exceeded
- `500 Internal Server Error` - Generation failed

**Notes:**
- Deducts 1 credit per generation
- May take 30 seconds to 2 minutes depending on parameters
- Consider implementing webhook or polling endpoint for status updates

---

### Get Generation Status
**Endpoint:** `GET /api/generate/{generationId}`

**Point of Use:** Polling during generation

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "generation": {
      "id": "string",
      "status": "pending | processing | completed | failed",
      "progress": "number (0-100)",
      "imageUrl": "string (if completed)",
      "error": "string (if failed)",
      "estimatedTimeRemaining": "number (seconds)"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Status retrieved
- `404 Not Found` - Generation not found
- `401 Unauthorized` - Not authenticated

---

### Get User Creations
**Endpoint:** `GET /api/creations`

**Point of Use:** Creations Page (`/app/(user)/creations/page.tsx`)

**Query Parameters:**
- `page` (number, default: 1)
- `limit` (number, default: 20)
- `style` (string, optional) - Filter by style
- `sortBy` (string, default: 'createdAt') - 'createdAt' | 'prompt'
- `order` (string, default: 'desc') - 'asc' | 'desc'

**Current Mock Data:**
```javascript
const mockCreations = [
  { 
    id: 1, 
    title: 'Yoruba King', 
    style: 'Traditional', 
    region: 'West Africa', 
    date: '2024-01-15', 
    prompt: 'A majestic Yoruba king in traditional attire...', 
    negativePrompt: 'blurry, low quality', 
    seed: 42156789, 
    steps: 50, 
    guidance: 7.5, 
    dimensions: '1024x1024', 
    image: '/images/card-1.png' 
  }
  // ... more creations
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "creations": [
      {
        "id": "string",
        "userId": "string",
        "title": "string (auto-generated from prompt)",
        "prompt": "string",
        "negativePrompt": "string",
        "style": "string",
        "region": "string",
        "aspectRatio": "string",
        "seed": "number",
        "steps": "number",
        "guidance": "number",
        "dimensions": "string",
        "imageUrl": "string (URL)",
        "thumbnailUrl": "string (URL)",
        "createdAt": "ISO 8601 timestamp"
      }
    ],
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalCreations": "number",
      "hasNext": "boolean",
      "hasPrev": "boolean"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Creations retrieved
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

### Download Creation
**Endpoint:** `GET /api/creations/{creationId}/download`

**Point of Use:** Creations Page - Download button

**Query Parameters:**
- `format` (string, default: 'png') - 'png' | 'jpg' | 'svg' | 'webp'

**Expected Response:**
- Returns image file with appropriate Content-Type header

**Headers:**
```
Content-Type: image/png (or appropriate type)
Content-Disposition: attachment; filename="creation-{id}.png"
```

**Status Codes:**
- `200 OK` - Download successful
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not owner of creation
- `404 Not Found` - Creation not found
- `500 Internal Server Error` - Server error

---

### Delete Creation
**Endpoint:** `DELETE /api/creations/{creationId}`

**Point of Use:** Creations Page - Delete button

**Expected Response:**
```json
{
  "success": true,
  "message": "Creation deleted successfully"
}
```

**Status Codes:**
- `200 OK` - Creation deleted
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not owner of creation
- `404 Not Found` - Creation not found
- `500 Internal Server Error` - Server error

---

## User Profile & Credits

### Get User Profile
**Endpoint:** `GET /api/user/profile`

**Point of Use:** Dashboard, Settings

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "string",
      "email": "string",
      "fullName": "string",
      "avatar": "string (URL, optional)",
      "role": "user | enterprise",
      "dateOfBirth": "YYYY-MM-DD",
      "createdAt": "ISO 8601 timestamp",
      "plan": {
        "id": "string",
        "name": "Free | Pro | Enterprise",
        "creditsPerMonth": "number",
        "features": ["string"]
      },
      "credits": {
        "used": "number",
        "total": "number",
        "remaining": "number",
        "resetsAt": "ISO 8601 timestamp"
      },
      "stats": {
        "totalCreations": "number",
        "daysActive": "number",
        "totalCreditsUsed": "number"
      }
    }
  }
}
```

**Current Mock Data (Dashboard):**
```javascript
const stats = [
  { label: 'Total Creations', value: '24' },
  { label: 'Credits Used', value: '156' },
  { label: 'Credits Remaining', value: '344' },
  { label: 'Days Active', value: '12' }
]
```

**Status Codes:**
- `200 OK` - Profile retrieved
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

### Update User Profile
**Endpoint:** `PATCH /api/user/profile`

**Point of Use:** Settings Page

**Request:**
```json
{
  "fullName": "string (optional)",
  "avatar": "string (base64 or URL, optional)",
  "dateOfBirth": "YYYY-MM-DD (optional)"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "string",
      "fullName": "string",
      "avatar": "string",
      "updatedAt": "ISO 8601 timestamp"
    }
  },
  "message": "Profile updated successfully"
}
```

**Status Codes:**
- `200 OK` - Profile updated
- `400 Bad Request` - Validation error
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

### Get Usage History
**Endpoint:** `GET /api/user/usage`

**Point of Use:** Billing Page - Usage History tab

**Query Parameters:**
- `page` (number, default: 1)
- `limit` (number, default: 20)
- `startDate` (string, optional) - ISO 8601 date
- `endDate` (string, optional) - ISO 8601 date

**Current Mock Data:**
```javascript
const usageHistory = [
  { date: '2024-01-15', action: 'Generated image', credits: -1 },
  { date: '2024-01-15', action: 'Generated image', credits: -1 },
  { date: '2024-01-13', action: 'Monthly credit refresh', credits: 100 },
  { date: '2024-01-12', action: 'Generated image', credits: -1 }
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "usage": [
      {
        "id": "string",
        "date": "ISO 8601 timestamp",
        "action": "string",
        "credits": "number (negative for deduction, positive for addition)",
        "description": "string (optional)",
        "relatedId": "string (generation ID if applicable)"
      }
    ],
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalRecords": "number"
    },
    "summary": {
      "totalCreditsUsed": "number",
      "totalCreditsAdded": "number"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Usage history retrieved
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

## Subscription & Billing

### Get Subscription Plans
**Endpoint:** `GET /api/billing/plans`

**Point of Use:** Billing Page

**Current Mock Data:**
```javascript
const plans = [
  {
    id: 'free',
    name: 'Free',
    price: 0,
    priceNGN: 0,
    credits: 10,
    features: ['10 credits/month', 'Standard quality', 'Community support', 'Basic styles']
  },
  {
    id: 'pro',
    name: 'Pro',
    price: 19,
    priceNGN: 15000,
    credits: 100,
    features: ['100 credits/month', 'HD quality', 'Priority support', 'All styles', 'API access']
  },
  {
    id: 'enterprise',
    name: 'Enterprise',
    price: 99,
    priceNGN: 80000,
    credits: 1000,
    features: ['1000 credits/month', '4K quality', '24/7 support', 'Custom styles', 'Full API access', 'Team management']
  }
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "plans": [
      {
        "id": "string",
        "name": "string",
        "description": "string",
        "priceUSD": "number",
        "priceNGN": "number",
        "interval": "month | year",
        "creditsPerMonth": "number",
        "features": ["string"],
        "recommended": "boolean"
      }
    ]
  }
}
```

**Status Codes:**
- `200 OK` - Plans retrieved
- `500 Internal Server Error` - Server error

---

### Subscribe/Upgrade Plan
**Endpoint:** `POST /api/billing/subscribe`

**Point of Use:** Billing Page - Upgrade button

**Request:**
```json
{
  "planId": "string",
  "paymentMethodId": "string (from Paystack)",
  "interval": "month | year"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "subscription": {
      "id": "string",
      "planId": "string",
      "status": "active",
      "currentPeriodStart": "ISO 8601 timestamp",
      "currentPeriodEnd": "ISO 8601 timestamp",
      "cancelAtPeriodEnd": false
    },
    "invoice": {
      "id": "string",
      "amount": "number",
      "currency": "NGN | USD",
      "status": "paid",
      "pdfUrl": "string"
    }
  },
  "message": "Subscription activated successfully"
}
```

**Status Codes:**
- `201 Created` - Subscription created
- `400 Bad Request` - Invalid plan or payment method
- `402 Payment Required` - Payment failed
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

### Get Payment History
**Endpoint:** `GET /api/billing/payments`

**Point of Use:** Billing Page - Payments History tab

**Query Parameters:**
- `page` (number, default: 1)
- `limit` (number, default: 10)

**Current Mock Data:**
```javascript
const paymentHistory = [
  { 
    id: 'PAY-001', 
    date: '2024-01-13', 
    description: 'Pro Plan - Monthly', 
    amount: 15000, 
    status: 'successful', 
    reference: 'ci_pay_abc123xyz' 
  },
  { 
    id: 'PAY-002', 
    date: '2023-12-13', 
    description: 'Pro Plan - Monthly', 
    amount: 15000, 
    status: 'successful', 
    reference: 'ci_pay_def456uvw' 
  }
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "payments": [
      {
        "id": "string",
        "date": "ISO 8601 timestamp",
        "description": "string",
        "amount": "number",
        "currency": "NGN | USD",
        "status": "successful | failed | pending | refunded",
        "reference": "string (Paystack reference)",
        "invoiceUrl": "string (optional)"
      }
    ],
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalPayments": "number"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Payment history retrieved
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

### Get Invoices
**Endpoint:** `GET /api/billing/invoices`

**Point of Use:** Billing Page - Invoices tab

**Query Parameters:**
- `page` (number, default: 1)
- `limit` (number, default: 10)

**Current Mock Data:**
```javascript
const invoices = [
  { 
    id: 'INV-2024-001', 
    date: '2024-01-13', 
    amount: 15000, 
    status: 'paid', 
    downloadUrl: '#' 
  },
  { 
    id: 'INV-2023-012', 
    date: '2023-12-13', 
    amount: 15000, 
    status: 'paid', 
    downloadUrl: '#' 
  }
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "invoices": [
      {
        "id": "string",
        "invoiceNumber": "string",
        "date": "ISO 8601 timestamp",
        "amount": "number",
        "currency": "NGN | USD",
        "status": "paid | pending | void",
        "pdfUrl": "string (download URL)",
        "items": [
          {
            "description": "string",
            "amount": "number"
          }
        ]
      }
    ],
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalInvoices": "number"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Invoices retrieved
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

### Download Invoice
**Endpoint:** `GET /api/billing/invoices/{invoiceId}/download`

**Point of Use:** Billing Page - Download invoice button

**Expected Response:**
- Returns PDF file

**Headers:**
```
Content-Type: application/pdf
Content-Disposition: attachment; filename="invoice-{invoiceNumber}.pdf"
```

**Status Codes:**
- `200 OK` - Download successful
- `401 Unauthorized` - Not authenticated
- `404 Not Found` - Invoice not found
- `500 Internal Server Error` - Server error

---

### Update Payment Method
**Endpoint:** `POST /api/billing/payment-method`

**Point of Use:** Billing Page - Update payment method

**Request:**
```json
{
  "paystackToken": "string (from Paystack)",
  "cardLast4": "string",
  "cardBrand": "visa | mastercard | verve",
  "expiryMonth": "string",
  "expiryYear": "string",
  "setAsDefault": "boolean"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "paymentMethod": {
      "id": "string",
      "cardLast4": "string",
      "cardBrand": "string",
      "expiryMonth": "string",
      "expiryYear": "string",
      "isDefault": "boolean"
    }
  },
  "message": "Payment method updated successfully"
}
```

**Status Codes:**
- `200 OK` - Payment method updated
- `400 Bad Request` - Invalid payment details
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

## API Keys Management

### Get API Keys
**Endpoint:** `GET /api/user/api-keys`

**Point of Use:** API Keys Page (`/app/(user)/api-keys/page.tsx`)

**Current Mock Data:**
```javascript
const mockApiKeys = [
  { 
    id: '1', 
    name: 'Production Key', 
    key: 'ci_prod_xxxxxxxxxxxxxxxxxxxx', 
    created: '2024-01-01', 
    lastUsed: '2024-01-15', 
    status: 'active' 
  },
  { 
    id: '2', 
    name: 'Development Key', 
    key: 'ci_dev_xxxxxxxxxxxxxxxxxxxxx', 
    created: '2024-01-05', 
    lastUsed: '2024-01-14', 
    status: 'active' 
  }
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "apiKeys": [
      {
        "id": "string",
        "name": "string",
        "keyPrefix": "string (first 20 chars)",
        "created": "ISO 8601 timestamp",
        "lastUsed": "ISO 8601 timestamp",
        "status": "active | revoked",
        "usageCount": "number"
      }
    ],
    "rateLimits": {
      "requestsPerMinute": 60,
      "requestsPerDay": 10000,
      "maxConcurrent": 5
    }
  }
}
```

**Status Codes:**
- `200 OK` - API keys retrieved
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - API access not available on current plan
- `500 Internal Server Error` - Server error

---

### Create API Key
**Endpoint:** `POST /api/user/api-keys`

**Point of Use:** API Keys Page - Create key button

**Request:**
```json
{
  "name": "string"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "apiKey": {
      "id": "string",
      "name": "string",
      "key": "string (full key - only shown once)",
      "created": "ISO 8601 timestamp",
      "status": "active"
    }
  },
  "message": "API key created successfully. Save it now - you won't see it again!"
}
```

**Status Codes:**
- `201 Created` - API key created
- `400 Bad Request` - Invalid name
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - API access not available or limit reached
- `500 Internal Server Error` - Server error

---

### Revoke API Key
**Endpoint:** `PATCH /api/user/api-keys/{keyId}/revoke`

**Point of Use:** API Keys Page - Revoke button

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "apiKey": {
      "id": "string",
      "status": "revoked",
      "revokedAt": "ISO 8601 timestamp"
    }
  },
  "message": "API key revoked successfully"
}
```

**Status Codes:**
- `200 OK` - API key revoked
- `401 Unauthorized` - Not authenticated
- `404 Not Found` - API key not found
- `500 Internal Server Error` - Server error

---

### Delete API Key
**Endpoint:** `DELETE /api/user/api-keys/{keyId}`

**Point of Use:** API Keys Page - Delete button

**Expected Response:**
```json
{
  "success": true,
  "message": "API key deleted successfully"
}
```

**Status Codes:**
- `200 OK` - API key deleted
- `401 Unauthorized` - Not authenticated
- `404 Not Found` - API key not found
- `500 Internal Server Error` - Server error

---

## Enterprise APIs

### Get Enterprise Dashboard Stats
**Endpoint:** `GET /api/enterprise/stats`

**Point of Use:** Enterprise Dashboard (`/app/(enterprise)/enterprise/page.tsx`)

**Current Mock Data:**
```javascript
const stats = [
  { label: 'Team Members', value: '12', change: '+2 this month' },
  { label: 'Total Usage', value: '2,450', change: 'credits used' },
  { label: 'Active Roles', value: '4', change: 'custom roles' },
  { label: 'API Requests', value: '15.2K', change: 'this month' }
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "stats": {
      "teamMembers": {
        "total": "number",
        "active": "number",
        "change": "number (change from last period)"
      },
      "usage": {
        "totalCredits": "number",
        "usedCredits": "number",
        "remainingCredits": "number"
      },
      "roles": {
        "total": "number",
        "custom": "number"
      },
      "apiRequests": {
        "thisMonth": "number",
        "lastMonth": "number",
        "change": "number (percentage)"
      }
    }
  }
}
```

**Status Codes:**
- `200 OK` - Stats retrieved
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise user
- `500 Internal Server Error` - Server error

---

### Get Team Members
**Endpoint:** `GET /api/enterprise/team`

**Point of Use:** Enterprise Team Page

**Query Parameters:**
- `page` (number, default: 1)
- `limit` (number, default: 20)
- `role` (string, optional) - Filter by role
- `status` (string, optional) - Filter by status

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "members": [
      {
        "id": "string",
        "userId": "string",
        "fullName": "string",
        "email": "string",
        "avatar": "string (optional)",
        "role": {
          "id": "string",
          "name": "string",
          "permissions": ["string"]
        },
        "status": "active | pending | suspended",
        "creditsUsed": "number",
        "joinedAt": "ISO 8601 timestamp",
        "lastActive": "ISO 8601 timestamp"
      }
    ],
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalMembers": "number"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Team members retrieved
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise admin
- `500 Internal Server Error` - Server error

---

### Invite Team Member
**Endpoint:** `POST /api/enterprise/team/invite`

**Point of Use:** Enterprise Invite Page

**Request:**
```json
{
  "email": "string",
  "roleId": "string",
  "message": "string (optional)"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "invitation": {
      "id": "string",
      "email": "string",
      "roleId": "string",
      "status": "pending",
      "invitedBy": "string (user ID)",
      "invitedAt": "ISO 8601 timestamp",
      "expiresAt": "ISO 8601 timestamp"
    }
  },
  "message": "Invitation sent successfully"
}
```

**Status Codes:**
- `201 Created` - Invitation sent
- `400 Bad Request` - Invalid email or role
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise admin
- `409 Conflict` - User already in workspace
- `500 Internal Server Error` - Server error

---

### Get Roles
**Endpoint:** `GET /api/enterprise/roles`

**Point of Use:** Enterprise Roles Page

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "roles": [
      {
        "id": "string",
        "name": "string",
        "description": "string",
        "isCustom": "boolean",
        "permissions": ["string"],
        "memberCount": "number",
        "createdAt": "ISO 8601 timestamp"
      }
    ]
  }
}
```

**Status Codes:**
- `200 OK` - Roles retrieved
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise user
- `500 Internal Server Error` - Server error

---

### Create Custom Role
**Endpoint:** `POST /api/enterprise/roles`

**Point of Use:** Enterprise Roles Page - Create role

**Request:**
```json
{
  "name": "string",
  "description": "string",
  "permissions": ["string"]
}
```

**Available Permissions:**
```javascript
[
  "generate_images",
  "view_all_creations",
  "delete_creations",
  "manage_team",
  "invite_members",
  "remove_members",
  "manage_roles",
  "view_analytics",
  "manage_billing",
  "manage_api_keys",
  "export_data"
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "role": {
      "id": "string",
      "name": "string",
      "description": "string",
      "isCustom": true,
      "permissions": ["string"],
      "createdAt": "ISO 8601 timestamp"
    }
  },
  "message": "Role created successfully"
}
```

**Status Codes:**
- `201 Created` - Role created
- `400 Bad Request` - Invalid permissions
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise admin
- `500 Internal Server Error` - Server error

---

### Get Audit Logs
**Endpoint:** `GET /api/enterprise/audit`

**Point of Use:** Enterprise Audit Page

**Query Parameters:**
- `page` (number, default: 1)
- `limit` (number, default: 50)
- `userId` (string, optional) - Filter by user
- `action` (string, optional) - Filter by action type
- `startDate` (string, optional) - ISO 8601 date
- `endDate` (string, optional) - ISO 8601 date

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "logs": [
      {
        "id": "string",
        "userId": "string",
        "userName": "string",
        "action": "string",
        "resource": "string",
        "resourceId": "string",
        "details": "object (additional data)",
        "ipAddress": "string",
        "userAgent": "string",
        "timestamp": "ISO 8601 timestamp"
      }
    ],
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalLogs": "number"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Audit logs retrieved
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise admin
- `500 Internal Server Error` - Server error

---

### Set Brand Guidelines
**Endpoint:** `POST /api/enterprise/guidelines`

**Point of Use:** Enterprise Guidelines Page

**Request:**
```json
{
  "brandColors": ["string"],
  "logoUrl": "string (optional)",
  "stylePreferences": ["string"],
  "culturalRegions": ["string"],
  "prohibitedElements": ["string"],
  "defaultPromptPrefix": "string (optional)",
  "defaultPromptSuffix": "string (optional)"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "guidelines": {
      "id": "string",
      "workspaceId": "string",
      "brandColors": ["string"],
      "logoUrl": "string",
      "stylePreferences": ["string"],
      "culturalRegions": ["string"],
      "prohibitedElements": ["string"],
      "defaultPromptPrefix": "string",
      "defaultPromptSuffix": "string",
      "updatedAt": "ISO 8601 timestamp"
    }
  },
  "message": "Guidelines updated successfully"
}
```

**Status Codes:**
- `200 OK` - Guidelines updated
- `400 Bad Request` - Invalid guidelines
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise admin
- `500 Internal Server Error` - Server error

---

## Blog & Content

### Get Blog Posts
**Endpoint:** `GET /api/blog/posts`

**Point of Use:** Blog Page (`/app/blog/page.tsx`)

**Query Parameters:**
- `page` (number, default: 1)
- `limit` (number, default: 10)
- `category` (string, optional) - Filter by category
- `search` (string, optional) - Search in title/content
- `sortBy` (string, default: 'publishedAt') - 'publishedAt' | 'views' | 'title'
- `order` (string, default: 'desc') - 'asc' | 'desc'

**Current Mock Data:**
```javascript
const blogPosts = [
  {
    id: '1',
    slug: 'bogolanfini-mudcloth',
    title: 'Bògòlanfini',
    excerpt: 'Mudcloth is a traditional handwoven fabric dyed with fermented mud...',
    content: '<h2>Introduction</h2><p>Full HTML content...</p>',
    image: '/images/blog-bogolan.png',
    category: 'African Art',
    author: { name: 'Dr. Mike Anthony', avatar: '/images/author.jpg' },
    publishedAt: 'January 15, 2025',
    readingTime: '7 Min',
    views: 50000
  },
  {
    id: '2',
    slug: 'kente-cloth-ghana',
    title: 'Kente Cloth – Ghana',
    excerpt: 'Kente is a vibrant, multicolored fabric...',
    image: '/images/blog-kente.png',
    category: 'Textiles',
    author: { name: 'Sarah Johnson' },
    publishedAt: 'January 12, 2025',
    readingTime: '5 Min',
    views: 32000
  }
  // More posts...
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "posts": [
      {
        "id": "string",
        "slug": "string",
        "title": "string",
        "excerpt": "string",
        "content": "string (HTML)",
        "image": "string (URL)",
        "thumbnail": "string (URL)",
        "category": "string",
        "tags": ["string"],
        "author": {
          "name": "string",
          "avatar": "string (URL)",
          "bio": "string"
        },
        "publishedAt": "ISO 8601 timestamp",
        "updatedAt": "ISO 8601 timestamp",
        "readingTime": "string (e.g., '7 Min')",
        "views": "number",
        "likes": "number"
      }
    ],
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalPosts": "number",
      "hasNext": "boolean",
      "hasPrev": "boolean"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Posts retrieved
- `400 Bad Request` - Invalid parameters
- `500 Internal Server Error` - Server error

---

### Get Single Blog Post
**Endpoint:** `GET /api/blog/posts/{slug}`

**Point of Use:** Blog Post Page (`/app/blog/[slug]/page.tsx`)

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "post": {
      "id": "string",
      "slug": "string",
      "title": "string",
      "excerpt": "string",
      "content": "string (HTML)",
      "image": "string (URL)",
      "category": "string",
      "tags": ["string"],
      "author": {
        "id": "string",
        "name": "string",
        "avatar": "string (URL)",
        "bio": "string",
        "social": {
          "twitter": "string",
          "linkedin": "string"
        }
      },
      "publishedAt": "ISO 8601 timestamp",
      "updatedAt": "ISO 8601 timestamp",
      "readingTime": "string",
      "views": "number",
      "likes": "number",
      "seo": {
        "metaTitle": "string",
        "metaDescription": "string",
        "keywords": ["string"]
      }
    },
    "relatedPosts": [
      {
        "id": "string",
        "slug": "string",
        "title": "string",
        "excerpt": "string",
        "image": "string",
        "publishedAt": "ISO 8601 timestamp"
      }
    ]
  }
}
```

**Status Codes:**
- `200 OK` - Post retrieved
- `404 Not Found` - Post not found
- `500 Internal Server Error` - Server error

**Notes:**
- Should increment view count on each request
- Consider caching for performance

---

### Get Blog Categories
**Endpoint:** `GET /api/blog/categories`

**Point of Use:** Blog page filters

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "categories": [
      {
        "id": "string",
        "name": "string",
        "slug": "string",
        "description": "string",
        "postCount": "number"
      }
    ]
  }
}
```

**Status Codes:**
- `200 OK` - Categories retrieved
- `500 Internal Server Error` - Server error

---

### Subscribe to Newsletter
**Endpoint:** `POST /api/newsletter/subscribe`

**Point of Use:** Blog page banner, Footer

**Request:**
```json
{
  "email": "string"
}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "Successfully subscribed to newsletter"
}
```

**Status Codes:**
- `200 OK` - Subscribed successfully
- `400 Bad Request` - Invalid email
- `409 Conflict` - Email already subscribed
- `500 Internal Server Error` - Server error

---

## FAQ & Help

### Get FAQ Items
**Endpoint:** `GET /api/faq`

**Point of Use:** FAQ Page (`/app/faq/page.tsx`)

**Query Parameters:**
- `category` (string, optional) - Filter by category
- `search` (string, optional) - Search in questions/answers

**Current Mock Data:**
```javascript
const faqItems = [
  {
    id: '1',
    question: 'Can I use illustro for free?',
    answer: 'Yes, totally! The Basic plan is free. You can have unlimited personal files...'
  },
  {
    id: '2',
    question: 'Why should I upgrade to illustro or illustro Pro?',
    answer: 'Upgrading gives you access to more features...'
  },
  {
    id: '3',
    question: 'What file formats will be available?',
    answer: 'We support SVG, EPS, PNG, and JPG formats...'
  },
  {
    id: '4',
    question: 'Can I freely use generated illustrations for commercials?',
    answer: 'Yes! All illustrations generated with illustro can be used for commercial purposes...'
  }
  // More FAQs...
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "faqs": [
      {
        "id": "string",
        "question": "string",
        "answer": "string",
        "category": "string",
        "order": "number",
        "helpful": "number (vote count)"
      }
    ],
    "categories": ["string"]
  }
}
```

**Status Codes:**
- `200 OK` - FAQs retrieved
- `500 Internal Server Error` - Server error

---

### Vote FAQ as Helpful
**Endpoint:** `POST /api/faq/{faqId}/helpful`

**Point of Use:** FAQ page - "Was this helpful?" buttons

**Request:**
```json
{
  "helpful": "boolean"
}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "Thank you for your feedback"
}
```

**Status Codes:**
- `200 OK` - Vote recorded
- `404 Not Found` - FAQ not found
- `500 Internal Server Error` - Server error

---

### Get Help Categories
**Endpoint:** `GET /api/help/categories`

**Point of Use:** Help Page (`/app/help/page.tsx`)

**Current Mock Data:**
```javascript
const helpCategories = [
  { id: '1', title: 'Getting Started', description: 'Getting started by integrating payments', articles: 4 },
  { id: '2', title: 'How to ?', description: 'Getting started by integrating payments', articles: 4 },
  { id: '3', title: 'Payments', description: 'Getting started by integrating payments', articles: 4 },
  { id: '4', title: 'Authentication', description: 'Getting started by integrating payments', articles: 4 },
  { id: '5', title: 'Cultural sensitivity', description: 'Getting started by integrating payments', articles: 4 },
  { id: '6', title: 'Security', description: 'Getting started by integrating payments', articles: 4 }
  // More categories...
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "categories": [
      {
        "id": "string",
        "title": "string",
        "description": "string",
        "icon": "string (icon name or URL)",
        "articleCount": "number",
        "order": "number"
      }
    ]
  }
}
```

**Status Codes:**
- `200 OK` - Categories retrieved
- `500 Internal Server Error` - Server error

---

### Get Help Articles
**Endpoint:** `GET /api/help/articles`

**Point of Use:** Help category pages

**Query Parameters:**
- `categoryId` (string, optional) - Filter by category
- `search` (string, optional) - Search articles
- `page` (number, default: 1)
- `limit` (number, default: 10)

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "articles": [
      {
        "id": "string",
        "title": "string",
        "slug": "string",
        "excerpt": "string",
        "content": "string (Markdown or HTML)",
        "categoryId": "string",
        "category": "string",
        "views": "number",
        "helpful": "number",
        "lastUpdated": "ISO 8601 timestamp"
      }
    ],
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalArticles": "number"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Articles retrieved
- `500 Internal Server Error` - Server error

---

### Submit Support Ticket
**Endpoint:** `POST /api/support/ticket`

**Point of Use:** Help/Contact page

**Request:**
```json
{
  "name": "string",
  "email": "string",
  "subject": "string",
  "category": "string",
  "message": "string",
  "priority": "low | medium | high",
  "attachments": ["string (URLs)"]
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "ticket": {
      "id": "string",
      "ticketNumber": "string (e.g., 'TICKET-001234')",
      "status": "open",
      "createdAt": "ISO 8601 timestamp"
    }
  },
  "message": "Support ticket submitted successfully. We'll get back to you within 24 hours."
}
```

**Status Codes:**
- `201 Created` - Ticket created
- `400 Bad Request` - Missing required fields
- `500 Internal Server Error` - Server error

---

## Company Information

### Get Company Info
**Endpoint:** `GET /api/company/about`

**Point of Use:** Company/About Page (`/app/company/page.tsx`)

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "company": {
      "name": "Craftdash Ltd",
      "tagline": "Culture Illustro",
      "founded": "2024",
      "mission": "string",
      "vision": "string",
      "description": "string",
      "stats": {
        "ethnicGroups": 3000,
        "illustrations": 50000,
        "users": 10000,
        "countries": 54
      }
    }
  }
}
```

**Status Codes:**
- `200 OK` - Info retrieved
- `500 Internal Server Error` - Server error

---

### Get Team Members
**Endpoint:** `GET /api/company/team`

**Point of Use:** Company page - Team section

**Current Mock Data:**
```javascript
const teamMembers = [
  { id: '1', name: 'June Smith', role: 'Project Manager', image: '/images/team-1.png' },
  { id: '2', name: 'Kiss Kington', role: 'Architecture Head', image: '/images/team-2.png' },
  { id: '3', name: 'Paul James', role: 'Company Secretary', image: '/images/team-3.png' }
  // More members...
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "team": [
      {
        "id": "string",
        "name": "string",
        "role": "string",
        "department": "string",
        "bio": "string",
        "image": "string (URL)",
        "social": {
          "linkedin": "string",
          "twitter": "string",
          "github": "string"
        }
      }
    ]
  }
}
```

**Status Codes:**
- `200 OK` - Team retrieved
- `500 Internal Server Error` - Server error

---

### Get Investors
**Endpoint:** `GET /api/company/investors`

**Point of Use:** Company page - Investors section

**Current Mock Data:**
```javascript
const investors = [
  { 
    id: '1', 
    name: 'Julien Bek', 
    role: 'Partner Sequoia', 
    company: 'Sequoia', 
    image: '/images/investor-1.png', 
    logo: '/images/sequoia-logo.svg' 
  }
  // More investors...
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "investors": [
      {
        "id": "string",
        "name": "string",
        "role": "string",
        "company": "string",
        "companyLogo": "string (URL)",
        "image": "string (URL)",
        "bio": "string"
      }
    ]
  }
}
```

**Status Codes:**
- `200 OK` - Investors retrieved
- `500 Internal Server Error` - Server error

---

## User Settings

### Update User Settings
**Endpoint:** `PATCH /api/user/settings`

**Point of Use:** Settings Page (`/app/(user)/settings/page.tsx`)

**Request:**
```json
{
  "notifications": {
    "email": "boolean",
    "marketing": "boolean",
    "updates": "boolean"
  },
  "preferences": {
    "language": "string",
    "timezone": "string",
    "theme": "light | dark | auto"
  }
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "settings": {
      "notifications": {
        "email": "boolean",
        "marketing": "boolean",
        "updates": "boolean"
      },
      "preferences": {
        "language": "string",
        "timezone": "string",
        "theme": "string"
      }
    }
  },
  "message": "Settings updated successfully"
}
```

**Status Codes:**
- `200 OK` - Settings updated
- `401 Unauthorized` - Not authenticated
- `400 Bad Request` - Invalid settings
- `500 Internal Server Error` - Server error

---

### Change Password
**Endpoint:** `POST /api/user/change-password`

**Point of Use:** Settings Page - Change Password section

**Request:**
```json
{
  "currentPassword": "string",
  "newPassword": "string"
}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "Password changed successfully"
}
```

**Status Codes:**
- `200 OK` - Password changed
- `400 Bad Request` - Password too weak or same as current
- `401 Unauthorized` - Current password incorrect
- `500 Internal Server Error` - Server error

---

### Upload Avatar
**Endpoint:** `POST /api/user/avatar`

**Point of Use:** Settings Page - Upload photo

**Request:**
- Multipart form data with image file

**Form Data:**
```
file: (binary)
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "avatar": {
      "url": "string (CDN URL)",
      "thumbnailUrl": "string (CDN URL)"
    }
  },
  "message": "Avatar updated successfully"
}
```

**Status Codes:**
- `200 OK` - Avatar uploaded
- `400 Bad Request` - Invalid file format or size (max 2MB)
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

**Supported Formats:**
- JPEG
- PNG
- GIF
- WebP

**Max File Size:** 2MB

---

### Delete Account
**Endpoint:** `DELETE /api/user/account`

**Point of Use:** Settings Page - Danger Zone

**Request:**
```json
{
  "password": "string (confirmation)",
  "reason": "string (optional)",
  "feedback": "string (optional)"
}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "Account deleted successfully. We're sorry to see you go."
}
```

**Status Codes:**
- `200 OK` - Account deleted
- `401 Unauthorized` - Invalid password
- `500 Internal Server Error` - Server error

**Notes:**
- Should send confirmation email
- Consider soft delete with grace period (30 days)
- Should delete all user data (GDPR compliance)

---

## Collections & Favorites (MISSING - Need to Add)

### Create Collection
**Endpoint:** `POST /api/collections`

**Point of Use:** Creations page - Save to collection button

**Request:**
```json
{
  "name": "string",
  "description": "string (optional)",
  "isPublic": "boolean"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "collection": {
      "id": "string",
      "name": "string",
      "description": "string",
      "isPublic": "boolean",
      "itemCount": 0,
      "createdAt": "ISO 8601 timestamp"
    }
  },
  "message": "Collection created successfully"
}
```

**Status Codes:**
- `201 Created` - Collection created
- `400 Bad Request` - Invalid name
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

### Add Creation to Collection
**Endpoint:** `POST /api/collections/{collectionId}/items`

**Point of Use:** Creations page - Save to collection

**Request:**
```json
{
  "creationId": "string"
}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "Creation added to collection"
}
```

**Status Codes:**
- `200 OK` - Added to collection
- `400 Bad Request` - Creation already in collection
- `401 Unauthorized` - Not authenticated
- `404 Not Found` - Collection or creation not found
- `500 Internal Server Error` - Server error

---

### Get User Collections
**Endpoint:** `GET /api/collections`

**Point of Use:** Collections page (if implemented)

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "collections": [
      {
        "id": "string",
        "name": "string",
        "description": "string",
        "isPublic": "boolean",
        "itemCount": "number",
        "thumbnail": "string (URL of first item)",
        "createdAt": "ISO 8601 timestamp",
        "updatedAt": "ISO 8601 timestamp"
      }
    ]
  }
}
```

**Status Codes:**
- `200 OK` - Collections retrieved
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

## Notifications

### Get Notifications
**Endpoint:** `GET /api/notifications`

**Point of Use:** Notification Dropdown (`/components/NotificationDropdown.tsx`)

**Query Parameters:**
- `page` (number, default: 1)
- `limit` (number, default: 10)
- `unreadOnly` (boolean, default: false)

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "notifications": [
      {
        "id": "string",
        "type": "generation_complete | credit_low | team_invite | payment_success | payment_failed",
        "title": "string",
        "message": "string",
        "data": "object (additional data)",
        "read": "boolean",
        "createdAt": "ISO 8601 timestamp"
      }
    ],
    "unreadCount": "number",
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalNotifications": "number"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Notifications retrieved
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

### Mark Notification as Read
**Endpoint:** `PATCH /api/notifications/{notificationId}/read`

**Point of Use:** Notification Dropdown

**Expected Response:**
```json
{
  "success": true,
  "message": "Notification marked as read"
}
```

**Status Codes:**
- `200 OK` - Marked as read
- `401 Unauthorized` - Not authenticated
- `404 Not Found` - Notification not found
- `500 Internal Server Error` - Server error

---

### Mark All Notifications as Read
**Endpoint:** `POST /api/notifications/read-all`

**Point of Use:** Notification Dropdown - Mark all as read

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "markedCount": "number"
  },
  "message": "All notifications marked as read"
}
```

**Status Codes:**
- `200 OK` - All marked as read
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

### Delete/Remove Notification
**Endpoint:** `DELETE /api/notifications/{notificationId}`

**Point of Use:** Notification Dropdown - X button on each notification

**Expected Response:**
```json
{
  "success": true,
  "message": "Notification removed"
}
```

**Status Codes:**
- `200 OK` - Notification removed
- `401 Unauthorized` - Not authenticated
- `404 Not Found` - Notification not found
- `500 Internal Server Error` - Server error

---

### Get All Notifications Page
**Endpoint:** `GET /api/notifications/all`

**Point of Use:** Notifications page (`/notifications`) - linked from dropdown footer

**Query Parameters:**
- `page` (number, default: 1)
- `limit` (number, default: 20)
- `type` (string, optional) - Filter by type
- `read` (boolean, optional) - Filter by read status

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "notifications": [
      {
        "id": "string",
        "type": "generation_complete | credit_low | team_invite | payment_success | payment_failed",
        "title": "string",
        "message": "string",
        "data": "object",
        "read": "boolean",
        "createdAt": "ISO 8601 timestamp",
        "link": "string (optional)"
      }
    ],
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalNotifications": "number"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Notifications retrieved
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

## Additional Missing Endpoints

### Email Verification (Post-Signup)
**Endpoint:** `POST /api/auth/verify-email`

**Point of Use:** Email link after signup (different from password reset OTP)

**Request:**
```json
{
  "token": "string (from email link)"
}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "Email verified successfully. You can now login.",
  "data": {
    "emailVerified": true
  }
}
```

**Status Codes:**
- `200 OK` - Email verified
- `400 Bad Request` - Invalid token
- `410 Gone` - Token expired
- `500 Internal Server Error` - Server error

---

### Resend Verification Email
**Endpoint:** `POST /api/auth/resend-verification`

**Point of Use:** Login page / Signup flow

**Request:**
```json
{
  "email": "string"
}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "Verification email sent"
}
```

**Status Codes:**
- `200 OK` - Email sent
- `400 Bad Request` - Email already verified
- `404 Not Found` - Email not found
- `429 Too Many Requests` - Rate limit exceeded
- `500 Internal Server Error` - Server error

---

### Get Enterprise Recent Activity
**Endpoint:** `GET /api/enterprise/activity/recent`

**Point of Use:** Enterprise Dashboard (`/app/(enterprise)/enterprise/page.tsx`)

**Query Parameters:**
- `limit` (number, default: 5) - Number of recent activities

**Current Mock Data:**
```javascript
const recentActivity = [
  { user: 'John Smith', action: 'Generated 5 images', time: '2 hours ago' },
  { user: 'Sarah Johnson', action: 'Joined the workspace', time: '5 hours ago' },
  { user: 'Mike Wilson', action: 'Updated team guidelines', time: '1 day ago' }
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "activities": [
      {
        "id": "string",
        "userId": "string",
        "userName": "string",
        "action": "string",
        "actionType": "generation | join | settings | invite | role_change",
        "details": "string",
        "timestamp": "ISO 8601 timestamp",
        "relativeTime": "string (e.g., '2 hours ago')"
      }
    ]
  }
}
```

**Status Codes:**
- `200 OK` - Activities retrieved
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise user
- `500 Internal Server Error` - Server error

---

### Get Enterprise Weekly Usage
**Endpoint:** `GET /api/enterprise/usage/weekly`

**Point of Use:** Enterprise Dashboard - Weekly usage chart

**Current Mock Data:**
```javascript
const usageData = [
  { day: 'Mon', value: 120 },
  { day: 'Tue', value: 180 },
  { day: 'Wed', value: 250 },
  { day: 'Thu', value: 190 },
  { day: 'Fri', value: 320 },
  { day: 'Sat', value: 280 },
  { day: 'Sun', value: 150 }
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "weeklyUsage": [
      {
        "day": "string (Mon, Tue, etc.)",
        "date": "ISO 8601 date",
        "credits": "number",
        "generations": "number"
      }
    ],
    "total": {
      "credits": "number",
      "generations": "number"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Usage data retrieved
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise user
- `500 Internal Server Error` - Server error

---

### Get Enterprise Member Usage Stats
**Endpoint:** `GET /api/enterprise/members/usage`

**Point of Use:** Enterprise Dashboard - Top users section

**Query Parameters:**
- `limit` (number, default: 5) - Top N users

**Current Mock Data:**
```javascript
const memberUsage = [
  { name: 'John Smith', role: 'Designer', credits: 450, percentage: 18 },
  { name: 'Emily Davis', role: 'Designer', credits: 380, percentage: 15 },
  { name: 'Sarah Johnson', role: 'Marketing', credits: 320, percentage: 13 }
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "topUsers": [
      {
        "userId": "string",
        "name": "string",
        "role": "string",
        "creditsUsed": "number",
        "percentage": "number (of total team usage)",
        "generationCount": "number"
      }
    ],
    "totalCreditsUsed": "number"
  }
}
```

**Status Codes:**
- `200 OK` - Member usage retrieved
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise admin
- `500 Internal Server Error` - Server error

---

### Remove Team Member
**Endpoint:** `DELETE /api/enterprise/team/{memberId}`

**Point of Use:** Enterprise Team page

**Request:**
```json
{
  "reason": "string (optional)"
}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "Team member removed successfully"
}
```

**Status Codes:**
- `200 OK` - Member removed
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise admin or trying to remove yourself
- `404 Not Found` - Member not found
- `500 Internal Server Error` - Server error

**Notes:**
- Cannot remove yourself (owner)
- Should send notification email to removed member
- Member's access is immediately revoked

---

### Update Team Member Role
**Endpoint:** `PATCH /api/enterprise/team/{memberId}/role`

**Point of Use:** Enterprise Team page - Change role dropdown

**Request:**
```json
{
  "roleId": "string"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "member": {
      "id": "string",
      "userId": "string",
      "roleId": "string",
      "roleName": "string",
      "updatedAt": "ISO 8601 timestamp"
    }
  },
  "message": "Role updated successfully"
}
```

**Status Codes:**
- `200 OK` - Role updated
- `400 Bad Request` - Invalid role
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise admin
- `404 Not Found` - Member or role not found
- `500 Internal Server Error` - Server error

---

### Update Role Permissions
**Endpoint:** `PATCH /api/enterprise/roles/{roleId}`

**Point of Use:** Enterprise Roles page - Edit role

**Request:**
```json
{
  "name": "string (optional)",
  "description": "string (optional)",
  "permissions": ["string"]
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "role": {
      "id": "string",
      "name": "string",
      "description": "string",
      "permissions": ["string"],
      "updatedAt": "ISO 8601 timestamp"
    }
  },
  "message": "Role updated successfully"
}
```

**Status Codes:**
- `200 OK` - Role updated
- `400 Bad Request` - Invalid permissions or cannot modify default role
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise admin
- `404 Not Found` - Role not found
- `500 Internal Server Error` - Server error

**Notes:**
- Cannot modify default system roles (Admin, Member, Viewer)
- Only custom roles can be edited

---

### Delete Custom Role
**Endpoint:** `DELETE /api/enterprise/roles/{roleId}`

**Point of Use:** Enterprise Roles page - Delete role

**Expected Response:**
```json
{
  "success": true,
  "message": "Role deleted successfully"
}
```

**Status Codes:**
- `200 OK` - Role deleted
- `400 Bad Request` - Cannot delete role with active members or default role
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise admin
- `404 Not Found` - Role not found
- `500 Internal Server Error` - Server error

**Notes:**
- Cannot delete if members are assigned to this role
- Cannot delete default system roles
- Must reassign members to different role first

---

### Cancel Subscription
**Endpoint:** `POST /api/billing/subscription/cancel`

**Point of Use:** Billing page

**Request:**
```json
{
  "cancelAtPeriodEnd": "boolean (true = cancel at end, false = cancel immediately)",
  "reason": "string (optional)",
  "feedback": "string (optional)"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "subscription": {
      "id": "string",
      "status": "active",
      "cancelAtPeriodEnd": true,
      "currentPeriodEnd": "ISO 8601 timestamp"
    }
  },
  "message": "Subscription will be canceled on [date]"
}
```

**Status Codes:**
- `200 OK` - Subscription canceled
- `401 Unauthorized` - Not authenticated
- `404 Not Found` - No active subscription
- `500 Internal Server Error` - Server error

---

### Reactivate Subscription
**Endpoint:** `POST /api/billing/subscription/reactivate`

**Point of Use:** Billing page - Undo cancel

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "subscription": {
      "id": "string",
      "status": "active",
      "cancelAtPeriodEnd": false,
      "currentPeriodEnd": "ISO 8601 timestamp"
    }
  },
  "message": "Subscription reactivated successfully"
}
```

**Status Codes:**
- `200 OK` - Subscription reactivated
- `400 Bad Request` - Subscription not scheduled for cancellation
- `401 Unauthorized` - Not authenticated
- `404 Not Found` - No subscription found
- `500 Internal Server Error` - Server error

---

### Get Current Subscription
**Endpoint:** `GET /api/billing/subscription`

**Point of Use:** Billing page, Enterprise billing page

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "subscription": {
      "id": "string",
      "planId": "string",
      "planName": "string",
      "status": "active | past_due | canceled | trialing",
      "currentPeriodStart": "ISO 8601 timestamp",
      "currentPeriodEnd": "ISO 8601 timestamp",
      "cancelAtPeriodEnd": "boolean",
      "trialEnd": "ISO 8601 timestamp (if trialing)",
      "priceAmount": "number",
      "priceCurrency": "NGN | USD",
      "interval": "month | year"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Subscription retrieved
- `401 Unauthorized` - Not authenticated
- `404 Not Found` - No active subscription
- `500 Internal Server Error` - Server error

---

### Get Payment Methods
**Endpoint:** `GET /api/billing/payment-methods`

**Point of Use:** Billing page, Enterprise billing page

**Current Mock Data:**
```javascript
const paymentMethods = [
  { id: '1', type: 'card', brand: 'Visa', last4: '4242', expiry: '12/25', isDefault: true },
  { id: '2', type: 'card', brand: 'Mastercard', last4: '8888', expiry: '06/26', isDefault: false }
]
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "paymentMethods": [
      {
        "id": "string",
        "type": "card",
        "brand": "visa | mastercard | verve",
        "last4": "string",
        "expiryMonth": "string",
        "expiryYear": "string",
        "isDefault": "boolean",
        "createdAt": "ISO 8601 timestamp"
      }
    ]
  }
}
```

**Status Codes:**
- `200 OK` - Payment methods retrieved
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

### Set Default Payment Method
**Endpoint:** `PATCH /api/billing/payment-methods/{methodId}/default`

**Point of Use:** Billing page - Set as default

**Expected Response:**
```json
{
  "success": true,
  "message": "Default payment method updated"
}
```

**Status Codes:**
- `200 OK` - Default updated
- `401 Unauthorized` - Not authenticated
- `404 Not Found` - Payment method not found
- `500 Internal Server Error` - Server error

---

### Delete Payment Method
**Endpoint:** `DELETE /api/billing/payment-methods/{methodId}`

**Point of Use:** Billing page - Remove payment method

**Expected Response:**
```json
{
  "success": true,
  "message": "Payment method removed"
}
```

**Status Codes:**
- `200 OK` - Payment method removed
- `400 Bad Request` - Cannot remove default payment method with active subscription
- `401 Unauthorized` - Not authenticated
- `404 Not Found` - Payment method not found
- `500 Internal Server Error` - Server error

---

### Search Creations
**Endpoint:** `GET /api/creations/search`

**Point of Use:** Creations page - Search box

**Query Parameters:**
- `q` (string, required) - Search query
- `page` (number, default: 1)
- `limit` (number, default: 20)

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "creations": [
      {
        "id": "string",
        "title": "string",
        "prompt": "string",
        "imageUrl": "string",
        "thumbnailUrl": "string",
        "style": "string",
        "createdAt": "ISO 8601 timestamp"
      }
    ],
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalResults": "number"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Search results retrieved
- `400 Bad Request` - Missing or invalid query
- `401 Unauthorized` - Not authenticated
- `500 Internal Server Error` - Server error

---

### Get Guidelines
**Endpoint:** `GET /api/enterprise/guidelines`

**Point of Use:** Enterprise Guidelines page

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "guidelines": {
      "id": "string",
      "workspaceId": "string",
      "brandColors": ["string"],
      "logoUrl": "string",
      "stylePreferences": ["string"],
      "culturalRegions": ["string"],
      "prohibitedElements": ["string"],
      "defaultPromptPrefix": "string",
      "defaultPromptSuffix": "string",
      "createdAt": "ISO 8601 timestamp",
      "updatedAt": "ISO 8601 timestamp"
    }
  }
}
```

**Status Codes:**
- `200 OK` - Guidelines retrieved
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - Not an enterprise user
- `404 Not Found` - No guidelines set
- `500 Internal Server Error` - Server error

---

## Error Response Format

All API endpoints follow a consistent error response format:

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {} // Optional additional error details
  }
}
```

### Common Error Codes:
- `INVALID_CREDENTIALS` - Authentication failed
- `TOKEN_EXPIRED` - JWT token has expired
- `UNAUTHORIZED` - Not authenticated
- `FORBIDDEN` - Insufficient permissions
- `NOT_FOUND` - Resource not found
- `VALIDATION_ERROR` - Request validation failed
- `RATE_LIMIT_EXCEEDED` - Too many requests
- `SERVER_ERROR` - Internal server error

---

## Authentication

All authenticated endpoints require a JWT token in the Authorization header:

```
Authorization: Bearer <token>
```

Tokens should be obtained from the login endpoint and stored securely (localStorage or httpOnly cookies).

---

## Rate Limiting

API endpoints are rate-limited to prevent abuse:

- **Authentication endpoints:** 5 requests per minute
- **Read endpoints (GET):** 100 requests per minute
- **Write endpoints (POST/PATCH/DELETE):** 30 requests per minute

Rate limit headers are included in all responses:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1645123456
```

---

## Pagination

Endpoints that return lists support pagination with the following parameters:

**Request:**
- `page` (number, default: 1)
- `limit` (number, default: 10, max: 100)

**Response includes:**
```json
{
  "pagination": {
    "currentPage": 1,
    "totalPages": 10,
    "totalItems": 100,
    "hasNext": true,
    "hasPrev": false
  }
}
```

---

## Notes for Backend Implementation

1. **Security:**
   - Implement proper JWT token validation
   - Use bcrypt or argon2 for password hashing
   - Implement CSRF protection
   - Rate limit all endpoints
   - Validate and sanitize all inputs

2. **Database Considerations:**
   - Index frequently queried fields (email, status, createdAt)
   - Use transactions for bulk operations
   - Implement soft deletes for audit trail

3. **Email System:**
   - Use a transactional email service (SendGrid, AWS SES, Mailgun)
   - Implement email queue for reliability
   - Track email delivery status
   - Support template variables

4. **File Storage:**
   - Use cloud storage (AWS S3, Cloudinary) for images
   - Implement CDN for image delivery
   - Generate signed URLs for temporary access
   - Implement image optimization

5. **Monitoring:**
   - Log all moderation actions
   - Track API performance metrics
   - Implement error tracking (Sentry, Rollbar)
   - Set up alerts for anomalies

---

**End of Admin/Moderator API Documentation**
