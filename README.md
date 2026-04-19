# RITA Services - Real-In-Transit Advertising

## Tablet Enrollment & MDM System

### Live URLs
- **Enrollment**: https://enroll.rita.services/
- **Dashboard**: https://enroll.rita.services/dashboard

### Features
- 📱 Tablet registration with vehicle and driver info
- 🔒 Automatic status tracking (pending/locked/active)
- 👨‍💼 Admin approval workflow
- 🗺️ Zone-based device assignment
- 🔄 Remote lock/unlock capabilities
- 📊 Driver dashboard for status checking

### Files
- `index.html` - Main tablet enrollment form
- `dashboard.html` - Driver/tablet dashboard
- `standalone.html` - Backup enrollment page

### Deployment
- **Hosting**: Cloudflare Pages
- **Project**: `rita-enroll`
- **Domain**: `enroll.rita.services`
- **Repository**: `rita-services`

### Technology
- HTML5/CSS3/JavaScript
- LocalStorage for demo data
- Responsive design for tablets
- No build step required

### Usage
1. Tablets scan QR code → open enrollment form
2. Driver enters vehicle and contact information
3. System stores data locally
4. Admin approves registration remotely
5. Tablet becomes active for advertising

### Future Enhancements
- Backend API integration
- Real-time device tracking
- Remote content management
- Geofencing capabilities

### License
MIT
