# Efficiency Policy

Apply these practices to reduce avoidable context, token, tool-call, and execution overhead. They are decision rules, not quotas. Do not sacrifice a required check to meet an arbitrary limit.

## Context management

- Treat the conversation and context window as shared resources. Add only information that changes the decision or implementation.
- Prefer a targeted file, symbol, or line-range read over a full-file read. Prefer a focused directory listing over a full repository inventory.
- Start with the user's named file, feature, error, or path. Expand to related files only when imports, references, tests, or runtime behavior show they are relevant.
- Do not repeatedly read unchanged files. Retain a compact working summary of relevant paths, constraints, findings, and unresolved questions.
- Do not copy large tool outputs into the response. Extract the relevant facts and retain exact paths, identifiers, or error messages needed for the next step.
- Avoid explaining standard concepts the agent can apply without additional instruction. Skill content should supply non-obvious procedures and constraints, not duplicate general model knowledge.

## Search and discovery

Use the narrowest search likely to answer the question:

1. Search the exact path, symbol, error string, or configuration key when known.
2. Search within the relevant module or file type when the location is uncertain.
3. Expand to repository-wide search only when there is evidence the concern crosses modules or narrower searches fail.
4. Inspect dependency or framework documentation only when version-specific behavior or an unknown API materially affects the result.

Avoid broad searches such as dumping every file, searching generated/vendor/build folders, or reading all documentation by default. Exclude irrelevant directories when the available tool supports it.

## Tool-call discipline

- Use the available tool that directly answers the current question. Do not invoke tools merely because they are available.
- Combine independent, read-only lookups into one call or batch when supported and when doing so does not obscure results.
- Keep dependent operations sequential. Do not run conflicting edits or state-changing actions concurrently.
- Reuse results from earlier calls in the same task. Repeat a call only if its result is stale, incomplete, failed, or a new question requires different evidence.
- Prefer concise command output, filters, limits, and structured output. Request more detail only when the first result identifies a need.
- Avoid repeated install/build/test cycles when inputs have not changed. After a failure, inspect the cause and change the next action rather than rerunning the same command unchanged.

## Web and external research

- Browse when the user requests current information, the fact is time-sensitive or niche, or external verification materially changes the answer.
- Do not browse for stable, well-understood facts when local evidence or general knowledge is sufficient.
- Prefer authoritative primary sources for specifications, security advisories, official APIs, laws, and release information.
- Search narrowly. Use the result to resolve the specific uncertainty; do not collect background material unrelated to the task.
- Do not use web research as a substitute for inspecting user-provided project files or data.

## Planning and communication

- Do not write a formal plan for a one-step or clearly bounded task.
- For multi-step tasks, use a short plan tied to deliverables and dependencies. Do not narrate every internal action.
- Send a progress update when work is lengthy, blocked, or has a meaningful finding. Avoid filler updates.
- Do not generate multiple alternatives unless the user requests them or a real trade-off requires a choice.
- Keep explanations proportional to the user's need. Include enough detail for the user to trust and use the result, but omit repeated context and irrelevant implementation notes.

## Reuse and stopping

- Prefer existing scripts, commands, libraries, components, and project conventions over recreating them.
- Automate a repeated deterministic operation only when the automation is simpler and safer than repeating the operation manually. Do not add a script solely to make this skill appear more complete.
- Stop exploring when the relevant behavior is understood and further inspection is unlikely to change the solution.
- Stop iterating when acceptance criteria are met and the appropriate verification has passed. Continue only for a specific unresolved defect, risk, or user requirement.
- If progress stalls, state what is known, what is blocked, and the smallest next step. Do not loop through the same failed approach.

## Credit and quality caveat

Actual credit or billing consumption depends on the agent, model, provider, context handling, and tool implementation. This policy reduces avoidable work; it cannot guarantee a fixed percentage of savings or identical billing behavior across platforms.
