# SynergySphere - Advanced Team Collaboration Platform

A comprehensive team collaboration platform built with Next.js, TypeScript, and Prisma. SynergySphere helps teams stay organized, communicate better, and manage resources effectively.

## 🚀 Features

### Core MVP Features
- **User Authentication** - Secure registration, login, and logout
- **Project Management** - Create, view, and manage projects
- **Team Members** - Add and invite team members with role-based access
- **Task Management** - Create, assign, and track tasks with status updates
- **Project Communication** - Threaded discussions for projects and tasks
- **Notifications** - Real-time notifications for important events
- **Task Visualization** - Progress bars and Kanban board view
- **User Profile & Settings** - Manage user information and preferences

### UI/UX Features
- **Mobile-First Design** - Responsive design that works on all devices
- **Desktop Command Center** - Comprehensive dashboard for project managers
- **Intuitive Interface** - Clean, modern UI with excellent UX
- **Real-time Updates** - Live notifications and status updates

## 🛠️ Tech Stack

- **Frontend**: Next.js 15, React 18, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes, NextAuth.js
- **Database**: PostgreSQL with Prisma ORM
- **State Management**: React Query (TanStack Query)
- **UI Components**: Radix UI primitives
- **Authentication**: NextAuth.js with credentials provider
- **Real-time**: WebSocket support (Socket.IO)
- **Icons**: Lucide React

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Node.js 18+ 
- npm or yarn
- PostgreSQL database

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd synergysphere
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Setup

Create a `.env` file in the root directory:

```env
# Database
DATABASE_URL="postgresql://username:password@localhost:5432/synergysphere?schema=public"

# NextAuth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret-key-here"

# Email (for development)
EMAIL_SERVER_HOST="smtp.gmail.com"
EMAIL_SERVER_PORT=587
EMAIL_SERVER_USER="your-email@gmail.com"
EMAIL_SERVER_PASSWORD="your-app-password"
EMAIL_FROM="your-email@gmail.com"
```

### 4. Database Setup

```bash
# Generate Prisma client
npx prisma generate

# Push schema to database
npm run db:push

# Seed the database with demo data
npm run db:seed
```

### 5. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🎯 Demo Accounts

The seed script creates three demo accounts:

- **John Doe**: john.doe@example.com / password123
- **Jane Smith**: jane.smith@example.com / password123  
- **Mike Wilson**: mike.wilson@example.com / password123

## 📱 Mobile-First Design

SynergySphere is designed with a mobile-first approach:

- **Mobile**: Lightweight, quick interactions for on-the-go task management
- **Desktop**: Command center view with comprehensive project overview
- **Responsive**: Seamless experience across all screen sizes

## 🏗️ Project Structure

```
src/
├── app/                    # Next.js app directory
│   ├── api/               # API routes
│   ├── auth/              # Authentication pages
│   ├── dashboard/         # Dashboard page
│   └── projects/          # Project pages
├── components/            # React components
│   ├── ui/               # Reusable UI components
│   └── ...               # Feature components
├── lib/                  # Utility functions
│   ├── auth.ts           # NextAuth configuration
│   ├── prisma.ts         # Prisma client
│   └── utils.ts          # Helper functions
└── types/                # TypeScript type definitions
```

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run db:push` - Push Prisma schema to database
- `npm run db:seed` - Seed database with demo data
- `npm run db:studio` - Open Prisma Studio

## 🚀 Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy!

### Database Setup for Production

For production, use a managed PostgreSQL service:
- **Vercel Postgres** (recommended for Vercel)
- **Railway**
- **Supabase**
- **PlanetScale**

## 🎨 Key Features Explained

### Dashboard
- Project overview with progress tracking
- Quick stats and metrics
- Recent activity feed
- Mobile-optimized navigation

### Project Management
- Create and manage multiple projects
- Team member management with roles
- Project-specific discussions
- Progress visualization

### Task Management
- Create tasks with descriptions, due dates, and priorities
- Assign tasks to team members
- Track task status (To Do, In Progress, Done)
- Kanban board view for visual task management
- Task comments and discussions

### Notifications
- Real-time notifications for task assignments
- Deadline reminders
- Discussion updates
- Project invitations

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/your-repo/issues) page
2. Create a new issue with detailed information
3. Contact the development team

## 🔮 Future Enhancements

- Real-time collaboration features
- File sharing and document management
- Advanced reporting and analytics
- Mobile app (React Native)
- Integration with external tools (Slack, GitHub, etc.)
- Advanced notification preferences
- Time tracking and productivity metrics

---

Built with ❤️ using Next.js, TypeScript, and modern web technologies.
