- Modular feature-based structure : Bloody Founder
```
project-root/
|   .env
│   .gitignore
│   cloudbuild.yaml
│   Dockerfile
│   package-lock.json
│   package.json
│   readme.md
│   tsconfig.json
│
├───src
│   │   server.ts
│   │
│   ├───config
│   │   │   Enviornment.config.ts
│   │   │   index.ts
│   │   │   Logs.config.ts
│   │   │
│   │   ├───db
│   │   │       mongo.config.ts
│   │   │
│   │   └───env
│   │           development.ts
│   │           index.ts
│   │           production.ts
│   │
│   ├───globalMiddlewares
│   │       Model.handler.ts
│   │       Route.handler.ts
│   │
│   └───versions
│       └───v1
│           ├───constants
│           │   │   RoutesMessage.const.ts
│           │   │
│           │   └───routes-constants
│           │           AdminRoutes.const.ts
│           │           AuthRoutes.const.ts
│           │           BookmarkRoutes.const.ts
│           │           CompanyRoutes.const.ts
│           │           index.ts
│           │           NotificationsRoutes.const.ts
│           │           OrdersRoute.const.ts
│           │           TripRoutes.const.ts
│           │           UserRoutes.const.ts
│           │           WalletRoutes.const.ts
│           │
│           ├───handlers
│           │   ├───data-models
│           │   │       MongoBluePrint.d.ts
│           │   │       Response.d.ts
│           │   │       Routes.d.ts
│           │   │
│           │   ├───mainControllers
│           │   │       index.ts
│           │   │       MainAdmin.controller.ts
│           │   │       MainAuth.controller.ts
│           │   │       MainBookmark.controller.ts
│           │   │       MainCompany.controller.ts
│           │   │       MainNotificatio.controller.ts
│           │   │       MainOrder.controller.ts
│           │   │       MainTri.controller.ts
│           │   │       MainUser.controller.ts
│           │   │       MainWallet.controller.ts
│           │   │
│           │   ├───middlewares
│           │   │       AdminJwtVerification.handler.ts
│           │   │       Authorization.handle.ts
│           │   │       JwtVarification.handler.ts
│           │   │       RateLimiter.handler.ts
│           │   │       Request.handler.ts
│           │   │       Response.handler.ts
│           │   │       Routes.handler.ts
│           │   │
│           │   ├───services
│           │   │   │   MongoBluePrint.ts
│           │   │   │
│           │   │   ├───cancellations
│           │   │   │       CancellationController.ts
│           │   │   │       CancellationHandler.ts
│           │   │   │       CancellationHelper.ts
│           │   │   │
│           │   │   ├───cloudinary
│           │   │   │       cloudinaryService.ts
│           │   │   │       config.ts
│           │   │   │       images.service.ts
│           │   │   │
│           │   │   ├───nodemailer
│           │   │   │       email.service.ts
│           │   │   │
│           │   │   ├───payment-processors
│           │   │   │   │   index.ts
│           │   │   │   │
│           │   │   │   └───razorpay
│           │   │   │           index.ts
│           │   │   │
│           │   │   └───socket
│           │   │           socketService.ts
│           │   │
│           │   └───utils
│           │           errorHandler.ts
│           │           helper.ts
│           │           validators.ts
│           │
│           ├───modules
│           │   ├───admin
│           │   │   ├───controllers
│           │   │   │       Admin.controller.ts
│           │   │   │       index.ts
│           │   │   │
│           │   │   ├───models
│           │   │   │       Admin.Model.ts
│           │   │   │       Admin.types.ts
│           │   │   │       index.ts
│           │   │   │
│           │   │   └───services
│           │   │           Admin.services.ts
│           │   │
│           │   ├───auth
│           │   │   ├───controllers
│           │   │   │       Auth.controller.ts
│           │   │   │       index.ts
│           │   │   │
│           │   │   ├───models
│           │   │   │       Auth.model.ts
│           │   │   │       Auth.types.ts
│           │   │   │       index.ts
│           │   │   │
│           │   │   ├───services
│           │   │   │       Auth.service.ts
│           │   │   │       index.ts
│           │   │   │       Otp.services.ts
│           │   │   │
│           │   │   └───utils
│           │   │           compare.pswd.ts
│           │   │           create.jwt.ts
│           │   │           hashPassword.ts
│           │   │           set.cookies.ts
│           │   │
│           │   ├───booking
│           │   │   └───models
│           │   │           Booking.Model.ts
│           │   │           index.ts
│           │   │
│           │   ├───bookmark
│           │   │   ├───controllers
│           │   │   │       Bookmark.controller.ts
│           │   │   │       index.ts
│           │   │   │
│           │   │   ├───formatters
│           │   │   │       bookmarkFormatter.ts
│           │   │   │
│           │   │   ├───models
│           │   │   │       Bookmark.Model.ts
│           │   │   │       Bookmark.types.ts
│           │   │   │       index.ts
│           │   │   │
│           │   │   └───services
│           │   │           Bookmark.services.ts
│           │   │           index.ts
│           │   │
│           │   ├───common
│           │   │   ├───models
│           │   │   │       Common.Model.ts
│           │   │   │
│           │   │   └───utils
│           │   │           fees.ts
│           │   │           paginator.ts
│           │   │           util.ts
│           │   │
│           │   ├───company
│           │   │   ├───controllers
│           │   │   │       Company.controller.ts
│           │   │   │       index.ts
│           │   │   │       Wallet.controller.ts
│           │   │   │
│           │   │   ├───formatters
│           │   │   │       profileFormatter.ts
│           │   │   │
│           │   │   ├───models
│           │   │   │       AddMoney.Model.ts
│           │   │   │       AddMoney.types.ts
│           │   │   │       Company.Model.ts
│           │   │   │       Company.types.ts
│           │   │   │       index.ts
│           │   │   │       TransactionHistory.Model.ts
│           │   │   │       TransactionHistory.types.ts
│           │   │   │       Wallet.Model.ts
│           │   │   │       Wallet.types.ts
│           │   │   │       WalletWithdrawal.Model.ts
│           │   │   │       WalletWithdrawal.types.ts
│           │   │   │
│           │   │   └───services
│           │   │           Company.services.ts
│           │   │           index.ts
│           │   │           TransactionHistory.services.ts
│           │   │           Wallet.services.ts
│           │   │
│           │   ├───notification
│           │   │   ├───controllers
│           │   │   │       index.ts
│           │   │   │       Notificatio.controller.ts
│           │   │   │
│           │   │   ├───helpers
│           │   │   │       generateOtp.ts
│           │   │   │
│           │   │   ├───models
│           │   │   │       index.ts
│           │   │   │       Notification.Model.ts
│           │   │   │
│           │   │   └───services
│           │   │           index.ts
│           │   │           Notifications.service.ts
│           │   │
│           │   ├───orders
│           │   │   ├───controllers
│           │   │   │       Boarding.controller.ts
│           │   │   │       index.ts
│           │   │   │       Order.controller.ts
│           │   │   │
│           │   │   ├───handlers
│           │   │   │   └───services
│           │   │   │       └───cancellations
│           │   │   ├───helpers
│           │   │   │       FeeCalculation.helper.ts
│           │   │   │       isValidOrder.ts
│           │   │   │       Order.helper.ts
│           │   │   │       PaymentStats.helper.ts
│           │   │   │       PaymentSummary.helper.ts
│           │   │   │
│           │   │   ├───models
│           │   │   │       Cupon.Model.ts
│           │   │   │       index.ts
│           │   │   │       Order.Model.ts
│           │   │   │       Orders.types.ts
│           │   │   │
│           │   │   ├───services
│           │   │   │       Order.services.ts
│           │   │   │
│           │   │   └───utils
│           │   │       │   util.ts
│           │   │       │
│           │   │       └───validators
│           │   │           └───requests
│           │   │                   orders.validator.ts
│           │   │
│           │   ├───review
│           │   │   └───models
│           │   │           index.ts
│           │   │           Review.Model.ts
│           │   │
│           │   ├───trips
│           │   │   ├───controllers
│           │   │   │       index.ts
│           │   │   │       Tri.controller.ts
│           │   │   │
│           │   │   ├───fromatters
│           │   │   │       trip.formatter.ts
│           │   │   │
│           │   │   ├───helpers
│           │   │   │       calculateTripDurationMs.ts
│           │   │   │       isTripDatesValid.ts
│           │   │   │       tripDurationCalculator.ts
│           │   │   │
│           │   │   ├───models
│           │   │   │       index.ts
│           │   │   │       Trip.Model.ts
│           │   │   │       Trip.types.ts
│           │   │   │
│           │   │   ├───services
│           │   │   │       index.ts
│           │   │   │       Trip.services.ts
│           │   │   │
│           │   │   └───utils
│           │   │           filterUtils.ts
│           │   │           generatePemalink.ts
│           │   │
│           │   ├───user
│           │   │   ├───controllers
│           │   │   │       index.ts
│           │   │   │       User.controller.ts
│           │   │   │
│           │   │   ├───fromatters
│           │   │   │       profile.formatter.ts
│           │   │   │
│           │   │   ├───models
│           │   │   │       index.ts
│           │   │   │       User.Model.ts
│           │   │   │       User.types.ts
│           │   │   │
│           │   │   └───services
│           │   │           index.ts
│           │   │           User.service.ts
│           │   │
│           │   └───__model__
│           │       │   index.ts
│           │       │
│           │       └───constants
│           │               Model.blueprint.ts
│           │               Model.const.ts
│           │
│           ├───routes
│           │   │   index.ts
│           │   │
│           │   ├───admin
│           │   │       Admin.route.ts
│           │   │       index.ts
│           │   │
│           │   ├───auth
│           │   │       Auth.route.ts
│           │   │       index.ts
│           │   │
│           │   ├───bookmark
│           │   │       Bookmark.route.ts
│           │   │       index.ts
│           │   │
│           │   ├───company
│           │   │       Company.route.ts
│           │   │       index.ts
│           │   │       Wallet.route.ts
│           │   │
│           │   ├───notifications
│           │   │       index.ts
│           │   │       Notifications.route.ts
│           │   │
│           │   ├───orders
│           │   │       index.ts
│           │   │       Order.route.ts
│           │   │
│           │   ├───trip
│           │   │       index.ts
│           │   │       Trip.route.ts
│           │   │
│           │   ├───user
│           │   │       index.ts
│           │   │       User.route.ts
│           │   │
│           │   └───__schema__
│           │       ├───baseSchema
│           │       │       paginatorQuery.ts
│           │       │
│           │       ├───body
│           │       │       admin.body.schema.ts
│           │       │       auth.body.schema.ts
│           │       │       bookmark.body.schema.ts
│           │       │       company.body.schema.ts
│           │       │       notifications.body.schema.ts
│           │       │       orders.body.schema.ts
│           │       │       trip.body.schema.ts
│           │       │       user.body.schema.ts
│           │       │       wallet.body.schema.ts
│           │       │
│           │       ├───params
│           │       │       admin.params.schema.ts
│           │       │       bookmark.params.schema.ts
│           │       │       orders.params.schema.ts
│           │       │       users.params.schema.ts
│           │       │
│           │       └───query
│           │               admin.query.schema.ts
│           │               bookmark.query.shema.ts
│           │               orders.query.schema.ts
│           │               trip.query.schema.ts
│           │               users.query.schema.ts
│           │               wallet.query.schema.ts
│           │
│           └───templates
│               └───emailTemplate
│                       Otp.ts
│                       SuccessPayment.ts
│                       Welcome.ts
│
└───extraTypes
        express.d.ts
```
