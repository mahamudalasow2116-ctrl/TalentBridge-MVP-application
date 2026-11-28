# TalentBridge MVP

A responsive demonstration of a skilled refugee inclusion platform: professional profiles, Skills Passport, credential review workflow, job matching, mentorship, career pathways, work/access resources, and role-based demo dashboards.

## Run locally

1. Install Node.js (LTS) from https://nodejs.org/.
2. Open a terminal in this project folder.
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```
5. Open the local URL Vite prints (usually `http://localhost:5173`).

## Demo features

- Use the **View as** dropdown in the top-right to switch between Professional, Employer, Mentor, and Administrator views.
- Professional: edit profile, add skills, submit credential evidence, search jobs, apply, save jobs, request mentors, and check off career readiness items.
- Employer: switch to Employer and open Dashboard to see fictional candidate profiles; use Opportunities to post a demo role.
- Administrator: switch to Administrator and open Dashboard to review credential statuses.
- The app stores changes in React state for the current browser session only. Reloading resets demo data.

## Important prototype limitations

- This version uses fictional sample data and local state. It does not include production authentication, persistent database, actual document uploads, email notifications, real job applications, or live legal resources.
- Credential status is a platform workflow demonstration, not official recognition of qualifications.
- Before production, connect Supabase Auth and PostgreSQL, implement server-enforced role permissions and row-level security, add private storage with signed access, audit logs, consent controls, and reviewed official country resources.
- Do not enter real identity, asylum, or other sensitive documents into this prototype.

## Technology

React, Vite, JavaScript, CSS, Lucide React. The code is kept in a small, beginner-friendly structure:

- `src/main.jsx` — application components and demo interactions
- `src/style.css` — responsive design
- `index.html` — app entry point
