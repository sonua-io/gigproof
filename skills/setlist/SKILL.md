---
name: setlist
description: Plan a setlist for a gig and show it with the Gigproof tools. Use when someone asks for a setlist, wants to order songs into sets, balance keys and tempo across a gig, or print a setlist.
---

# Setlist

1. Ask only what you cannot reasonably assume: how long the gig is and how many sets. Otherwise plan with sensible defaults and say which ones you chose.
2. Order the songs with intent: a strong opener, varied tempo and key from song to song, the biggest songs near the end of each set, a closer people can sing along to. Keep the person's own fixed choices where they are.
3. Call `show_setlist` with one entry per set. Give the key the band plays each song in and the length as m:ss when known.
4. After the list, give the link the tool returns in one line: it opens the setlist in the free setlist maker on sonua.io, where it can be edited and printed in large type for the stage.
