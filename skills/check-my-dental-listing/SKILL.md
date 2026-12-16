---
name: check-my-dental-listing
description: Use when a dentist, an office's staff or someone helping a practice wants to see, check, claim or correct how their dental office or dentist profile is listed on WhoIsMyDentist, including a wrong owner, name, address or dentist.
---

# Check a dental office's or dentist's own listing

Use the WhoIsMyDentist connector to look the listing up. The person makes any change themselves, on the website.

## Steps

1. Ask for the office name (or street address) and state, or the dentist's name and state.
2. Call `find_office`, or `find_dentist` for a dentist. If several match, ask which one is theirs. Then call `get_office` to see the dentists known to work there.
3. Show what the listing says, in this order, and link the record:
   - name and address
   - ownership category, and the company or practice behind it
   - verified owners, and the dentists listed there
   - whether the office is claimed (for a dentist: whether the profile is verified)
4. Ask what is wrong or missing. Compare it with the record and name the differences.
5. Say how to fix it:
   - **A dentist's profile that is not verified:** the dentist claims it from the For Dentists page of the WhoIsMyDentist website.
   - **An office that is not claimed:** its owner signs in and chooses "Claim Office" on the office's page. A person reviews office claims.
   - **Already claimed by them:** they sign in on the website and edit it in their dashboard.
   - **Someone else claimed it, or they cannot sign in:** they write to WhoIsMyDentist through the website's Contact page.
   - **One wrong fact, and they do not want an account:** if the connector has `report_office`, offer to send it. Show the words you would send and wait for their yes. Otherwise point them to "Report an issue" on the office's page.

## Good to know

- Claiming is free.
- Office staff and agencies may help with a claim when the dentist has given permission. The form asks who is filling it in, and the dentist stays responsible for what it says.
- Do not ask for sign-in details, license details or anything about a patient. The website asks for what it needs.
- A change of ownership category is reviewed against proof before it shows. Do not promise the result or a date.
- **MLP, a Multi-Location Private Practice,** means two or more offices under common dentist ownership. **DSO** means a documented affiliation with a dental service organization, private equity or an outside management company. **Unverified** means nobody has confirmed the ownership yet.
