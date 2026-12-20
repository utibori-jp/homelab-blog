---
title: "Honey pod連載 1.自己改善するハニーポッドを作る　構築編"
subtitle: ""
date: 2026-09-12T00:00:00+09:00
draft: true
author:
  name: "koki uchibori"
  link: ""
description: "Honey pot連載の2本目。ハニーポッドを実際に構築する"
keywords: ["honey-pod", "data-science", "ai", "digital-ocean"]
license: ""
comment: false
weight: 0
tags:
  - ai
  - honey-pod
  - data-science
categories:
  - estonia
hiddenFromHomePage: false
hiddenFromSearch: false
hiddenFromRss: false
hiddenFromRelated: false
summary: ""
resources:
featuredImage: ""
featuredImagePreview: ""
toc:
  enable: true
math:
  enable: false
lightgallery: false
password: ""
message: ""
repost:
  enable: false
  url: ""
---


## 全体の手順

1. 管理用SSHをポート2222へ退避(22番をCowrieに明け渡すため)
2. Cowrie本体をインストール(pip install、非rootユーザーで運用)
3. authbindでポート22に公開
4. 動作確認(外部から22番へ接続し、偽シェルへのログインを確認)
5. 運用準備(ログローテーション、監視まわりの設定)

環境はDigitalOceanの最小Droplet(当初512MB→後に1GBへリサイズ)。

---

## Cowrie構築のポイント

### なぜポート22にこだわるか、なぜauthbindか

Cowrieのデフォルト待受けは2222番だが、これは開発時に本物のsshdと衝突しないための初期値に過ぎない。実運用でここに価値を持たせるなら22番必須。理由は単純で、Mirai系を筆頭とする無差別スキャン・ブルートフォースの母数がほぼ全て22番宛だから。2222番のままだと観測できるデータの量・質が大きく落ちる。

22番は1024番未満のためroot権限が必要になるが、Cowrieはroot起動を拒否する設計。この矛盾を解く手段はiptablesリダイレクト/authbind/setcapの3通りだが、非rootユーザーの権限を必要最小限(このポートのbindのみ)に絞れるauthbindを採用。

```bash
sudo apt install -y authbind
sudo touch /etc/authbind/byport/22
sudo chown cowrie:cowrie /etc/authbind/byport/22
sudo chmod 770 /etc/authbind/byport/22
```

`etc/cowrie.cfg`側は以下だけ:

```ini
[ssh]
listen_endpoints = tcp:22:interface=0.0.0.0
```

起動時に`AUTHBIND_ENABLED=yes`を付与:

```bash
AUTHBIND_ENABLED=yes cowrie start
```

### 沼ったポイント:「22番のsshdが離れない」問題

管理用SSHを2222番へ移設したのに、22番へ接続すると本物のsshdが応答し続けるという事象が発生。切り分けは以下の順で行った。

1. `sshd -T | grep port` → 設定上は2222番のみを返す(設定ファイル自体は正しい)
2. `ss -tlnp` → 実際には22番にもsshdがLISTENしている(設定と実態が乖離)
3. `systemctl status ssh` のCGroup表示を見ると、リスナープロセスが**2本**ぶら下がっていた

```
CGroup: /system.slice/ssh.service
        ├─1121 "sshd: ... [listener] ..."   # 古い(Port 22時代に起動)
        └─4136 "sshd: ... [listener] ..."   # 新しい(Port 2222を読み込み済み)
```

原因はUbuntuの`ssh.service`が`KillMode=process`である点。この設定では、サービスの再起動・reload時にsystemdはMainPIDしか殺さず、cgroup内の他プロセス(古いリスナー)は生かしたまま残る。本来は「再起動で既存セッションを切らない」ための配慮だが、副作用として「設定変更前のポートで待ち受け続ける古いリスナー」が残存してしまう。

`sshd -T`はあくまで設定ファイルの再読込結果を返すだけで、稼働中プロセスの実態を反映しない、という点がハマりどころ。設定を直しただけで安心してはいけない。

対処は単純で、古いPIDを直接killするだけ:

```bash
kill 1121
ss -tlnp | grep -E ':(22|2222)\s'
```

22番のLISTENが消え、2222番だけが残れば解消。事前に**別ウィンドウで2222番への接続を確立しておく**のが安全策(誤って新しいプロセスまで巻き込んで自分が締め出されるリスクを避けるため)。

### ポート22での動作確認

ホスト鍵の変化に注意。22番の主が本物のsshdからCowrieに変わるため、これまで`known_hosts`に記憶していたホスト鍵と一致しなくなり`Host key verification failed`が出る。これはCowrieが独自のダミーホスト鍵を生成している証拠であり、正常な挙動。

```bash
ssh-keygen -R <IPアドレス>
ssh -p 22 root@<IPアドレス>
```

適当なパスワードでログインが通り、`root@svr04:~#`のような偽Debian環境のプロンプトが返ってくれば成功。`cat /etc/passwd`や`wget`など試したコマンドが`var/log/cowrie/cowrie.json`にイベントとして記録されているかも合わせて確認。

### ログの外部退避(VPS → オブジェクトストレージ)

Cowrie自体は`twistd`の日次ローテーションで`cowrie.json`を日付単位のファイルに分けてくれるが、古いファイルを消したり外部へ逃がしたりはしてくれない。放置するとディスクを圧迫するうえ、侵入されればログごと消される/改竄されるリスクも残るため、退避処理を別途組んだ。

**保存先: Backblaze B2**

- 外部マネージドな分析基盤(Athenaなど)と直接連携する必要がなく、単に安全に退避できればよい用途のため採用。想定データ量なら無料枠に収まる。
- 書き込み専用(Append-only)のAPIキーを発行できる点も決め手。Cowrie(VPS)側には読み取り権限を持たせたくない。
- B2側でDroplet専用のAppend-onlyキーを発行し、VPSに配置。

**転送方法: cron + `rclone copy`**

- `rclone sync`はローカルに存在しないファイルを転送先から削除しうるため不採用。今回は片方向の追記のみで良いので`copy`を使用。
- 転送対象は「日付が確定した過去分の`cowrie.json.YYYY-MM-DD`」のみ。ローテーション前の当日分(書き込み中のアクティブなファイル)は対象外にしている。
- オブジェクトストレージに送るのはJSONログのみ。ダウンロードされた検体などのバイナリはVPS内保持のみとし、一定期間で削除する運用にした。

rcloneの設定とシェルのソースは以下・

```
mkdir -p /root/.config/rclone
cat > /root/.config/rclone/rclone.conf <<'EOF'
[b2]
type = s3
provider = Other
access_key_id = <blackblazeで作成したAPIのkeyID>
secret_access_key = <blackblazeで作成したAPIのシークレットID>
endpoint = s3.us-west-004.backblazeb2.com
acl = private
EOF
chmod 600 /root/.config/rclone/rclone.conf

#!/bin/bash
set -euo pipefail

BASE=/home/cowrie/honeypot
LOGDIR=$BASE/var/log/cowrie
TTYDIR=$BASE/var/lib/cowrie/tty
SENTDIR=$LOGDIR/sent
REMOTE=b2:cowrie-log/cowrie/honeypod1

mkdir -p "$SENTDIR"

find "$LOGDIR" -maxdepth 1 -name 'cowrie.json.20*' ! -name '*.gz' -exec gzip -9 {} \;

shopt -s nullglob
for f in "$LOGDIR"/cowrie.json.*.gz; do
  base=$(basename "$f")
  date_part=$(echo "$base" | grep -oE '[0-9]{4}-[0-9]{2}-[0-9]{2}') || true
  [ -n "${date_part:-}" ] || { echo "skip (no date): $base" >&2; continue; }
  y=${date_part:0:4}; m=${date_part:5:2}; d=${date_part:8:2}

  if rclone copy "$f" "$REMOTE/year=$y/month=$m/day=$d/" \
       --no-check-dest --s3-no-head --s3-no-check-bucket \
       --retries 3 --low-level-retries 10; then
    mv "$f" "$SENTDIR/"
    echo "sent: $base"
  else
    echo "FAILED: $base" >&2
  fi
done

# Log Rotation
find "$SENTDIR" -type f -mtime +14 -delete

find "$LOGDIR" -maxdepth 1 -name 'cowrie.log.20*' ! -name '*.gz' -exec gzip -9 {} \;
find "$LOGDIR" -maxdepth 1 -name 'cowrie.log.*.gz' -mtime +90 -delete

[ -d "$TTYDIR" ] && find "$TTYDIR" -type f -mtime +30 -delete

find "$BASE/var/lib/cowrie/downloads" -type f -mtime +30 -delete

echo "$(date -Is) ship-cowrie-logs OK"
```

### 沼ったポイント:書き込み権限があるのに転送できない

Append-only(書き込み専用)のAPIキーを使うと、`rclone copy`がデフォルトで行う「転送先に同名ファイルが既にあるか、内容が同一か」の比較(実質的に読み取りアクセスが必要)に失敗し、転送自体がエラーになる。

Cowrie用のキーに読み取り権限までは持たせたくなかったため、`--no-check-dest`を付けて比較処理自体をスキップする方針にした。ローテーション済みのログはファイル名が日付で確定し、同一ファイルを再送する状況が構造上発生しないため、比較を省いても実質的な冪等性は保たれる。

---

## セキュリティ面での注意点

### ファイアウォール

今回はOS側(ufw)ではなく、DigitalOceanのCloud Firewall側でインバウンドルールを制御。ufwは`inactive`のまま放置している。Cloud Firewallで22・2222のみ許可設定を入れる形にした。

理由は、OS側と2重管理にすると設定漏れによる自己ロックアウトのリスクが上がるため。特に今回のように22番の役割(SSH→Cowrie)が入れ替わる作業中は、片方だけ更新して閉め出される事故が起きやすい。Cloud Firewall一本化はこのリスクを下げる狙い。

### その他

- Cowrieは非root専用ユーザーで動かす前提(authbindはそのための仕組みでもある)。万一の脆弱性悪用時の被害範囲を切り分ける意味がある。
- `var/lib/cowrie/downloads/`配下には攻撃者がアップロード/ダウンロードさせようとした実ファイル(マルウェア検体)がSHA-256名で溜まる。分析時にうっかり実行しないよう、隔離された環境で扱う前提を徹底する必要がある。
- アラートを設定する。Blackblaze B2は無料枠の75％と100％でアラートしてくれるようにデフォルトでなってるが、Digital　Oceanは必要。一応ローテーション機構を入れてあるが、Diskが10GBしかないので、80％行ったらアラートと、Public Outbound Widthが72mbps（割り当てられた帯域からしたら余裕だが、普段の用途からしたら異常と判断できる）で設定した。

## 実際の攻撃を観察してみる

せっかくログを取れるようにしたので、次回へのフックも兼ねて少し中身を覗いてみる。今回は簡単にできる送信元IPとセッション継続時間を分析してみた。一晩放置してみたが、24時間分・46個の送信元IPから、SSHログイン成功だけで168件のサンプルが集まった。

### 送信元IPの偏り

接続数で並べると、上位1件だけが突出しているのが分かる。

| 送信元IP | 接続数 |
|---|---|
| 193.32.162.84 | 463 |
| 159.65.95.5 | 52 |
| 167.172.96.68 | 52 |
| 104.248.225.225 | 52 |
| 144.126.225.192 | 52 |
| 188.166.107.70 | 52 |
| 146.190.247.45 | 45 |
| 45.55.236.117 | 43 |
| 103.149.170.125 | 39 |

`193.32.162.84`だけで全接続の3割超を占めている。他のIPが概ね40〜50件台で横並びなのに対し、この1ホストだけ明らかに毛色が違う挙動をしている(単純な連投か、複数ボットの集約ノードか)。

### セッション継続時間は即離脱組と長時間居座るの2つに分かれる

セッションが`connection lost`するまでの秒数を分布にすると、はっきり二つの山ができる。

| 継続時間 | セッション数 |
|---|---|
| 1秒未満 | 65 |
| 1〜5秒 | 68 |
| 5〜30秒 | 23 |
| 30〜120秒 | 50 |
| 120秒以上 | 2 |

「一瞬で切れる自動スキャン」の山(5秒未満で全体の約6割)と、「30秒以上居座る」山(約4分の1)にはっきり分かれている。後者は偵察スクリプトやファイルダウンロードまで一連の作業をこなしてから抜けているケースが多く、前者とは明らかに毛色が異なる。

この二山が具体的に何(スキャナー種別・使用ツール・離脱コマンド)で分かれているのかは、次回の生存時間解析編で定量的に見ていく。
