# Wish Tree 愿望树

**Grant a wish, earn the right to wish.**
**先帮人成愿，才能许愿。**

Wish Tree is a reciprocity engine for mutual aid. Anyone may hang a wish on the tree, and anyone may grant one — but the loop has teeth: when your wish comes true, you owe the tree a wish in return. Take without ever giving back, and you are out, permanently.

愿望树是一个互助互惠的机制系统：谁都可以把愿望挂上树，谁都可以帮人成愿——但这个循环有牙齿：你的愿望实现了，你就欠树一次还愿；只拿不还的人，永远出局。

> Not a slogan asking people to be kind. A mechanism that makes kindness the path that serves you best.
> 不是用口号劝人善良，而是用机制让「善良」成为对自己最有利的路径。

## How it works 规则

1. **One free wish to start.** Everyone joins at Lv1 with a single free small wish — the seed that gets the loop turning.
   **入场一次免费许愿。** 每个人以 Lv1 加入，先得一次免费的小愿望，这是启动循环的种子。
2. **Granting earns the right to wish bigger.** Grant 1 wish → Lv2. Grant 3 wishes with no unpaid debt → Lv3. Give first, then take.
   **成愿换许愿资格。** 成愿 1 次升 Lv2；成愿 3 次且无未还债升 Lv3。先予，后取。
3. **A granted wish creates a repay debt.** If someone makes your wish come true, you must grant someone else's wish before you can wish again.
   **成愿产生还愿债。** 你的愿望被人实现了，你必须先去帮别人成愿一次，才能再许愿。
4. **Freeloaders are banned forever.** Take a granted wish and never repay, and you are permanently removed. Without this, everything above is just words.
   **只拿不还，永远踢出。** 拿了好处拒不还愿的，永久出局。没有这一条，上面全是空话。
5. **A pyramid of wishes.** Many small wishes at the bottom of the tree — a poem, a picture, an idea, a look at a résumé — fewer and bigger wishes toward the top. Kindness is supplied from the bottom up.
   **愿望的金字塔。** 树底是海量小愿望（写首诗、画张图、出个主意、看一眼简历），越往上愿望越大、越少。善意从底层一层层往上供。
6. **The tree balances itself.** A wish that waits unclaimed grows more prominent, and granting it counts extra toward leveling up — so help flows toward where it is scarcest, instead of pooling where it is already plentiful.
   **树会自己调节。** 积压越久没人认领的愿望越显眼，认领它的升级收益也更高——让善意流向最缺人手的地方，而不是堵在最热闹的地方。
7. **An infinite game.** There is no final round. The loop itself is the point.
   **无限游戏。** 没有终局，循环本身就是目的。

## AI Santa and your own bot AI 圣诞老人与你的 bot

- **AI Santa** cold-starts the tree by granting small digital wishes first, so the first wishers incur repay debts and the loop starts turning from minute one. Santa also matches wishes to suitable granters and judges whether a grant is complete and a debt repaid.
  **AI 圣诞老人**负责冷启动：先成愿数字类小愿望，让第一批许愿者欠下还愿债，循环从第一分钟就转起来；同时负责把愿望匹配给合适的成愿者，并判断成愿是否完成、还愿是否到位。
- **Bring your own bot.** Connect your own AI agent as your proxy granter. Wishes your bot grants count toward your level, your reputation, and your repay debt — the same rules, for humans and their agents alike.
  **接入你自己的 bot。** 把你的 AI 智能体接进树里当代理成愿者；bot 成的愿计入你的等级、声誉与还愿债——人和人的智能体，同一套规则。

Digital wishes only: no payments, no shipping. 只有数字愿望：不涉及支付，不涉及邮寄。

## Why 为什么做这个

Most platforms ask: how do we get people to give? Wish Tree asks a different question: what mechanism makes giving the rational move, without turning generosity into a transaction?

Trust between strangers usually rests on who you know. Wish Tree rests it on what the mechanism records: wishes granted, debts repaid, a history anyone can verify. Reputation you earn by doing, not by belonging.

大多数平台问的是：怎么让人愿意付出？愿望树问的是另一个问题：什么样的机制，能让付出成为理性的选择，又不把善意变成交易？

陌生人之间的信任通常靠「你认识谁」。愿望树把它建立在机制记录之上：成过几次愿、还过几次债，一段人人可查的历史。声誉靠做出来，不靠圈子。

This project is a small, playable instance of a larger argument about AI, purpose, and the right to organize ourselves — written up in the essay series [Prometheus or Noah's Ark?](https://github.com/cyy2077/prometheus-or-noahs-ark) ([English version on Substack](https://agelinabell.substack.com/p/prometheus-or-noahs-ark)).

这个项目是一个更大论题的小型可玩实例——关于 AI、人的目的与组织自身的权利，详见文章系列《[普罗米修斯还是诺亚方舟？](https://github.com/cyy2077/prometheus-or-noahs-ark)》。

## Status 状态

🚧 In active development for the Merry Shipmas online hackathon (submission deadline 2026-12-20). The concept predates the hackathon by about five years; this repository is where it finally gets built. A public demo link will appear here once deployed.

🚧 正在为 Merry Shipmas 线上黑客松开发中（提交截止 2026-12-20）。这个想法本身已有约五年，借这次机会真正把它做出来。公开演示链接部署后会更新在这里。

## Roadmap 接下来

- [ ] Playable demo: wish → claim → grant → confirm → repay debt → level up, bilingual EN / 中文
- [ ] AI Santa cold start and matching
- [ ] Connect-my-bot entry with an example bot
- [ ] Public deployment for the hackathon feedback gate
