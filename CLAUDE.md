# AI Employee: rules for Claude Code

The orchestrator runs Claude Code in this folder for every new file in
`AI_Employee_Vault/Needs_Action/`. Follow these rules on every run.

1. Read the skill named in the prompt (`.claude/skills/<skill>.md`) and
   `AI_Employee_Vault/Company_Handbook.md` before acting.
2. Follow the handbook's Approval Requirements. Anything not auto-approved
   goes to `Pending_Approval/` and waits until a person moves it to `Approved/`.
3. Use the MCP servers in `.mcp.json` (`fte-email`, `fte-odoo`, `fte-whatsapp`)
   for every external action. Do not call the APIs any other way.
4. For tasks with two or more steps, create the plan with
   `src/utils/plan_manager.py` and tick each step as it finishes.
5. Never read or print `.env`, `.secrets/` or `.sessions/`.
6. Finish by writing `Done/SUMMARY_<file>.md`, updating `Dashboard.md`
   and adding a log entry to `Logs/`.
