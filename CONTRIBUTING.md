# Contributing

Thank you for helping improve the Vinodham Telugu TV catalogue.

## Before submitting a channel

1. Confirm the channel exists and is genuinely associated with the stated language.
2. Use a reliable source for its name, language, category and official website.
3. Add the channel with `status: "unverified"` unless you have tested the source recently.
4. Record the source used to verify the metadata.
5. Keep IDs stable and unique (lowercase; use hyphens where needed).

## Stream and logo rules

- Only submit stream URLs when you own them, have explicit permission to redistribute them, or the provider expressly makes them available for this use.
- Do not submit paid-channel restreams, credential-protected streams, token workarounds, or links that bypass subscriptions or access controls.
- Prefer official channel websites and authorised public streams.
- Only add logo URLs when their use is permitted. Do not upload copyrighted logos without permission.

## Categories

Use one category from the controlled list in `categories.json`. Do not invent new category names in individual records.

## Pull requests

- Keep changes focused.
- Validate JSON syntax before submitting.
- Include a source URL and a short explanation for new records.
- Do not mark a stream as working without a recent check.

## Suggested validation

Use a JSON Schema validator that supports JSON Schema 2020-12 and validate each channel record against `schema/channel.schema.json`.
