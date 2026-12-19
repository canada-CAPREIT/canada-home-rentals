# Canada Home Rentals — website bundle

## Files
- `index.html` — responsive static website, search/filter UI, Canadian province and territory directory, reference-property cards, enquiry email-draft form and legal-information modals.
- `assets/images/illustrative-canadian-apartment-exterior.webp` — AI-generated illustrative exterior image. It is not a photograph of a named property.
- `data/properties.json` — empty authorized/company inventory plus a separate set of third-party public reference records.
- `sitemap.xml`, `robots.txt` — replace the GitHub Pages URL placeholders before deployment.

## Current status and important limits
1. No company-owned, managed or authorized rental property records have been supplied. The company inventory is intentionally empty.
2. Four CAPREIT property examples are separately labelled as third-party public references. They are not offered, managed or represented by Canada Home Rentals. Current rents, unit availability, photos, amenities and policies are not copied into the site.
3. The enquiry form prepares a `mailto:` email draft addressed to `canadacapreit.propertyinvest@gmail.com`. The visitor must send it manually. There is no server-side delivery, database storage, confirmation receipt or appointment booking.
4. Resident login, password recovery, saved homes, application tracking, admin editing, file uploads, notifications and payments are not implemented in static HTML. Do not simulate authentication in browser JavaScript.
5. The map links open a map search for verified third-party reference addresses. No third-party map API key or embedded map is used.

## Deploy to GitHub Pages
1. Create or open your repository.
2. Upload the contents of this folder to the repository root (not the parent folder).
3. Replace `YOUR-GITHUB-USERNAME` and `YOUR-REPOSITORY` in `sitemap.xml` and `robots.txt`.
4. Open **Settings → Pages**.
5. Choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
6. Wait for GitHub Pages to publish the site.

## Before using this as a rental business website
- Confirm the legal company name, business registration and final logo.
- Obtain written authority to market each property.
- Supply a property inventory with full address, property type, rent, unit details, amenities, policies, source evidence, photos and last-verified date.
- Only use photos owned by the business or licensed for this use. AI imagery must remain clearly labelled illustrative.
- Replace the draft privacy and terms text with reviewed legal policies.
- Configure a backend before accepting real applications or storing personal information.

## Suggested secure backend architecture (Supabase or equivalent)
Create tables:
- `properties`: id, name, street, city, province_code, postal_code, property_type, description, source_url, authority_document_path, status, last_verified_at, created_by.
- `units`: id, property_id, bedrooms, bathrooms, square_feet, rent_cad, availability_status, available_from, floorplan_path, last_verified_at.
- `amenities`: id, property_id, label, details, source_url.
- `media`: id, property_id, storage_path, alt_text, is_ai_illustrative, licence_or_authority_note.
- `enquiries`: id, property_id, full_name, email, request_type, preferred_viewing_date, occupants, message, status, assigned_to, created_at.
- `profiles`: id linked to authenticated user, role (`tenant`, `staff`, `admin`), created_at.
- `saved_properties`: user_id, property_id, created_at.
- `audit_logs`: actor_id, action, record_type, record_id, created_at.

Security:
- Enable Row Level Security on every table.
- Public visitors may read only published property and unit fields that are explicitly public.
- Tenants may read and update only their own profile and records.
- Staff/admin actions must be protected by role checks enforced in database policies or trusted server functions.
- Keep service-role keys, SMTP credentials and payment secrets only in server-side environment variables. Never put them in `index.html` or a public GitHub repository.
- Use a serverless function/Edge Function for enquiry intake, email notifications, rate limiting, spam protection and audit logging.
- Use a trusted payment provider only after legal and business verification. Never collect card data directly.
- Configure backups, retention, consent, privacy notices and incident response before launch.

## Property data source note
The public reference cards link directly to the CAPREIT pages used to verify their addresses. They are research examples only. This website is not affiliated with CAPREIT.
