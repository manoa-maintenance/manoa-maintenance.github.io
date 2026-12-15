---
layout: page
title: Manoa Maintenance
subtitle: Report and track campus maintenance issues
---

[![Manoa Maintenance CI](https://img.shields.io/github/actions/workflow/status/manoa-maintenance/manoa-maintenance/ci.yml?branch=main&label=Manoa%20Maintenance%20CI&logo=github)](https://github.com/manoa-maintenance/manoa-maintenance/actions/workflows/ci.yml)

## Table of Contents

- [Overview](#overview)
- [User Guide](#user-guide)
- [Developer Guide](#developer-guide)
- [Development History](#development-history)
- [Community Feedback](#community-feedback)
- [Contact Us](#contact-us)

## Overview

Manoa Maintenance aims to help students at the University of Hawaiʻi at Mānoa stay informed about broken or damaged facilities around campus.

Students may encounter broken water fountains, vending machines, bathrooms, sidewalks, and other campus facilities without knowing whether these problems have already been reported.

Our application provides a centralized platform where students can report maintenance issues, browse reports submitted by others, check their statuses, and favorite issues they want to follow.

Each student will have a personalized dashboard displaying their submitted and favorited reports, including the current status and how long each issue has been active.

Administrators will be able to review reports, remove spam submissions, and update maintenance statuses.

### Our Team

- [Bryant Baptista](https://bryantbaptista.github.io/)
- [Abigail Butay](https://abbybutay.github.io/)
- [Justin Camerlingo](https://camerlingo.github.io/)
- [Peter Nguyen](https://pkn47.github.io/)

### Project Links

- [GitHub Organization](https://github.com/manoa-maintenance)
- [Team Contract](https://docs.google.com/document/d/1f4wfhXAxkfQnbE1ag5_OznjIxdNxA-wbZJp1pjkTvIo/edit?usp=sharing)
- [M1 Project Board](https://github.com/orgs/manoa-maintenance/projects/3)
- [M2 Project Board](https://github.com/orgs/manoa-maintenance/projects/5)
- [M3 Project Board](https://github.com/orgs/manoa-maintenance/projects/8)

### Deployment

The application is now deployed to Vercel. Visit the Manoa Maintenance application [here](https://manoa-maintenance.vercel.app).

### Technologies

Manoa Maintenance was developed using the following technologies:

- GitHub
- GitHub Actions
- Next.js
- React
- React Leaflet
- TypeScript
- Bootstrap 5
- PostgreSQL
- Prisma
- Auth.js
- Playwright
- ESLint
- Vercel

## User Guide

The following pages demonstrate the functionality of Manoa Maintenance.

### Landing Page

Introduces Manoa Maintenance, explains how students can report maintenance problems, and provides options to sign in or register.

<img src="landing_m3.png" alt="Landing Page" width="100%">

### Sign In and Sign Up

Students can register for an account or sign in to access the application's features.

Once logged in, students will be able to access their personalized dashboard and submit reports.

<img src="signinupdated.png" alt="Sign In Page" width="100%">
<img src="signupupdated.png" alt="Sign Up Page" width="100%">

### User Dashboard Page

The User Dashboard displays maintenance reports submitted or favorited by the logged-in student.

Students can view the status of each report (Pending, In-Progress, or Resolved) and the date of submission.

The dashboard allows students to conveniently track issues they are interested in.

<img src="finaldashboard_m3.png" alt="Dashboard Page" width="100%">

### Browse Page

The Browse Page displays existing maintenance reports submitted by students.

Users can filter reports by location and maintenance status to find issues most relevant to them.

Each report's location is linked to the Campus Map Page, allowing students to see exactly where the reported issue is located.

This feature helps students determine whether a maintenance issue has already been reported, reducing duplicate reports and making it easier to stay informed about campus facility conditions.

<img src="finalbrowse_m3.png" alt="Browse Page" width="100%">

### Submit a Report Page

The Submit a Report Page allows logged-in students to report broken or damaged campus facilities.

Students provide a title, building name, location details, description, and select an issue category. Attaching a photo is optional.

The building field includes a searchable dropdown menu of UH Manoa buildings, making it easier to select the correct location without worrying about typos.

After submission, the report will appear on the Browse Page and the user's dashboard.

<img src="finalsubmit_m3.png" alt="Submit Page" width="100%">

### Report Details Page

The Report Details Page displays detailed information about a specific maintenance issue reported on campus.

Students can view the report's location, description, attached photo (if provided), submission date, and current status.

A separate section displays other maintenance reports within the same building, allowing students to identify related issues nearby.

The page also includes a comment section where students can add and view comments related to the report. All comments are anonymous.

<img src="finalview_m3.png" alt="Report Details Page" width="100%">
<img src="finalcomment_m3.png" alt="Comment Section" width="100%">

### Admin Pages

Admin accounts have access to additional features on the Browse Page that regular User accounts do not.

Administrators can update report statuses to reflect the progress of repairs and also delete spam or inappropriate reports and comments.

This allows administrators to keep maintenance information organized and provide students with updates on reported issues.

Admin accounts will also have access to the User Management Page, which shows a list of all Users, Admins, and their associated email upon signup.

<img src="admin_m3.png" alt="Admin Page" width="100%">
<img src="finaladmin_m3.png" alt="Admin Page 2" width="100%">

### Campus Map Page

The Campus Map Page allows students to visualize the locations of reported maintenance issues across campus.

Each map marker represents a location with one or more maintenance reports.

Clicking on a marker displays all reports associated with that building. Each report includes a clickable link that directs students to its respective Report Details Page.

This feature helps students easily identify maintenance issues in different areas of campus.

<img src="finalmap_m3.png" alt="Campus Map Page" width="100%">

### Feedback Page

The Feedback Page allows students to give their thoughts on the functionality of Manoa Maintenance directly to us.

Students may choose to provide their name and email, or remain anonymous. After pressing Submit, their form will be sent to a team member's email inbox for review.

This also allows us to quickly address technical issues with Manoa Maintenance should students discover any.

<img src="finalfeedback_m3.png" alt="Campus Map Page" width="100%">

### Change Password Page

The Change Password page allows students to easily change their password when needed.

Students must correctly type their current password in order to change to a new one.

<img src="finalchangepass_m3.png" alt="Change Password Page" width="100%">

## Developer Guide

This guide explains how to download, install, run, and modify the Manoa Maintenance application.

### Prerequisites

Before installing Manoa Maintenance, make sure you have the following software installed:

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) and npm
- [PostgreSQL](https://www.postgresql.org/download/)
- [Visual Studio Code](https://code.visualstudio.com/) (recommended)

### Download the Application

Clone the Manoa Maintenance application repository:

```bash
git clone https://github.com/manoa-maintenance/manoa-maintenance.git
```

Navigate into the project directory:

```bash
cd manoa-maintenance
```

### Install Dependencies

Install the required packages:

```bash
npm install
```

### Configure the Database

Create a PostgreSQL database named `manoa-maintenance`.

Create a `.env` file in the root directory of the application and add:

```dotenv
DATABASE_URL="postgresql://USERNAME:PASSWORD@localhost:5432/manoa-maintenance?schema=public"
NEXTAUTH_SECRET="YOUR_GENERATED_SECRET"
```

Replace `USERNAME` and `PASSWORD` with your PostgreSQL credentials. Replace `YOUR_GENERATED_SECRET` with a securely generated secret.

Do not commit the `.env` file to GitHub.

Apply the database migrations:

```bash
npx prisma migrate dev
```

Generate the Prisma Client:

```bash
npx prisma generate
```

Optionally, populate the database with development data:

```bash
npm run seed
```

### Run the Application

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Modify the Application

The project uses Next.js, React, TypeScript, PostgreSQL, and Prisma.

Important directories include:

- `src/app/` — Application pages and routes.
- `src/components/` — Reusable React components.
- `src/lib/` — Database connections, authentication, and application logic.
- `prisma/` — Database schema and migrations.
- `public/` — Static images and other assets.

Developers can modify the appropriate files in Visual Studio Code. Next.js automatically updates the development application when source files change.

If you modify the Prisma database schema, create and apply a new migration:

```bash
npx prisma migrate dev --name describe-change
```

### Test the Application

Check the code using ESLint:

```bash
npm run lint
```

Run Playwright tests:

```bash
npx playwright test
```

Verify that the application builds successfully:

```bash
npm run build
```

## Development History
### Milestone 1

[Milestone 1](https://github.com/orgs/manoa-maintenance/projects/3) focused on project planning, initial setup, and creating mockups for the application.

### Milestone 2

For [Milestone 2](https://github.com/orgs/manoa-maintenance/projects/5), our team focused on developing the core functionality of Manoa Maintenance. This includes implementing maintenance report submission, displaying reported issues, managing report statuses, and connecting the application to a database.

### Milestone 3

For [Milestone 3](https://github.com/orgs/manoa-maintenance/projects/8), our team focused on completing the remaining functionality and improving the overall quality of Manoa Maintenance. This included finishing maintenance report submission, developing administrative and campus map features, implementing a feedback page, improving testing, fixing outstanding issues, and preparing the application for its final release.

## Community Feedback

Manoa Maintenance was shown to several students outside of ICS 314 to gather feedback on usefulness, functionality and future improvements.

Overall, users shared that Manoa Maintenance is useful for both students and faculty. One user stated that they were on their way to a bathroom but learned it was closed through Manoa Maintenance. Another user stated that Manoa Maintenance saves time for students and allows school faculty to take action faster than before.

Users also suggested several features for future development:

- Live Bathroom Status: Display a live ticker at the top of the website showing which campus bathrooms are open or closed.
- Report Notifications: Allow users to receive text notifications when reports they have favorited are marked as fixed.
- Nearby Alternatives: Show nearby functioning facilities when users view a report about a broken or unavailable facility.

## Contact Us

Feedback for Manoa Maintenance can be given through this [form](https://manoa-maintenance.vercel.app/feedback).

Additionally, feel free to reach out to any member of our team below:

- [Bryant Baptista](https://bryantbaptista.github.io/) (bryantb4@hawaii.edu)
- [Abigail Butay](https://abbybutay.github.io/) (abutay4@hawaii.edu)
- [Justin Camerlingo](https://camerlingo.github.io/) (camerlin@hawaii.edu)
- [Peter Nguyen](https://pkn47.github.io/) (pk49@hawaii.edu)
