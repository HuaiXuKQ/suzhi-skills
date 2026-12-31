# Reference Workbench Replication

## Read the reference before building

- Open the reference itself before promising a copy. A post or video shows the surface, while the data source, update method, cost and any external service behind it decide whether the same result is buildable, so separate what the reference proves from what its author claims.

- Search for a public skill, connector or source the reference depends on before rebuilding it by hand. When a found candidate fails a safety check or no public version exists, say so plainly and rebuild only the structure, rather than installing an unreviewed candidate to match the reference faster.

- Name the parts worth borrowing and the parts to drop for this user. A reference built for another platform, catalogue size or risk appetite rarely transfers whole, and the borrowed structure should serve the user's actual decision.

## State the scope before building

- Say in one breath what the built thing does and does not do before building it. A comparison space that only shows prices is not the service it compares, a selector with previews is not connected to the external service it imitates, and neither takes a key, calls a model or completes a purchase unless that connection is actually built.

- Name what still needs the user's decision, such as registering for an external service, supplying a key through secure entry, or paying. A finished-looking interface must not imply those steps are done.

- Label every proxy control by what it really changes. A strength slider that only changes playback speed, or a preset that only stores a choice, should say so where the user touches it, because a control that imitates the reference without its mechanism misleads at the moment of use.

## Show data provenance

- Mark each data source by how it was obtained, such as pulled directly from an official interface, taken from a catalogue, estimated from a multiplier, or not yet verified. Leave a missing entry blank rather than filling it with a plausible value, and keep the estimate adjustable when the user may know a better figure.

- Put the source, check date and risk label beside prices or offers that can change or can harm. Promotional first-period prices stay separate from renewal prices, and grey-market channels such as account resale, code receiving or top-up services appear only with their failure and account risks named, never as a recommended cheapest route.

- Compare like with like in the same view, and show ties as ties. A cheapest marker that picks one of several equal prices, or a total that quietly omits fees and exchange rates, turns a comparison tool into a wrong recommendation.

## Prove refresh and interaction

- Run the refresh once and confirm rows actually landed before claiming prices update on a schedule. A scheduled job existing and a manual refresh returning data are two separate facts, and the delivery message should state which sources returned, which are estimates, and when the next automatic run happens.

- Exercise the controls the user will touch, such as search, filters, sorting, comparison tray, favourites, presets and saved entries, on desktop and phone widths. A build report is the builder's own test, so report what was checked and ask the user to look at the spot that matters to them.

- Deliver with the scope restated in plain words, covering what is live, what is estimated, what is not connected and what decision remains. Repeat the limit the user is most likely to misread, even when it was stated before building.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Build the smallest version that answers the user's pending decision first, such as comparing only the services they are choosing between, and widen the catalogue after that decision is made. A large catalogue built before the decision buries the few entries that matter.

- Keep a manual entry path beside automatic refresh. A price or preset the user records themselves stays useful when a source has no interface or a refresh fails.
