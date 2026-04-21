# TableTrack - Laravel Cloud Quick Start Guide

Complete step-by-step instructions for deploying TableTrack to Laravel Cloud (cloud.laravel.com).

---

## Prerequisites

- ✅ GitHub account with repository access to `taxvui/bootcamp`
- ✅ Laravel Cloud account (https://cloud.laravel.com)
- ✅ Domain name for your application
- ✅ All payment gateway API keys ready
- ✅ Mail service credentials (SMTP)

---

## Step 1: Prepare Your Code

### 1.1 Generate New Application Key
```bash
php artisan key:generate
```
Save the generated key - you'll need it in Laravel Cloud environment variables.

### 1.2 Format Code
```bash
vendor/bin/pint --dirty
```

### 1.3 Check for Security Issues
```bash
composer audit
```

### 1.4 Verify .env is Ignored
```bash
# Ensure .env is in .gitignore
grep "^\.env$" .gitignore
```

### 1.5 Commit Changes
```bash
git add .
git commit -m "Prepare for Laravel Cloud deployment"
git push origin main
```

---

## Step 2: Set Up Laravel Cloud Project

### 2.1 Create New Project
1. Go to **https://cloud.laravel.com**
2. Click **"New Project"**
3. Select **"GitHub"**
4. Search for **`taxvui/bootcamp`** repository
5. Select it and click **"Continue"**

### 2.2 Configure Project Settings
1. **Project Name:** `TableTrack` (or your choice)
2. **GitHub Branch:** `main`
3. **Server Region:** Choose region closest to your users
4. Click **"Create Project"**

---

## Step 3: Configure Database

### 3.1 Create Database
1. In Laravel Cloud dashboard, go to your project
2. Click **"Databases"**
3. Click **"New Database"**
4. **Database Name:** `tabletrack`
5. **Database Type:** `MySQL 8.0+`
6. Click **"Create"**
7. Copy the connection details (you'll need them)

### 3.2 Create Database User
1. Go to your project's **"Databases"** section
2. Select the `tabletrack` database
3. Click **"Users"** tab
4. Click **"New User"**
5. **Username:** `tabletrack_user`
6. **Password:** Generate strong password (copy it)
7. Click **"Create"**

---

## Step 4: Set Up Redis Cache (Recommended)

### 4.1 Create Redis Instance
1. In project dashboard, go to **"Cache"**
2. Click **"New Cache"**
3. **Cache Type:** `Redis`
4. **Name:** `tabletrack-redis`
5. Click **"Create"**
6. Copy the connection details

---

## Step 5: Configure Environment Variables

### 5.1 Add Environment Variables
1. Go to project **"Settings"**
2. Click **"Environment Variables"** or **"Variables"**
3. Add the following variables:

```env
# Application
APP_NAME=TableTrack
APP_ENV=production
APP_KEY=base64:xxxxx (from Step 1.1)
APP_DEBUG=false
APP_URL=https://your-domain.com (update with your domain)
REDIRECT_HTTPS=true

# Database (from Step 3.1-3.2)
DB_CONNECTION=mysql
DB_HOST=xxxxx (from Laravel Cloud)
DB_PORT=3306
DB_DATABASE=tabletrack
DB_USERNAME=tabletrack_user
DB_PASSWORD=xxxxx (from Step 3.2)

# Cache (from Step 4.1)
CACHE_DRIVER=redis
REDIS_HOST=xxxxx (from Laravel Cloud)
REDIS_PASSWORD=xxxxx (from Laravel Cloud)
REDIS_PORT=6379

# Session
SESSION_DRIVER=redis

# Queue (optional, for background jobs)
QUEUE_CONNECTION=redis

# Mail (update with your SMTP provider)
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=587
MAIL_ENCRYPTION=tls
MAIL_USERNAME=your_mailtrap_username
MAIL_PASSWORD=your_mailtrap_password
MAIL_FROM_ADDRESS=noreply@yourdomain.com
MAIL_FROM_NAME=TableTrack

# Payment Gateways (add your production keys)
STRIPE_PUBLIC_KEY=pk_live_xxxxx
STRIPE_SECRET_KEY=sk_live_xxxxx
PAYPAL_MODE=live
PAYPAL_CLIENT_ID=xxxxx
PAYPAL_SECRET=xxxxx
MOLLIE_KEY=live_xxxxx
FLUTTERWAVE_PUBLIC_KEY=xxxxx
FLUTTERWAVE_SECRET_KEY=xxxxx
PAYSTACK_PUBLIC_KEY=pk_live_xxxxx
PAYSTACK_SECRET_KEY=sk_live_xxxxx
RAZORPAY_KEY=rzp_live_xxxxx
RAZORPAY_SECRET=xxxxx
XENDIT_SECRET_KEY=xnd_live_xxxxx

# Broadcasting (if using Pusher for real-time)
BROADCAST_DRIVER=pusher
PUSHER_APP_ID=xxxxx
PUSHER_APP_KEY=xxxxx
PUSHER_APP_SECRET=xxxxx
PUSHER_APP_CLUSTER=xxxxx

# SMS (Vonage)
VONAGE_KEY=xxxxx
VONAGE_SECRET=xxxxx
```

### 5.2 Verify Variables
- [ ] All database variables filled
- [ ] APP_KEY set correctly
- [ ] Payment gateway keys added
- [ ] Mail configuration complete

---

## Step 6: Configure Domain

### 6.1 Add Custom Domain
1. Go to project **"Settings"**
2. Click **"Domains"**
3. Click **"New Domain"**
4. Enter your domain: `your-domain.com`
5. Laravel Cloud will provide DNS records

### 6.2 Update DNS Records
1. Go to your domain registrar
2. Add the DNS records provided by Laravel Cloud
3. Wait for DNS propagation (5-30 minutes)

### 6.3 Verify Domain
Once DNS is updated:
1. Return to Laravel Cloud
2. Click **"Verify"** next to your domain
3. SSL certificate will auto-provision

---

## Step 7: Deploy Application

### 7.1 Configure Deployment Settings
1. Go to **"Settings"** → **"Deployment"**
2. Verify:
   - **Build Command:** `npm run build && composer install`
   - **Start Command:** (leave empty or let Laravel Cloud use defaults)
3. Save settings

### 7.2 Trigger Deployment
1. Click **"Deploy"** button
2. Monitor deployment logs
3. Wait for green checkmark ✅

### 7.3 Monitor Deployment
Watch for these stages:
- `Building application...` - Building your app
- `Installing dependencies...` - Installing PHP/Node packages
- `Compiling assets...` - Building frontend
- `Starting application...` - Starting Laravel
- `✅ Deployment successful` - Ready to use

---

## Step 8: Run Migrations

### 8.1 Access Application Shell
1. In Laravel Cloud, go to **"Tools"** or **"Console"**
2. Click **"Tinker"** or **"Shell"**

### 8.2 Run Migrations
```bash
php artisan migrate --force
```

### 8.3 Seed Database (Optional)
```bash
php artisan db:seed --force
```

---

## Step 9: Post-Deployment Verification

### 9.1 Test Application
1. Visit `https://your-domain.com`
2. Verify page loads without errors
3. Check Laravel logs for warnings

### 9.2 Test Key Features
- [ ] User registration works
- [ ] User login works
- [ ] Can create restaurant
- [ ] Can manage menu items
- [ ] Can create orders
- [ ] Can process payments
- [ ] Emails send correctly

### 9.3 Check Logs
1. Go to **"Tools"** → **"Logs"**
2. Review for any errors
3. Fix any critical issues

### 9.4 Monitor Performance
1. Go to **"Monitoring"** (if available)
2. Check application health
3. Monitor memory and CPU usage

---

## Step 10: Set Up Scheduled Tasks (Optional)

### 10.1 Configure Cron Job
If you have scheduled commands in `routes/console.php`:

1. Go to **"Settings"** → **"Scheduled Tasks"**
2. Add cron job:
```
* * * * * php artisan schedule:run >> /dev/null 2>&1
```

---

## Step 11: Maintenance & Monitoring

### 11.1 Enable Error Tracking (Recommended)
```bash
# Add to environment variables
SENTRY_DSN=your_sentry_dsn_url
```

### 11.2 Set Up Backups
1. Go to **"Settings"** → **"Backups"**
2. Enable automatic daily backups
3. Set backup retention (30+ days recommended)

### 11.3 Configure Health Checks
1. Go to **"Settings"** → **"Health Checks"**
2. Enable application health monitoring
3. Set up alerts

---

## Troubleshooting

### Issue: Deployment Failed

**Check deployment logs:**
1. Click on failed deployment
2. Scroll through logs to find error
3. Common issues:
   - Missing environment variable
   - Database connection failed
   - Insufficient disk space

**Resolution:**
1. Fix the issue
2. Click **"Redeploy"**
3. Or push code change and auto-deploy

### Issue: Database Connection Error

```
Error: Connection refused or SQLSTATE[HY000]
```

**Solution:**
1. Verify database is created in Step 3.1
2. Verify credentials in environment variables match
3. Check database user is created in Step 3.2
4. Wait for database to be fully initialized (may take a few minutes)

### Issue: Assets Not Loading (Styling Broken)

**Solution:**
1. Run: `npm run build`
2. Push changes to GitHub
3. Redeploy application

### Issue: 500 Internal Server Error

**Solution:**
1. Check logs in Laravel Cloud
2. Verify APP_KEY is set correctly
3. Run migrations: `php artisan migrate --force`
4. Clear cache: `php artisan config:cache`

### Issue: Emails Not Sending

**Solution:**
1. Verify MAIL_* variables in environment
2. Test mail configuration:
   ```bash
   php artisan tinker
   >>> Mail::raw('Test', function ($msg) { $msg->to('your@email.com'); });
   ```
3. Check spam folder
4. Verify SMTP credentials

### Issue: Payment Gateway Not Working

**Solution:**
1. Verify API keys are set to **production** keys (not test keys)
2. Check payment provider webhook settings
3. Verify webhook URLs are pointing to your domain
4. Test payment in sandbox mode first (if available)

---

## Useful Commands

Access these through Laravel Cloud console/shell:

```bash
# Database
php artisan migrate              # Run migrations
php artisan migrate:rollback     # Rollback migrations
php artisan db:seed              # Seed database

# Cache & Config
php artisan config:cache         # Cache configuration
php artisan cache:clear          # Clear cache
php artisan view:clear           # Clear views

# Optimization
php artisan optimize             # Optimize application
php artisan route:cache          # Cache routes

# Testing
php artisan test                 # Run tests
```

---

## Performance Tips

1. **Use Redis for Cache & Sessions** (done in Step 4)
2. **Enable HTTP Caching** - Set proper cache headers
3. **Optimize Database Queries** - Use eager loading
4. **Minify Assets** - Run `npm run build` for production
5. **Configure CDN** - Consider CloudFlare or similar
6. **Monitor Performance** - Use Laravel Cloud monitoring tools

---

## Security Checklist

- [ ] APP_KEY is securely generated
- [ ] Database password is strong and unique
- [ ] HTTPS is enforced (automatic with custom domain)
- [ ] All credentials are in environment (not hardcoded)
- [ ] CSRF protection is enabled
- [ ] Rate limiting is configured
- [ ] Backup strategy is in place
- [ ] Error tracking is configured
- [ ] Security headers are set

---

## Next Steps

1. **Monitor Logs** - Check logs daily for first week
2. **Test Thoroughly** - Run through all workflows
3. **Gather Feedback** - Get user feedback on performance
4. **Optimize** - Fine-tune based on usage patterns
5. **Document** - Create runbooks for common tasks

---

## Support & Resources

- **Laravel Cloud Docs:** https://cloud.laravel.com/docs
- **Laravel Framework:** https://laravel.com/docs
- **Livewire:** https://livewire.laravel.com/docs
- **GitHub Issues:** Check GitHub repo for known issues

---

## Rollback Plan

If something goes wrong after deployment:

1. **Immediate Rollback:**
   - Go to Laravel Cloud **"Deployments"**
   - Select previous working deployment
   - Click **"Rollback"**

2. **Quick Fix:**
   - Fix code issue locally
   - Push to GitHub main branch
   - New deployment will auto-trigger

3. **Investigation:**
   - Check logs in Laravel Cloud
   - Review recent code changes
   - Test locally before redeploying

---

## Monitoring & Maintenance Schedule

**Daily:**
- Check application logs
- Monitor error rates
- Verify critical features work

**Weekly:**
- Review performance metrics
- Check database size
- Verify backups are working

**Monthly:**
- Review security logs
- Update dependencies (minor versions)
- Analyze usage patterns

**Quarterly:**
- Major version updates (after testing)
- Performance optimization review
- Disaster recovery testing

---

**Deployment Completed!** 🎉

Your TableTrack application is now live on Laravel Cloud. Monitor the application closely during the first week of deployment.

For additional support, refer to the comprehensive **CODE_REVIEW_DEPLOYMENT.md** and **DEPLOYMENT_CHECKLIST_LARAVEL_CLOUD.md** documents in your project root.

