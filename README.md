# Email Templates

This folder contains professional email templates inspired by modern design trends and best practices. These templates are designed to be responsive, accessible, and compatible across different email clients.

## Templates Included

### 1. Welcome Email (`welcome-email.html`)
- **Purpose**: Onboarding new users
- **Features**: 
  - Modern gradient header
  - Feature highlights with icons
  - Call-to-action section
  - Social media links
  - Responsive design

### 2. Newsletter Email (`newsletter-email.html`)
- **Purpose**: Regular updates and content sharing
- **Features**:
  - Article previews with images
  - Statistics section
  - Grid layout for content
  - Social engagement elements
  - Mobile-optimized

### 3. Notification Email (`notification-email.html`)
- **Purpose**: Important alerts and system notifications
- **Features**:
  - Color-coded notification types (info, success, warning, error)
  - Security notices
  - Action buttons
  - Detailed information display
  - Compact design

### 4. Promotional Email (`promotional-email.html`)
- **Purpose**: Marketing campaigns and special offers
- **Features**:
  - Eye-catching discount badges
  - Countdown timers
  - Customer testimonials
  - Multiple call-to-action buttons
  - Urgency elements

## Template Variables

All templates use placeholder variables that you can replace with your actual content:

### Common Variables
- `{{user_name}}` - Recipient's name
- `{{user_email}}` - Recipient's email
- `{{company_address}}` - Your company address
- `{{support_url}}` - Support contact URL
- `{{unsubscribe_url}}` - Unsubscribe link
- `{{preferences_url}}` - Email preferences URL

### Welcome Email Specific
- `{{dashboard_url}}` - Link to user dashboard
- `{{twitter_url}}`, `{{linkedin_url}}`, etc. - Social media links

### Newsletter Specific
- `{{newsletter_title}}` - Newsletter name
- `{{newsletter_date}}` - Publication date
- `{{hero_title}}`, `{{hero_subtitle}}` - Main content
- `{{article1_title}}`, `{{article1_excerpt}}`, etc. - Article content
- `{{new_users}}`, `{{total_posts}}`, `{{engagement_rate}}` - Statistics

### Notification Specific
- `{{notification_type}}` - Type: info, success, warning, error
- `{{notification_title}}` - Alert title
- `{{message_title}}`, `{{message_content}}` - Notification content
- `{{notification_time}}`, `{{user_location}}` - Context info
- `{{transaction_id}}`, `{{amount}}` - Transaction details (optional)

### Promotional Specific
- `{{promotion_title}}`, `{{promotion_subtitle}}` - Campaign content
- `{{discount_percentage}}` - Discount amount
- `{{offer1_title}}`, `{{offer1_description}}` - Offer details
- `{{days_left}}`, `{{hours_left}}`, `{{minutes_left}}` - Countdown timer
- `{{testimonial1_text}}`, `{{testimonial1_author}}` - Customer reviews

## Implementation Guide

### 1. Template Processing
Replace all `{{variable}}` placeholders with actual content using your preferred template engine:

**PHP Example:**
```php
$template = file_get_contents('welcome-email.html');
$template = str_replace('{{user_name}}', $userName, $template);
$template = str_replace('{{dashboard_url}}', $dashboardUrl, $template);
```

**Node.js Example:**
```javascript
const template = fs.readFileSync('welcome-email.html', 'utf8');
const html = template
  .replace(/\{\{user_name\}\}/g, userName)
  .replace(/\{\{dashboard_url\}\}/g, dashboardUrl);
```

### 2. Email Service Integration

**SendGrid:**
```javascript
const sgMail = require('@sendgrid/mail');
sgMail.setApiKey(process.env.SENDGRID_API_KEY);

const msg = {
  to: userEmail,
  from: 'noreply@yoursite.com',
  subject: 'Welcome to YourSite!',
  html: processedTemplate
};
```

**Mailgun:**
```javascript
const mailgun = require('mailgun-js')({apiKey: apiKey, domain: domain});
const data = {
  from: 'noreply@yoursite.com',
  to: userEmail,
  subject: 'Welcome to YourSite!',
  html: processedTemplate
};
```

### 3. Customization Tips

#### Colors
The templates use a modern color palette:
- Primary: `#667eea` (Blue gradient)
- Secondary: `#764ba2` (Purple gradient)
- Success: `#10b981` (Green)
- Warning: `#f59e0b` (Orange)
- Error: `#ef4444` (Red)
- Text: `#1e293b` (Dark gray)
- Background: `#f8fafc` (Light gray)

#### Typography
- Font Family: `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif`
- Headers: 700 weight, larger sizes
- Body: 400 weight, 16px default

#### Responsive Design
All templates include mobile-responsive styles that automatically adjust for screens under 600px width.

## Testing

### Email Client Testing
Test your templates across different email clients:
- Gmail (Web, Mobile, Desktop)
- Outlook (2016, 2019, 365, Web)
- Apple Mail
- Yahoo Mail
- Thunderbird

### Tools for Testing
- [Litmus](https://litmus.com/) - Comprehensive email testing
- [Email on Acid](https://www.emailonacid.com/) - Cross-client testing
- [Mail Tester](https://www.mail-tester.com/) - Spam score testing

## Best Practices

1. **Keep it Simple**: Avoid overly complex layouts
2. **Mobile First**: Design for mobile, enhance for desktop
3. **Fast Loading**: Optimize images and minimize code
4. **Accessibility**: Use proper alt text and semantic HTML
5. **Unsubscribe**: Always include unsubscribe links
6. **Testing**: Test thoroughly before sending

## Support

For questions about implementing these templates or customizing them for your needs, please refer to your development team or email service provider documentation.

## License

These templates are provided as-is for use in your projects. Feel free to modify and customize them according to your brand guidelines and requirements.
