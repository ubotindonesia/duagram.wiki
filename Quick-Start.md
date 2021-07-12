## Install

`npm i duagram`

or

`yarn add duagram`

or

`pnpm add duagram`

## Example

```javascript
const { duaGram } = require("duagram");

const bot = new duaGram({
    api_id: 1,
    api_hash: 'your-api-hash'
});

bot.cmd('ping', async (ctx) => {
    // message in only
    if (!ctx.out) {
        bot.sendMessage(ctx, '**Pong**!', { parse_mode: 'markdown' });
    }
});

bot.start();
```