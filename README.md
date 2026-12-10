# Shithead

The card game on your phone. Play against the computer, or start a table and play your mates online, each on their own phone.

Live at: https://mumblesace.github.io/shithead/

## House rules

- **2** goes on anything. You go again and can put any card on it.
- **5** goes on anything. The next player misses a go, and the one after must play 5 or higher.
- **10** goes on anything. Burns the pile, and you go again.
- **Four of a kind** burns the pile (in one go or stacked across turns), and you go again.

Each rule can be switched off on the home screen.

## Leaderboard

Every finished game is saved on each player's phone. When phones sit at the same table, they swap the friends' games the others are missing, so the group's leaderboard stays the same for everyone, and a new or wiped phone gets its history back. Games against the computer go on a separate Computer tab and never count towards the friends' board.

The board ranks players by how often they end up the Shithead (lowest is best, after 5 games), with head-to-head records and recent games. Your record against the people at a table shows before you deal.

## How online play works

The phone that starts a table runs the game. Friends join with the invite link or the 5-letter code, and their phones connect directly to the host's phone (using PeerJS). Each phone is only sent what that player is allowed to see. There's no server to run or pay for.

- The host should keep the app open. If their phone locks or drops signal, the game pauses until it's back.
- If a friend drops out, the computer plays for them until they rejoin.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole game: rules engine, computer players, online play, fonts and PeerJS |
| `sw.js` | Lets the app open offline and load fast |
| `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png`, `favicon.png` | Home screen app name and icons |
| `og.png` | The picture shown when an invite link is shared in WhatsApp, Messages and so on |
| `LICENSES.md` | Licences for PeerJS and the two fonts |

## Publishing

1. Upload all the files to the root of this repository.
2. In **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`, and save.
3. After a minute or two the game is live at the address above.

To update, upload the new files over the old ones. Phones pick up the new version the next time the app is opened (sometimes the time after).

## Testing on one computer

Open `index.html?local` in two or more tabs of the same browser. Start a table in one tab and join from the others: they talk to each other inside the browser instead of over the internet.
