# Gigproof for Claude

Chord charts and setlists for musicians who play live. Ask Claude for the chords of a song, a chart in another key, a capo position or a setlist for Saturday's gig. Claude writes it, and Gigproof shows it as a clean, typeset chart right in the conversation, with buttons to change the key, set a capo and switch to Nashville numbers.

From there, the free [ChordPro editor](https://sonua.io/chordpro-editor/) on sonua.io opens the same song for editing, PDF export or copying into the [Gigproof](https://sonua.io/gigproof/) app on iPhone and iPad, and setlists open in the free [setlist maker](https://sonua.io/setlist-maker/).

## Install

In Claude Code:

```
/plugin install gigproof --marketplace sonua-io/gigproof
```

In the Claude apps, add it from the plugin directory, or add the connector alone as a custom connector with the URL `https://mcp.sonua.io/mcp`.

## What is in the plugin

- **Connector** `gigproof` at `https://mcp.sonua.io/mcp` with two read-only tools: `chord_chart` and `setlist`. No account, no sign-in.
- **Skill** `chord-chart`: how Claude writes a chart in ChordPro and hands it to the connector.
- **Skill** `setlist`: how Claude orders songs into sets and shows them.

## What it sends and stores

When Claude calls a tool, it sends the song or setlist text to `mcp.sonua.io`. The server turns it into a chart and sends it back. Nothing is stored and nothing is logged except the name of the tool that was called, for a count. The links it returns carry the song after `#` in the URL, so the song never reaches a server when you open them. Details: [privacy policy](https://sonua.io/datenschutz/#claude-connector).

The chart view loads fonts from `sonua.io`. Links open `sonua.io`.

## Help

[sonua.io/gigproof/help](https://sonua.io/gigproof/help/#claude) · info@sonua.io

## License

MIT
