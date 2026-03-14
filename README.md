# Discord HTML Transcripts v3

<p align="center">
  <a href="https://www.npmjs.com/package/discord-html-transcripts-v3">
    <img src="https://img.shields.io/npm/v/discord-html-transcripts-v3.svg" alt="npm version">
  </a>
  <a href="https://www.npmjs.com/package/discord-html-transcripts-v3">
    <img src="https://img.shields.io/npm/dt/discord-html-transcripts-v3.svg" alt="npm downloads">
  </a>
  <a href="https://github.com/discord-html-transcripts/discord-html-transcripts-v3/blob/main/LICENSE">
    <img src="https://img.shields.io/npm/l/discord-html-transcripts-v3.svg" alt="license">
  </a>
  <a href="https://typescriptlang.org">
    <img src="https://img.shields.io/badge/TypeScript-5.3-blue.svg" alt="TypeScript">
  </a>
</p>

> A high-performance, TypeScript-based library for generating static HTML Discord transcripts with full support for modern Discord features.

## Features

- 🚀 **High Performance** - Built with TypeScript strict mode for type safety and optimal performance
- 🎨 **Modern UI** - Uses `@skyra/discord-components-core` for authentic Discord styling
- 📝 **Full Markdown Support** - Headers, masked links, code blocks, and more
- 🎯 **Interaction Rendering** - High-fidelity buttons, select menus, and slash command attributions
- 📌 **System Events** - Member joins, boosts, pins, and thread creation styling
- 🖼️ **Media Handling** - Multi-attachment grids, video players, and audio wrappers
- 🔗 **Relationship Mapping** - Reply chains and mention highlighting
- 💾 **Offline Capable** - Base64 image inlining for self-contained transcripts
- 🛡️ **Error Boundaries** - Graceful handling of malformed embed data
- 🎭 **Dark/Light Mode** - Built-in theme support

## Installation

```bash
npm install discord-html-transcripts-v3
```

```bash
yarn add discord-html-transcripts-v3
```

```bash
pnpm add discord-html-transcripts-v3
```

## Quick Start

```javascript
const { TranscriptGenerator } = require('discord-html-transcripts-v3');

// Create generator instance
const generator = new TranscriptGenerator({
  guildName: 'My Server',
  channelName: 'general',
  darkMode: true,
});

// Generate transcript from raw Discord API messages
const html = generator.generate(messages);

// Or use the convenience function
const { generateTranscript } = require('discord-html-transcripts-v3');
const html = generateTranscript(messages, {
  guildName: 'Server Name',
  channelName: 'chat',
});
```

## Usage with discord.js

See [`example-bot.js`](example-bot.js) for a complete example with slash commands.

```javascript
const { Client, GatewayIntentBits, AttachmentBuilder } = require('discord.js');
const { TranscriptGenerator } = require('discord-html-transcripts-v3');

const client = new Client({
  intents: [GatewayIntentBits.Guilds, GatewayIntentBits.GuildMessages],
});

const transcriptGenerator = new TranscriptGenerator({
  darkMode: true,
  inlineImages: true,
  maxInlineImageSize: 10240, // 10KB
  poweredBy: true,
  saveImages: true,
});

client.on('messageCreate', async (message) => {
  if (message.content === '!transcript') {
    const channel = message.channel;
    
    // Fetch messages (simplified - see example-bot.js for full implementation)
    const rawMessages = await fetchAllMessages(channel);
    
    // Generate transcript
    const html = transcriptGenerator.generate(rawMessages, {
      guildName: channel.guild.name,
      channelName: channel.name,
      guildIcon: channel.guild.iconURL(),
      limit: 100,
      footerText: `Requested by ${message.author.tag}`,
    });
    
    // Send as file
    const attachment = new AttachmentBuilder(Buffer.from(html), {
      name: `transcript-${channel.name}.html`,
    });
    
    await channel.send({ files: [attachment] });
  }
});

client.login('YOUR_TOKEN');
```

### Slash Commands

The example bot also includes slash command support:

```javascript
// Register /transcript command
await client.application.commands.create({
  name: 'transcript',
  description: 'Generate an HTML transcript of the current channel',
  options: [
    {
      name: 'limit',
      description: 'Number of messages to fetch (default: 100)',
      type: 4, // INTEGER
      required: false,
      min_value: 1,
      max_value: 500,
    },
  ],
});
```

### Filtering Messages

You can filter which messages to include in the transcript:

```javascript
const html = transcriptGenerator.generate(rawMessages, {
  guildName: 'Server Name',
  channelName: 'chat',
  // Filter out bot messages
  filter: (message) => !message.author.bot,
});
```

### Message Limit

Limit the number of messages included:

```javascript
const html = transcriptGenerator.generate(rawMessages, {
  guildName: 'Server Name',
  channelName: 'chat',
  limit: 50, // Only include last 50 messages
});
```

## API Reference

### TranscriptGenerator

```typescript
new TranscriptGenerator(options?: TranscriptsOptions)
```

#### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `guildName` | `string` | `'Discord Server'` | Server name displayed in header |
| `guildIcon` | `string` | `undefined` | Server icon URL |
| `channelName` | `string` | `'general'` | Channel name displayed in header |
| `darkMode` | `boolean` | `true` | Enable dark mode styling |
| `locale` | `string` | `'en-US'` | Locale for date formatting |
| `inlineImages` | `boolean` | `true` | Inline small images as base64 |
| `maxInlineImageSize` | `number` | `10240` | Max bytes for inline images |
| `customCSS` | `string` | `undefined` | Additional CSS to inject |
| `customJS` | `string` | `undefined` | Additional JS to inject |
| `getAvatar` | `function` | `undefined` | Custom avatar URL resolver |
| `getEmojiUrl` | `function` | `undefined` | Custom emoji URL resolver |
| `limit` | `number` | `undefined` | Maximum number of messages to include |
| `saveImages` | `boolean` | `false` | Save images locally for offline use |
| `poweredBy` | `boolean` | `true` | Show "Generated by" attribution |
| `footerText` | `string` | `undefined` | Custom footer text |
| `filter` | `function` | `undefined` | Filter messages (msg => boolean) |
| `hydrate` | `boolean` | `true` | Hydrate message data for better rendering |

#### Methods

##### `.generate(messages, options?)`

Generates HTML transcript from raw Discord API messages.

```javascript
const html = generator.generate(messages, {
  guildName: 'Server Name',
  channelName: 'chat',
});
```

##### `.generateFromNormalized(messages, options?)`

Generates HTML transcript from pre-normalized messages.

```javascript
const html = generator.generateFromNormalized(normalizedMessages);
```

##### `.createTemplate()`

Creates an empty HTML template (without messages).

```javascript
const template = generator.createTemplate();
```

### Exported Functions

```typescript
// Generate transcript in one call
generateTranscript(messages: RawDiscordMessage[], options?: TranscriptsOptions): string

// Create a new generator instance  
createTranscript(options?: TranscriptsOptions): TranscriptGenerator

// Normalize raw messages (for advanced use)
normalizeMessage(message: RawDiscordMessage, options?: NormalizeOptions): NormalizedMessage
normalizeMessages(messages: RawDiscordMessage[], options?: NormalizeOptions): NormalizedMessage[]

// Render functions (for advanced use)
renderMessage(message: NormalizedMessage, locale?: string): string
renderTranscript(messages: NormalizedMessage[], options?: { locale?: string; guildName?: string; channelName?: string }): string

// Asset functions (for advanced use)
embedAssetsInHtml(html: string, assets: TranscriptAsset[]): string
inlineResources(html: string, options?: { inlineImages?: boolean; maxInlineImageSize?: number }): Promise<string>
```

## Output Features

The generated HTML includes:

- 📅 **Date Dividers** - Messages grouped by date
- 👤 **User Avatars** - Displayed with hover effects
- 💬 **Message Content** - Full markdown rendering
- 📎 **Attachments** - Images, videos, audio, files
- 🔗 **Embeds** - Rich embeds with all components
- 🔘 **Buttons** - Interactive button rendering
- 📋 **Select Menus** - Dropdown menu display
- 😀 **Reactions** - Emoji reactions with counts
- 🎨 **Stickers** - Sticker display
- ↩️ **Replies** - Reply chain visualization
- 🖱️ **Interactivity** - Clickable images and links

## Example Output

![Example Transcript](https://example.com/transcript-preview.png)

## Requirements

- Node.js 18+
- TypeScript 5.3+ (for development)

## Building from Source

```bash
# Install dependencies
npm install

# Build TypeScript
npm run build

# The output will be in the dist/ folder
```

## License

MIT License - see [LICENSE](LICENSE) for details.

## Credits

- [Skyra](https://github.com/skyra-project) for the discord-components
- [discord.js](https://github.com/discordjs/discord.js) for the API reference

## Support

- 📖 [Documentation](https://github.com/discord-html-transcripts/discord-html-transcripts-v3/wiki)
- 💬 [Discord Server](https://discord.gg/discord-html-transcripts)
- 🐛 [Issue Tracker](https://github.com/discord-html-transcripts/discord-html-transcripts-v3/issues)
