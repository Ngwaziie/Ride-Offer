generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

model User {
  id            Int       @id @default(autoincrement())
  name          String
  email         String    @unique
  passwordHash  String
  role          Role      @default(CUSTOMER)
  idNumber      String?
  idPicture     String?   // path to uploaded ID picture
  verified      Boolean   @default(false)
  driverProfile DriverProfile?
  bookingsAsCustomer Booking[] @relation("customerBookings")
  bookingsAsDriver   Booking[] @relation("driverBookings")
  messages      Message[]
  createdAt     DateTime  @default(now())
}

model DriverProfile {
  id               Int     @id @default(autoincrement())
  user             User    @relation(fields: [userId], references: [id])
  userId           Int     @unique
  photo            String? // driver personal picture
  licensePicture   String?
  prdpValid        Boolean @default(false)
  bankAccountInfo  String? // JSON or masked text
  documentsUploaded Boolean @default(false)
  createdAt        DateTime @default(now())
}

model Booking {
  id         Int      @id @default(autoincrement())
  customer   User     @relation("customerBookings", fields: [customerId], references: [id])
  customerId Int
  driver     User?    @relation("driverBookings", fields: [driverId], references: [id])
  driverId   Int?
  pickup     String
  dropoff    String
  dateTime   DateTime
  amount     Float
  status     BookingStatus @default(PENDING)
  idNumber   String?       // customer-provided id number (required to confirm)
  idPicture  String?       // path to uploaded id picture (required to confirm)
  feePaid    Boolean       @default(false) // set true once driver pays platform fee
  messages   Message[]
  createdAt  DateTime @default(now())
}

model Message {
  id        Int      @id @default(autoincrement())
  booking   Booking  @relation(fields: [bookingId], references: [id])
  bookingId Int
  sender    User     @relation(fields: [senderId], references: [id])
  senderId  Int
  text      String
  createdAt DateTime @default(now())
}

model Payment {
  id                    Int            @id @default(autoincrement())
  booking               Booking        @relation(fields: [bookingId], references: [id])
  bookingId             Int
  driver                User           @relation(fields: [driverId], references: [id])
  driverId              Int
  amountCents           Int
  currency              String         @default("usd")
  stripePaymentIntentId String?        @unique
  status                PaymentStatus  @default(PENDING)
  metadata              String?        // optional JSON string
  createdAt             DateTime       @default(now())
  updatedAt             DateTime       @updatedAt
}

enum Role {
  CUSTOMER
  DRIVER
  ADMIN
}

enum BookingStatus {
  PENDING
  OFFERED
  ACCEPTED
  CONFIRMED
  COMPLETED
  CANCELLED
}

enum PaymentStatus {
  PENDING
  SUCCEEDED
  FAILED
}# Ride-Offer
