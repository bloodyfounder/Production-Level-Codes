# Production-Level Code Structure: A Complete Guide

## Project Structure Overview

```
project-root/
│   .env                  # Environment variables
│   .gitignore           # Git ignore rules
│   package.json         # Dependencies & scripts
│   tsconfig.json        # TypeScript configuration
│   Dockerfile           # Container configuration
│   cloudbuild.yaml      # CI/CD configuration
│   readme.md            # Project documentation
│
└───src/                 # Source code
    │   server.ts        # Application entry point
    │
    ├───config/          # Configuration management
    │   ├───environments/
    │   ├───databases/
    │   └───*.config.ts
    │
    ├───features/        # Business features/modules
    │   ├───constants/
    │   ├───modules/
    │   ├───routes/
    │   └───templates/
    │
    ├───global/          # Shared utilities & services
    │   ├───controllers/
    │   ├───interfaces/
    │   ├───middlewares/
    │   ├───services/
    │   └───utils/
    │
    └───extraTypes/      # TypeScript declarations
```

## 1. Constants Organization

**Rule:** Extract as much code as possible into constants

**Location:** `src/features/constants/_routes_constants/`

```typescript
// Example: AuthRoutes.const.ts
export enum AuthRoutes {
  LOGIN = '/api/auth/login',
  REGISTER = '/api/auth/register',
  LOGOUT = '/api/auth/logout',
  REFRESH_TOKEN = '/api/auth/refresh'
}

// Example: RoutesMessage.const.ts
export enum ROUTES_MESSAGES {
  // Auth Module
  INITIAL_SIGNUP_SUCCESS = "Account creation initialized successfully.",
  COMPLETE_SIGNUP_SUCCESS = "Account created successfully.",
  COMPLETE_LOGIN_SUCCESS = "You logged in successfully",
  ALREADY_LOGGEDIN = "You are already logged in",
  EMAIL_ALREADY_REGISTERED = "You are already registered. Please use a different email",
  EMAIL_MATCH_ERROR = "Please enter a new email",
  INVALID_CREDENTIALS = "Invalid credentials provided"
}

// Example: HTTP Methods
export enum HttpMethods {
  GET = 'get',
  POST = 'post',
  PUT = 'put',
  PATCH = 'patch',
  DELETE = 'delete'
}
```

**Key Rules:**
- Place **specific constants** in their respective module's `_constants/` directory
- Group **route constants** in `_routes_constants/`
- Store **module constants** in `_modules_constants/constants/`
- Use **enums** for type safety and autocompletion
- **Export all** from `index.ts` files for clean imports

**Constant Types Structure:**
```
features/constants/
├───_routes_constants/          # Route paths
│       AdminRoutes.const.ts
│       AuthRoutes.const.ts
│       BookmarkRoutes.const.ts
│       ...
│       index.ts
│
└───_modules_constants/         # Module-level constants
    │   index.ts
    │
    └───constants/
            Model.blueprint.ts   # Database model blueprints
            Model.const.ts       # Model configurations
```

## 2. Global Code Architecture

**Rule:** Place reusable code serving multiple modules in global scope

**Location:** `src/global/`

**Global Structure:**
```
global/
│   Model.handler.ts           # Base model handler
│   Route.handler.ts          # Base route handler
│
├───controllers/              # Main controllers for each module
│       MainAdmin.controller.ts
│       MainAuth.controller.ts
│       MainBookmark.controller.ts
│       ...
│       index.ts
│
├───interfaces/              # TypeScript interfaces
│       MongoBluePrint.d.ts
│       Response.d.ts
│       Routes.d.ts
│
├───middlewares/             # Shared middleware
│       AdminJwtVerification.handler.ts
│       Authorization.handle.ts
│       JwtVerification.handler.ts
│       RateLimiter.handler.ts
│       Request.handler.ts
│       Response.handler.ts
│       Routes.handler.ts
│
├───services/                # Global services
│   │   MongoBluePrint.ts   # Base MongoDB service
│   │
│   ├───cancellations/      # Payment cancellation logic
│   │       CancellationController.ts
│   │       CancellationHandler.ts
│   │       CancellationHelper.ts
│   │
│   ├───cloudinary/         # File upload service
│   │       cloudinaryService.ts
│   │       config.ts
│   │       images.service.ts
│   │
│   ├───nodemailer/         # Email service
│   │       email.service.ts
│   │
│   ├───payment-processors/ # Payment integrations
│   │   │   index.ts
│   │   │
│   │   └───razorpay/
│   │           index.ts
│   │
│   └───socket/            # WebSocket service
│           socketService.ts
│
└───utils/                 # Shared utilities
        errorHandler.ts
        helper.ts
        validators.ts
```

**Example - Error Handler:**
```typescript
// global/utils/errorHandler.ts
export class AppError extends Error {
  constructor(
    public status: "success" | "error",
    public messageType: string,
    public message: string
  ) {
    super(message);
  }
}

export const globalErrorHandler = (err: AppError, req: Request, res: Response) => {
  // Global error handling logic
  const statusCode = err.status === "error" ? 500 : 200;
  res.status(statusCode).json({
    status: err.status,
    messageType: err.messageType,
    message: err.message,
    timestamp: new Date().toISOString()
  });
};
```

## 3. Environment Configuration

**Rule:** Store not only secrets but also application behavior configurations

**Location:** `src/config/`

**Structure:**
```
config/
│   Environment.config.ts    # Main configuration loader
│   index.ts                # Config exports
│   logger.config.ts        # Logging configuration
│
├───databases/              # Database configurations
│       mongo.config.ts
│
└───environments/           # Environment-specific configs
        development.ts      # Development settings
        production.ts       # Production settings
        index.ts           # Environment export
```

**Proper .env & Configuration Usage:**
```typescript
// src/config/environments/production.ts
export const productionConfig = {
  payment: {
    currencyCode: process.env.PAYMENT_CURRENCYCODE || "INR",
    isPayOnlineAtBoarding: process.env.PAYMENT_IS_PAY_ONLINE_AT_BOARDING === 'true',
    partialRefundPercentage: parseFloat(process.env.PAYMENT_PARTIAL_REFUND_PERCENTAGE || '30'),
    hybridUpfrontPercentage: parseFloat(process.env.PAYMENT_HYBRID_PAYMENT_BEFORE_BOARDING || '20'),
    hybridAtBoardingPercentage: parseFloat(process.env.PAYMENT_HYBRID_PAYMENT_AT_BOARDING || '80'),
    
    // Cancellation Configuration
    cancellation: {
      razorpayTimeoutMs: parseInt(process.env.PAYMENT_CANCELLATION_RAZORPAY_TIMEOUT_MS || '30000', 10),
      maxRetries: parseInt(process.env.PAYMENT_CANCELLATION_MAX_RETRIES || '3', 10),
      retryDelayMs: parseInt(process.env.PAYMENT_CANCELLATION_RETRY_DELAY_MS || '1000', 10),
      batchSize: parseInt(process.env.PAYMENT_CANCELLATION_BATCH_SIZE || '10', 10),
    }
  },
  
  // Database Configuration
  db: {
    mongoDB: {
      connectionString: process.env.DB_MONGODB_CONNECTIONSTRING,
    },
    redis: {
      connectionString: process.env.DB_REDIS_CONNECTIONSTRING,
    },
  },

  // Cookies Configuration
  cookies: {
    maxAge: parseInt(process.env.COOKIES_MAXAGE || '604800000', 10),
    expiresIn: process.env.COOKIES_EXPIRESIN || '7d',
  },

  // Feature Flags
  features: {
    enableSocketIO: process.env.FEATURE_ENABLE_SOCKETIO === 'true',
    enableCaching: process.env.FEATURE_ENABLE_CACHING === 'true',
    enableEmailNotifications: process.env.FEATURE_ENABLE_EMAIL_NOTIFICATIONS === 'true',
  }
};
```

## 4. Naming Conventions

**Rule:** Names should be self-explanatory and immediately convey purpose

**File Naming Rules:**

**Regular Files (PascalCase with dot notation):**
```
CORRECT:                        INCORRECT:
User.controller.ts              userController.ts
Auth.service.ts                 authService.ts
Trip.Model.ts                   tripModel.ts
Booking.types.ts                bookingTypes.ts
errorHandler.ts                 ErrorHandler.ts
```

**Constant Files (Underscore prefix):**
```
"_" + module_name + "_" + type + ".const.ts"
Example:
_auth_constants.ts
_route_constants.ts
_module_constants.ts

Specific files:
features/constants/_routes_constants/
    AuthRoutes.const.ts
    UserRoutes.const.ts
    AdminRoutes.const.ts
```

**.env Variable Naming Convention:**
```
RULE: Use UPPERCASE with underscores "_" following object hierarchy

Example: "DB_MONGODB_CONNECTIONSTRING"
Pattern: db -> DB + "_" + mongoDB -> MONGODB + "_" + connectionString -> CONNECTIONSTRING

Real Example:
  db: {
    mongoDB: {
      connectionString: process.env.DB_MONGODB_CONNECTIONSTRING,
    },
    redis: {
      connectionString: process.env.DB_REDIS_CONNECTIONSTRING,
    },
  },

  cookies: {
    maxAge: parseInt(process.env.COOKIES_MAXAGE || '604800000', 10),
    expiresIn: process.env.COOKIES_EXPIRESIN || '7d',
  },

  payment: {
    cancellation: {
      razorpayTimeoutMs: parseInt(process.env.PAYMENT_CANCELLATION_RAZORPAY_TIMEOUT_MS || '30000', 10),
    }
  }
```

**Variable/Function Naming:**
```typescript
// Clear, self-explanatory names
export const calculateOrderTotal = () => {};
export const validateUserCredentials = () => {};
export const sendPasswordResetEmail = () => {};
export const formatUserProfileForResponse = () => {};
export const generatePaymentLink = () => {};

// Avoid ambiguous names
export const calc = () => {};           // What does it calculate?
export const check = () => {};          // Check what?
export const handle = () => {};         // Handle what?
export const process = () => {};        // Process what?
```

## 5. Module Structure

**Rule:** Treat each business feature as an independent module (AUTH, NOTIFICATIONS, ORDERS, etc.)

**Global vs Local Modules:**

**Global Modules (`src/global/`):**
```
- Reusable across ALL features
- Core infrastructure (DB, Auth, Payments)
- Shared utilities (Error handling, Validators)
- Global Middlewares (JWT, Rate Limiting)
- Cross-cutting concerns
```

**Local Modules (`src/features/modules/`):**
```
- Feature-specific business logic
- Domain models and types
- Feature controllers and services
- Module-specific utilities
- Business rules and validations
```

**Feature Module Structure:**
```
features/modules/user/
├───controllers/             # Module controllers
│       User.controller.ts   # User-specific controller
│       index.ts            # Export all controllers
│
├───formatters/             # Response formatters
│       profile.formatter.ts
│
├───models/                 # Database models & types
│       User.Model.ts       # Mongoose model
│       User.types.ts       # TypeScript interfaces
│       index.ts           # Export all models
│
├───services/              # Business logic
│       User.service.ts    # User service
│       index.ts          # Export all services
│
└───utils/                # Module-specific utilities
        (empty in this case - uses global utils)
```

**Complete Module Example - Auth Module:**
```
features/modules/auth/
├───controllers/
│       Auth.controller.ts
│       index.ts
│
├───models/
│       Auth.model.ts      # Auth-specific models
│       Auth.types.ts      # Auth TypeScript types
│       index.ts
│
├───services/
│       Auth.service.ts    # Main auth service
│       Otp.services.ts    # OTP-specific service
│       index.ts
│
└───utils/                # Auth-specific utilities
        compare.pswd.ts    # Password comparison
        create.jwt.ts      # JWT creation
        hashPassword.ts    # Password hashing
        set.cookies.ts     # Cookie management
```

## 6. Hierarchy & Import Structure

**Rule:** Maintain separate global and local codebases with identical structures. Files should serve only their children or siblings, not parents. Imports should flow strictly from top to bottom.

**Import Hierarchy Rules:**

**1. Top → Bottom Only (Never Bottom → Top)**
```typescript
// Valid: Parent imports child or sibling
// server.ts (top-level) can import from anywhere
import { Config } from './config/Environment.config';
import { UserRoutes } from './features/routes/user';
import { errorHandler } from './global/utils/errorHandler';

// Valid: Module-level sibling imports
// features/modules/user/services/User.service.ts
import { UserModel } from '../models/User.Model';          // Sibling import
import { formatProfile } from '../formatters/profile.formatter'; // Sibling
import { sendEmail } from '../../../global/services/nodemailer'; // Global import

// INVALID: Child importing from unrelated parent/sibling
// features/modules/user/services/User.service.ts
import { TripService } from '../../trip/services/Trip.services'; // AVOID!
import { AuthController } from '../../auth/controllers/Auth.controller'; // AVOID!
```

**2. Sibling Imports Only (When Necessary)**
```typescript
// Within same module - sibling imports allowed
// features/modules/orders/services/Order.services.ts
import { OrderModel } from '../models/Order.Model';               // Allowed
import { isValidOrder } from '../helpers/isValidOrder.ts';        // Allowed
import { FeeCalculationHelper } from '../helpers/FeeCalculation.helper.ts'; // Allowed

// To parent module components
// features/modules/orders/utils/validators/requests/orders.validator.ts
import { paginatorQuery } from '../../../../routes/_routes_validators/baseSchema/paginatorQuery.ts'; // Allowed (deep)
```

**3. Avoid Circular Dependencies**
```typescript
// CIRCULAR DEPENDENCY EXAMPLE
// Module A
import { B } from './module-b';
export const A = () => B();

// Module B
import { A } from './module-a'; // Circular dependency
export const B = () => A();
```