---
title: Stopping payment fraud and phishing: cybersecurity basics for a small company
description: How business email compromise and fake vendor bank changes work, what the FBI's latest data shows, and the controls that stop most payment fraud.
date: 2027-01-19
kicker: Technology
tags: Cybersecurity, Payment Fraud, Business Email Compromise, Internal Controls
---

The most expensive cyberattack most small businesses will face does not involve hacking servers or encrypting files. It involves an email that looks completely normal: a vendor writing to say their bank account has changed, or the owner asking the bookkeeper to wire money for an urgent deal.

The money goes out. It lands in an account the criminals control. By the time anyone notices, it has often been moved again.

This is business email compromise, and it is not a big-company problem. Small businesses are attractive targets because they move real money and rarely have formal verification procedures.

This is general information, not legal or security advice. Work with a qualified IT or security provider to fit these controls to your systems.

## What the FBI data shows

The FBI's Internet Crime Complaint Center publishes an annual report on complaints it receives. The most recent edition, the [2025 IC3 report](https://www.ic3.gov/AnnualReport/Reports/2025_IC3Report.pdf), covers calendar year 2025. The report for 2026 has not yet been released as of this writing.

According to the 2025 report:

- IC3 received **1,008,597 complaints**, with reported losses of about **$20.9 billion.**
- **Business email compromise** accounted for **24,768 complaints** and about **$3.05 billion** in reported losses.

These figures are only what victims reported. Plenty of incidents never reach the FBI.

The same report includes a reason for hope. Through its Recovery Asset Team and the Financial Fraud Kill Chain, IC3 reported freezing about $679 million in 2025, with a 58% success rate across the incidents it worked. Speed matters. In the report's words, "If you discover a fraudulent transfer, time is of the essence."

## How these schemes usually work

**Fake vendor bank changes.** A criminal sends an email, often from an address that looks almost identical to a real vendor's, or from the vendor's actual account after compromising it. The message says the vendor has a new bank and asks you to update payment details. The next invoice payment goes to the criminal.

**Executive impersonation.** An email appears to come from the owner or CEO, asking someone in finance to send a wire or buy gift cards urgently and quietly.

**Invoice fraud.** A fake or altered invoice arrives that matches a real relationship closely enough to get paid without questions.

**Account takeover.** A criminal gets into an employee's email account through a phishing link or a reused password, then watches real conversations and inserts payment instructions at the right moment.

The common thread is pressure and plausibility. The request looks normal, arrives at a busy time, and asks someone to act quickly.

## Control 1: Call back before any payment change

This is the single most important control. The FBI's [business email compromise guidance](https://www.fbi.gov/how-we-can-help-you/common-frauds-and-scams/business-email-compromise) advises verifying payment and purchase requests in person or by phone, and verifying any change to account numbers or payment procedures with the person making the request.

Make it a written policy:

- **No change to vendor banking details without a phone call** to a number you already have on file. Never use the phone number in the email requesting the change.
- **Confirm unusual or urgent payment requests from executives** by phone or in person, even if the request seems to come from the owner. Owners: tell your team you will never be offended by a verification call.
- **Log the verification:** who called, which number, when, and who confirmed.

The FTC's [small business cybersecurity guidance](https://www.ftc.gov/business-guidance/small-businesses/cybersecurity) recommends the same approach: require employees to verify certain requests by another channel, such as calling to confirm wire requests received by email.

## Control 2: Separate the duties

No single person should be able to add a vendor, change bank details, and release a payment. My post on [segregation of duties for a small team](https://insights.ninomihilli.com/blog/segregation-of-duties-small-team/) walks through how to split these roles even when you only have a few people in the office.

At a minimum, require a second approval for new vendors, bank detail changes, and payments above a set amount.

## Control 3: Turn on multifactor authentication everywhere

The FBI advises enabling multifactor authentication wherever it is offered and never turning it off. Prioritize:

- Email accounts, especially for anyone involved in finance
- Online banking
- Accounting and payroll software
- Your domain and website hosting accounts

CISA offers free [resources for small and medium-sized businesses](https://www.cisa.gov/audiences/small-and-medium-businesses/secure-your-business/smb-resources), including guidance on MFA. Where your systems support it, ask your IT provider about phishing-resistant options like security keys or passkeys for your most sensitive accounts.

## Control 4: Use your bank's fraud tools

Ask your bank about:

- **Positive pay.** You send the bank a list of checks or payments you have issued, and the bank flags anything that does not match.
- **ACH debit blocks or filters,** which limit who can pull money from your account.
- **Dual approval** for wires and ACH batches inside online banking.
- **Payment limits** by user.

These tools are often inexpensive compared with a single loss. Know your bank's fraud reporting number before you need it.

## Control 5: Keep admin accounts clean

Many breaches succeed because one account had more access than it needed.

- Give each person their own login. No shared passwords for banking or email.
- Limit administrator rights to the few people who truly need them, and use separate admin accounts for administrative work.
- Remove access promptly when someone leaves or changes roles.
- Review who has access to banking, payroll, and accounting systems at least quarterly.

## Control 6: Protect your email domain and back up your data

The FTC recommends email authentication technologies, specifically SPF, DKIM, and DMARC, which help receiving servers confirm that email from your domain actually came from you. Ask your IT provider or email host to set them up.

Also keep regular backups of critical data, with at least one copy that cannot be changed or deleted from your main network. Test that you can actually restore it.

## Train the team, then train again

Most of these attacks target people, not technology. Brief your team on the patterns above. Show real examples. Make it safe to say "I think I clicked something" immediately rather than hiding it. Repeat the training at least once a year and whenever someone new joins the finance or office team.

## If it happens

Act fast:

1. **Call your bank immediately** and ask them to recall the transfer and contact the receiving bank.
2. **File a complaint at [ic3.gov](https://www.ic3.gov),** regardless of the amount.
3. **Secure the compromised accounts:** reset passwords, review email forwarding rules, and check for unknown devices.
4. **Notify your insurance carrier** if you have cyber or crime coverage.

## Get help where you need it

You do not need to become a security expert, but you do need someone accountable for these controls. If you want help reviewing your systems, setting up MFA and email authentication, or automating safer payment workflows, my team at [Xsatori Labs](https://xsatorilabs.net) works with small companies on exactly this kind of technology.

If you want help designing financial controls and approval workflows that fit your team, [book an Executive Strategy Hour](https://calendly.com/ninomihilli).

---

**Sources:** [FBI IC3 — 2025 Internet Crime Report](https://www.ic3.gov/AnnualReport/Reports/2025_IC3Report.pdf) · [FBI — Business email compromise](https://www.fbi.gov/how-we-can-help-you/common-frauds-and-scams/business-email-compromise) · [FTC — Cybersecurity for small business](https://www.ftc.gov/business-guidance/small-businesses/cybersecurity) · [CISA — Small and medium-sized business resources](https://www.cisa.gov/audiences/small-and-medium-businesses/secure-your-business/smb-resources)
