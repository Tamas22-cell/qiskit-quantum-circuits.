# Qiskit Quantum Circuits

### From Beginner to Advanced

A responsive ebook landing page with registration and sign-in. After authentication, users can open the ebook using a short-lived signed link from a private Supabase Storage bucket.

## Ebook

- **Title:** Qiskit Quantum Circuits — From Beginner to Advanced
- **Language:** English
- **Format:** PDF

## Setup

1. Create a Supabase project.
2. In **Authentication → URL Configuration**, add the deployed website URL to the allowed redirect URLs.
3. Create a **private** Storage bucket named `ebooks`.
4. Upload the PDF to that bucket with this exact object name: `Qiskit_Quantum_Circuits_ebook_EN.pdf`.
5. In `index.html`, replace `YOUR_SUPABASE_URL` and `YOUR_SUPABASE_ANON_KEY` with the project's URL and public anon/publishable key. Never put a service-role key in this website.
6. In Supabase SQL Editor, allow signed-in users to read the ebook object (the bucket must remain private):

   ```sql
   create policy "Authenticated users can access ebook"
   on storage.objects
   for select
   to authenticated
   using (bucket_id = 'ebooks');
   ```

   This allows authenticated users to request a signed link; the link expires after 60 seconds.

## Publish with GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then save. The site uses `index.html` and requires no build step.

## Development status

The landing page, responsive styling, registration/sign-in interface, and authenticated ebook-link flow are in place. Connect the Supabase project and upload the PDF before registration and ebook access can work.
