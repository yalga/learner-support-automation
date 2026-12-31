PE html>
<!--
  ============================================================================
  LEARNER SUPPORT AUTOMATION — Phase 3 & 4
  ============================================================================
  README / HOW TO USE
  ----------------------------------------------------------------------------
  This is a single self-contained web app (HTML + CSS + JavaScript, no server,
  no internet connection needed). All data is stored in your browser's
  localStorage on this device; nothing is ever sent anywhere.

  HOW TO OPEN
    Double-click this file (or open it in Chrome, Edge, Firefox or Safari).

  TABS
    1. Intake          — log a learner's pre-session intake and the post-session
                         record. Every submission appears in the records table
                         below the form, where it can be edited, deleted or
                         exported to CSV.
    2. Resume Tailoring — paste a job posting, extract keywords, work through
                         the tailoring checklist, then save the outcome to the
                         learner's record. (This module guides you — it never
                         edits a resume file itself.)
    3. LinkedIn        — track the status of each LinkedIn section per learner
                         and see completion %.
    4. Platforms       — track each learner's job-platform accounts: account
                         exists, profile %, resume uploaded, job alerts, notes.
    5. Interview Prep  — record the 3 STAR stories built with each learner.
    6. Portfolio       — track GitHub portfolio sites, sections completed and
                         deployment status.
    7. Dashboard       — monthly summary counts for review, plus JSON backup
                         and CSV export.

  DATA MODEL NOTES
    - Learners are created automatically the first time you save an intake
      record for them (matched on email, then name).
    - The LinkedIn checklist, platform tracker, STAR stories and portfolio
      records are stored on the LEARNER (not per session), so a returning
      learner keeps their progress.
    - Each platform row says whether the learner already had the account or
      created it with Captiva, and keeps the creation date. The dashboard
      counts only accounts marked "Created with Captiva", in the month of
      that date.
    - Sample data is loaded the first time the app runs so you can try every
      tab immediately. Export JSON first, then clear your browser's site data
      (or use the Reset button on the Dashboard) to start with a blank app.

  BACKUP
    Header → "Export JSON" downloads everything as one file.
    Header → "Import JSON" validates the file and asks whether to merge it
    into your current data or replace it.
-->
