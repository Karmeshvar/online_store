# File-Based Online Store Architecture (No Database)

## Goals & Constraints
- **Database-less persistence**: Store all data in flat files (JSON/CSV/Markdown). No SQL/NoSQL servers.
- **Split responsibilities**: Separate **Customer Store** (frontend) and **Admin Panel** (backend UI).
- **Editable blog**: Admin can edit a blog page; storefront renders it.
- **Product management**: Admin can create/update products in flat-file storage.
- **Lightweight**: Simple operational footprint, deployable on a single host.

## Recommended Stack
### Backend (Admin + API)
- **Runtime**: Node.js (LTS)
- **Framework**: Express.js (REST API + static admin UI hosting)
- **Auth**: HTTP-only session cookies + bcrypt password hash stored in flat file
- **File I/O**: Atomic writes with temp files and rename to prevent corruption
- **Validation**: Zod or Joi for request payload validation

### Frontend (Customer Store)
- **Framework**: Vite + React (or plain server-rendered templates if ultra-light)
- **Data access**: Fetch from backend API endpoints (read-only routes)
- **Styling**: Tailwind or simple CSS

### Data Storage Format (Flat Files)
- **Products**: `data/products.json`
- **Orders** (optional future): `data/orders.json`
- **Blog**: `data/blog.md` (or JSON with `title/body`)
- **Users**: `data/admin.json` (single admin account)

## Directory Layout (Example)
```
/online_store
  /admin
    /ui        # Admin SPA or server-rendered templates
    /server    # Express server
  /store
    /ui        # Customer-facing storefront
  /data        # JSON/MD files (flat-file storage)
  /docs
```

## Core Data Models
### Product (JSON)
```json
{
  "id": "sku_123",
  "name": "Canvas Tote",
  "description": "A durable canvas tote.",
  "price": 24.99,
  "currency": "USD",
  "images": ["/images/tote.jpg"],
  "inventory": 42,
  "categories": ["bags", "featured"],
  "status": "active",
  "createdAt": "2025-01-01T10:00:00Z",
  "updatedAt": "2025-01-02T12:00:00Z"
}
```

### Blog (Markdown)
- `data/blog.md` stores the full blog content.
- Optional `data/blog.json` for metadata (`title`, `updatedAt`, `author`).

## Backend API Design
### Public (Storefront)
- `GET /api/products` — list products (supports filters).
- `GET /api/products/:id` — product details.
- `GET /api/blog` — blog content (markdown or rendered HTML).

### Admin (Protected)
- `POST /api/admin/login` — authenticate admin.
- `GET /api/admin/products` — list products.
- `POST /api/admin/products` — create product.
- `PUT /api/admin/products/:id` — update product.
- `DELETE /api/admin/products/:id` — archive or delete product.
- `GET /api/admin/blog` — get blog content.
- `PUT /api/admin/blog` — update blog content.

## File Handling Strategy (Atomic Writes)
1. Validate payload with schema.
2. Read existing JSON/MD.
3. Apply mutation in memory.
4. Write to `*.tmp` file.
5. `fs.rename` temp file to actual file (atomic on most OS).
6. Maintain backup or version history if required.

## Admin Panel Features
- Product form (create/edit)
- Product listing with search/filter
- Blog editor (markdown textarea or WYSIWYG)
- Preview mode using markdown renderer (e.g., `marked`)
- Login form with session cookie

## Storefront Features
- Product grid with filters
- Product detail page
- Blog page renders markdown content
- Optional static generation for performance

## Implementation Plan (Step-by-Step)
1. **Initialize repo** with Vite React apps for `/store/ui` and `/admin/ui`.
2. **Create Express server** in `/admin/server` with routes for public + admin APIs.
3. **Define data folder** `/data` and seed `products.json` + `blog.md`.
4. **Implement file service** to read/write JSON/MD with atomic writes.
5. **Build admin auth** with session cookies and hashed password stored in `data/admin.json`.
6. **Build admin UI**: product CRUD + blog editor.
7. **Build storefront UI**: product listing, detail view, blog page.
8. **Integrate markdown rendering** in storefront (server-side or client-side).
9. **Add validation & error handling** around file operations.
10. **Add backups**: optional `data/backups/` rotation on write.
11. **Add tests** for file service and API endpoints.
12. **Deployment**: single Node process + static hosting of UI assets.

## Operational Considerations
- **Concurrency**: Use a write queue or mutex to avoid race conditions in file writes.
- **Data integrity**: Validate data on every write; keep backups.
- **Scalability**: Flat files are best for low-to-moderate traffic. For larger scale, migrate to DB.
- **Security**: Admin routes protected by auth middleware; store password hashes only.

## Optional Enhancements
- Versioned content for blog (timestamped file history).
- Soft-delete products by status instead of removing.
- Export/import tools for product data.
- Simple analytics via log files.
