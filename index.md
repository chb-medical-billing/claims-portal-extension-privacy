---
title: Claims Portal extension privacy policy
---

# Claims Portal extension: privacy policy

*Last updated: December 9, 2026 (version 0.1.4)*

The Claims Portal extension is an internal tool of CHBMD Billing, for its staff only. It fills payers' online
credentialing applications (Aetna's Request for Participation, Health Net's Add to Group Online Form) with details
from the company's Claims Portal.

## What it handles

When a staff member clicks "Open Aetna" or "Open Health Net" in the Claims Portal, the portal hands the extension
the details that application needs, and only those:

- the doctor's name, degree, gender, NPI and professional details the form asks for (medical school and graduation
  year, state license, its type and whether it expires within 3 months, DEA, board certification, CAQH and Medi-Cal
  IDs, primary and secondary specialty, hospital affiliation and privileges);
- the doctor's date of birth, only for a form that asks for it (Health Net's);
- the practice's name, legal name, NPI, Tax ID (EIN), and its practice, mailing and billing addresses, phone, fax and
  office hours;
- the practice's W-9 form (a PDF or picture file), only for a form that asks to attach it (Health Net's). It is not
  handed over for a sole proprietorship, whose W-9 may show the owner's Social Security number;
- the staff member's name, email, phone, fax and role (the application's contact);
- the answers chosen for the application's questions.

The date of birth and the W-9 leave the Claims Portal only when the staff member clicks "Open Health Net", and the
portal records each time they do (which details and which file, never their content).

It never receives patient information or Social Security numbers.

## What it does with them

- It types them into the payer's application form in the staff member's own browser, and puts the W-9 in the form's
  file box, as the person choosing the file would. A person checks every page and submits it; the extension never
  clicks Continue or Submit.
- It keeps them in the browser's session memory only, until the browser closes, at most 8 hours, or until the person
  clicks "Forget" in the extension. Nothing is written to disk.
- It sends them nowhere: the extension makes no network requests of its own. No analytics, no tracking.
- It runs only on portal.chbmdbilling.com, where it reads only what the portal hands over, and on the payers'
  application pages (Aetna: extaz-oci.aetna.com; Health Net: the provider operations pages of www.healthnet.com),
  where it reads only the form it fills.

The details are not sold, not shared with anyone, and not used for any other purpose.

## Contact

CHBMD Billing, chbmdbilling.com.
