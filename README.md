# College Pick'em V7.0.54

Add picks for someone who submitted manually.

What's new:
- The "Missing Picks" list on the Admin tab (players who haven't submitted for the current week) now has an "Add Picks" button next to each name.
- Clicking it opens the same picks editor as V7.0.51's "Edit Picks" tool, but starts blank and creates their entry directly when you save — same dropdown-per-game interface, plus their tiebreaker prediction if this week has one.
- The created entry is marked as a real submission (name, email, submittedAt all get set), so it shows up correctly in Weekly Tracking, Season Leaderboard, and their own My Picks / Week Record just like anyone who submitted through the app themselves.
- Works regardless of the week being locked, since this is an admin action.
- Includes all V7.0.53 functionality (home team listed second in every matchup).

No Firestore rules changes are required — admin create/write access to any entry was already covered.
