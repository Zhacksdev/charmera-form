# Charmera order site

Order site for Charmera, which sells charm bracelets and photo keychains. Customers design a set, pay by QRIS and follow their order. The owner runs the shop from an admin page.

**Live site:** [charmera-form.vercel.app](https://charmera-form.vercel.app)

![Charmera order page with three bracelet packages and a list of chosen charms](docs/preview.jpg)

## Features

**For customers**

- Build a bracelet charm by charm, or a keychain from an uploaded photo that can be cropped on the page
- See the total while choosing, then pay by QRIS and upload the proof
- Track an order with its code and the WhatsApp number used at checkout

**For the owner, at `/admin`**

- Orders and their status, with CSV import and export
- Finance dashboard, packages, charms, stock and shop settings

## Built with

Next.js 16 (App Router and Server Actions), React 19, TypeScript, Tailwind CSS, Supabase (PostgreSQL and file storage), Vercel.

## Security

- Row level security lets visitors read active packages and charms, and create orders. They cannot read orders.
- Order tracking runs on the server. It needs the order code and the matching WhatsApp number, and returns only what the customer needs.
- The admin password lives in the environment, and the session is a signed, HTTP-only cookie.

## Run it locally

1. Create a Supabase project and run [`supabase/schema.sql`](supabase/schema.sql) in the SQL Editor.
2. Create `.env.local`:

   ```bash
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=
   SUPABASE_SERVICE_ROLE_KEY=
   ADMIN_PASSWORD=
   ```

3. Start the site at `http://localhost:3000`:

   ```bash
   npm install
   npm run dev
   ```

The web images in `public/` are generated from the Figma exports in `assets/`. After replacing an SVG there, run `node scripts/export-assets.mjs`.
