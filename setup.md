# SynergySphere Setup Guide

## Quick Start

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Set up Environment Variables**
   Create a `.env.local` file in the root directory:
   ```env
   # Database
   DATABASE_URL="postgresql://username:password@localhost:5432/synergysphere?schema=public"
   
   # NextAuth
   NEXTAUTH_URL="http://localhost:3000"
   NEXTAUTH_SECRET="your-secret-key-here-change-in-production"
   
   # Email (for development)
   EMAIL_SERVER_HOST="smtp.gmail.com"
   EMAIL_SERVER_PORT=587
   EMAIL_SERVER_USER="your-email@gmail.com"
   EMAIL_SERVER_PASSWORD="your-app-password"
   EMAIL_FROM="your-email@gmail.com"
   ```

3. **Set up Database**
   ```bash
   # Generate Prisma client
   npx prisma generate
   
   # Push schema to database
   npm run db:push
   
   # Seed with demo data
   npm run db:seed
   ```

4. **Start Development Server**
   ```bash
   npm run dev
   ```

5. **Open in Browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## Demo Accounts

After seeding, you can use these accounts:
- **John Doe**: john.doe@example.com / password123
- **Jane Smith**: jane.smith@example.com / password123  
- **Mike Wilson**: mike.wilson@example.com / password123

## Features Available

✅ **Completed MVP Features:**
- User Authentication (Register, Login, Logout)
- Project Management (Create, View, Manage)
- Team Members (Add/Invite with Roles)
- Task Management (Create, Assign, Update Status)
- Project Communication (Threaded Discussions)
- Notifications (In-app for tasks, assignments, comments)
- Task Visualization (Progress bars, Kanban board)
- User Profile & Settings
- Mobile-First Responsive Design
- Desktop Command Center View

## Troubleshooting

### Build Issues
- Make sure all dependencies are installed: `npm install`
- Check TypeScript errors: `npm run lint`
- Verify environment variables are set correctly

### Database Issues
- Ensure PostgreSQL is running
- Check DATABASE_URL in .env.local
- Run `npx prisma db push` to sync schema

### Authentication Issues
- Verify NEXTAUTH_SECRET is set
- Check NEXTAUTH_URL matches your domain
- Ensure user passwords are properly hashed

## Next Steps

1. Set up a PostgreSQL database
2. Configure environment variables
3. Run the seed script to populate demo data
4. Start the development server
5. Test all features with demo accounts

The application is now ready for development and testing!
