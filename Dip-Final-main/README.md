# 🏆 Sports Academy Management System
A comprehensive full-stack web application designed to bridge the gap between athletic talent and opportunity. This platform connects **Players**, **Coaches**, and **Sponsors/Donors** on a single, streamlined system for talent discovery, training management, and financial sponsorship.

## ✨ Features

### 👥 Multi-Role User System
- **Players**: Register, manage profiles, view training schedules, find coaches, register for tournaments, and make payments.
- **Coaches**: Create profiles, manage availability, schedule sessions, evaluate players, and track assigned trainees.
- **Donors/Sponsors**: Browse talented players, make donations, sponsor athletes, and track contributions.
- **Admins**: Oversee entire system, manage users, tournaments, donations, and generate reports.

### 🚀 Core Functionalities
- **Talent Discovery Portal** for donors to find and support athletes
- **Coach-Player Matching System** with scheduling capabilities
- **Tournament Management & Registration**
- **Secure Payment Integration** (Stripe Sandbox)
- **Performance Evaluation Tracking**
- **Role-based Dashboards**
- **Document Management** (Medical records, GN certificates)

## 🛠️ Technology Stack

### Frontend
- **HTML5** - Page structure
- **CSS3** - Styling and responsive design
- **JavaScript** - Client-side functionality

### Backend
- **PHP** - Server-side scripting and business logic
- **Java** - Additional backend services
- **C#** - Supplementary modules

### Database
- **MySQL** - Relational database management
- **Database Name**: `legacy_db`

### Development Tools
- **IDEs**: Visual Studio, IntelliJ IDEA
- **Version Control**: Git
- **Deployment**: Microsoft Azure
- **Methodology**: Agile Development

## 📁 Database Schema

The system uses 11 main tables:
- `tbladmin` - Administrator details
- `tblplayer` - Player profiles and information
- `tblcoach` - Coach profiles and qualifications
- `tbl_sponsor_donor` - Donor and sponsor information
- `tbldonation` - Donation records
- `tblpayment` - Payment transactions
- `tbltournament` - Tournament details
- `tblschedule` - Training schedules
- `tblplayer_coach` - Player-coach relationships
- `tblplayer_spon_donr` - Player-sponsor connections
- `tblplayer_tournmt` - Tournament registrations

## 🚀 Installation & Setup

### Prerequisites
- Web server (Apache/Nginx)
- PHP 7.4+
- MySQL 5.7+
- Web browser


