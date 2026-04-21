# Laravel Cloud Deployment Checklist - TableTrack

A comprehensive guide to prepare and deploy the TableTrack Laravel application to Laravel Cloud (cloud.laravel.com).

---

## Pre-Deployment Verification

### 1. Code Quality & Standards
- [ ] Run code formatter: `vendor/bin/pint --dirty`
- [ ] Check for syntax errors in PHP files
- [ ] Verify all custom code follows Laravel conventions
- [ ] Remove any debug code or console.log statements
- [ ] Check for hardcoded credentials or sensitive data in code

### 2. Environment Configuration
- [ ] Review `.env.example` contains all required variables
- [ ] Verify `APP_ENV=production` (or appropriate environment)
- [ ] Check `APP_DEBUG=false` for production
- [ ] Verify `APP_URL` is correctly set for your domain
- [ ] Ensure `REDIRECT_HTTPS=true` for production
- [ ] Validate all database credentials are properly set in environment
- [ ] Check cache and session drivers are configured correctly
- [ ] Verify mail configuration is set up

### 3. Database Readiness
- [ ] All migrations are created and tested
- [ ] Database structure is properly documented
- [ ] Foreign key constraints are properly configured
- [ ] Indexes are created on frequently queried columns
- [ ] Database backup strategy is in place
- [ ] Verify `DB_CONNECTION=mysql` (or appropriate driver)
- [ ] Check database user has appropriate permissions

### 4. Dependencies & Composer
- [ ] All composer dependencies are locked: `composer.lock` exists
- [ ] Run `composer install --no-dev` to verify production setup
- [ ] Check for security vulnerabilities: `composer audit`
- [ ] Verify no conflicting dependency versions
- [ ] All required PHP extensions are available (check composer.json requires)

### 5. NPM/Frontend Assets
- [ ] Build frontend assets: `npm run build`
- [ ] Verify Tailwind CSS v4 is properly compiled
- [ ] Check all static assets are optimized
- [ ] Verify `public` directory contains all required assets
- [ ] Test frontend build on production-like environment

### 6. Security Checks
- [ ] Generate new `APP_KEY` if not already done: `php artisan key:generate`
- [ ] Verify CORS configuration in `config/cors.php`
- [ ] Check CSRF token exemptions in `bootstrap/app.php` are intentional
- [ ] Review authentication & authorization configuration
- [ ] Verify password validation rules in `app/Actions/Fortify/`
- [ ] Check rate limiting is configured appropriately
- [ ] Review webhook endpoints have proper validation

### 7. Configuration Files
- [ ] Check `config/app.php` - correct application name and timezone
- [ ] Verify `config/database.php` - connection settings
- [ ] Check `config/cache.php` - cache driver configuration
- [ ] Verify `config/session.php` - session driver and settings
- [ ] Check `config/filesystems.php` - disk configurations
- [ ] Verify `config/mail.php` - email driver settings
- [ ] Check all custom modules are properly configured

### 8. Application Features Verification
- [ ] Multi-restaurant management is working
- [ ] Menu and category management functions
- [ ] Order management system is operational
- [ ] POS system is functional
- [ ] Table and reservation system works
- [ ] Payment gateway integrations are configured
- [ ] Email notifications are set up
- [ ] SMS notifications are configured (if using)
- [ ] Export functionality (Excel, PDF) works
- [ ] Backup module is operational

### 9. Payment Gateways
- [ ] Stripe credentials are environment-based (not hardcoded)
- [ ] PayPal credentials are properly configured
- [ ] Mollie, Flutterwave, Paystack credentials are set
- [ ] Razorpay, Xendit credentials are configured
- [ ] Webhook endpoints are properly registered
- [ ] Payment test transactions completed successfully
- [ ] Refund logic is verified

### 10. File Uploads & Storage
- [ ] File upload directories exist and have correct permissions
- [ ] Menu images are properly handled
- [ ] Receipt/invoice generation works
- [ ] PDF export functionality is tested
- [ ] Verify storage drivers are configured (local, S3, etc.)
- [ ] Check image processing with `intervention/image` works

### 11. Caching & Performance
- [ ] Cache configuration is appropriate for production
- [ ] Redis/Memcached is configured (if using)
- [ ] Database query N+1 problems are addressed
- [ ] Eager loading is properly implemented
- [ ] Asset optimization is in place
- [ ] View caching is configured

### 12. Logging & Monitoring
- [ ] Log channel is configured: `config/logging.php`
- [ ] Log rotation is enabled for production
- [ ] Error tracking is set up (optional: Sentry, etc.)
- [ ] Application monitoring is configured
- [ ] Backup logs strategy is in place

### 13. Artisan Commands
- [ ] All custom commands are functional
- [ ] Scheduled commands (if any) are configured in `routes/console.php`
- [ ] Database seeding works properly
- [ ] Migration rollback can be performed safely

### 14. Testing
- [ ] Run test suite: `php artisan test` (if tests exist)
- [ ] Key workflows are tested:
  - [ ] User registration and login
  - [ ] Restaurant creation
  - [ ] Order creation and processing
  - [ ] Payment processing
  - [ ] Report generation

### 15. Documentation
- [ ] API documentation is complete (if applicable)
- [ ] Setup instructions are documented
- [ ] Deployment steps are recorded
- [ ] Troubleshooting guide is available
- [ ] Emergency rollback procedures documented

---

## Laravel Cloud Specific Setup

### 1. DNS & Domain Configuration
- [ ] Domain is registered and accessible
- [ ] DNS records point to Laravel Cloud servers
- [ ] SSL certificate is provisioned (automatic with Laravel Cloud)
- [ ] Subdomain setup is verified (if using multi-tenant feature)

### 2. Environment Variables
Create environment variables in Laravel Cloud dashboard for:
```
APP_NAME=TableTrack
APP_ENV=production
APP_KEY=base64:xxxxx
APP_DEBUG=false
APP_URL=https://yourdomain.com
REDIRECT_HTTPS=true
DB_CONNECTION=mysql
DB_HOST=your-cloud-db-host
DB_PORT=3306
DB_DATABASE=tabletrack
DB_USERNAME=cloud_user
DB_PASSWORD=secure_password
CACHE_DRIVER=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=587
MAIL_USERNAME=your_username
MAIL_PASSWORD=your_password
MAIL_FROM_ADDRESS=noreply@yourdomain.com
```

### 3. Database Provisioning
- [ ] Create database in Laravel Cloud
- [ ] Create database user with appropriate permissions
- [ ] Ensure backups are enabled
- [ ] Test connection before deployment
- [ ] Run migrations: `php artisan migrate --force`

### 4. Deployment Configuration
- [ ] `composer.json` is properly configured
- [ ] `package.json` build scripts are set for production
- [ ] Laravel Cloud detects PHP version (8.2+ required)
- [ ] Build command: `npm run build && composer install`
- [ ] Start command: `php artisan migrate --force` (if needed)

### 5. File System Setup
- [ ] Configure storage disk for uploads (Laravel Cloud storage or S3)
- [ ] Set up log rotation
- [ ] Create necessary directories with proper permissions

### 6. Cron Jobs & Scheduling
If using scheduled tasks, configure in Laravel Cloud:
```
* * * * * php artisan schedule:run >> /dev/null 2>&1
```

### 7. Redis Cache & Sessions (Optional)
- [ ] Redis instance is provisioned
- [ ] Connection parameters are set in environment
- [ ] Test Redis connectivity

---

## Pre-Deployment Testing Checklist

### Local Testing
```bash
# Install dependencies
composer install

# Generate app key if needed
php artisan key:generate

# Run migrations
php artisan migrate

# Build assets
npm run build

# Run tests
php artisan test

# Check code formatting
vendor/bin/pint --dirty

# Check for security issues
composer audit
```

### Production-Like Testing
- [ ] Set `APP_ENV=production` locally
- [ ] Set `APP_DEBUG=false`
- [ ] Test with production-like database
- [ ] Verify all third-party integrations
- [ ] Test payment gateway webhooks
- [ ] Verify email sending
- [ ] Test file uploads and downloads

---

## Deployment Steps

### 1. Push Code to Repository
```bash
git add .
git commit -m "Prepare for Laravel Cloud deployment"
git push origin main
```

### 2. Configure in Laravel Cloud Dashboard
- [ ] Connect GitHub repository to Laravel Cloud
- [ ] Set up automatic deployments on push to main branch
- [ ] Configure environment variables
- [ ] Set up database and cache servers
- [ ] Configure SSL certificate

### 3. Deploy Application
- [ ] Trigger deployment in Laravel Cloud dashboard
- [ ] Monitor deployment logs for errors
- [ ] Verify application is accessible
- [ ] Check all critical features work

### 4. Post-Deployment Verification
- [ ] Application loads without errors
- [ ] Login functionality works
- [ ] Create test restaurant and verify operations
- [ ] Test payment processing
- [ ] Verify reports generation
- [ ] Check email notifications
- [ ] Review application logs for warnings

---

## Troubleshooting

### Common Issues

**Issue: Database connection error**
- Verify database credentials in Laravel Cloud environment
- Check database user permissions
- Ensure database server is running
- Test connection locally with same credentials

**Issue: 500 Internal Server Error**
- Check Laravel Cloud application logs
- Verify `APP_KEY` is set correctly
- Ensure database migrations have run
- Check file permissions in storage directory

**Issue: Assets not loading (CSS/JS broken)**
- Run `npm run build` and redeploy
- Verify `APP_URL` is correct
- Check file permissions in public directory

**Issue: Payment webhooks failing**
- Verify webhook endpoint URLs in payment provider settings
- Check CSRF exemptions in `bootstrap/app.php`
- Review webhook payload handling in controllers

**Issue: Email not sending**
- Verify mail configuration in environment variables
- Test mail driver locally
- Check Laravel Cloud mail logs
- Verify sender email address is configured

---

## Security Reminders

- Never commit `.env` file to repository
- Use strong database passwords
- Enable HTTPS (automatic with Laravel Cloud)
- Regularly update dependencies: `composer update`
- Monitor application logs for suspicious activity
- Implement proper backup strategy
- Review access logs periodically
- Keep Laravel and packages updated

---

## Rollback Procedure

If deployment fails:
1. Access Laravel Cloud dashboard
2. Select previous working deployment
3. Click "Rollback" button
4. Verify application is stable
5. Investigate and fix issues in code
6. Redeploy with fixes

---

## Additional Resources

- **Laravel Documentation:** https://laravel.com/docs
- **Laravel Cloud Documentation:** https://cloud.laravel.com/docs
- **Livewire Documentation:** https://livewire.laravel.com
- **Composer Documentation:** https://getcomposer.org/doc

---

## Support & Maintenance

- Monitor application performance in Laravel Cloud dashboard
- Set up error tracking (optional: Sentry integration)
- Schedule regular backups
- Plan for security updates and patches
- Document any custom configurations
- Maintain changelog of deployments

---

**Last Updated:** April 21, 2026
**Application:** TableTrack v12
**Framework:** Laravel 12
