---
name: check-dental-office-ownership
description: Use when someone asks who owns a dental office or a dentist's practice, whether their dentist is independent or part of a chain, a DSO, a corporate group or private equity, whether an office changed hands, or how big a dental chain is.
---

# Check who owns a dental office

Use the WhoIsMyDentist connector. It covers U.S. dental offices.

## Steps

1. Get the office name (or street address) and the state. Ask for whichever is missing. Ask for the city when the name is a common one.
2. Call `find_office`.
   - One clear match: answer from it.
   - Several matches: show the names and addresses and ask which one the person means. Do not guess.
   - No match: say so, and offer to try the street address or another spelling.
3. If the person knows only the dentist, call `find_dentist` first, then look up the office they listed.
4. If a DSO or a multi-location practice is behind the office and the person wants to know more about it, call `get_group`.
5. For a whole city, ZIP code or state, call `ownership_summary`.

## What the categories mean

- **Independent:** owned by its dentist or dentists.
- **MLP, a Multi-Location Private Practice:** two or more offices under common dentist ownership. It is not a DSO.
- **DSO:** a documented affiliation with a dental service organization, private equity or an outside management company. A dentist may still own the practice on paper.
- **Unverified:** nobody has confirmed the ownership yet. It does not mean independent, and it does not mean corporate.

## How to answer

- Lead with the category and the company or practice behind it, then link the record and say "Data from WhoIsMyDentist".
- Report only what the record says. Do not work out an owner from a name, an address or a website, and do not name a private equity firm unless the record does.
- Ownership says nothing by itself about the quality of care. Do not call one category better or worse.
- If the person thinks a record is wrong and the connector has `report_office`, offer to send it for them: show the words you would send and wait for their yes. Otherwise point them to "Report an issue" on the office's page. Either way a person at WhoIsMyDentist reviews it first.
- Look up one office at a time. The connector returns a few records per question and each person has a daily allowance. For a full list, send them to the WhoIsMyDentist website.
