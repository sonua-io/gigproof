# Gigproof for Claude: chord charts and setlists in Claude

A Claude plugin and MCP connector for musicians who play live. Ask Claude for the chords of a song, a chart in another key, a capo position or a setlist for Saturday's gig. Claude writes the song in ChordPro, and Gigproof shows it as a clean, typeset chord chart right in the conversation, with buttons to transpose, set a capo and switch to Nashville numbers.

![A chord chart typeset by Gigproof inside a Claude conversation](docs/chord-chart-in-claude.png)

From there, the free [ChordPro editor](https://sonua.io/chordpro-editor/) on sonua.io opens the same song for editing, PDF export or copying into the [Gigproof app](https://sonua.io/gigproof/) for iPhone and iPad, and setlists open in the free [setlist maker](https://sonua.io/setlist-maker/).

## What you can ask

- "Chords for Amazing Grace in G, capo on 2."
- "Write a chord chart for my song, here are the lyrics and chords: …"
- "Transpose this chart to E flat and show it in Nashville numbers."
- "Make a setlist of two 45-minute sets from these 24 songs, strong opener, ballads in the middle."

## Features

- **Chord charts** from ChordPro: sections, chords above the syllable, key, tempo and comments, set in a readable layout.
- **Transpose** to any key.
- **Capo**: shows the shapes you play and the key that sounds.
- **Nashville numbers** with one tap.
- **Setlists** with sets, the key of each song and its length.
- **Edit and print**: open the chart in the free web editor and save a PDF, or take it into the Gigproof app.
- No account, no sign-in, nothing stored.

![A setlist with two sets shown by Gigproof in Claude](docs/setlist-in-claude.png)

## Install

In Claude Code:

```
/plugin install gigproof --marketplace sonua-io/gigproof
```

In the Claude apps (claude.ai, desktop, mobile), add it from the directory, or add the connector alone as a custom connector with the URL `https://mcp.sonua.io/mcp`.

## What is in the plugin

- **Connector** `gigproof` at `https://mcp.sonua.io/mcp` (MCP, Streamable HTTP) with two read-only tools, `chord_chart` and `setlist`. Both render as an interactive view (MCP App) in the conversation.
- **Skill** `chord-chart`: how Claude writes a chart in ChordPro and hands it to the connector.
- **Skill** `setlist`: how Claude orders songs into sets and shows them.

![The same chart in Nashville numbers](docs/nashville-numbers-in-claude.png)

## What it sends and stores

When Claude calls a tool, it sends the song or setlist text to `mcp.sonua.io`. The server turns it into a chart and sends it back. Nothing is stored and nothing is logged except the name of the tool that was called, for a count. The links it returns carry the song after `#` in the URL, so the song never reaches a server when you open them. Details: [privacy policy](https://sonua.io/datenschutz/#claude-connector).

The chart view loads fonts from `sonua.io`. Links open `sonua.io`.

## Help

[sonua.io/gigproof/help](https://sonua.io/gigproof/help/#claude) · info@sonua.io

## License

MIT
