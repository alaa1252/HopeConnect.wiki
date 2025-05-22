# Technical specs and general description

The API has 9 main endpoints: `/auth`, `/orphanages`, `/orphans`, `/donations`, `/sponsorships`, `/campaigns`, `/volunteers`, `/deliveries`, and `/notifications`.

Which enables the users to:

**Create their profiles and authenticate securely**
- Register with role-based access (donor, volunteer, orphanage_manager, admin)
- Login with JWT token authentication
- Update profile details and manage passwords

**Manage orphanages and orphan profiles**
- View orphanages with filtering by location, verification status
- Create and update orphan profiles with health, education status
- Add reviews and ratings for orphanages

**Handle donations and financial transactions**
- Create monetary and in-kind donations with receipt tracking
- Process donation status updates (pending, verified, completed, rejected)
- Generate donation statistics and reports

**Manage child sponsorships**
- Create monthly sponsorship commitments for orphans
- Process recurring sponsorship payments
- Track sponsorship history and payment schedules

**Coordinate emergency campaigns**
- Launch fundraising campaigns with target amounts and deadlines
- Track campaign progress and donor contributions
- Send notifications to potential donors about new campaigns

**Facilitate volunteer opportunities**
- Post volunteer positions with skill requirements and time commitments
- Handle volunteer applications with resume uploads
- Manage application approval workflow

**Track delivery logistics**
- Monitor in-kind donation deliveries with carrier tracking
- Update delivery status (preparing, in_transit, delivered, failed)
- Maintain delivery history and notifications

**Send real-time notifications**
- Alert users about donation status changes, campaign updates
- Notify sponsors about orphan progress updates
- Send volunteer opportunity notifications

## How does the API handle role-based permissions?

The authentication middleware utilizes JWT tokens and role verification. It implements a `protect` middleware that validates JWT tokens and an `authorize` middleware that checks user roles against required permissions. This ensures that sensitive operations like creating orphanages are restricted to admin users, while donors can only access their own donation records.

## Other technical specs:

We used Node.js with Express.js to build the HopeConnect API. The database layer uses MySQL2 with promise-based queries for better async/await support. Authentication is implemented using bcryptjs for password hashing and jsonwebtoken for session management.

## Dependencies used in this project

- **"bcryptjs"**: Password hashing and verification
- **"cors"**: Cross-Origin Resource Sharing
- **"dotenv"**: Environment variable management
- **"express"**: Web application framework
- **"helmet"**: Security middleware
- **"jsonwebtoken"**: JWT token handling
- **"mysql2"**: MySQL database driver with promise support
- **"nodemailer"**: Email sending functionality
- **"uuid"**: Unique identifier generation