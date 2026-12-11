# Body Recomposition Tracker

The `strivly` MCP server (https://mcp.adelyons.com/strivly/mcp) reads the user's own Body Recomposition Tracker data, read-only:
Your weight and body trackers, custom metrics, food diary, workouts, meal plans and logging streaks.
Use its tools (`list_trackers`, `tracker_history`, `food_summary`, `workouts`, `meal_plans`, `streaks_and_recent`, `profile_and_plan`, `log_food`, `log_tracker_value`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the Body Recomposition Tracker app (Settings → Pro → Connect an AI assistant). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/strivly.
