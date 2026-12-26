# men-project-planning
HOME SERVICE

A full-stack web application built with the MEN stack (MongoDB, Express, Node.js) and EJS that connects homeowners with trusted local service providers (plumbers, electricians, cleaners, handymen, and more). Service providers can advertise their offerings, while homeowners can browse listings, check availability, and request services.

Features:
 User Authentication & Authorization: Secure sign-up, sign-in, and session management using bcrypt and express-session.
 Service Listings (Full CRUD): Providers can create, view, edit, and delete their home service advertisements.
 Service Requests / Inquiries: Signed-in users can submit booking inquiries or reviews directly on service listings.•
 Ownership Protection: Middleware ensures only the creator of a service listing can update or delete it.
 Responsive UI: Clean, accessible interface styled with custom CSS and EJS templates.

 Tech Stack:
 Backend: Node.js, Express.js
 Database: MongoDB & Mongoose ODM
 Frontend / Templating: EJS (Embedded JavaScript), HTML5, CSS3
 Authentication: bcrypt, express-session, connect-mongo
 Middleware & Utilities: method-override, morgan, dotenv

 Data Models (Schemas)
 1. User: Stores account credentials (username, hashed password) and optional profile details (display name, contact info).
 2. Service: Stores home service advertisements (title, category, description, price, location, imageUrl, isAvailable, and
    owner referencing User).
