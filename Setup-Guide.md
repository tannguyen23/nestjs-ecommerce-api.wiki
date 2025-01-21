# Setup Guide

## Prerequisites
- Node.js (>=16.x)
- PostgreSQL or MySQL
- Docker (Optional for deployment)

## Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/nestjs-ecommerce-api.git
   cd nestjs-ecommerce-api
2. **Set up environment variables: Create a .env file and add the following:**
   ```bash
   PORT=3000
   DATABASE_URL=postgres://user:password@localhost:5432/ecommerce
   JWT_SECRET=your_secret_key
   STRIPE_SECRET=your_stripe_secret_key
3. **Run database migations:**
    ```bash
    npm run typeorm migration:run
4. **Start the application:**
    ```bash
    npm run start:dev
4. **Access the API:**
    
    Swagger: http://localhost:3000/api

    Application: http://localhost:3000