# Handoff Documentation

**Project:** HEW Talent Analytics & Job Matching Platform  
**Team:** Team-Boogies  
**Handoff Date:** December 2026  
**Receiving Team:** HEW University Career Services and University IT

This document gives the operations team what it needs to run, support, and extend the platform after the project closes.

---

## 1. System Architecture

```mermaid
flowchart LR
    S["Students"] --> W["Web Application"]
    E["Employers"] --> W
    C["Career Coaches"] --> W
    W --> SSO["University SSO Login"]
    W --> P["Profile & Resume Parser"]
    W --> J["Job Posting Portal"]
    P --> M["Matching Engine"]
    J --> M
    M --> G["Skill-Gap & Admin Dashboards"]
    P --> DB[("Platform Database")]
    J --> DB
    M --> DB
    SIS["Student Records System"] --> P
```

| Component | Purpose |
|---|---|
| **Web Application** | Single site for students, employers, and career coaches, with role-based permissions |
| **University SSO Login** | All users sign in with university or employer accounts |
| **Profile & Resume Parser** | Extracts text and skills from resumes and normalizes them to a standard skill list |
| **Student Records System (SIS)** | Supplies course completion records to student profiles |
| **Job Posting Portal** | Employers create, edit, close, and repost job listings |
| **Matching Engine** | Scores each student against each posting based on skill overlap |
| **Skill-Gap & Admin Dashboards** | Show students missing skills; show coaches placement and engagement metrics |
| **Platform Database** | Stores profiles, postings, match scores, and consent records |

**Data privacy (FERPA):** Students must opt in before any employer can see their profile. Consent is stored with each profile and checked on every employer view.

---

## 2. Operational Runbook

### Routine Operations

| Task | Frequency | Owner |
|---|---|---|
| Sync course records from the SIS | Nightly | University IT |
| Recalculate match scores for active postings | Nightly | University IT |
| Review parser errors and unrecognized skills | Weekly | Career Services admin |
| Add new skills to the standard skill list | Monthly | Career Services admin |
| Review user access and remove inactive employer accounts | Each semester | University IT |
| Audit consent records for FERPA compliance | Each semester | Compliance Office |

### Common Issues

| Issue | Likely Cause | Action |
|---|---|---|
| Student cannot log in | SSO account not active | Confirm enrollment status with University IT |
| Resume skills look wrong | Unusual resume format | Ask the student to review and correct skills on their profile |
| Course records missing | Nightly SIS sync failed | Check the sync log and rerun the job |
| Employer sees no candidates | Students have not opted in, or posting has no listed skills | Confirm posting skills and consent settings |

### Escalation Path

Career Services admin → University IT help desk → Platform technical lead → Project sponsor (Director of Career Services)

---

## 3. User Manual

### Students
1. Sign in with your university account.
2. Upload your resume and add portfolio links.
3. Review the skills the system extracted and correct any errors.
4. Opt in to share your profile with employers.
5. Open **My Matches** to see your top jobs and the skills you are missing for each one.

### Employers
1. Sign in with your employer account.
2. Create a job posting and list the required skills.
3. Open a posting to see ranked candidates who have opted in.
4. Mark each candidate's status (reviewed, interviewing, hired, or declined).

### Career Coaches
1. Sign in with your staff account.
2. Use the admin dashboard to track placement and engagement metrics.
3. Use the in-demand skills report to guide advising and workshops.

---

## 4. Deferred Scope

Live video interviews, interview recordings, and AI interview summaries were deferred by the CCB on 10/26/2026. They are logged as issues #40 to #46 with the `deferred-scope` label for a future phase.
