# E-Commerce MERN Application

A full-stack e-commerce application built with MERN stack (MongoDB, Express, React, Node.js) with user authentication, product management, and review system.

## Features

- **User Authentication**: Register, login, logout with JWT tokens
- **Product Management**: Create, read, update, delete products (admin only)
- **Product Reviews**: Users can add, update, and delete product reviews
- **Password Management**: Forgot password with email reset functionality
- **Role-Based Access**: Admin and user role authorization
- **Product Search & Filter**: Search and filter products by category and ratings
- **Responsive API**: RESTful API with proper error handling

## Tech Stack

- **Frontend**: React, Redux (to be implemented)
- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **Authentication**: JWT (JSON Web Tokens)
- **Email Service**: Nodemailer (Gmail SMTP)

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn package manager
- Gmail account (for email functionality)

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd MERN-Project
```

### 2. Install dependencies

```bash
npm install
```

### 3. Setup Environment Variables

Create a `backend/config/config.env` file with the following variables:

```env
PORT = 4000
DB_URI = mongodb://localhost:27017/ecommerce

# JWT Configuration
JWT_SECRET = your_jwt_secret_key
JWT_EXPIRE = 5d
COOKIE_EXPIRE = 5

# Gmail SMTP Configuration
SMTP_SERVICE = Gmail
SMTP_MAIL = your_gmail@gmail.com
SMTP_PASSWORD = your_app_password
SMTP_HOST = smtp.gmail.com
SMTP_PORT = 587
```

**Important**: For Gmail SMTP:

- Enable "Less secure app access" OR
- Use an [App-specific password](https://myaccount.google.com/apppasswords) if 2FA is enabled

### 4. Setup MongoDB

**Local MongoDB**:

```bash
# Make sure MongoDB is running
mongod
```

**MongoDB Atlas** (Cloud):

- Replace `DB_URI` with your Atlas connection string

## Running the Project

### Development Mode

```bash
npm run dev
```

Server runs on: `http://localhost:4000`

### Production Mode

```bash
npm start
```

## API Routes

### Authentication Routes

#### Register User

- **POST** `/api/v1/register`
- **Body**:

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

#### Login User

- **POST** `/api/v1/login`
- **Body**:

```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

#### Logout User

- **GET** `/api/v1/logout`
- **Auth**: Required (token in cookies)

#### Get User Details

- **GET** `/api/v1/me`
- **Auth**: Required

#### Update Password

- **PUT** `/api/v1/password/update`
- **Auth**: Required
- **Body**:

```json
{
  "oldPassword": "oldpass123",
  "newPassword": "newpass123",
  "confirmPassword": "newpass123"
}
```

#### Forgot Password

- **POST** `/api/v1/password/forgot`
- **Body**:

```json
{
  "email": "john@example.com"
}
```

#### Reset Password

- **PUT** `/api/v1/password/reset/:token`
- **Body**:

```json
{
  "password": "newpass123",
  "confirmPassword": "newpass123"
}
```

### Product Routes

#### Get All Products

- **GET** `/api/v1/products`
- **Query Params**: `keyword`, `category`, `ratings` (optional)
- **Auth**: Not required

#### Get Product Details

- **GET** `/api/v1/product/:id`
- **Auth**: Not required

#### Create Product (Admin Only)

- **POST** `/api/v1/product/new`
- **Auth**: Required (Admin role)
- **Body**:

```json
{
  "name": "Product Name",
  "description": "Product description",
  "price": 1200,
  "category": "Electronics",
  "stock": 50,
  "images": [
    {
      "public_id": "sample_id",
      "url": "image_url"
    }
  ]
}
```

#### Update Product (Admin Only)

- **PUT** `/api/v1/product/:id`
- **Auth**: Required (Admin role)
- **Body**: Same as create product

#### Delete Product (Admin Only)

- **DELETE** `/api/v1/product/:id`
- **Auth**: Required (Admin role)

### Review Routes

#### Create/Update Product Review

- **PUT** `/api/v1/review`
- **Auth**: Required
- **Body**:

```json
{
  "rating": 4,
  "comment": "Great product!",
  "productId": "product_id"
}
```

#### Get All Reviews of a Product

- **GET** `/api/v1/reviews/:productId`
- **Auth**: Not required

#### Delete Review

- **DELETE** `/api/v1/review`
- **Auth**: Required
- **Query Params**: `id` (review id), `productId` (product id)

## Project Structure

```
MERN-Project/
├── backend/
│   ├── config/
│   │   ├── config.env
│   │   └── database.js
│   ├── controllers/
│   │   ├── productController.js
│   │   └── userController.js
│   ├── middleware/
│   │   ├── auth.js
│   │   ├── catchAsyncErrors.js
│   │   └── error.js
│   ├── models/
│   │   ├── productModel.js
│   │   └── userModel.js
│   ├── routes/
│   │   ├── productRoute.js
│   │   └── userRoute.js
│   ├── utils/
│   │   ├── apifeatures.js
│   │   ├── errorHandler.js
│   │   ├── jwtToken.js
│   │   └── sendEmail.js
│   ├── app.js
│   └── server.js
├── frontend/ (to be implemented)
├── .gitignore
├── package.json
└── Readme.md
```

## Error Handling

The application includes comprehensive error handling with appropriate HTTP status codes:

- **400**: Bad Request (validation errors)
- **401**: Unauthorized (authentication required or failed)
- **403**: Forbidden (insufficient permissions)
- **404**: Not Found (resource not found)
- **500**: Internal Server Error

## Future Enhancements

- [ ] Frontend implementation with React
- [ ] Payment integration (Stripe/PayPal)
- [ ] Order management system
- [ ] User profile management
- [ ] Product image upload
- [ ] Advanced filtering and search
- [ ] Admin dashboard
- [ ] Email notifications

## License

ISC

## Author

Aneela Fatima

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
