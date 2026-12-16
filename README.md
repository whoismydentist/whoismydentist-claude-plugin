# WhoIsMyDentist for Claude

Ask Claude who owns a U.S. dental office, and get help comparing dental offices near you.

## What you can ask

- Who owns my dentist's office?
- Is this office independent, or part of a DSO?
- Find independent dental offices near ZIP code 19803.
- I just moved. Help me choose a pediatric dentist.
- How many offices does Aspen Dental have?

## What is inside

- **The WhoIsMyDentist connector** (`https://mcp.whoismydentist.com/mcp`): six read-only tools over the WhoIsMyDentist directory. No account or key is needed.
- **check-dental-office-ownership**: looks up an office and explains its ownership category.
- **choose-a-dentist**: finds a few offices near you, and suggests what to ask before a first visit.

## What it sends

The plugin runs no code on your computer. When Claude uses a tool, it sends the words of that lookup, such as an office name, a state or a ZIP code, to `mcp.whoismydentist.com`. It sends nothing to anyone else and changes nothing. See the [privacy policy](https://whoismydentist.com/privacy-policy#api-and-assistants).

## Good to know

- Each answer holds a few records, and there is a daily limit on questions. For full lists, use [whoismydentist.com](https://whoismydentist.com).
- "Unverified" means an office's ownership has not been confirmed yet.
- The directory has no patient reviews, prices or insurance networks, and it does not give medical advice.

## License

The files in this plugin are under the MIT license. The directory's data is not part of the plugin: it is licensed separately under the [terms of service](https://whoismydentist.com/terms-of-service).

Questions: https://whoismydentist.com/contact
