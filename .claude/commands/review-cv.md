Run a comprehensive review of Jaroslaw_Lach_CV.md using the cv-reviewer agent.

Steps:
1. Invoke the `cv-reviewer` agent using the Agent tool:
   Agent(subagent_type="cv-reviewer", description="Review Jaroslaw_Lach_CV.md for quality and impact", prompt="Please review Jaroslaw_Lach_CV.md and produce a structured review report covering: summary assessment, strengths, specific improvement suggestions with line references, and the top 3 priority fixes.")

2. Present the agent's report to the user in a clear, readable format.

3. Ask the user: "Would you like me to apply any of these suggestions to the CV?"

4. If yes, apply only the changes the user explicitly approves — one at a time — committing each change in a separate git commit.
