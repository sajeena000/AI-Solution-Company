# AI-Solution Company Website

A Laravel-based corporate website for AI-Solution Company that showcases software solutions, manages customer inquiries, and provides an admin dashboard for business insights.

## Features

- **Company Portfolio**: Detailed information about software solutions and services
- **Case Studies**: Highlights of past solutions provided to various industries  
- **Customer Testimonials**: Feedback and ratings from clients
- **Blog/Articles**: Content promoting company expertise and thought leadership
- **Photo Gallery**: Showcase of promotional events and company activities
- **Events**: Information about upcoming events and activities
- **Contact System**: Customer inquiry form without account registration required
- **Admin Dashboard**: Password-protected area for managing inquiries and analytics
- **Simple Chatbot**: Interactive customer support feature

## Customer Inquiry Form

Customers can reach out with their requirements by providing:
- Name
- Email Address  
- Phone Number
- Company Name
- Country
- Job Title
- Job Details

No account creation or passwords required for customers.

## Tech Stack

- **Framework**: Laravel
- **Database**: MySQL (via phpMyAdmin on localhost)
- **Frontend**: Blade templates with Bootstrap
- **Authentication**: Laravel's built-in authentication for admin area

## Installation

1. Clone the repository
2. Install dependencies: `composer install`
3. Copy `.env.example` to `.env` and configure database settings
4. Generate application key: `php artisan key:generate`
5. Run migrations: `php artisan migrate`
6. Start the server: `php artisan serve`

## Admin Access

The admin panel provides access to:
- Customer inquiry management
- Analytics and reporting
- Content management for services and events

## Database

Uses phpMyAdmin on localhost for database management and administration.

## License

This project is proprietary software for AI-Solution Company.