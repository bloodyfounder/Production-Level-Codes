- Modular feature-based structure : Bloody Founder
```
project-root/
├── .env
├── .gitignore
├── Dockerfile
├── package.json
├── tsconfig.json
└── src/
    ├── server.ts                          # Entry point (Express setup)
    ├── config/                            # App configurations
    │   ├── Enviornment.config.ts
    │   ├── Logs.config.ts
    │   ├── index.ts
    │   ├── db/
    │   │   └── mongo.config.ts
    │   └── env/
    │       ├── development.ts
    │       ├── production.ts
    │       └── index.ts
    ├── globalMiddlewares/                 # Global reusable middlewares
    │   ├── Model.handler.ts
    │   └── Route.handler.ts
    └── versions/
        └── v1/
            ├── constants/                 # Shared constants
            │   ├── RoutesMessage.const.ts
            │   └── routes-constants/
            │       ├── AuthRoutes.const.ts
            │       ├── UserRoutes.const.ts
            │       └── ... (other route constants)
            ├── handlers/                  # Shared across modules
            │   ├── data-models/           # Types/interfaces
            │   │   ├── Response.d.ts
            │   │   └── Routes.d.ts
            │   ├── mainControllers/       # Optional high-level controllers
            │   ├── middlewares/           # Reusable middlewares
            │   │   ├── JwtVarification.handler.ts
            │   │   ├── Authorization.handle.ts
            │   │   └── RateLimiter.handler.ts
            │   ├── services/              # Shared services (e.g., email, payments, cloud)
            │   │   ├── cloudinary/
            │   │   ├── nodemailer/
            │   │   ├── payment-processors/razorpay/
            │   │   └── socket/
            │   └── utils/
            │       ├── errorHandler.ts
            │       ├── helper.ts
            │       └── validators.ts
            ├── modules/                   # Feature modules (core of the app)
            │   ├── auth/                  # Example module 1
            │   │   ├── controllers/
            │   │   │   └── Auth.controller.ts
            │   │   ├── models/
            │   │   │   ├── Auth.model.ts
            │   │   │   └── Auth.types.ts
            │   │   ├── services/
            │   │   │   ├── Auth.service.ts
            │   │   │   └── Otp.services.ts
            │   │   └── utils/
            │   │       ├── hashPassword.ts
            │   │       └── create.jwt.ts
            │   ├── user/                  # Example module 2
            │   │   ├── controllers/
            │   │   │   └── User.controller.ts
            │   │   ├── models/
            │   │   │   ├── User.Model.ts
            │   │   │   └── User.types.ts
            │   │   ├── services/
            │   │   │   └── User.service.ts
            │   │   └── formatters/
            │   │       └── profile.formatter.ts
            │   └── ...                    # Other modules: admin, trips, orders, etc.
            │       └── (follow same pattern: controllers → services → models → utils/formatters)
            ├── routes/                    # Route definitions
            │   ├── index.ts               # Barrel export for all v1 routes
            │   ├── auth/
            │   │   └── Auth.route.ts
            │   ├── user/
            │   │   └── User.route.ts
            │   └── ...                    # One folder per module
            └── templates/                 # Email templates, etc.
                └── emailTemplate/
                    ├── welcome.ts
                    ├── Otp.ts
                    └── SuccessPayment.ts
└── types/
    └── express.d.ts                       # Custom Express typings
```
