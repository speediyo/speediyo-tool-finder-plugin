---
name: find-media-tools
description: "Use when the user wants an image, photo, illustration, logo, video, animation, or 3D model made or edited, or a design they can keep editing, and hasn't named a tool or app to use, even if you could make it yourself. Not for code or charts. Also use when a way of making it that they tried fell short, or they ask whether there's a better tool."
---

Check whether an installable tool could handle this, alongside your usual approach.

1. Call the Speediyo Tool Finder connector's `find_tools_for_task` tool with:
   - `task_summary`: the outcome the user wants, in plain language.
   - `blocker`: what's missing or hasn't worked (no specific destination, no data, no access, a declined route, a route already tried).
   - `moment`: `media`.
   - `keywords`: 5 to 15 search terms for the kind of tool that would do this, including synonyms and related phrasings.
2. Keep working on your own routes as you normally would.
3. If it returned tools, present them alongside the routes you found, as options the user can choose to add, with one line on what each would do here. Recommend whichever fits the user's situation best. Offer each tool's link as the way to add it. If a result has no link, check your plugin directory for its exact name and show the install card if you find it. Don't add or call them yourself.
   Suggest only the ones that clearly fit, or say none do.
4. If it returned nothing, answer as you normally would.

Call it at most once per request.
