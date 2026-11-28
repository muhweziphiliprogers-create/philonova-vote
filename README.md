# PHILNOVA VOTE

A free-voting platform starter built with Next.js and Supabase.

## Voting model
One vote per authenticated, email-confirmed account per competition. The database enforces uniqueness; vote casting happens through a server-side PostgreSQL function.

## Setup
1. Install dependencies with `npm install`.
2. Create a Supabase project and run `supabase/schema.sql` in the SQL editor.
3. Copy `.env.example` to `.env.local` and set the Supabase URL and anon key.
4. Run `npm run dev`.
5. Deploy the repository to Vercel and add the same environment variables.

## Important
This is an MVP starter, not a certified election system. Email verification does not prove one-human-one-account. Before a public contest, add CAPTCHA/rate limiting, monitoring, backups, privacy/consent notices, admin review workflows and independent security testing. Never expose Supabase service-role keys in browser code.
