# AuthApp - Complete Authentication System

A complete authentication system built with Next.js 15, featuring secure login, signup, and user management with beautiful, responsive UI.

## 🚀 Features

- **Secure Authentication**: JWT-based authentication with password hashing
- **User Management**: Complete user registration and login system
- **Responsive Design**: Beautiful, modern UI that works on all devices
- **Form Validation**: Client-side and server-side validation
- **Protected Routes**: Secure API endpoints with authentication middleware
- **Modern Tech Stack**: Built with Next.js 15, React 19, and Tailwind CSS

## 🛠️ Tech Stack

- **Frontend**: Next.js 15, React 19, Tailwind CSS
- **Backend**: Next.js API Routes
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs
- **Styling**: Tailwind CSS

## 📁 Project Structure

```
src/
├── app/
│   ├── api/
│   │   └── auth/
│   │       ├── login/
│   │       │   └── route.js
│   │       ├── signup/
│   │       │   └── route.js
│   │       └── me/
│   │           └── route.js
│   ├── login/
│   │   └── page.js
│   ├── signup/
│   │   └── page.js
│   ├── dashboard/
│   │   └── page.js
│   ├── layout.js
│   ├── page.js
│   └── globals.css
├── components/
│   └── ui/
│       ├── Button.js
│       ├── Input.js
│       └── Card.js
├── lib/
│   ├── auth.js
│   └── db.js
└── models/
    └── User.js
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- MongoDB (local or cloud)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd my-next-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp env.example .env.local
   ```
   
   Edit `.env.local` and add your configuration:
   ```env
   MONGODB_URI=mongodb://localhost:27017/next-auth-app
   JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
   NODE_ENV=development
   ```

4. **Start MongoDB**
   - If using local MongoDB, make sure it's running
   - Or use MongoDB Atlas (cloud service)

5. **Run the development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 📱 Pages & Features

### Home Page (`/`)
- Landing page with feature overview
- Navigation to login and signup
- Responsive design with modern UI

### Login Page (`/login`)
- Email and password authentication
- Form validation
- Error handling
- Redirect to dashboard on success

### Signup Page (`/signup`)
- User registration with name, email, and password
- Password confirmation
- Form validation
- Automatic login after successful registration

### Dashboard (`/dashboard`)
- Protected route (requires authentication)
- User information display
- Logout functionality
- Responsive layout

## 🔐 API Endpoints

### Authentication Routes

#### POST `/api/auth/signup`
Register a new user
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

#### POST `/api/auth/login`
Login with existing credentials
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

#### GET `/api/auth/me`
Get current user information (requires authentication)
- Headers: `Authorization: Bearer <token>`

## 🎨 UI Components

### Button Component
```jsx
<Button variant="primary" size="lg" loading={false}>
  Click Me
</Button>
```

### Input Component
```jsx
<Input 
  label="Email" 
  type="email" 
  error={errors.email}
  placeholder="Enter your email"
/>
```

### Card Component
```jsx
<Card className="p-6">
  <h2>Card Title</h2>
  <p>Card content</p>
</Card>
```

## 🔒 Security Features

- **Password Hashing**: All passwords are hashed using bcryptjs
- **JWT Tokens**: Secure token-based authentication
- **Input Validation**: Both client-side and server-side validation
- **Protected Routes**: API endpoints protected with authentication middleware
- **Error Handling**: Comprehensive error handling and user feedback

## 📱 Responsive Design

The application is fully responsive and works on:
- Desktop computers
- Tablets
- Mobile phones
- All modern browsers

## 🚀 Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy!

### Other Platforms
- Netlify
- Railway
- Heroku
- AWS

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

If you encounter any issues or have questions:
1. Check the documentation
2. Search existing issues
3. Create a new issue with detailed information

## 🔄 Updates

Stay updated with the latest features and security patches by:
- Following the repository
- Checking for updates regularly
- Reading the changelog

---

Built with ❤️ using Next.js and modern web technologies.
