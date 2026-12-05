Project patch notes
===================

- Fixed the browser request field for /api/clanjoin to use guild_id.
- Routed /api/clanjoin to a dedicated handler so it cannot accidentally start
  the general account automation workflow.
- The legacy Clan Join operation remains intentionally disabled: its former
  flow required sending raw account passwords to a third-party service.
  The endpoint now returns a clear message and sends no credentials.
- Original project files and dashboard layout were retained otherwise.

Validation performed:
- Python syntax compilation passed for all top-level .py files.

Not verified:
- Live third-party API availability, hosting deployment, or in-game behavior.
