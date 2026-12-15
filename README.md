# リリィ
## Discordサーバー「わくせい」の常駐型BOT

![リリィ画像](リリィ.png)
*illust by yukinoshita*


### 機能
- 同じボイスチャット内における入退出者読み上げ機能
- 同じボイスチャット内においてミュートしているユーザーがメッセージを送った場合にそれを読み上げる機能
- 1時間に1回時間を知らせる時報機能(セリフを交えて)

### 起動・定期再起動
`restart.sh` で tmux セッション `lily` 内に bot を(再)起動する。

```bash
chmod +x restart.sh   # 初回のみ
./restart.sh
```

cron に登録すると決まった時間に自動で再起動できる(`crontab -e`)。
サーバーのタイムゾーンが UTC の場合は時刻を 9 時間ずらすこと。

```
# 毎日 5:00 に再起動
0 5 * * * /home/ubuntu/discord-bot-lily/restart.sh >> /home/ubuntu/discord-bot-lily/restart.log 2>&1
# サーバー自体が再起動したときも自動で起動
@reboot sleep 30 && /home/ubuntu/discord-bot-lily/restart.sh >> /home/ubuntu/discord-bot-lily/restart.log 2>&1
```

※ 既に別名の tmux セッションで bot を動かしている場合は、先にそれを止めてから `restart.sh` を使うこと(二重起動になる)。

venv などで別の Python を使う場合は `PYTHON=/path/to/python` を先頭に付ける。
