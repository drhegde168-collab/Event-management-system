# 🎉 Celebrare — Event Planning Application

A modern, full-featured event planning and booking platform built with React. Celebrate life's special moments with beautiful event discovery, management, and booking capabilities.

## ✨ Features

### For Event Attendees
- **Event Discovery** — Browse events across multiple categories (weddings, birthdays, concerts, corporate, etc.)
- **Smart Search & Filter** — Filter events by category, location, and date
- **Event Details** — View comprehensive event information with beautiful photo galleries
- **RSVP Management** — Register for free events instantly
- **Paid Event Booking** — Secure payment processing with multiple payment methods
- **Payment Methods** — Credit/Debit Cards, UPI, and Net Banking
- **Digital Receipts** — Download and view booking receipts and transactions
- **My RSVP Management** — Track all your upcoming events in one place

### For Event Organizers
- **Plan Events** — Create and submit custom events for approval
- **Event Management** — Edit or delete your planned events
- **Submission Tracking** — Monitor pending, approved, and rejected submissions
- **Event Status** — Real-time updates on approval status

### For Administrators
- **Event Moderation** — Review and approve/reject event submissions
- **User Management** — Monitor registered users and their activity
- **Analytics Dashboard** — View platform statistics and category distribution
- **Public Events** — Manage official platform events
- **Request Management** — Handle all user event submissions with approval workflow

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- npm (v6 or higher)

### Installation

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start Development Server**
   ```bash
   npm start
   ```

3. **Open in Browser**
   ```
   http://localhost:3000
   ```

The application will automatically reload when you make changes to the code.

## 📱 Demo Credentials

### User Account
- **Email:** priya@example.com
- **Password:** priya123

### Admin Account
- **Email:** admin@celebrare.com
- **Password:** admin123

## 🏗️ Project Structure

```
celebrare-event-app/
├── public/
│   └── index.html              # HTML template
├── src/
│   ├── App.jsx                 # Main React application component
│   ├── index.js                # React entry point
│   └── index.css               # Global styles and animations
├── package.json                # Project dependencies and scripts
└── README.md                   # This file
```

## 🛠️ Technologies Used

- **React 18.2.0** — UI library
- **React DOM 18.2.0** — React rendering
- **React Scripts 5.0.1** — Build tools and webpack configuration
- **CSS-in-JS** — Inline styling for components
- **HTML5 & ES6+** — Modern web standards

## 📚 Component Overview

### Core Components

#### `AuthScreen`
Handles user authentication with login and signup functionality.

#### `UserDash`
Main user interface with:
- **Discover** — Browse and search events
- **My Events** — View planned and RSVP'd events
- **Receipts** — Manage payment receipts
- **Plan Event** — Create new events

#### `AdminDash`
Administrative interface with:
- **Overview** — Dashboard statistics
- **Requests** — Pending event approvals
- **Public Events** — Manage official events
- **Users** — User management

#### `EventDetailModal`
Displays comprehensive event information with booking options.

#### `PaymentModal`
Secure payment processing with multiple payment methods.

#### `ReceiptModal`
Digital receipt display with print functionality.

### Utility Components

- **EventPhoto** — Photo component with SVG art fallbacks
- **Icon** — Scalable icon system with 20+ icons
- **Toast** — Temporary notification system
- **Modal** — Reusable modal dialogs
- **ECard** — Event card display component
- **StatCard** — Statistics card display
- **CatPill** — Category filter pills

## 🎨 Design Features

### Theme System
- **Dark Theme** — Professional dark background (#0d1208)
- **Gold Accents** — Premium color (#c9a84c)
- **Cream Text** — High contrast text (#f5f0e8)
- **Glassmorphism** — Frosted glass effects with blur

### Animations & Transitions
- Smooth fade-in effects for modals and cards
- Toast notifications with slide animation
- Pulsing load indicators
- Hover effects on interactive elements

### Photo System
- Real image gallery from Picsum
- Beautiful SVG art fallbacks for all categories
- Gradient overlays for visual enhancement
- Responsive image loading

## 💳 Payment System

### Supported Payment Methods
1. **Credit/Debit Card** — 16-digit card number with validation
2. **UPI** — Mobile payment via popular UPI providers
3. **Net Banking** — 6 major Indian banks supported

### Features
- Real-time payment processing animation
- Order summary with GST calculation (18%)
- Convenience fee (2%)
- Secure transaction IDs
- Digital receipt generation

## 📊 Data Management

### Event Categories
- 💍 Wedding
- 💎 Engagement
- 🎪 Festival
- 🎂 Birthday
- 🏢 Corporate
- 🎵 Concert
- 🍼 Baby Shower
- 🤝 Reunion

### Event Status
- **Approved** — Live on platform
- **Pending** — Awaiting admin review
- **Rejected** — Not approved with reason

## 🔐 Security Features

- Password validation (minimum 6 characters)
- Email uniqueness verification
- Secure form validation
- SSL encryption messaging
- No card data persistence

## 📋 Event Information

Each event includes:
- Title and description
- Category with emoji indicator
- Date, time, and venue
- Host/organizer name
- Guest capacity
- Pricing with GST calculation
- Event status with badges
- Rejection reasons (if applicable)

## 🎯 User Actions

### Event Discovery
- Browse all approved events
- Search by event title or location
- Filter by event category
- View event details
- RSVP to free events

### Event Management
- Create new event proposals
- Edit submitted events
- Delete own events
- View submission status

### Payment & Booking
- Select number of tickets
- Choose payment method
- Secure payment processing
- Instant booking confirmation
- Download receipt

## 🔔 Notifications

The app includes a toast notification system for:
- Successful actions (green)
- Error messages (red)
- Information updates (neutral)

## 📈 Admin Dashboard Metrics

- Total events count
- Active users count
- Pending approvals
- Approved events count
- Category distribution with visual bars

## 🌐 Responsive Design

- Mobile-first approach
- Flexible grid layouts
- Responsive typography
- Touch-friendly buttons
- Adaptive spacing

## 🚀 Running the Project

### Development Mode
```bash
npm start
```
Runs the app in development mode with hot reload.

### Build for Production
```bash
npm run build
```
Builds the app for production to the `build` folder.

### Run Tests
```bash
npm test
```
Launches the test runner in interactive watch mode.

## 📝 Available Scripts

In the project directory, you can run:

- `npm start` — Runs development server
- `npm build` — Builds for production
- `npm test` — Runs tests
- `npm eject` — Ejects from Create React App (irreversible)

## ⚠️ Known Issues & Notes

- Some browser security policies may block external image loading
- SVG art fallbacks ensure graceful degradation
- Payment processing is simulated for demo purposes
- Default storage uses in-memory state (not persisted)

## 🔄 Data Flow

1. **Authentication** → User logs in or signs up
2. **Discovery** → User browses events or searches
3. **Details** → User views complete event information
4. **Booking** → User RSVPs or processes payment
5. **Confirmation** → Receipt generated and stored
6. **Management** → User can view bookings and receipts

## 🎓 Learning Resources

This project demonstrates:
- React hooks (useState, useEffect, useCallback)
- Component composition and reusability
- Inline styling and CSS-in-JS patterns
- Modal dialogs and form handling
- State management best practices
- Event handling and user interactions
- Conditional rendering
- Array filtering and mapping

## 💡 Future Enhancements

- User email notifications
- Real payment gateway integration
- Event calendar view
- Advanced search with filters
- User profiles and preferences
- Event ratings and reviews
- Social sharing
- Offline support with PWA
- Backend API integration
- Database persistence

## 📞 Support

For issues or questions about the application, please review the code comments or submit an issue.

## 📄 License

This project is open source and available for educational and personal use.

---

**Celebrare** — Where celebrations become legends. ✨
