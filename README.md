# supabase setup file is listed below.
# 🚀 Telecom Device Management System

A comprehensive web application for managing telecom devices, locations, utilization logs, and system alerts. Built with React, TypeScript, PostgreSQL, and Express.js.

## ✨ Features

### 📊 Dashboard
- Real-time statistics and metrics
- Device utilization charts
- Recent alerts overview
- System health monitoring

### 🔧 Device Management
- Add, edit, and delete devices
- Device status tracking (Active, Inactive, Maintenance, Decommissioned)
- Serial number and model management
- Purchase date tracking

### 📍 Location Management
- Manage physical locations
- Address and city information
- Device-location relationships

### 📈 Utilization Logs
- Track device usage hours
- Date-based logging
- Interactive charts with tooltips
- Device-specific utilization tracking

### 🚨 Alert System
- System alerts and notifications
- Alert severity levels (High, Medium, Low, Critical)
- Alert status management

### 👥 User Management
- Role-based access control
- Admin, Manager, and Technician roles
- User authentication and authorization

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI framework
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Styling
- **Recharts** - Data visualization
- **React Router** - Navigation
- **React Hot Toast** - Notifications

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **PostgreSQL** - Database
- **pg** - PostgreSQL client

### Development Tools
- **ESLint** - Code linting
- **TypeScript** - Type checking
- **Vite HMR** - Hot module replacement

## 📋 Prerequisites

Before running this application, make sure you have:

- **Node.js** (v16 or higher)
- **PostgreSQL** (v12 or higher)
- **npm** or **yarn** package manager

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd device-management-system
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Database Setup

#### PostgreSQL Configuration
Make sure PostgreSQL is running on your system with the following details:
- **Host**: localhost
- **Port**: 5432
- **Database**: telecom_device_management
- **Username**: postgres
- **Password**: 111111

#### Create Database
```sql
CREATE DATABASE telecom_device_management;
```

#### Initialize Database Schema
The database schema will be automatically created when you start the backend server for the first time.

### 4. Environment Variables
Create a `.env` file in the root directory (optional - defaults are provided):
```env
VITE_DEMO_ADMIN_EMAIL=admin@telecom.demo
VITE_DEMO_ADMIN_PASSWORD=demo123
```

### 5. Start the Application

#### Start Backend Server
```bash
node server.cjs
```
The backend will run on `http://localhost:3001`

#### Start Frontend Development Server
```bash
npm run dev
```
The frontend will run on `http://localhost:5173`

## 📁 Project Structure

```
device-management-system/
├── src/
│   ├── components/
│   │   ├── auth/           # Authentication components
│   │   ├── dashboard/      # Dashboard components
│   │   ├── layout/         # Layout components
│   │   └── ui/             # Reusable UI components
│   ├── contexts/           # React contexts
│   ├── lib/                # Utility libraries
│   ├── pages/              # Page components
│   └── types/              # TypeScript type definitions
├── server.cjs              # Backend Express server
├── package.json
└── README.md
```

## 🗄️ Database Schema

### Tables

#### Users
- `id` (UUID, Primary Key)
- `email` (String, Unique)
- `role` (Enum: admin, manager, technician)
- `created_at` (Timestamp)

#### Devices
- `id` (UUID, Primary Key)
- `device_name` (String)
- `type` (String: router, switch, server, etc.)
- `status` (String: Active, Inactive, Maintenance, Decommissioned)
- `serial_number` (String, Unique)
- `model` (String)
- `purchase_date` (Date)
- `location_id` (UUID, Foreign Key)
- `created_at` (Timestamp)
- `updated_at` (Timestamp)

#### Locations
- `id` (UUID, Primary Key)
- `location_name` (String)
- `address` (String)
- `city` (String)
- `country` (String)
- `created_at` (Timestamp)
- `updated_at` (Timestamp)

#### Utilization Logs
- `id` (UUID, Primary Key)
- `device_id` (UUID, Foreign Key)
- `hours_used` (Integer)
- `date` (Date)
- `notes` (Text)
- `logged_by` (UUID, Foreign Key)
- `created_at` (Timestamp)

#### System Alerts
- `id` (UUID, Primary Key)
- `alert` (String)
- `description` (Text)
- `type` (String: maintenance, low_stock, end_of_life, system)
- `severity` (String: high, medium, low, critical)
- `status` (String: Active, Resolved)
- `created_at` (Timestamp)

## 🔧 API Endpoints

### Devices
- `GET /api/devices` - Get all devices
- `POST /api/devices` - Create new device
- `PUT /api/devices/:id` - Update device
- `DELETE /api/devices/:id` - Delete device

### Locations
- `GET /api/locations` - Get all locations
- `POST /api/locations` - Create new location
- `PUT /api/locations/:id` - Update location
- `DELETE /api/locations/:id` - Delete location

### Utilization Logs
- `GET /api/utilization-logs` - Get all utilization logs
- `POST /api/utilization-logs` - Create new utilization log
- `PUT /api/utilization-logs/:id` - Update utilization log
- `DELETE /api/utilization-logs/:id` - Delete utilization log

### Alerts
- `GET /api/alerts` - Get all alerts
- `POST /api/alerts` - Create new alert
- `PUT /api/alerts/:id` - Update alert

### Dashboard
- `GET /api/dashboard/stats` - Get dashboard statistics
- `GET /api/dashboard/device-types` - Get device type statistics
- `GET /api/dashboard/monthly-usage` - Get monthly usage data

## 🎯 Usage

### Adding Devices
1. Navigate to the Devices page
2. Click the "+" button to add a new device
3. Fill in device details (name, type, status, serial number, model, purchase date)
4. Select a location from the dropdown
5. Click "Add Device"

### Logging Utilization
1. Go to the Utilization Logs page
2. Click "Log Usage" button
3. Select a device from the dropdown
4. Enter hours used and date
5. Add optional notes
6. Click "Log Usage"

### Managing Locations
1. Navigate to the Locations page
2. Click "+" to add a new location
3. Fill in location details (name, address, city, country)
4. Click "Add Location"

## 🔐 Authentication

The application includes a demo authentication system:
- **Email**: admin@telecom.demo
- **Password**: demo123
- **Role**: Admin

Users are automatically logged in on application startup for demo purposes.

## 🚀 Deployment

### Production Build
```bash
npm run build
```

### Backend Deployment
1. Ensure PostgreSQL is accessible
2. Update database connection settings in `server.cjs`
3. Deploy the server to your hosting platform
4. Set up environment variables for production

### Frontend Deployment
1. Build the application: `npm run build`
2. Deploy the `dist` folder to your static hosting service
3. Update API endpoints to point to your production backend

## 🐛 Troubleshooting

### Common Issues

#### Database Connection Issues
- Ensure PostgreSQL is running
- Check database credentials
- Verify database exists

#### Port Conflicts
- Backend runs on port 3001
- Frontend runs on port 5173
- Change ports in configuration if needed

#### UUID Errors
- Ensure all foreign key references use valid UUIDs
- Check database schema initialization

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 📞 Support

For support and questions:
- Create an issue in the repository
- Contact the development team

## 🔄 Version History

- **v1.0.0** - Initial release with core functionality
- Device management
- Location management
- Utilization logging
- Dashboard and analytics
- Alert system

## supabase setup
# 🚀 Supabase Setup Guide

This guide explains how to set up Supabase for your Telecom Device Management System when you're ready to switch from PostgreSQL to Supabase.

## 📋 Prerequisites

- Supabase account (sign up at [supabase.com](https://supabase.com))
- Supabase CLI installed (`npm install -g supabase`)
- Node.js and npm installed

## 🛠️ Setup Steps

### 1. Create Supabase Project

1. Go to [supabase.com](https://supabase.com) and sign in
2. Click "New Project"
3. Choose your organization
4. Enter project details:
   - **Name**: `telecom-device-management`
   - **Database Password**: Choose a strong password
   - **Region**: Select the closest region to your users
5. Click "Create new project"
6. Wait for the project to be ready (usually 2-3 minutes)

### 2. Get Project Credentials

1. Go to your project dashboard
2. Navigate to **Settings** → **API**
3. Copy the following values:
   - **Project URL** (e.g., `https://your-project.supabase.co`)
   - **anon public** key
   - **service_role** key (keep this secret!)

### 3. Update Environment Variables

1. Copy `env.example` to `.env`:
   ```bash
   cp env.example .env
   ```

2. Update the `.env` file with your Supabase credentials:
   ```env
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-key-here
   ```

### 4. Initialize Supabase Locally

1. Initialize Supabase in your project:
   ```bash
   supabase init
   ```

2. Link to your remote project:
   ```bash
   supabase link --project-ref your-project-ref
   ```

3. Copy the migration file:
   ```bash
   cp supabase/migrations/20250101000000_initial_schema.sql supabase/migrations/
   ```

### 5. Run Database Migration

1. Apply the migration to your Supabase database:
   ```bash
   supabase db push
   ```

2. Or run the SQL directly in the Supabase SQL Editor:
   - Go to **SQL Editor** in your Supabase dashboard
   - Copy and paste the contents of `supabase/migrations/20250101000000_initial_schema.sql`
   - Click "Run"

### 6. Deploy Edge Functions (Optional)

If you want to use the advanced analytics functions:

1. Deploy the device utilization function:
   ```bash
   supabase functions deploy device-utilization
   ```

2. Deploy the device alerts function:
   ```bash
   supabase functions deploy device-alerts
   ```

### 7. Update Your Application

To switch from PostgreSQL to Supabase:

1. **Install Supabase dependencies**:
   ```bash
   npm install @supabase/supabase-js
   ```

2. **Update your API service**:
   - Replace `src/lib/api-service.ts` with `src/lib/supabase-api-service.ts`
   - Or gradually migrate by updating imports

3. **Update authentication**:
   - Replace `src/contexts/AuthContext.tsx` with `src/contexts/SupabaseAuthContext.tsx`
   - Update your App.tsx to use the new context

4. **Update environment variables**:
   - Make sure your `.env` file has the correct Supabase credentials

## 🔧 Configuration

### Row Level Security (RLS)

The migration includes basic RLS policies. You may want to customize them based on your needs:

1. Go to **Authentication** → **Policies** in your Supabase dashboard
2. Review and modify the policies for each table
3. Consider adding more specific policies based on user roles

### Real-time Subscriptions

The Supabase setup includes real-time subscriptions for:
- Device changes
- Utilization log updates
- Alert notifications

To use them, import the subscription functions from `src/lib/supabase.ts`:

```typescript
import { subscribeToDevices, subscribeToUtilizationLogs } from '../lib/supabase'

// Subscribe to device changes
const subscription = subscribeToDevices((payload) => {
  console.log('Device changed:', payload)
})
```

### Storage (Optional)

If you want to add file uploads (device images, documents):

1. Go to **Storage** in your Supabase dashboard
2. Create buckets:
   - `device-images` (public)
   - `documents` (private)
3. Update the storage policies as needed

## 🚀 Advanced Features

### Edge Functions

The included Edge Functions provide:

1. **Device Utilization Analytics** (`device-utilization`):
   - Utilization trends over time
   - Device efficiency metrics
   - Peak usage patterns
   - Utilization summary

2. **Automated Alerts** (`device-alerts`):
   - Low/high utilization alerts
   - Maintenance due alerts
   - End-of-life warnings
   - Automated alert generation

### Usage Examples

```typescript
// Get utilization trends
const response = await fetch('/functions/v1/device-utilization?action=utilization-trends')
const data = await response.json()

// Generate all alerts
const response = await fetch('/functions/v1/device-alerts?action=generate-alerts')
const data = await response.json()
```

## 🔄 Migration Strategy

### Gradual Migration

1. **Phase 1**: Set up Supabase alongside PostgreSQL
2. **Phase 2**: Migrate read operations to Supabase
3. **Phase 3**: Migrate write operations to Supabase
4. **Phase 4**: Remove PostgreSQL dependencies

### Data Migration

To migrate existing data from PostgreSQL to Supabase:

1. Export data from PostgreSQL:
   ```bash
   pg_dump -h localhost -U postgres -d telecom_device_management > backup.sql
   ```

2. Transform the data to match Supabase schema
3. Import using Supabase dashboard or API

## 🛡️ Security Considerations

1. **API Keys**: Never commit your service role key to version control
2. **RLS Policies**: Review and test all Row Level Security policies
3. **CORS**: Configure CORS settings for your domain
4. **Rate Limiting**: Consider implementing rate limiting for API calls

## 📊 Monitoring

1. **Database**: Monitor database performance in the Supabase dashboard
2. **API**: Check API usage and limits
3. **Functions**: Monitor Edge Function execution and logs
4. **Auth**: Track authentication events and user activity

## 🆘 Troubleshooting

### Common Issues

1. **Connection Issues**:
   - Check your project URL and API keys
   - Verify your project is active and not paused

2. **Migration Errors**:
   - Check the SQL syntax in the migration file
   - Ensure all required extensions are enabled

3. **RLS Issues**:
   - Test policies with different user roles
   - Check if policies are properly enabled

4. **Function Deployment**:
   - Ensure you're logged in to Supabase CLI
   - Check function logs for errors

### Getting Help

- [Supabase Documentation](https://supabase.com/docs)
- [Supabase Discord](https://discord.supabase.com)
- [GitHub Issues](https://github.com/supabase/supabase/issues)

## 🎉 You're Ready!

Once you've completed these steps, your Telecom Device Management System will be running on Supabase with:

- ✅ Real-time database updates
- ✅ Built-in authentication
- ✅ Row Level Security
- ✅ Edge Functions for advanced analytics
- ✅ Automated alert generation
- ✅ File storage capabilities
- ✅ Scalable infrastructure

Happy coding! 🚀


---

**Built with ❤️ for Telecom Device Management**
# demo1
# demo2
