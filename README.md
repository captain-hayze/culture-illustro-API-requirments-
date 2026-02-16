# Culture Illustro API Flow Guide
**Version:** 1.0  
**Last Updated:** February 16, 2026

This guide shows you the ACTUAL order of API calls as a user navigates through the app, with all the mock data currently used in the frontend.

---

## 🚀 App Startup Flow

### 1. First Request: Check Authentication

**Endpoint:** `GET /api/auth/verify`

**When:** App loads, before showing any content

**Headers:**
```
Authorization: Bearer <token from localStorage>
```

**What Happens:**
- If token exists → Validate it
- If valid → Show dashboard
- If invalid/missing → Show login page

**Response (Valid Token):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "string",
      "email": "string",
      "fullName": "string",
      "avatar": "string (optional)",
      "role": "user | enterprise"
    }
  }
}
```

**Response (Invalid Token):**
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Invalid or expired token"
  }
}
```

---

## 🔐 Login/Signup Flow

### Option A: User Signs Up

**Endpoint:** `POST /api/auth/signup`

**Point of Use:** `/app/(auth)/signup/page.tsx`

**Request:**
```json
{
  "email": "string",
  "fullName": "string",
  "password": "string",
  "dateOfBirth": "YYYY-MM-DD"
}
```

**Current Mock Validation:**
```javascript
// In the app right now:
// - Email must be valid format
// - Password must be min 6 characters
// - fullName required
// - Sets pendingEmail for OTP verification
```

**Response:**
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

**Then:** User gets verification email, clicks link → `POST /api/auth/verify-email`

---

### Option B: User Logs In

**Endpoint:** `POST /api/auth/login`

**Point of Use:** `/app/(auth)/login/page.tsx`

**Request:**
```json
{
  "email": "string",
  "password": "string"
}
```

**Current Mock Behavior:**
```javascript
// Mock creates user from any email + password combo:
const mockUser = {
  id: '1',
  email: email,
  fullName: email.split('@')[0],
  role: email.includes('enterprise') ? 'enterprise' : 'user'
}
// Role is determined by email:
// - If email contains 'enterprise' → role = 'enterprise'
// - Otherwise → role = 'user'
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "string",
      "email": "string",
      "fullName": "string",
      "avatar": "string (optional)",
      "role": "user | enterprise",
      "workspace": {
        "id": "string",
        "name": "string",
        "role": "string"
      }
    },
    "token": "string (JWT)",
    "expiresAt": "ISO 8601 timestamp"
  }
}
```

**Then:** Store token in localStorage → Redirect to dashboard

---

### Option C: Continue as Guest

**Endpoint:** `POST /api/auth/login/guest`

**Point of Use:** `/app/(auth)/login/page.tsx` - "Continue as Guest" button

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

**Response:**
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

**Limitations for Guest Users:**
- Can only generate 3 images
- Cannot save creations
- Cannot access API keys
- No billing/subscription access

---

## 📊 Dashboard Loading (After Login)

### 2. Load User Profile & Stats

**Endpoint:** `GET /api/user/profile`

**Point of Use:** `/app/(user)/dashboard/page.tsx` - Loads immediately after login

**Headers:**
```
Authorization: Bearer <token>
```

**Current Mock Data Displayed:**
```javascript
const stats = [
  { label: 'Total Creations', value: '24' },
  { label: 'Credits Used', value: '156' },
  { label: 'Credits Remaining', value: '344' },
  { label: 'Days Active', value: '12' }
]
```

**Response:**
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
        "used": 156,
        "total": 500,
        "remaining": 344,
        "resetsAt": "ISO 8601 timestamp"
      },
      "stats": {
        "totalCreations": 24,
        "daysActive": 12,
        "totalCreditsUsed": 156
      }
    }
  }
}
```

---

### 3. Load Notifications

**Endpoint:** `GET /api/notifications`

**Point of Use:** Notification dropdown in header (loads on every page)

**Query Parameters:**
```
?limit=10&unreadOnly=false
```

**Current Mock Data:**
```javascript
const mockNotifications = [
  {
    id: '1',
    type: 'success',
    title: 'Generation Complete',
    message: 'Your "Yoruba Festival Scene" illustration is ready',
    read: false,
    createdAt: new Date(Date.now() - 1000 * 60 * 5), // 5 min ago
    link: '/creations'
  },
  {
    id: '2',
    type: 'info',
    title: 'Credits Added',
    message: 'Your monthly credits have been refreshed. 500 credits added.',
    read: false,
    createdAt: new Date(Date.now() - 1000 * 60 * 60 * 2) // 2 hours ago
  },
  {
    id: '3',
    type: 'warning',
    title: 'Low Credits Warning',
    message: 'You have 50 credits remaining. Consider upgrading your plan.',
    read: true,
    createdAt: new Date(Date.now() - 1000 * 60 * 60 * 24), // 1 day ago
    link: '/billing'
  }
]
```

**Response:**
```json
{
  "success": true,
  "data": {
    "notifications": [
      {
        "id": "string",
        "type": "info | success | warning | alert",
        "title": "string",
        "message": "string",
        "read": "boolean",
        "createdAt": "ISO 8601 timestamp",
        "link": "string (optional)"
      }
    ],
    "unreadCount": 2
  }
}
```

---

## 🎨 Image Generation Flow

### 4. User Clicks "Generate" Page

**Endpoint:** `POST /api/generate`

**Point of Use:** `/app/(user)/generate/page.tsx` - After user fills form and clicks "Generate"

**Request:**
```json
{
  "prompt": "A majestic Yoruba king in traditional attire with gold crown",
  "negativePrompt": "blurry, low quality, distorted",
  "style": "traditional",
  "region": "west",
  "aspectRatio": "1:1",
  "seed": 42156789,
  "steps": 50,
  "guidance": 7.5
}
```

**Current Mock Behavior:**
```javascript
// Simulates 3 second generation time
// Returns placeholder image from /images/
```

**Response:**
```json
{
  "success": true,
  "data": {
    "generation": {
      "id": "gen_abc123",
      "userId": "user_123",
      "prompt": "A majestic Yoruba king in traditional attire with gold crown",
      "negativePrompt": "blurry, low quality, distorted",
      "style": "traditional",
      "region": "west",
      "aspectRatio": "1:1",
      "seed": 42156789,
      "steps": 50,
      "guidance": 7.5,
      "imageUrl": "https://cdn.example.com/images/gen_abc123.png",
      "thumbnailUrl": "https://cdn.example.com/images/gen_abc123_thumb.png",
      "status": "completed",
      "dimensions": "1024x1024",
      "creditsUsed": 1,
      "createdAt": "2025-02-16T10:30:00Z",
      "completedAt": "2025-02-16T10:30:03Z"
    }
  }
}
```

**Available Options:**
- **Styles:** traditional, modern, minimalist, detailed, watercolor, digital
- **Regions:** west, east, north, south, central
- **Aspect Ratios:** 1:1, 4:3, 3:4, 16:9

---

### 5. Poll Generation Status (If Needed)

**Endpoint:** `GET /api/generate/{generationId}`

**Point of Use:** During generation - polls every 2 seconds

**Response (Processing):**
```json
{
  "success": true,
  "data": {
    "generation": {
      "id": "gen_abc123",
      "status": "processing",
      "progress": 45,
      "estimatedTimeRemaining": 30
    }
  }
}
```

**Response (Completed):**
```json
{
  "success": true,
  "data": {
    "generation": {
      "id": "gen_abc123",
      "status": "completed",
      "progress": 100,
      "imageUrl": "https://cdn.example.com/images/gen_abc123.png",
      "estimatedTimeRemaining": 0
    }
  }
}
```

---

## 🖼️ Viewing Creations

### 6. Load Creations Page

**Endpoint:** `GET /api/creations`

**Point of Use:** `/app/(user)/creations/page.tsx`

**Query Parameters:**
```
?page=1&limit=20&sortBy=createdAt&order=desc
```

**Current Mock Data:**
```javascript
const mockCreations = [
  { 
    id: 1, 
    title: 'Yoruba King', 
    style: 'Traditional', 
    region: 'West Africa', 
    date: '2024-01-15', 
    prompt: 'A majestic Yoruba king in traditional attire with gold crown and coral beads', 
    negativePrompt: 'blurry, low quality', 
    seed: 42156789, 
    steps: 50, 
    guidance: 7.5, 
    dimensions: '1024x1024', 
    image: '/images/card-1.png' 
  },
  { 
    id: 2, 
    title: 'Maasai Warrior', 
    style: 'Traditional', 
    region: 'East Africa', 
    date: '2024-01-14', 
    prompt: 'A proud Maasai warrior in red shuka with traditional beadwork', 
    negativePrompt: 'blurry, modern clothing', 
    seed: 98765432, 
    steps: 50, 
    guidance: 7.5, 
    dimensions: '1024x1024', 
    image: '/images/card-2.png' 
  },
  { 
    id: 3, 
    title: 'Egyptian Queen', 
    style: 'Detailed', 
    region: 'North Africa', 
    date: '2024-01-13', 
    prompt: 'Ancient Egyptian queen with golden headdress and hieroglyphic background', 
    negativePrompt: 'blurry, low quality, modern', 
    seed: 11223344, 
    steps: 50, 
    guidance: 8.0, 
    dimensions: '1024x1024', 
    image: '/images/card-3.png' 
  },
  { 
    id: 4, 
    title: 'Zulu Shield', 
    style: 'Minimalist', 
    region: 'South Africa', 
    date: '2024-01-12', 
    prompt: 'Traditional Zulu war shield with geometric patterns in black and white', 
    negativePrompt: 'blurry, colors, complex', 
    seed: 55667788, 
    steps: 40, 
    guidance: 7.0, 
    dimensions: '768x1024', 
    image: '/images/card-4.png' 
  },
  { 
    id: 5, 
    title: 'Ashanti Gold', 
    style: 'Detailed', 
    region: 'West Africa', 
    date: '2024-01-11', 
    prompt: 'Ashanti gold weight symbol with intricate details and cultural significance', 
    negativePrompt: 'blurry, silver, simple', 
    seed: 99887766, 
    steps: 60, 
    guidance: 8.5, 
    dimensions: '1024x1024', 
    image: '/images/card-5.png' 
  },
  { 
    id: 6, 
    title: 'Berber Pattern', 
    style: 'Traditional', 
    region: 'North Africa', 
    date: '2024-01-10', 
    prompt: 'Traditional Berber carpet pattern with geometric symbols and earth tones', 
    negativePrompt: 'blurry, modern, bright colors', 
    seed: 44556677, 
    steps: 50, 
    guidance: 7.5, 
    dimensions: '1024x768', 
    image: '/images/card-6.png' 
  },
  { 
    id: 7, 
    title: 'Kente Cloth', 
    style: 'Traditional', 
    region: 'West Africa', 
    date: '2024-01-09', 
    prompt: 'Vibrant Ghanaian kente cloth with traditional color symbolism', 
    negativePrompt: 'blurry, plain, monochrome', 
    seed: 22334455, 
    steps: 50, 
    guidance: 7.5, 
    dimensions: '1024x1024', 
    image: '/images/card-7.png' 
  },
  { 
    id: 8, 
    title: 'Nubian Princess', 
    style: 'Detailed', 
    region: 'North Africa', 
    date: '2024-01-08', 
    prompt: 'Nubian princess with traditional jewelry and headwrap in warm desert tones', 
    negativePrompt: 'blurry, modern, cold colors', 
    seed: 66778899, 
    steps: 55, 
    guidance: 8.0, 
    dimensions: '1024x1024', 
    image: '/images/card-8.png' 
  }
]
```

**Response:**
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
      "currentPage": 1,
      "totalPages": 5,
      "totalCreations": 8,
      "hasNext": true,
      "hasPrev": false
    }
  }
}
```

---

### 7. Download Creation

**Endpoint:** `GET /api/creations/{creationId}/download?format=png`

**Point of Use:** Creations page - Download button

**Query Parameters:**
- `format`: png, jpg, svg, webp

**Response:**
- Returns image file directly

**Headers:**
```
Content-Type: image/png
Content-Disposition: attachment; filename="yoruba-king.png"
```

---

### 8. Delete Creation

**Endpoint:** `DELETE /api/creations/{creationId}`

**Point of Use:** Creations page - Delete button

**Response:**
```json
{
  "success": true,
  "message": "Creation deleted successfully"
}
```

---

### 9. Search Creations

**Endpoint:** `GET /api/creations/search?q=yoruba`

**Point of Use:** Creations page - Search box

**Response:**
```json
{
  "success": true,
  "data": {
    "creations": [
      {
        "id": "1",
        "title": "Yoruba King",
        "prompt": "A majestic Yoruba king...",
        "imageUrl": "...",
        "style": "Traditional",
        "createdAt": "2024-01-15T10:30:00Z"
      }
    ],
    "pagination": {
      "currentPage": 1,
      "totalPages": 1,
      "totalResults": 1
    }
  }
}
```

---

## 💳 Billing & Subscription Flow

### 10. View Billing Plans

**Endpoint:** `GET /api/billing/plans`

**Point of Use:** `/app/(user)/billing/page.tsx`

**Current Mock Data:**
```javascript
const plans = [
  {
    id: 'free',
    name: 'Free',
    price: 0,
    priceNGN: 0,
    credits: 10,
    features: [
      '10 credits/month',
      'Standard quality',
      'Community support',
      'Basic styles'
    ]
  },
  {
    id: 'pro',
    name: 'Pro',
    price: 19,
    priceNGN: 15000,
    credits: 100,
    features: [
      '100 credits/month',
      'HD quality',
      'Priority support',
      'All styles',
      'API access'
    ]
  },
  {
    id: 'enterprise',
    name: 'Enterprise',
    price: 99,
    priceNGN: 80000,
    credits: 1000,
    features: [
      '1000 credits/month',
      '4K quality',
      '24/7 support',
      'Custom styles',
      'Full API access',
      'Team management'
    ]
  }
]
```

**Response:**
```json
{
  "success": true,
  "data": {
    "plans": [
      {
        "id": "string",
        "name": "string",
        "priceUSD": 19,
        "priceNGN": 15000,
        "interval": "month",
        "creditsPerMonth": 100,
        "features": ["string"],
        "recommended": false
      }
    ]
  }
}
```

---

### 11. Get Current Subscription

**Endpoint:** `GET /api/billing/subscription`

**Point of Use:** Billing page - Shows current plan status

**Response:**
```json
{
  "success": true,
  "data": {
    "subscription": {
      "id": "sub_123",
      "planId": "pro",
      "planName": "Pro",
      "status": "active",
      "currentPeriodStart": "2025-01-13T00:00:00Z",
      "currentPeriodEnd": "2025-02-13T00:00:00Z",
      "cancelAtPeriodEnd": false,
      "priceAmount": 15000,
      "priceCurrency": "NGN",
      "interval": "month"
    }
  }
}
```

---

### 12. Subscribe to Plan

**Endpoint:** `POST /api/billing/subscribe`

**Point of Use:** Billing page - "Upgrade" button

**Request:**
```json
{
  "planId": "pro",
  "paymentMethodId": "pm_1234567890abcdef",
  "interval": "month"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "subscription": {
      "id": "sub_123",
      "planId": "pro",
      "status": "active",
      "currentPeriodStart": "2025-02-16T10:30:00Z",
      "currentPeriodEnd": "2025-03-16T10:30:00Z",
      "cancelAtPeriodEnd": false
    },
    "invoice": {
      "id": "inv_123",
      "amount": 15000,
      "currency": "NGN",
      "status": "paid",
      "pdfUrl": "https://cdn.example.com/invoices/inv_123.pdf"
    }
  },
  "message": "Subscription activated successfully"
}
```

---

### 13. Get Payment History

**Endpoint:** `GET /api/billing/payments`

**Point of Use:** Billing page - "Payments" tab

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
  },
  { 
    id: 'PAY-003', 
    date: '2023-11-13', 
    description: 'Pro Plan - Monthly', 
    amount: 15000, 
    status: 'successful', 
    reference: 'ci_pay_ghi789rst' 
  }
]
```

**Response:**
```json
{
  "success": true,
  "data": {
    "payments": [
      {
        "id": "PAY-001",
        "date": "2024-01-13T00:00:00Z",
        "description": "Pro Plan - Monthly",
        "amount": 15000,
        "currency": "NGN",
        "status": "successful",
        "reference": "ci_pay_abc123xyz",
        "invoiceUrl": "https://cdn.example.com/invoices/inv_123.pdf"
      }
    ],
    "pagination": {
      "currentPage": 1,
      "totalPages": 1,
      "totalPayments": 3
    }
  }
}
```

---

### 14. Get Invoices

**Endpoint:** `GET /api/billing/invoices`

**Point of Use:** Billing page - "Invoices" tab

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

**Response:**
```json
{
  "success": true,
  "data": {
    "invoices": [
      {
        "id": "INV-2024-001",
        "invoiceNumber": "INV-2024-001",
        "date": "2024-01-13T00:00:00Z",
        "amount": 15000,
        "currency": "NGN",
        "status": "paid",
        "pdfUrl": "https://cdn.example.com/invoices/INV-2024-001.pdf"
      }
    ]
  }
}
```

---

### 15. Get Usage History

**Endpoint:** `GET /api/user/usage`

**Point of Use:** Billing page - "Usage" tab

**Current Mock Data:**
```javascript
const usageHistory = [
  { date: '2024-01-15', action: 'Generated image', credits: -1 },
  { date: '2024-01-15', action: 'Generated image', credits: -1 },
  { date: '2024-01-13', action: 'Monthly credit refresh', credits: 100 },
  { date: '2024-01-12', action: 'Generated image', credits: -1 },
  { date: '2024-01-12', action: 'Generated image', credits: -1 },
  { date: '2024-01-11', action: 'Generated image', credits: -1 }
]
```

**Response:**
```json
{
  "success": true,
  "data": {
    "usage": [
      {
        "id": "use_123",
        "date": "2024-01-15T14:30:00Z",
        "action": "Generated image",
        "credits": -1,
        "description": "Yoruba King - Traditional style",
        "relatedId": "gen_abc123"
      }
    ],
    "summary": {
      "totalCreditsUsed": 156,
      "totalCreditsAdded": 500
    }
  }
}
```

---

### 16. Get Payment Methods

**Endpoint:** `GET /api/billing/payment-methods`

**Point of Use:** Billing page - Payment methods section

**Current Mock Data:**
```javascript
const paymentMethods = [
  { 
    id: '1', 
    type: 'card', 
    brand: 'Visa', 
    last4: '4242', 
    expiry: '12/25', 
    isDefault: true 
  },
  { 
    id: '2', 
    type: 'card', 
    brand: 'Mastercard', 
    last4: '8888', 
    expiry: '06/26', 
    isDefault: false 
  }
]
```

**Response:**
```json
{
  "success": true,
  "data": {
    "paymentMethods": [
      {
        "id": "pm_123",
        "type": "card",
        "brand": "visa",
        "last4": "4242",
        "expiryMonth": "12",
        "expiryYear": "2025",
        "isDefault": true,
        "createdAt": "2024-01-01T00:00:00Z"
      }
    ]
  }
}
```

---

## 🔑 API Keys Flow

### 17. View API Keys

**Endpoint:** `GET /api/user/api-keys`

**Point of Use:** `/app/(user)/api-keys/page.tsx`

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

**Response:**
```json
{
  "success": true,
  "data": {
    "apiKeys": [
      {
        "id": "key_123",
        "name": "Production Key",
        "keyPrefix": "ci_prod_xxxxxxxxxxxx",
        "created": "2024-01-01T00:00:00Z",
        "lastUsed": "2024-01-15T10:30:00Z",
        "status": "active",
        "usageCount": 1543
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

---

### 18. Create API Key

**Endpoint:** `POST /api/user/api-keys`

**Point of Use:** API Keys page - "Create New Key" button

**Request:**
```json
{
  "name": "My New API Key"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "apiKey": {
      "id": "key_456",
      "name": "My New API Key",
      "key": "ci_live_sk_1234567890abcdefghijklmnopqrstuvwxyz",
      "created": "2025-02-16T10:30:00Z",
      "status": "active"
    }
  },
  "message": "API key created successfully. Save it now - you won't see it again!"
}
```

**⚠️ Important:** The full key is only shown once!

---

## ⚙️ Settings Flow

### 19. Update Profile

**Endpoint:** `PATCH /api/user/profile`

**Point of Use:** `/app/(user)/settings/page.tsx` - "Save Changes" button

**Request:**
```json
{
  "fullName": "Updated Name",
  "dateOfBirth": "1990-05-15"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_123",
      "fullName": "Updated Name",
      "avatar": "https://cdn.example.com/avatars/user_123.jpg",
      "updatedAt": "2025-02-16T10:30:00Z"
    }
  },
  "message": "Profile updated successfully"
}
```

---

### 20. Change Password

**Endpoint:** `POST /api/user/change-password`

**Point of Use:** Settings page - "Update Password" button

**Request:**
```json
{
  "currentPassword": "oldpass123",
  "newPassword": "newpass456"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Password changed successfully"
}
```

---

### 21. Upload Avatar

**Endpoint:** `POST /api/user/avatar`

**Point of Use:** Settings page - "Upload Photo" button

**Request:**
- Multipart form data with file

**Current Validation:**
- Max file size: 2MB
- Formats: JPG, PNG, GIF, WebP

**Response:**
```json
{
  "success": true,
  "data": {
    "avatar": {
      "url": "https://cdn.example.com/avatars/user_123.jpg",
      "thumbnailUrl": "https://cdn.example.com/avatars/user_123_thumb.jpg"
    }
  },
  "message": "Avatar updated successfully"
}
```

---

### 22. Update Notification Settings

**Endpoint:** `PATCH /api/user/settings`

**Point of Use:** Settings page - Notification toggles

**Request:**
```json
{
  "notifications": {
    "email": true,
    "marketing": false,
    "updates": true
  }
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "settings": {
      "notifications": {
        "email": true,
        "marketing": false,
        "updates": true
      }
    }
  },
  "message": "Settings updated successfully"
}
```

---

## 🏢 Enterprise Flow (Only for Enterprise Users)

### 23. Load Enterprise Dashboard

**Endpoint:** `GET /api/enterprise/stats`

**Point of Use:** `/app/(enterprise)/enterprise/page.tsx`

**Current Mock Data:**
```javascript
const stats = [
  { label: 'Team Members', value: '12', change: '+2 this month' },
  { label: 'Total Usage', value: '2,450', change: 'credits used' },
  { label: 'Active Roles', value: '4', change: 'custom roles' },
  { label: 'API Requests', value: '15.2K', change: 'this month' }
]
```

**Response:**
```json
{
  "success": true,
  "data": {
    "stats": {
      "teamMembers": {
        "total": 12,
        "active": 10,
        "change": 2
      },
      "usage": {
        "totalCredits": 5000,
        "usedCredits": 2450,
        "remainingCredits": 2550
      },
      "roles": {
        "total": 6,
        "custom": 4
      },
      "apiRequests": {
        "thisMonth": 15200,
        "lastMonth": 12800,
        "change": 18.75
      }
    }
  }
}
```

---

### 24. Get Recent Activity

**Endpoint:** `GET /api/enterprise/activity/recent?limit=5`

**Point of Use:** Enterprise dashboard - Recent activity section

**Current Mock Data:**
```javascript
const recentActivity = [
  { user: 'John Smith', action: 'Generated 5 images', time: '2 hours ago' },
  { user: 'Sarah Johnson', action: 'Joined the workspace', time: '5 hours ago' },
  { user: 'Mike Wilson', action: 'Updated team guidelines', time: '1 day ago' },
  { user: 'Emily Davis', action: 'Created custom role', time: '2 days ago' },
  { user: 'David Chen', action: 'Invited team member', time: '3 days ago' }
]
```

**Response:**
```json
{
  "success": true,
  "data": {
    "activities": [
      {
        "id": "act_123",
        "userId": "user_456",
        "userName": "John Smith",
        "action": "Generated 5 images",
        "actionType": "generation",
        "timestamp": "2025-02-16T08:30:00Z",
        "relativeTime": "2 hours ago"
      }
    ]
  }
}
```

---

### 25. Get Weekly Usage Chart Data

**Endpoint:** `GET /api/enterprise/usage/weekly`

**Point of Use:** Enterprise dashboard - Weekly usage chart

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

**Response:**
```json
{
  "success": true,
  "data": {
    "weeklyUsage": [
      {
        "day": "Mon",
        "date": "2025-02-10",
        "credits": 120,
        "generations": 120
      }
    ],
    "total": {
      "credits": 1490,
      "generations": 1490
    }
  }
}
```

---

### 26. Get Top Team Members Usage

**Endpoint:** `GET /api/enterprise/members/usage?limit=5`

**Point of Use:** Enterprise dashboard - Top users section

**Current Mock Data:**
```javascript
const memberUsage = [
  { name: 'John Smith', role: 'Designer', credits: 450, percentage: 18 },
  { name: 'Emily Davis', role: 'Designer', credits: 380, percentage: 15 },
  { name: 'Sarah Johnson', role: 'Marketing', credits: 320, percentage: 13 },
  { name: 'Mike Wilson', role: 'Developer', credits: 290, percentage: 12 },
  { name: 'Lisa Chen', role: 'Designer', credits: 250, percentage: 10 }
]
```

**Response:**
```json
{
  "success": true,
  "data": {
    "topUsers": [
      {
        "userId": "user_789",
        "name": "John Smith",
        "role": "Designer",
        "creditsUsed": 450,
        "percentage": 18,
        "generationCount": 450
      }
    ],
    "totalCreditsUsed": 2450
  }
}
```

---

## 📰 Public Content (No Auth Required)

### 27. Get Blog Posts

**Endpoint:** `GET /api/blog/posts`

**Point of Use:** `/app/blog/page.tsx`

**Current Mock Data:**
```javascript
const blogPosts = [
  {
    id: '1',
    slug: 'bogolanfini-mudcloth',
    title: 'Bògòlanfini',
    excerpt: 'Mudcloth is a traditional handwoven fabric dyed with fermented mud...',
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
]
```

**Response:**
```json
{
  "success": true,
  "data": {
    "posts": [
      {
        "id": "1",
        "slug": "bogolanfini-mudcloth",
        "title": "Bògòlanfini",
        "excerpt": "Mudcloth is a traditional...",
        "image": "https://cdn.example.com/blog/bogolan.png",
        "category": "African Art",
        "author": {
          "name": "Dr. Mike Anthony",
          "avatar": "https://cdn.example.com/authors/mike.jpg"
        },
        "publishedAt": "2025-01-15T00:00:00Z",
        "readingTime": "7 Min",
        "views": 50000
      }
    ],
    "pagination": {
      "currentPage": 1,
      "totalPages": 10,
      "totalPosts": 24
    }
  }
}
```

---

### 28. Get Single Blog Post

**Endpoint:** `GET /api/blog/posts/bogolanfini-mudcloth`

**Point of Use:** `/app/blog/[slug]/page.tsx`

**Response:**
```json
{
  "success": true,
  "data": {
    "post": {
      "id": "1",
      "slug": "bogolanfini-mudcloth",
      "title": "Bògòlanfini",
      "content": "<h2>Introduction</h2><p>Full HTML content...</p>",
      "image": "https://cdn.example.com/blog/bogolan.png",
      "category": "African Art",
      "tags": ["mudcloth", "african textiles", "traditional art"],
      "author": {
        "name": "Dr. Mike Anthony",
        "bio": "Expert in African textiles...",
        "avatar": "https://cdn.example.com/authors/mike.jpg"
      },
      "publishedAt": "2025-01-15T00:00:00Z",
      "readingTime": "7 Min",
      "views": 50000
    },
    "relatedPosts": [
      {
        "id": "2",
        "slug": "kente-cloth-ghana",
        "title": "Kente Cloth – Ghana",
        "image": "https://cdn.example.com/blog/kente.png"
      }
    ]
  }
}
```

---

### 29. Get FAQ

**Endpoint:** `GET /api/faq`

**Point of Use:** `/app/faq/page.tsx`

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
]
```

**Response:**
```json
{
  "success": true,
  "data": {
    "faqs": [
      {
        "id": "1",
        "question": "Can I use illustro for free?",
        "answer": "Yes, totally! The Basic plan is free...",
        "category": "Pricing",
        "order": 1,
        "helpful": 245
      }
    ],
    "categories": ["Pricing", "Features", "Technical", "Licensing"]
  }
}
```

---

### 30. Get Company Info

**Endpoint:** `GET /api/company/about`

**Point of Use:** `/app/company/page.tsx`

**Response:**
```json
{
  "success": true,
  "data": {
    "company": {
      "name": "Craftdash Ltd",
      "tagline": "Culture Illustro",
      "founded": "2024",
      "mission": "To document and celebrate African cultural heritage through AI-powered illustrations",
      "vision": "Preserving 3000+ African ethnic groups through culturally accurate art",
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

---

### 31. Get Team Members

**Endpoint:** `GET /api/company/team`

**Point of Use:** Company page - Team section

**Current Mock Data:**
```javascript
const teamMembers = [
  { id: '1', name: 'June Smith', role: 'Project Manager', image: '/images/team-1.png' },
  { id: '2', name: 'Kiss Kington', role: 'Architecture Head', image: '/images/team-2.png' },
  { id: '3', name: 'Paul James', role: 'Company Secretary', image: '/images/team-3.png' }
]
```

**Response:**
```json
{
  "success": true,
  "data": {
    "team": [
      {
        "id": "1",
        "name": "June Smith",
        "role": "Project Manager",
        "image": "https://cdn.example.com/team/june.png",
        "bio": "Leading our product vision...",
        "social": {
          "linkedin": "https://linkedin.com/in/junesmith",
          "twitter": "@junesmith"
        }
      }
    ]
  }
}
```

---

### 32. Newsletter Subscribe

**Endpoint:** `POST /api/newsletter/subscribe`

**Point of Use:** Blog page banner, Footer, Landing page

**Request:**
```json
{
  "email": "user@example.com"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Successfully subscribed to newsletter"
}
```


**Last Updated:** February 16, 2026
