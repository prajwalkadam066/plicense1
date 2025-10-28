# Overview

LicenseHub is an enterprise software license management system designed to track, monitor, and manage software licenses efficiently. It offers features like automated expiry notifications, multi-currency cost tracking, client management, and detailed reporting. The system aims to centralize software procurement, renewal cycles, and compliance tracking to streamline operations and enhance regulatory adherence.

# Recent Changes

**October 28, 2025** - Fixed Automatic Email Delivery for Inbox (Not Spam):
- ✅ Updated existing SimpleMailService.php with enhanced email headers to ensure inbox delivery
- ✅ Improved automatic email system with proper authentication markers (Message-ID, Date, Return-Path, List-Unsubscribe)
- ✅ Implemented multipart emails (HTML + plain text) with quoted-printable encoding for spam prevention
- ✅ Added professional HTML email template with color-coded urgency levels
- ✅ Automatic emails triggered based on notification settings (45, 30, 15, 7, 5, 1, 0 days, expired)
- ✅ Emails sent to both client and admin automatically
- ✅ User preference: Simple PHP mail() solution without SMTP or external services
- ✅ Removed manual email page - using only automatic license expiration emails

**October 27, 2025** - Migrated to Resend Email Service:
- ✅ Successfully migrated project to Replit environment with all npm packages installed
- ✅ Configured MySQL database connection using secure Replit Secrets (MYSQL_HOST, MYSQL_DATABASE, MYSQL_USER, MYSQL_PASSWORD, MYSQL_PORT)
- ✅ **Migrated email sending from Replit Mail connector to Resend API using environment variables**
- ✅ **Updated resendClient.ts to use RESEND_API_KEY and RESEND_FROM_EMAIL from Replit Secrets**
- ✅ **Added rate limiting protection (600ms delay between emails) to prevent Resend API throttling**
- ✅ **Email system now supports any email domain - sends to client email + admin email**
- ✅ Configured automatic and manual email notifications for license expiry
- ✅ Email system automatically sends to both client email addresses AND admin email for every notification
- ✅ All notification activities logged in database with full audit trail
- ✅ Verified automatic scheduler runs at configured time

**Important Note**: To send emails, you must:
1. Set up a Resend account at https://resend.com
2. Verify your domain OR use Resend's test domain (onboarding@resend.dev)
3. Add RESEND_API_KEY and RESEND_FROM_EMAIL to Replit Secrets
4. If using a custom domain in RESEND_FROM_EMAIL, verify it in Resend dashboard first

**October 17, 2025** - Fixed and Enhanced Email Notification System:
- ✅ Added ADMIN_EMAIL secret to receive copies of all license expiration notifications
- ✅ Updated NotificationCenter page to use correct Node.js API endpoints (/api/notifications/check-expiring-licenses)
- ✅ Added "Clear Today's Log" button to allow re-sending emails without duplicates
- ✅ Added comprehensive troubleshooting documentation panel for spam folder issues

**October 16, 2025** - Simplified Client Form to Focus on Core Fields:
- ✅ Commented out `mode_of_payment`, `amount`, and `quantity` fields from Client interface
- ✅ Removed these fields from form data state and submission logic
- ✅ Retained only Currency field for payment-related information
- ✅ Client form now focuses on: Basic Information (name, contact, email, phone, company, address) and Tax & Compliance (GST treatment, source of supply, GST number, currency)
- ✅ Form validation and submission work correctly without the removed fields
- ✅ Editing existing clients continues to function properly with no data loss

**October 16, 2025** - Added Currency Column to Clients Table:
- ✅ Added Currency column to the clients table display (shows between GST Number and Actions)
- ✅ Displays currency code and symbol (e.g., "INR (₹)") for each client
- ✅ Currency data fetched from currencies table and matched with client's currency_id
- ✅ Graceful fallback showing "-" when no currency is assigned
- ✅ Updated table colspan for loading and empty states to accommodate new column
- ✅ Currency field already connected to Add Client form in Tax & Compliance section

**October 16, 2025** - Added Currency Dropdown to Client Tax & Compliance Section:
- ✅ Added Currency dropdown in Tax & Compliance section (after GST Number field)
- ✅ Fetches currencies from /api/currencies endpoint
- ✅ Displays format: "Currency Code – Currency Name (Symbol)" (e.g., "INR – Indian Rupee (₹)")
- ✅ Uses existing currency_id field from database (no schema changes needed)
- ✅ Dropdown properly populates during client edit flows
- ✅ Gracefully handles API failures without blocking the form
- ✅ Follows existing React patterns and component structure

**October 16, 2025** - Added Auto-Generated Serial Numbers for Clients:
- ✅ Added serial_no column (INT AUTO_INCREMENT) to clients table via database migration
- ✅ Existing clients automatically assigned sequential serial numbers (starting from 1)
- ✅ New clients will automatically receive incrementing serial numbers
- ✅ Updated Client TypeScript interface to include serial_no field
- ✅ Updated Clients.tsx to display Serial No in the table (replaced index counter)
- ✅ Serial numbers are purely for display and identification purposes
- ✅ API automatically returns serial_no in client responses

**October 16, 2025** - Completed PAN to GST Migration:
- ✅ Migrated database schema from 'pan' (10-char) to 'gst' (15-char) columns across clients, vendors, and license_purchases tables
- ✅ Updated all Node.js backend APIs (server/index.ts) to use 'gst' field in INSERT, UPDATE, and SELECT queries
- ✅ Updated all PHP backend APIs (api/licenses.php, api/clients.php) to use 'gst' field
- ✅ Updated PHP controllers (VendorsController.php, ClientController.php) for 'gst' field handling
- ✅ Updated frontend components (Clients.tsx) to display "GST Number" labels instead of "PAN"
- ✅ Updated AddLicenseModal component with 15-character GST Number input field
- ✅ Fixed notification settings error - removed reference to non-existent notification_time column
- ✅ All create, update, and display operations now use GST Number format throughout the application

**October 15, 2025** - Fixed cPanel Vendor Page 404 and 500 Errors:
- ✅ Resolved 404 "Not Found" errors for vendor page on cPanel deployment
- ✅ Fixed "Unexpected token '<', "<!DOCTYPE "... is not valid JSON" error
- ✅ Resolved 500 "Internal server error" by fixing `/License/api/` path handling in `api/index.php`
- ✅ Fixed critical 500 error caused by JWT_SECRET check in `api/config/constants.php` - removed production check since JWT isn't used (session-based auth is used instead)
- ✅ Updated `api/.htaccess` to route all API requests through `index.php` router
- ✅ Modified `cpanel.htaccess` to let the API folder handle its own routing
- ✅ Fixed API endpoint routing - now properly uses controller pattern instead of looking for individual PHP files
- ✅ Added path prefix handling for `/License/api/` URLs in router (previously only handled `/lms/api/` and `/api/`)
- ✅ Created comprehensive deployment guide (CPANEL_VENDOR_FIX.md) with clear instructions
- ✅ All API endpoints (vendors, clients, licenses, currencies, notification-settings) now work correctly on cPanel

**October 15, 2025** - Fixed Vendor Data Display and Field Issues:
- ✅ Resolved vendor field display issues - GST Treatment and other fields now show correctly
- ✅ Fixed JSON parsing error on cPanel deployment for vendors endpoint
- ✅ Implemented normalizeOptional helper in VendorsController to properly handle empty fields
- ✅ Empty strings are now converted to NULL in the database instead of being stored as empty strings
- ✅ Updated frontend display logic to properly differentiate between NULL and actual empty values
- ✅ Vendor information (Contact Person, Email, Phone, Company, Address, GST Treatment, Source of Supply, GST Number, Payment Mode) now displays correctly

**October 15, 2025** - Fixed Client Data Display and Update Issues:
- ✅ Resolved "Client ID is required" error when updating clients on cPanel deployment
- ✅ Fixed N/A display issue - client data now shows correctly in the table
- ✅ Updated PHP API to extract client ID from URL path (/api/clients/{id}) in addition to request body
- ✅ Modified optional field handling to preserve actual string values instead of converting to NULL
- ✅ Improved frontend display logic to properly differentiate between empty and missing data
- ✅ Client information (Contact Person, Company, Address, GST Treatment, Source of Supply, GST Number) now displays correctly after adding or updating

**October 15, 2025** - Fixed Vendors API Endpoint Errors:
- ✅ Resolved "Endpoint not found" error on Replit and "Unexpected token '<'" error on cPanel
- ✅ Created missing API infrastructure (utils/Response.php, middleware/CORS.php)
- ✅ Built complete controller-based API system with VendorsController
- ✅ Implemented RESTful routing with path-based IDs (/api/vendors/{id})
- ✅ Standardized API responses across all endpoints
- ✅ Fixed environment detection for Replit development mode
- ✅ Vendors endpoint now returns proper JSON: `{"success":true,"message":"Vendors retrieved successfully","data":[]}`

**October 15, 2025** - Fixed Client Name Display Issue:
- ✅ Fixed "No Client" display bug in Licenses table
- ✅ Changed data accessor from `client_name` to `client?.name` to match API response structure
- ✅ Updated setup_mysql_database.sql with complete schema
- ✅ Added 45_days and 7_days notification types to email_notifications table
- ✅ Added all notification day columns (45, 30, 15, 7, 5, 1, 0) to notification_settings table
- ✅ Client names now display correctly throughout the application

**October 15, 2025** - Resolved cPanel Data Fetching Issues:
- ✅ Fixed .htaccess configuration for /License/ subdirectory deployment
- ✅ Updated RewriteBase from `/` to `/License/` for correct routing
- ✅ Fixed API path exclusion from `/api/` to `/License/api/`
- ✅ Created deployment guide (CPANEL_DEPLOYMENT_FIX_GUIDE.md)
- ✅ Data fetching now works correctly on cPanel deployment

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript.
- **Styling**: Tailwind CSS, supporting dark mode and responsive design.
- **State Management**: React Hooks.
- **Routing**: React Router DOM for SPA navigation.
- **Build Tool**: Vite.
- **Component Structure**: Modular, with reusable components.

## Backend Architecture
- **Runtime**: PHP 8.4.10 for native PHP API support.
- **API Design**: RESTful endpoints with CORS support.
- **Authentication**: Session-based authentication using bcrypt for password hashing.
- **Database Driver**: `mysqli` for cPanel MySQL.
- **Email Notifications**: PHPMailer SMTP integration for automated expiry notifications.

## Data Storage Solutions
- **Primary Database**: MySQL (cPanel hosted).
- **Key Tables**: `users`, `license_purchases`, `clients`, `currencies`, `email_notifications`, `notification_settings`, `vendors`, `tools`, `license_allocations`.

## Authentication & Authorization
- **Authentication**: Email/password with bcrypt hashing.
- **Session Management**: Basic session handling.
- **User Roles**: Supports Admin, Accounts, and User roles with CRUD permission controls.

## Notification System Architecture
- **Email Provider**: PHPMailer SMTP with environment-based credentials.
- **Trigger Points**: Configurable days before license expiry (e.g., 45, 30, 15, 7, 5, 1, 0, expired).
- **Delivery Method**: Rich HTML email notifications with urgency-based color coding.
- **Recipients**: Both admin (via `ADMIN_EMAIL` env var) and client email addresses.
- **Automated Scheduler**: Background service runs daily at user-configured time to check and send notifications.
- **Configuration UI**: Web-based settings interface in NotificationCenter for time and notification day configuration.
- **Duplicate Prevention**: Database-backed tracking prevents sending duplicate notifications.
- **Tracking & Logging**: `email_notifications` table logs all sent/failed emails.

## UI/UX Decisions
- **Design Template**: Admin dashboard template.
- **Theming**: Dark mode support via Tailwind CSS.
- **Forms**: Multi-step license form, direct input fields for clients/vendors, comprehensive forms for vendor and client details.
- **Currency Display**: Prioritizes INR display with real-time conversion for non-INR currencies.

## Technical Implementations
- **Cross-platform Compatibility**: `cross-env` for environment variables.
- **Automated Client/Vendor Creation**: License form automatically creates client and vendor records if new.
- **Data Validation**: Robust validation for fields (e.g., GST Number with 15-character alphanumeric format).

# External Dependencies

## Core Services
- **cPanel MySQL Database**: Primary database storage.
- **PHP's `mysqli` extension**: For MySQL database interaction.

## Development & Build Tools
- **Vite**: Frontend build tool and development server.
- **TypeScript**: For static type checking.
- **ESLint**: Code linting.
- **Tailwind CSS**: Utility-first CSS framework.

## Frontend Libraries
- **React Router DOM**: Client-side routing.
- **Recharts**: Data visualization.
- **Lucide React**: Icon library.
- **date-fns**: Date manipulation.

## Backend Dependencies
- **PHPMailer**: For SMTP email sending.
- **Bcrypt**: Password hashing library.