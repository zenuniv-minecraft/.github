# BOTとの会話のデータについて

ZEN大学 マイクラサークルのDiscord BOTに話しかけたとき、書いた内容がどう扱われるかの説明です。[English](#english)

## BOTが送るもの、覚えるもの

BOTの返事は、アメリカのAnthropic社のAI「Claude」が書いています。最初に確認のメッセージが出るので、「はい」と答えた人の分だけを扱います。答えるまでは、何もAIに送りません。

| | 内容 |
|---|---|
| AIに送るもの | このサーバーで、あなたがBOTに話しかけた文章（メンションと、BOTのメッセージへの返信）と、BOTが覚えている、そのチャンネルでのあなたとの会話 |
| 送らないもの | あなたの名前・ID・プロフィール、ほかの人のメッセージ、画像、チケットの内容。ただし、あなたが文章の中に書いた名前などは、そのまま送られます |
| BOTが覚えるもの | チャンネルごとに、最近の会話（最大40往復）と、それより前の会話の短いまとめ。ほかに、「はい」と答えたこと、最後に話した日時 |
| 使いみち | あなたへの返事だけ。ほかの人への返事にも、別のチャンネルでの返事にも使いません |
| 覚えている期間 | 最後に話してから180日まで。そのあと自動で消えます |
| 保存する場所 | サークルの運営が管理するサーバー。暗号化して保存します。見られるのはサーバーの管理者だけです |

「はい」と答える前に書いた最初の質問は、すぐ答えられるように、最長1日だけBOTのメモリに置きます。答えがなければ、送らずに消えます。

## 消したいとき、やめたいとき

BOTに話しかけるだけです。理由はいりません。

- **「忘れて」**：BOTが覚えている会話を、全部のチャンネルの分まとめて消します。
- **「同意を取り消す」**：会話を消し、AIに送るのもやめます。次に話しかけたときは、もう一度確認します。

BOTが動いていないときや、うまくいかないときは、`/ticket new` で運営に伝えてください。

Discordに書いたメッセージそのものは、Discordに残ります。消したいときは自分で削除してください。すでにAnthropic社に送ったものは、下の期間で消えます。

## Anthropic社での扱い

- 送った内容は、AIの学習には使われません（[利用条件](https://www.anthropic.com/legal/commercial-terms)）。
- 原則として30日以内に削除されます。規約違反の調査や、法律で必要な場合は、それより長く残ることがあります（[保存期間の説明](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-personal-data)）。
- アメリカには、日本の個人情報保護法のように全体をまとめて定めた連邦の法律はなく、分野ごとの法律があります。くわしくは[個人情報保護委員会の調査](https://www.ppc.go.jp/enforcement/infoprovision/laws/offshore_report_america/)（2021年10月時点）を見てください。

## AIの返事について

AIはまちがえることがあります。大事なことは、返事についているリンクや運営に確認してください。

この説明を大きく変えるときは、先にBOTがもう一度確認します。

## English

Claude, an AI run by Anthropic in the United States, writes this bot's replies. The bot asks once, and nothing is sent until you say yes.

- **Sent to the AI:** what you say to the bot in this server (mentions and replies to its messages) and what it remembers of your chats in that channel. Not your name, ID or profile, other people's messages, images or tickets. Anything you type yourself, including names, is sent as written.
- **Remembered:** for each channel, your recent exchanges (up to 40) and a short summary of older ones, plus your yes and when you last talked. It is used only to reply to you in that same channel, stored encrypted on a server run by the society, and deleted after 180 days without talking.
- **Before you say yes:** your first question waits in memory for up to a day so the bot can answer it, then it is dropped unsent.
- **To delete it:** say "forget me" to the bot in any channel. It deletes your chats from all of them. To stop the sending as well, say "withdraw consent". If the bot is down, use `/ticket new`. Your messages on Discord stay until you delete them there.
- **At Anthropic:** not used to train AI ([terms](https://www.anthropic.com/legal/commercial-terms)), normally deleted within 30 days, longer for misuse investigations or legal duties ([retention](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-personal-data)). The United States has no single federal privacy law like Japan's, only laws for particular fields ([survey, October 2021](https://www.ppc.go.jp/enforcement/infoprovision/laws/offshore_report_america/)).
- The AI can be wrong. Check anything important with the linked source or the organizers. If this page changes in an important way, the bot asks again first.
