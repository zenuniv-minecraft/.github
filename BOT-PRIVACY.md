# BOTとの会話のデータについて

ZEN大学 マイクラサークルのDiscord BOTに話しかけたとき、書いた内容がどう扱われるかの説明です。[English](#english)

## BOTが送るもの、覚えるもの

BOTの返事は、アメリカのAnthropic社のAI「Claude」が書いています。最初に確認のメッセージが出るので、「はい」と答えた人の分だけを扱います。答えるまでは、何もAIに送りません。

| | 内容 |
|---|---|
| AIに送るもの | このサーバーで、あなたがBOTに話しかけた文章（メンションと、BOTのメッセージへの返信）と、BOTが覚えている、あなたとの会話（[どの会話を思い出すか](#どの会話を思い出すか)） |
| 送らないもの | あなたの名前・ID・プロフィール、ほかの人のメッセージ、画像、チケットの内容。ただし、あなたが文章の中に書いた名前などは、そのまま送られます |
| BOTが覚えるもの | 最近の会話（最大40往復。見られる人が限られたチャンネルの分は、チャンネルごとに別に40往復まで）と、それより前の会話の短いまとめ。ほかに、「はい」と答えたこと、最後に話した日時 |
| 使いみち | あなたへの返事だけ。ほかの人への返事には使いません |
| 覚えている期間 | 最後に話してから180日まで。そのあと自動で消えます |
| 保存する場所 | サークルの運営が管理するサーバー。暗号化して保存します。見られるのはサーバーの管理者だけです |

### どの会話を思い出すか

- **サーバーのみんなが見られるチャンネルでの会話**：どのチャンネルで話すときにも思い出します。
- **見られる人が限られたチャンネルでの会話**：そのチャンネルでの返事にしか使いません。だれが見られるかBOTに分からないチャンネル（非公開スレッドなど）も同じです。

2026年12月25日にこの形に変えました。それまでに「はい」と答えていた人には、BOTがもう一度確認します。「はい」と答えるまで、AIには何も送らず、前の会話も使いません。答えたあとも、前の会話はみんなが見られるチャンネルでは使いません。

### Minecraftサーバー（lkjsxc.com）の操作を頼むとき

BOTに頼んで、lkjsxc.comのMinecraftサーバーにある自分のサーバーを起動したり、友達を招待したりできます。運営はlkjsxcで、サークルのサーバー（society.lkjsxc.com）とは別のものです。

- **連携する前**：サーバーの話をすると、連携しているか調べるために、あなたのDiscordのIDをlkjsxc.comに送ります。
- **連携するとき**：DiscordのIDとユーザー名をlkjsxc.comに送ります。DMで届くコードを、自分でゲームに入力すると連携できます。使わなかったコードは、期限が切れると消えます。lkjsxc.comは、連携をやめるまでIDとユーザー名を保存し、やめるとすぐに消します。
- **「認証」とだけ送ったとき**：AIには何も送らずに、DMでコードを届けます。AIに送ることに「はい」と答えていない人も使えます。lkjsxc.comに送るものは、上の「連携するとき」と同じです。
- **連携しているあいだ**：BOTは約5分ごとに、連携した人がこのDiscordサーバーのメンバーかどうかを、DiscordのIDで確かめます。サーバーを抜けた人の連携は、自動で解除します。
- **AIに送るもの**：連携した人がサーバーの話をしたときだけ、次の内容を送ります。自分が管理するサーバーの名前・バージョン・状態・人数、できる操作、作れるサーバーの数と種類、直前の操作の結果。サーバーにいる人の名前は送りません（コマンドの返事に入っている場合を除きます）。
- **操作するとき**：何をするかをBOTが表示し、あなたが「はい」などと答えたときだけ実行します。lkjsxc.comは、DiscordのIDと操作の結果を記録し、操作から30日で消します。その前に連携をやめても、30日たつまでは残ります。
- **コマンドを実行するとき**：BOTに頼むと、自分のサーバーでMinecraftのコマンドを実行できます。実行するコマンドをBOTがそのまま表示し、あなたが「はい」などと答えたときだけ送ります。サーバーの返事は、BOTの返信の下に表示します。そのチャンネルを見られる人には、返事も見えます。サーバーの返事は、結果を説明できるように、AIにも送ります。ほかの人のプレイヤー名が入ることがあります。lkjsxc.comは、サーバーの返事を約1日で消します。実行したコマンドは、だれが実行したか分かるように、lkjsxc.comのアカウントと一緒に記録し、記録から180日で消します。この記録にDiscordのIDは入りません。

連携をやめるには、BOTに頼むか、ゲームで `/lkjmc discord unlink` と入力します。「忘れて」や「同意を取り消す」では、連携は切れません。消す前に作ったlkjsxc.comのバックアップには、消したデータも残っています。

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

Claude, an AI run by Anthropic in the United States, writes this bot's replies. Nothing is sent until you say yes.

- **Sent to the AI:** what you say to the bot in this server (mentions and replies to its messages) and what it remembers of your chats, as described below. Not your name, ID or profile, other people's messages, images or tickets. Anything you type yourself, including names, is sent as written.
- **Remembered:** your recent exchanges (up to 40, and up to 40 more for each channel that only some people can read) and a short summary of older ones, plus your yes and when you last talked. It is used only to reply to you, stored encrypted on a server run by the society, and deleted after 180 days without talking.
- **Which chats it uses where:** chats in channels that everyone in the server can read can come up in any channel. Chats in a channel that only some people can read are used only for replies in that channel. The same goes for any channel where the bot can't tell, such as a private thread. This changed on December 25, 2026. If you had said yes before then, the bot asks you again. Until you say yes, it sends nothing and doesn't use your earlier chats. After that, it still doesn't use them in channels that everyone can read.
- **Your servers on lkjsxc.com:** you can ask the bot to start your own servers on lkjsxc.com, a Minecraft server run by lkjsxc and separate from the society's own (society.lkjsxc.com), or to invite friends to them. When you talk about servers, the bot sends lkjsxc.com your Discord ID to see whether you are linked. To link, it also sends your Discord username, and you type a code from a private message in the game. lkjsxc.com keeps both until you unlink, then deletes them at once. An unused code is deleted when it expires. Sending the bot only "verify" gets you the code without the AI, even if you never said yes to it. While you are linked, the bot checks about every 5 minutes, by your Discord ID, that you are still in this Discord server, and unlinks you if you have left. Only once you are linked, and only when you talk about servers, the AI gets the names, versions, states and player counts of the servers you run, what you may do and create, and how your last action went. It doesn't get the names of the players on them, except when a command's answer contains them. The bot shows each action and runs it only after you agree. You can also ask it to run a Minecraft command on your own server: it shows the exact command and sends it only after you agree. The server's answer appears under the bot's reply, where everyone who can read that channel can see it, and also goes to the AI so that it can explain the result. The answer can contain other people's player names. lkjsxc.com deletes the answer after about a day. It keeps a record of each command with the lkjsxc.com account that ran it, without your Discord ID, and deletes it 180 days after recording it. lkjsxc.com records the result of each action with your Discord ID and deletes it 30 days after the action, even if you unlink sooner. Backups of lkjsxc.com made before a deletion still contain the deleted data. To unlink, ask the bot or type `/lkjmc discord unlink` in the game. "Forget me" and "withdraw consent" do not unlink you.
- **Before you say yes:** your first question waits in memory for up to a day so the bot can answer it, then it is dropped unsent.
- **To delete it:** say "forget me" to the bot in any channel. It deletes your chats from all of them. To stop the sending as well, say "withdraw consent". If the bot is down, use `/ticket new`. Your messages on Discord stay until you delete them there.
- **At Anthropic:** not used to train AI ([terms](https://www.anthropic.com/legal/commercial-terms)), normally deleted within 30 days, longer for misuse investigations or legal duties ([retention](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-personal-data)). The United States has no single federal privacy law like Japan's, only laws for particular fields ([survey, October 2021](https://www.ppc.go.jp/enforcement/infoprovision/laws/offshore_report_america/)).
- The AI can be wrong. Check anything important with the linked source or the organizers. If this page changes in an important way, the bot asks again first.
