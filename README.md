# Dotefo Multi-Platform Product Catalogue Website

**Dotefo** is an official multi-platform product discovery catalogue website for premium Indian clothing and textile products (microfiber towels, Egyptian cotton bath towels, quick-dry travel towels, and loungewear apparel).

The platform allows customers to browse authentic Dotefo products, inspect detailed GSM specifications, compare live prices across **Amazon, Flipkart, Dotefo Official Store, Meesho, Myntra**, and redirect directly to their preferred marketplace. Customers can also read verified reviews, submit product/color suggestions, and receive direct replies from Dotefo admins.

---

## Key Features

1. **Official Brand Experience**: Clean, modern, trustworthy textile brand visual aesthetic.
2. **Multi-Marketplace Price Comparison**: Real-time price comparison across Dotefo Direct, Amazon, Flipkart, Meesho, Myntra, or any future platform.
3. **Automatic Best Price Badge**: Identifies and highlights the lowest active price.
4. **Secure Outbound Redirect Tracking**: Redirects via `/go/[platformSlug]/[productSlug]` with click analytics logging.
5. **Customer Feedback & Reviews System**:
   - Floating "Suggestions & Reviews" widget.
   - Moderation workflow: New feedback defaults to `Pending`.
   - Admin can approve, reject, hide, and post official replies to customer comments.
   - Customer email and phone number are kept strictly private.
6. **Floating WhatsApp Support**: Configurable WhatsApp number & pre-filled inquiry text via Admin Settings.
7. **Zero-Code Platform Management**: Admin can add unlimited new marketplaces (e.g., Tata CLiQ, JioMart) with logo, website, and theme color without editing code.
8. **Executive Admin Portal (`/admin`)**:
   - Key performance indicators & marketplace click charts.
   - Product CRUD with dynamic key-value specifications (GSM, Dimensions, Care, Weight).
   - Quick Price Update matrix for fast price edits.
   - Category management.
   - Brand settings & CSV export.

---

## Tech Stack

- **Framework**: Next.js 16 (App Router, React 19, TypeScript)
- **Styling**: Tailwind CSS v4, Lucide Icons
- **Database**: PostgreSQL
- **ORM**: Drizzle ORM + Drizzle Kit
- **Authentication**: JWT HttpOnly Sessions with `bcryptjs` password hashing

---

## Getting Started

### 1. Environment Variables

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:5432/app_db
JWT_SECRET=dotefo_super_secret_jwt_key_2026_xyz
ADMIN_EMAIL=admin@dotefo.com
ADMIN_PASSWORD=admin123
```

### 2. Database Migration & Seeding

Push the schema to PostgreSQL and initialize seed data:

```bash
# Push schema
npx drizzle-kit push

# The application automatically seeds default admin user, platforms, categories, products, and feedback on first run.
```

### 3. Running Development Server

```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) in your browser.

---

## Default Admin Credentials

- **URL**: `http://localhost:3000/admin/login`
- **Email**: `admin@dotefo.com`
- **Password**: `admin123`

---

## Admin Documentation

### How to Add a New Marketplace Platform (e.g. Myntra or JioMart)

1. Go to **Admin Portal → Marketplace Platforms**.
2. Click **Add Marketplace Platform**.
3. Enter Platform Name (e.g. `JioMart`), Website URL (`https://jiomart.com`), and choose a theme color.
4. Click **Save Platform**.
5. The new platform is immediately available when creating or editing products—**no code modifications required**!

### How to Update Prices Rapidly

1. Go to **Admin Portal → Quick Price Editor**.
2. Find the product and click **Edit** on the platform price card.
3. Enter the updated price and click **Update Price**.

### How to Moderate Customer Reviews & Suggestions

1. Go to **Admin Portal → Customer Feedback**.
2. View new entries under the **Pending** tab.
3. Click **Approve** to publish publicly, or click **Post Reply** to attach an official response from Dotefo.

### How to Configure WhatsApp Support Number

1. Go to **Admin Portal → Brand Settings**.
2. Select the **WhatsApp Config** tab.
3. Enter your business phone number (with country code, e.g., `+919876543210`).
4. Click **Save Settings**.

---

## Production Build & Deployment

```bash
# Type generation
npx next typegen

# Type check
npm exec tsc -- --noEmit

# Production Build
npm run build

# Start Production Server
npm run start
```
