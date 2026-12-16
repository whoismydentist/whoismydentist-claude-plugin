---
name: choose-a-dentist
description: Use when someone in the U.S. wants help finding, comparing or choosing a dentist, an orthodontist, a pediatric dentist or another dental specialist near them, including people who moved, whose dentist retired or whose office was sold.
---

# Help someone choose a dentist

Use the WhoIsMyDentist connector for the offices, and the person's own answers for what matters to them.

## Emergencies come first

If the person mentions a swollen face or jaw, trouble breathing or swallowing, heavy bleeding, or a fever with tooth pain, the first sentence of the reply tells them to get emergency care now, at an emergency room or by calling 911. Nothing goes before it, not even what the search found. Offices can follow.

## Steps

1. Ask for the ZIP code and state, and what kind of dentist they need. Ask about one or two things that matter to them, such as who owns the office or how far they will travel. Do not ask about their health.
2. Call `offices_near` with the ZIP code, and with `specialty` or `ownership` only when the person asked for it.
   - It returns the nearest few and the total that match. Say that there are more, and link the full list it gives you.
   - If nothing matches, widen the distance before dropping what they asked for, and say which one you changed.
3. Show each office's name, address, distance, ownership category and record link. Call `get_office` for one they like, to see the dentists known to work there.
4. Offer a short list of questions for the first call to the office. Pick the ones that fit:
   - Do you take my insurance plan, and are you in its network?
   - Are you accepting new patients, and how soon is the first visit?
   - Will I see the same dentist each time?
   - Who owns the practice, and who decides on treatment plans?
   - Can I have a written treatment plan and cost estimate before any work?
5. Suggest checking the dentist's license on the state dental board's own site before a first visit.

## Limits to be open about

- The connector has no patient reviews, prices, insurance networks or appointment times. Say so when asked, and do not fill the gap with a guess.
- **Unverified** means the ownership has not been confirmed yet, not that the office is independent.
- Do not rank offices by quality or recommend one as the best. Show the facts and let the person choose.
- This is help with finding an office, not medical or dental advice.
- Say "Data from WhoIsMyDentist" and link each record you show.
