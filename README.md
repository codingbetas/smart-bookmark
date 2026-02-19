Smart Bookmark Manager

A real-time bookmark manager built with Next.js (App Router), Supabase (Auth, Database, Realtime), and Tailwind CSS.

🚀 Live Demo

Live URL:
(Add your Vercel URL here after deployment)

📦 GitHub Repository

https://github.com/codingbetas/smart-bookmark

✅ Features

Google OAuth authentication (no email/password)

Add bookmark (title + URL)

Delete bookmark

Bookmarks are private per user

Real-time updates across tabs

Secure Row Level Security (RLS)

Fully deployed on Vercel

🛠 Tech Stack

Next.js (App Router)

Supabase

Authentication (Google OAuth)

PostgreSQL Database

Realtime subscriptions

Tailwind CSS

TypeScript

🔐 How It Works

Users authenticate using Google OAuth via Supabase.

Supabase creates a user session.

Bookmarks are stored in a bookmarks table.

Each bookmark includes a user_id.

RLS policies ensure users only access their own data.

Supabase Realtime listens for changes and updates the UI instantly.

🧠 Problems Faced & Solutions
1️⃣ React 19 setState Warning

Problem:
React 19 threw a "Calling setState synchronously within an effect" warning.

Solution:
Refactored data fetching to avoid synchronous state updates inside effects and used async patterns compatible with React 19.

2️⃣ Realtime Not Updating Initially

Problem:
Realtime updates were not triggering across tabs.

Solution:
Configured Supabase Realtime subscription correctly with user-specific filters and ensured proper cleanup on unmount.

3️⃣ OAuth Redirect Issues in Production

Problem:
Google login failed after deployment.

Solution:
Configured Supabase Authentication URL settings to include the Vercel deployment URL as both Site URL and Redirect URL.

⏱ Development Time

Completed within the 72-hour time limit.

📌 Notes

Environment variables are stored securely and not committed.

RLS is enabled to ensure user data isolation.

Realtime updates are implemented using Supabase subscriptions.