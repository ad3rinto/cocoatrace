✅ MASTER CURSOR PROMPT
(Paste this into Cursor as a new project instruction)

You are a senior full-stack engineer.

Build a production-ready Progressive Web App for a Cocoa Farm Visibility MVP using:

Next.js 14 (App Router)
TypeScript
Tailwind CSS
Supabase (Postgres + Auth + Storage)
Mapbox GL JS (or Leaflet if simpler)
IndexedDB for offline storage
Service Worker for offline sync
Deployable on Vercel
The app must be mobile-first and optimized for low-end Android devices.

PROJECT PURPOSE
Field agents in rural areas use Android phones to:

Register cocoa farmers
Capture GPS plot location (6 decimal precision WGS84)
Optionally draw polygon boundaries
Capture farmer + farm photos
Work fully offline
Sync automatically when internet returns
Admins export CSV for EUDR compliance
Target scale: 500–2000 farms initially.

CORE REQUIREMENTS
1️⃣ Authentication
Use Supabase Auth.

Roles:

agent
admin
Agents:

Can create/edit farmers and plots
Only see their own data
Admins:

View all data
Export CSV
See dashboard totals
2️⃣ Data Model (Create Supabase Schema)
Create SQL schema and migration file.

Tables:

agents

id (uuid, pk)
name
email
role (agent/admin)
created_at
farmers

id (uuid, pk)
full_name
phone
id_number
photo_url
agent_id (fk agents.id)
created_at
plots

id (uuid, pk)
farmer_id (fk farmers.id)
latitude decimal(9,6)
longitude decimal(9,6)
polygon_geojson jsonb (nullable)
plot_size_hectares decimal
cocoa_variety text
last_harvest_volume_kg decimal
land_clearing_since_2020 boolean
clearing_photo_url text
agent_id (fk agents.id)
created_at
plot_photos

id (uuid)
plot_id (fk plots.id)
photo_url
Add proper indexes.

3️⃣ Mobile UI Requirements
Mobile-first layout.

Large touch buttons.
Minimal typing.
Clear icons.
High contrast.

Screens:

Login Screen

Agent Home Screen:

Register Farmer (large button)
Map Plot
My Farms
Register Farmer Screen:

Full name
Phone
ID number
Camera capture
Save button (large)
Map Plot Screen:

Button: “Capture GPS Location”
Show current coordinates (6 decimals)
Button: “Start Boundary Walk” (optional polygon drawing)
Show calculated area in hectares
Capture 2–3 plot photos
Cocoa variety dropdown
Harvest volume input
Yes/No land clearing toggle
Conditional clearing photo upload
Save Plot button
My Farms:

List view
Search
Filter
Admin Dashboard:

Total farms mapped
Total area
Export CSV button
Table view
4️⃣ GPS + Mapping
Use Mapbox or Leaflet.

Requirements:

Get high accuracy GPS
Store latitude/longitude to 6 decimals
Allow optional polygon drawing
Calculate area in hectares from polygon
Display map preview after capture
5️⃣ Offline-First Architecture
CRITICAL:

App must work without internet.

Implement:

IndexedDB local storage layer
Store farmers + plots locally first
Mark records as “pending_sync”
Background sync when connection restored
Retry failed uploads
Queue photo uploads
Use a service worker.

If offline:

All forms still usable
Show “Offline Mode” badge
When online:

Auto sync silently
Prevent duplicate submissions.

6️⃣ File Storage
Use Supabase Storage buckets:

farmer-photos
plot-photos
clearing-photos
Compress images before upload.
Limit file size for low data usage.

Store public URLs in database.

7️⃣ CSV Export
Admin-only feature.

Generate CSV with columns:

Farmer ID
Farmer Name
Plot ID
Latitude
Longitude
Plot Size (ha)
Cocoa Variety
Harvest Volume
Land Clearing Since 2020
Agent
Created Date

Allow one-click download.

8️⃣ Performance Requirements
Lighthouse mobile score above 85
Lazy load map component
Optimize bundle size
Use dynamic imports
Compress images
Minimal dependencies
Must load fast on 3G.

9️⃣ PWA Requirements
Installable
Manifest.json
Offline fallback page
Cache static assets
Background sync enabled
10️⃣ Deliverables
Generate:

Folder structure
Supabase SQL schema
API routes
Offline sync utility
IndexedDB wrapper
Map component
Forms
CSV export utility
Service worker setup
Setup instructions
Provide step-by-step instructions to:

Create Supabase project
Add environment variables
Deploy to Vercel
Keep code clean and modular.

Use best practices.

Do not over-engineer.

Focus on reliability and clarity.

DEVELOPMENT APPROACH
First:

Scaffold project
Create database schema
Build authentication
Build farmer form
Build plot mapping
Implement offline layer
Implement sync logic
Add dashboard
Add CSV export
Optimize for performance
Work step-by-step and explain major architectural decisions briefly.

End of instructions.