# culture-illustro-API-requirments
Loose guide on operable API for frontend according to Figma designs
**Version:** 1.0  
**Last Updated:** February 16, 2026

## Table of Contents
## Table of Contents
1. [Authentication](#authentication)
2. [Image Generation](#image-generation)
3. [User Profile & Credits](#user-profile--credits)
4. [Subscription & Billing](#subscription--billing)
5. [API Keys Management](#api-keys-management)
6. [Enterprise APIs](#enterprise-apis)
7. [Blog & Content](#blog--content)
8. [FAQ & Help](#faq--help)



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
