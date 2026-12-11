# Body Recomposition Tracker: Gemini CLI extension

Your weight and body trackers, custom metrics, food diary, workouts, meal plans and logging streaks.

Ask Gemini CLI about your own [Body Recomposition Tracker](https://mcp.adelyons.com/strivly) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/body-recomposition-tracker
```

## Connect

1. In the Body Recomposition Tracker app, open **Settings → Pro → Connect an AI assistant** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth strivly`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `list_trackers`, `tracker_history`, `food_summary`, `workouts`, `meal_plans`, `streaks_and_recent`, `profile_and_plan`, `log_food`, `log_tracker_value`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/strivly/mcp`.
Step-by-step setup: https://mcp.adelyons.com/strivly#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
