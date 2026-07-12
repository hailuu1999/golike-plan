# UI/UX Design Brief: Social Media Engagement Platform

**Project Overview:** A platform connecting Advertisers (who buy social media engagement) with Workers (who complete tasks to earn points/money). 

**Designer Goal:** We need high-fidelity UI designs for **three separate interfaces**. 
1. **Worker App:** Mobile-first (App-like feel). Needs to feel gamified, energetic, and trustworthy.
2. **Advertiser Portal:** Desktop-first (Dashboard). Needs to feel professional, clean, and data-driven.
3. **Admin Dashboard:** Desktop-first (Internal tool). Needs to focus on data density and fast workflows (like rapid approvals).

---

## 1. Global Design System & Vibe
*   **Color Palette (Suggestion):** 
    *   *Worker App:* Energetic colors (Electric Blue or vibrant Purple/Orange gradients) to make earning points feel fun.
    *   *Advertiser/Admin:* Professional tones (Deep navy, clean white, slate gray).
*   **Typography:** Modern, clean sans-serif (e.g., Inter, Poppins, or Roboto).
*   **Style:** Modern, slight glassmorphism for cards, soft shadows, rounded corners. Very clean and intuitive.

---

## 2. Worker App (Mobile-First UI)
*This is for everyday users trying to make money. It must look trustworthy and easy to use.*

**Key Screens Needed:**
1.  **Splash & Onboarding:** Introduction to how they can earn money.
2.  **Auth Flow:** Login, Sign Up, Forgot Password.
3.  **Home / Dashboard:**
    *   Big visually appealing card showing **Current Points Balance**.
    *   Quick stats: Tasks completed today.
    *   A "News / Announcements" carousel at the top.
    *   "Quick Start" button to jump into available tasks.
4.  **Job Feed (Task Marketplace):**
    *   A list/feed of available tasks (cards showing platform icon like Facebook/TikTok, action type, and point reward).
    *   Filter tabs (e.g., "All", "TikTok", "Facebook", "Instagram").
5.  **Task Execution Screen:**
    *   When a user clicks a task, show a detailed view: "Like this post".
    *   A big CTA button: "Open App to Perform Task".
    *   Below it: A section to **Upload Screenshot** as proof, or a "Verify Now" button (for API).
6.  **Mission Center (Gamification):**
    *   Progress bars for daily/weekly missions (e.g., "Do 10 TikTok likes - 5/10 completed").
    *   Gift box icons for claiming rewards.
7.  **Wallet & Cash-out:**
    *   Points balance and the fiat currency equivalent (e.g., 5000 Points = $5).
    *   Form to add Bank/E-Wallet details.
    *   Withdrawal history list (Status: Pending, Completed, Rejected).
8.  **Profile & Settings:**
    *   UI to link Social Accounts (Input fields for Facebook link, TikTok ID, etc. with verification badges).

---

## 3. Advertiser Portal (Desktop-First Dashboard)
*This is for business clients spending money. It must look like a professional SaaS product.*

**Key Screens Needed:**
1.  **Auth Flow:** Login, Sign Up.
2.  **Advertiser Dashboard:**
    *   Summary cards: Total Spend, Active Campaigns, Total Engagement Gained.
    *   Simple line charts showing daily engagement velocity.
3.  **Campaign Management (List):**
    *   A data table of all their campaigns (ID, Name, Platform, Status, Progress Bar, Budget Spent).
4.  **Create Campaign Wizard (Crucial Flow):**
    *   Step 1: Select Platform (Big logos for FB, IG, TikTok).
    *   Step 2: Select Action (Like, Follow, Comment).
    *   Step 3: Paste Post URL.
    *   Step 4: Set Quantity (How many likes?) and budget overview.
5.  **Wallet & Billing:**
    *   Current balance.
    *   "Add Funds" modal (showing bank transfer info or payment gateway).
    *   Transaction history table.

---

## 4. Admin Dashboard (Desktop-First UI)
*This is for internal staff. Focus on data density and speed.*

**Key Screens Needed:**
1.  **Admin Login:** Secure login page.
2.  **Main Overview:** Platform health, total profit, pending withdrawal requests alert.
3.  **User Management:**
    *   Table listing all users.
    *   Detail view to see a user's linked accounts and fraud rating.
    *   Buttons to "Ban", "Suspend", "Warn".
4.  **Task Verification Queue (Crucial for Admin Speed):**
    *   A UI optimized for rapid checking. 
    *   Shows a split screen or cards: Left side shows the task requirements, Right side shows the image uploaded by the worker.
    *   Two big buttons: **[Approve (Hotkey: Enter)]** and **[Reject (Hotkey: Del)]**.
5.  **Financial Queue:**
    *   List of pending Worker withdrawal requests (with "Approve Payment" button).
    *   List of pending Advertiser manual deposits.
6.  **News & Mission Builder:**
    *   Simple forms to create new announcements or daily missions.
    *   Settings page to adjust the "Point-to-Money Exchange Rate".
