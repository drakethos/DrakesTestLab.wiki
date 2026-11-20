# Wards and Play As

Testing a mod that touches wards, chests, locks or anything ownership-based normally needs a second player. The **Wards** tab stages any scenario on your own: you can spawn a ward, give it any owner, switch it on and off, edit its permitted list, and even *become* another player.

![Wards tab](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/tab-wards.png)

## Identities

Built-in test identities, with fixed ids: **Alice** (100001), **Bob** (100002), **Carol** (100003), **Amy** (100004) and **Bjornita** (100005, test player 2: the default [virtual player](Automation#virtual-players-a-second-client)). Any other name works too and gets a stable made-up id; write `Name:12345` to choose the id yourself. `me` always means the identity you currently are.

## Play as

*Play as* changes who the game thinks you are:

- the player id and name on your player object (used by the ward **permitted list**), and
- the id and name on your character profile (used by **owner** checks: `Piece.IsCreator`, private chests, locks).

The game uses both, which is why changing only one gives half access. With both changed, a ward owned by Amy treats you as its owner while you are Amy and as a stranger when you switch to Bob. *Also change look* applies the identity's model, hair and colours (Alice, Amy, Carol and Bjornita are female, Bob is male). **Back to me** restores your original name, id and look.

## The ward bench

- **Spawn ward** (off, owned by you or by Alice), with a radius slider.
- The nearest ward within 60 m is described live: owner, on/off, radius, permitted list, and whether *you* currently have access. A second line shows the game's own access check at your position.
- **Switch:** turn on / off.
- **Owner:** you, Alice, Amy, Bob, Carol, Bjornita, or any name.
- **Permitted players:** add or remove you, Alice, Amy, Bob, Carol, Bjornita, any name, or clear all.
- **Ready-made scenarios:** reset (mine, on, nobody else); stranger's ward on with no access; stranger's ward with you permitted; stranger's ward off; my ward on with Alice permitted; my ward off.
- **Overlap test:** spawn a second overlapping ward owned by Bob.

## Player 2: a second player at the same time

*Play as* makes **you** someone else. **Player 2** is someone else connected **next to** you. *Connect Bjornita here* brings test player 2 into your world as a second client, with a character that owns things and answers like a real player's client would. *Bring Bjornita to me* moves her over, and *Disconnect* lets her leave the way a real client does. `[Automation] Player2` picks who player 2 is. In tests she is controlled with the `peer...` steps: see [Virtual players](Automation#virtual-players-a-second-client).

## In a test case

```json
{
  "playAs": "Amy",
  "wards": [
    { "dx": 0, "dz": 9, "owner": "Amy", "enabled": true, "permitted": ["Bob"], "radius": 10 }
  ]
}
```

See [[Test Cases]]. The shipped `ward-amy-owner` and `play-as-amy` cases are working examples.

## Notes

- Wards are spawned **off** unless `enabled` is `true`, so you can stage a scenario before it takes effect.
- A reset (Session tab or *Reset state now*) removes test wards and restores your own identity.
- The identity change is stored in the test character, which is recreated every launch. With *Keep character* on, press **Back to me** before quitting if you want your original id back.

## Player 2 (a second client)

Bjornita (test player 2, `[Automation] Player2`) can join the test world as a virtual second client: Wards tab > **Connect Bjornita here**, or the `peerJoin` step in a test. She owns her own character and answers what is sent to her with the same mod code a real client runs, so access rules between two players can be tested in one game. Since 0.7 she also animates (copying you with `peerMirror`, or posed directly), chats, emotes, pings and fights in PvP. See [[Automation]] for the peer steps.

![Bjornita in the test world](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/feature-player2-in-world.png)

![The Wards tab: Player 2 connected](https://raw.githubusercontent.com/drakethos/DrakesTestLab/main/docs/images/feature-player2-wards-tab.png)
