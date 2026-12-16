# WhoIsMyDentist for Claude

Ask Claude who owns a U.S. dental office, and get help comparing dental offices near you.

## What you can ask

- Who owns my dentist's office?
- Is this office independent, or part of a DSO?
- Find independent dental offices near ZIP code 19803.
- I just moved. Help me choose a pediatric dentist.
- How many offices does Aspen Dental have?
- I own a dental office. Is it listed correctly?

## What is inside

- **The WhoIsMyDentist connector**: six tools that look things up in the WhoIsMyDentist directory, and one that reports a mistake in an office's record. No account or key is needed.
- **check-dental-office-ownership**: looks up an office and explains its ownership category.
- **choose-a-dentist**: finds a few offices near you, and suggests what to ask before a first visit.
- **check-my-dental-listing**: for dentists and their staff. Shows what an office's or dentist's listing says, and how to claim or correct it.

## What it sends

The plugin runs no code on your computer. When Claude uses a tool, it sends the words of that lookup, such as an office name, a state or a ZIP code, to the WhoIsMyDentist server named in `.mcp.json`. If you ask it to report a mistake, it sends your report, and a person at WhoIsMyDentist reviews it before any record changes. It sends nothing to anyone else. The privacy policy is linked from this plugin's page in the directory.

## Good to know

- Each answer holds a few records, and there is a daily limit on questions. For full lists, use the WhoIsMyDentist website.
- "Unverified" means an office's ownership has not been confirmed yet.
- The directory has no patient reviews, prices or insurance networks, and it does not give medical advice.

## License

The files in this plugin are under the MIT license. The directory's data is not part of the plugin: it is licensed separately under the WhoIsMyDentist terms of service.

For questions, use the support link on this plugin's page.
