# Bevery Multiplayer API

Build a shared game with Bevery avatars, live positions, and persistent leaderboards. Bevery supplies the signed-in player and game ID through `window.Bevery` in uploaded HTML games. You don't need an SDK, API key, or Firebase configuration.

## Try it in Develop

1. In a Bevery version with multiplayer support, open **Develop ? Game files ? Multiplayer API and starter game**.
2. Choose **Load starter into empty game files**, then **Preview**. Tap the field to move and **Add a point** to try the leaderboard.
3. Submit your game for review. Once approved, open the same published game with two different accounts to see both avatars moving.

**Preview is solo.** Its scores reset when you restart or leave. Each published game has one shared room, and its stats survive game updates. Only players who join that room appear online. The roster doesn't list everyone signed in to Bevery.

## Make a tap-to-move game

Save this as `index.html` and upload it as the HTML file in Develop. It uses percentages so the same position works on different screen sizes.

```html
<style>
  body { margin: 0; font: 16px system-ui; background: #e5f6ec; }
  #field { position: fixed; inset: 0; overflow: hidden; }
  #status { position: fixed; top: 12px; left: 12px; pointer-events: none; }
  .player { position: absolute; transform: translate(-50%, -50%);
            text-align: center; transition: left 100ms, top 100ms; }
  .player img { display: block; width: 88px; height: 88px; }
</style>
<div id="field"></div>
<div id="status">Joining...</div>
<script>
  const field = document.querySelector('#field');
  const statusLine = document.querySelector('#status');
  const sprites = new Map();

  function draw(players) {
    statusLine.textContent = players.length + ' online | Tap to move';
    for (const [id, sprite] of sprites) {
      if (!players.some(p => p.id === id)) {
        sprite.remove();
        sprites.delete(id);
      }
    }
    for (const p of players) {
      let sprite = sprites.get(p.id);
      if (!sprite) {
        sprite = document.createElement('div');
        sprite.className = 'player';
        sprite.append(new Image(), document.createElement('span'));
        sprites.set(p.id, sprite);
        field.append(sprite);
      }
      sprite.style.left = p.x + '%';
      sprite.style.top = p.y + '%';
      sprite.lastChild.textContent = p.name + (p.me ? ' (you)' : '');
      if (p.avatar && !sprite.firstChild.src) sprite.firstChild.src = p.avatar;
    }
  }

  async function start() {
    await Bevery.join();
    Bevery.onPlayers(draw);
    Bevery.move(50, 50);
    field.onpointerdown = event => {
      const box = field.getBoundingClientRect();
      Bevery.move(100 * (event.clientX - box.left) / box.width,
                  100 * (event.clientY - box.top) / box.height);
    };
  }

  window.addEventListener('beveryerror', event => {
    statusLine.textContent = event.detail;
  });
  start().catch(error => { statusLine.textContent = error.message; });
</script>
```

## Players and movement

| Call | What it does |
| --- | --- |
| `await Bevery.join()` | Joins the room and returns your account ID. Repeated calls reuse the same join. |
| `Bevery.players` | Reads the latest roster, including you. It can be empty while the first update loads. |
| `Bevery.onPlayers(fn)` | Calls `fn(players)` immediately and on updates. Returns a function you can call to stop listening. |
| `Bevery.move(x, y, z = 0)` | Shares your latest position up to 10 times per second. Choose your own units. |

Each player has an `id`, display `name`, a boolean `me`, coordinates `x`, `y`, `z`, and an `avatar`. Use the ID to track a player across updates. The name can start as "Player" and the avatar as `null`. Once loaded, `avatar` is a full-body PNG data URL rendered from the player's saved Bevery outfit. Use it as an image source. Render names with `textContent`.

Stopping a listener leaves you in the room. Bevery removes your session when you leave or reset the game. Disconnected sessions disappear once Firebase detects the disconnect.

## Stats and leaderboards

Choose a stat name and write a value to create its leaderboard. You can use stats without joining a room. Call this example once at the end of a round.

```js
async function finishRound(points) {
  const best = await Bevery.best('highScore', points);
  const rounds = await Bevery.addStat('rounds');
  console.log('Personal best', best, 'Rounds played', rounds);

  const top = await Bevery.leaderboard('highScore', 5);
  top.forEach((row, i) => console.log(i + 1, row.name, row.value));
}

finishRound(420).catch(console.error);
```

| Call | Result |
| --- | --- |
| `await Bevery.getStat('wins')` | Your value, or zero if missing. |
| `await Bevery.setStat('level', 4)` | Replaces your value and returns the saved number. |
| `await Bevery.addStat('wins', 1)` | Adds to your value atomically and returns the total. The amount defaults to 1. |
| `await Bevery.best('highScore', 420)` | Saves the higher of your previous and submitted scores and returns it. |
| `await Bevery.leaderboard('wins', 10)` | Returns a snapshot of the highest scores first, including offline players. Each row has `id`, `name`, and `value`. |

- Names are case-sensitive. Start with an ASCII letter and use up to 32 letters, digits, underscores, or hyphens in total.
- Coordinates and stats must be finite numbers between -1 trillion and 1 trillion. Leaderboard limits are integers from 1 to 100, defaulting to 10.
- Refresh rankings when the board opens or a round ends. Avoid stat requests in animation loops. The host limits concurrent requests to eight and sustained requests to about ten per second.
- Catch rejected promises for failed calls. The `beveryerror` window event reports background failures through `event.detail`.
- Treat stats as public. Players can write only their own values, but the game client supplies the scores. Use trusted server verification before awarding valuable prizes.
