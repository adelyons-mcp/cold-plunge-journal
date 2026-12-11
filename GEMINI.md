# Cold Plunge Journal

The `kelvin` MCP server (https://mcp.adelyons.com/kelvin/mcp) reads the user's own Cold Plunge Journal data, read-only:
Ask about your cold plunges: sessions, water temperature and duration trends, streaks and personal bests.
Use its tools (`list_sessions`, `plunge_trends`, `streaks`, `personal_bests`, `log_plunge`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the Cold Plunge Journal app (Settings → Connect an AI assistant). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/kelvin.
