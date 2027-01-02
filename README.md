# Zero Trust IAM Lab

> Someone was inside the company, using other people's names. This is how I found the laptop behind it.

Hi, I'm Bryton McClintock. I've always been interested in cybersecurity, and identity and access management (IAM) is where I want to build my career.

This is my IAM project: a complete identity system running on one Ubuntu machine. It does the jobs that Microsoft Entra ID and SailPoint do in a company: sign-in with MFA, joiner/mover/leaver automation, access approvals, and a policy check on every request.

**43 live scenarios** attack and operate the running system, and **85 unit tests** cover the rules.

## The case of laptop LT-1008

In the lab's company, a stolen sign-in token was used to reach for Maria's account. Then someone signed in as Sam. Going by names alone, Maria and Sam looked like the problem.

I had planted bait: an account called `svc.payroll-backup` and a page called `/payroll/export-all`. Neither one is real, so nobody has a reason to touch them. Then someone touched both.

The names kept changing. The laptop never did.

![The investigation names laptop LT-1008 and lists the evidence](screenshots/3-investigation.png)

I locked that one laptop and its owner's account, and everyone else kept working. I did not call the owner guilty. The certificate proves which laptop was used, not who was typing, and he could be a victim too. The lock can be undone, and the evidence is kept in a log that shows any tampering.

That is the kind of work I want to do every day.

## My story

I stayed up all night for weeks, studying nonstop, because I wanted to understand how security really works. I earned my CompTIA Security+ in 2025. In December 2026 I finished my bachelor's degree in AI and robotics at Houston City College with a 4.0 GPA.

Then I wanted hands-on practice. I tried to get into Microsoft Entra ID and tools like it, and I kept running into things I had to pay for. I already knew my way around Linux virtual machines, so I didn't let that stop me. This project uses free, open-source parts instead.

I've helped a lot of people, and that is a big part of why IAM means so much to me. Behind every account is a person. Someone needs the right access on their first day. Someone's paycheck and private information need to stay private. When IAM is done well, people can do their jobs and trust that they are protected.

## Why hire me

**I find a way.** The tools I wanted to practice on cost money, so this project shows the same ideas for $0.

**I test what I claim.** The first time this ran on my own Ubuntu VM, it scored 38 of 39. One test needed a tool that setup never installed. The fix went into setup, that test got stricter, and it ran again until everything passed.

**I'm fair.** An investigation can hurt an innocent person. Mine follows the evidence to a laptop, protects the victims, and leaves room for the owner to be cleared.

**I think about the business.** One bad HR file could lock out a whole company, so the lab refuses a file that would remove too many people at once.

**I'm honest about limits.** I keep a list of what I would change before using this in a real company, and I can walk you through it.

## See it running on my VM

**Who has access to what.** Maria left the company, so she has nothing. James moved from finance to sales, so his payment access is gone.

![Access report](screenshots/1-who-has-access.png)

**The security manager is refused, and the log says why.** Grace's laptop, network and MFA all checked out. She still has no standing right to the encryption keys, because nobody does. Security staff request temporary access, get approval, and lose it within 30 minutes.

![Grace is denied, with the reason in the audit log](screenshots/2-denied-and-why.png)

**Every check passes.**

![43 of 43 checks passed](screenshots/4-all-checks-passed.png)

## What it does

| Problem at work | What the lab does | Proof |
|---|---|---|
| Someone leaves while still signed in | HR file disables the person, ends the live session, and revokes the laptop certificate | Unexpired token rejected on the next click |
| Someone changes jobs and keeps old access | Mover process removes everything the new job does not include | Payments access gone, same session |
| One person can create and approve a payment | Separation of duties blocks the role; the app blocks self-approval too | Request refused |
| Admins hold powerful rights all day | Just-in-time admin: approved, 30 minutes at most, expires by itself | Access refused after 1 minute |
| A token is stolen | Tokens are bound to the owner's laptop certificate | Replay from another laptop rejected |
| A laptop turns off disk encryption | Device health is checked on every request | Access stops mid-session |
| An attacker adds an account straight into the directory | Drift check compares the directory with approved access | Account and role found and removed |
| An attacker is inside using stolen identities | Bait accounts and pages, then an investigation that names the laptop behind the attack | One laptop identified and locked, everyone else keeps working |
| A server is hacked | Default-deny firewall between zones | App server cannot reach anything |

## Architecture

```mermaid
flowchart LR
  subgraph corp[Corp]
    L[Managed laptop<br/>device certificate]
  end
  subgraph guest[Guest]
    G[Same laptop<br/>on guest Wi-Fi]
  end
  subgraph gw[Gateway]
    N[nginx<br/>policy enforcement point]
  end
  subgraph id[Identity]
    I[Identity provider<br/>OIDC, PKCE, TOTP]
    P[Policy decision point<br/>Cedar]
    D[(OpenLDAP<br/>Argon2, lockout)]
  end
  subgraph app[Apps]
    A[Payroll, payments,<br/>key management]
  end
  subgraph mgmt[Management]
    H[HR file] --> V[Identity governance]
  end
  L -->|TLS 1.3 + device cert| N
  G -->|TLS 1.3 + device cert| N
  N -->|sign-in| I
  N -->|allowed?| P
  N -->|only if yes| A
  I --> D
  P -->|live status, roles, device health| D
  V -->|provision| D
```

Each box is its own network zone, and a firewall blocks anything between them that isn't expected. Every request is checked again, even from someone already signed in.

## See the code

The code is private. I'm happy to share my screen and walk you through it in an interview.

## More of my work

- **[RackPulse](https://github.com/BrytBit/RackPulse)**, a server factory dashboard built with SQL and Tableau on simulated data. It traces a jump in test failures to one production line and one shift.
- **Course Modality Analyzer**, my final degree project in Python and SQLite. It shows which of a college's 457 degrees and certificates a student can finish online each term. It read all 5,110 course requirements in the real catalog with no mismatches, and when it can't tell, it says so and asks a person.
- **A scheduling app I built on contract in 2026.** Staff used to pull data by hand before every meeting. The scheduler who uses my app says it saves her six hours a day.

## Where I'm headed

I want to join an IAM team and help protect the people who depend on it. I'm excited to work with the platforms companies use every day, like Entra ID and SailPoint, to learn from people who have done this for years, and to keep helping others along the way.

I put in the nights to get here, and I'm ready to bring that same drive to a team.

If you're hiring for IAM or security, I'd love to talk: [linkedin.com/in/brytonmcclintock](https://www.linkedin.com/in/brytonmcclintock)

Bryton McClintock

## Copyright

© 2026 Bryton McClintock. All rights reserved. Please ask before reusing anything on this page.
