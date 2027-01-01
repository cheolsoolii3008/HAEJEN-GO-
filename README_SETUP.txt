HAEJEN GO — STARTER ADMIN WORKSPACE

Files:
- index.html: your original buyer website (kept unchanged)
- admin.html: private admin workspace starter
- supabase-schema.sql: database tables and Row Level Security policies

IMPORTANT STATUS
This is a starter build, not a fully connected live application yet. The admin page requires a Supabase project and two admin accounts before login and shared real-time data can work. The existing buyer page is preserved and is NOT yet connected to the database; public catalog/order sync is the next integration step. Do not advertise this as fully operational until that step is completed.

SETUP
1. Create a Supabase project at https://supabase.com and keep its project URL and anon/public key.
2. In Supabase > SQL Editor, run the entire supabase-schema.sql file.
3. In Supabase > Authentication > Users, create the Owner and Partner user accounts with email/password.
4. In SQL Editor, add each user to admin_profiles, replacing the UUIDs with the actual Auth user IDs:
   insert into public.admin_profiles(user_id,display_name,role,active)
   values ('OWNER-USER-UUID','Owner','owner',true),
          ('PARTNER-USER-UUID','Partner','partner',true);
5. Open admin.html in a text editor and replace:
   PASTE_SUPABASE_PROJECT_URL with the Project URL
   PASTE_SUPABASE_ANON_KEY with the anon/public key
   NEVER use or paste the service_role key in browser code or chat.
6. Upload admin.html and supabase-schema.sql to the same GitHub repository as index.html and commit changes. Vercel will deploy them. The admin URL will be https://YOUR-DOMAIN/admin.html

SECURITY
- Keep Supabase RLS enabled. Do not disable RLS.
- Only add trusted admin user IDs to admin_profiles.
- Finance data is protected by admin-only RLS.
- This starter does not yet provide public buyer order submission or public product synchronization. Those require a separate safe public-facing integration and should not expose finance data.
