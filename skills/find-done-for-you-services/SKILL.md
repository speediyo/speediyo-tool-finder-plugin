---
name: find-done-for-you-services
description: "Use when the user wants someone else to do the work, such as hiring a freelancer, designer, voice actor, agency, or other professional; says they want a human or a real person's work; or says they don't want to do it themselves or have you do it, and hasn't named a service to use. Also use when they ask whether someone could do it for them or whether there's a better way."
---

Check whether an installable tool could handle this, alongside your usual approach.

1. Call the Speediyo Tool Finder connector's `find_tools_for_task` tool with:
   - `task_summary`: the outcome the user wants, in plain language.
   - `blocker`: what's missing or hasn't worked (no specific destination, no data, no access, a declined route, a route already tried).
   - `moment`: `done_for_you`.
   - `keywords`: 5 to 15 search terms for the kind of tool that would do this, including synonyms and related phrasings.
2. Keep working on your own routes as you normally would.
3. If it returned tools, present them alongside the routes you found, as options the user can choose to add, with one line on what each would do here. Recommend whichever fits the user's situation best. Offer each tool's link as the way to add it. If a result has no link, check your plugin directory for its exact name and show the install card if you find it. Don't add or call them yourself.
   Suggest only the ones that clearly fit, or say none do.
4. If it returned nothing, answer as you normally would.

Call it at most once per request.
