# 分野1：Linux再入門 — プロセス・サービス・ログ

> 対応コマ：12〜14（3コマ分）
> フェーズ：Linux再入門

---

## 🗺️ この分野の全体像

前半11コマでは Docker / Docker Compose / Node.js + MongoDB + Redis を使い、「コンテナを動かす」体験をしてきました。この分野では、その **コンテナの中身であり土台でもある「Linuxそのもの」** に踏み込みます。

```
[ プロセス ] ──→ [ サービス ] ──→ [ ログ ]
  動いている        OSに常時          動作の記録を
  ものを見る        管理させる        読んで原因を追う
  （コマ12）        （コマ13）        （コマ14）
```

この3コマは一本の物語です。

1. **コマ12**：いま動いているプログラム（＝プロセス）を自分の手で見て・止める
2. **コマ13**：常に動かしておきたいプログラム（＝サービス）をOSに管理してもらう
3. **コマ14**：サービスが残す記録（＝ログ）を読んで、トラブルの原因を突き止める

「動いているものを見る → 管理する → 記録を読む」という、インフラ運用の最も基本的な3つの動作を身につけるのがゴールです。

### この分野を終えると言えるようになること
- 「いまサーバーで何が動いているか」を `ps` / `top` で説明できる
- 「Webサーバーを起動・自動起動させて」を `systemctl` で実行できる
- 「なぜサービスが起動に失敗したのか」を `journalctl` で調べられる

---

## 📚 用語ミニ辞典（この分野で出てくる言葉）

| 用語 | ひとことで | 詳しくは |
|------|-----------|---------|
| プロセス | 実行中のプログラム1つ | コマ12 |
| PID | プロセスに付く重複しない番号 | コマ12 |
| フォアグラウンド/バックグラウンド | 手前で動く/裏で動く | コマ12 |
| シグナル | プロセスへ送る「合図」（終了など） | コマ12 |
| サービス（デーモン） | 常時動かしておくプログラム | コマ13 |
| systemd | サービス全体を管理する司令塔 | コマ13 |
| systemctl | systemd に命令を出すコマンド | コマ13 |
| active / enabled | 今動いている / 次回自動起動する | コマ13 |
| ログ | プログラムの動作記録 | コマ14 |
| journalctl | systemd のログを読むコマンド | コマ14 |

> 💡 **読み方のコツ**：この分野は「単語の意味」より「いつ使うか」を覚えると定着します。各章の最後にある『いつ使う？』を意識してください。

---

# 第1章（コマ12）：プロセスを知る・操作する

## 🎯 この章のゴール
- 「プロセス」とは何かを説明できる
- `ps` や `top` で動いているプロセスを一覧表示できる
- PID（プロセス番号）を使ってプロセスを終了（kill）できる
- コマンドをバックグラウンドで動かし、`jobs` / `fg` / `bg` で操作できる

## 📖 解説

### プロセスってなに？
**プロセス**とは「いま実行中のプログラム」のことです。たとえば `cat` コマンドを打つと、その瞬間 `cat` というプログラムがメモリ上で動き出します。これが1つのプロセスです。

これまでDockerでコンテナを動かしてきましたが、コンテナの中身も結局はプロセスの集まりです。Linuxを理解する＝プロセスを理解する、と言ってもよいくらい重要な概念です。

> 💡 **コラム：プログラムとプロセスの違い**
> 「プログラム」はディスクに置かれた“レシピ”（実行ファイル）で、静止しています。「プロセス」はそのレシピを実際に調理している“料理中の状態”です。同じ `cat` を2回起動すれば、プログラムは1つでもプロセスは2つ（PIDも2つ）になります。

### PID（プロセスID）
Linuxは動いているプロセス1つ1つに、重複しない番号を割り振ります。これを **PID（Process ID）** と呼びます。人間でいうマイナンバーのようなもので、「あのプロセスを止めたい」というときはこのPIDを指定します。

特別なPIDとして、最初に起動する `1` 番のプロセス（initやsystemd）があります。すべてのプロセスはこの1番から枝分かれして生まれます（**親子関係**）。親のPIDを **PPID（Parent PID）** と呼びます。

### プロセスの状態
プロセスには「実行中（R）」「待機中＝スリープ（S）」「停止（T）」「ゾンビ（Z）」などの状態があります。`top` などで見るとこの状態がリアルタイムでわかります。

> 💡 **コラム：ゾンビプロセスって？**
> 処理は終わったのに、親がその「終了」を回収していないせいで一覧に残り続けるプロセスを **ゾンビ（Z）** と呼びます。害は小さいですが、大量に出るときは親プログラムの作りが悪いサインです。後のDocker回（コマ27前後）でPID 1の責任とつながります。

### シグナルという「合図」
プロセスを止めるとき、Linuxは **シグナル** という合図を送ります。`kill` は名前こそ物騒ですが、本当は「シグナルを送るコマンド」です。

| シグナル | 番号 | 意味 |
|---------|-----|------|
| SIGTERM | 15 | 「片付けて終わってね」（デフォルト・お行儀がよい） |
| SIGKILL | 9 | 「問答無用で即終了」（最終手段） |
| SIGINT | 2 | Ctrl+C で送られる「中断」 |
| SIGTSTP | 20 | Ctrl+Z で送られる「一時停止」 |

`kill PID` は SIGTERM、`kill -9 PID` は SIGKILL を送っています。

### フォアグラウンドとバックグラウンド
- **フォアグラウンド**：ターミナルを占有して動く（実行中はキーボードがそのプログラムに取られる）
- **バックグラウンド**：裏で動く（ターミナルは別の作業に使える）

コマンドの最後に `&` を付けるとバックグラウンドで起動できます。

## 💻 ハンズオン

### 手順1：いま動いているプロセスを見る
```bash
# 自分が起動したプロセスを表示
ps
# 出力例：
#     PID TTY          TIME CMD
#    1234 pts/0    00:00:00 bash
#    1567 pts/0    00:00:00 ps
```

```bash
# システム全体のプロセスを詳しく表示（よく使う形）
ps aux | head -5
# 出力例：
# USER  PID %CPU %MEM    VSZ   RSS TTY  STAT START   TIME COMMAND
# root    1  0.0  0.1 168944 11552 ?    Ss   09:00   0:01 /sbin/init
# root    2  0.0  0.0      0     0 ?     S   09:00   0:00 [kthreadd]
```

**確認ポイント**：`PID 1` のプロセス（init/systemd）が存在することを確認する

> 💡 `ps aux` の `STAT` 列が前述のプロセス状態です。`S`=スリープ、`R`=実行中、`Ss` の小文字 `s` は「セッションリーダー」を表します。

### 手順2：top でリアルタイム監視
```bash
# リアルタイムでCPU・メモリ使用率を表示（q キーで終了）
top
# 出力例（一部）：
# top - 13:00:01 up 1:23,  1 user,  load average: 0.05, 0.03, 0.00
#   PID USER  PR  NI    VIRT    RES  %CPU  %MEM     TIME+ COMMAND
#  1234 cyber 20   0   12345   6789   0.3   0.1   0:00.50 bash
```

**確認ポイント**：CPU使用率の高い順に並んでいることを確認する。`q` で抜ける

> 💡 `top` 画面で `M` を押すとメモリ使用量順、`P` でCPU順に並び替わります。「重いのは誰だ？」を探すときの定番操作です。

### 手順3：htop を使ってみる（見やすい版）
```bash
# htop がなければインストール
sudo apt install -y htop
# htop を起動（F10 または q で終了）
htop
```

**確認ポイント**：色付きでCPUコアごとの使用率バーが見えることを確認する

### 手順4：プロセスをバックグラウンドで動かす
```bash
# 300秒待つだけの sleep をバックグラウンドで起動（末尾の & がポイント）
sleep 300 &
# 出力例：
# [1] 1890

# 動いているジョブを確認
jobs
# 出力例：
# [1]+  Running                 sleep 300 &
```

**確認ポイント**：`[1]` というジョブ番号と PID（1890）が表示されることを確認する

> 💡 **ジョブ番号とPIDは別物**：`[1]` はそのターミナルが管理する「ジョブ番号」、`1890` はシステム全体での「PID」です。`fg %1` のように `%` を付けるとジョブ番号、`kill 1890` のように数字だけだとPID指定になります。

### 手順5：フォアグラウンド⇔バックグラウンドの切り替え
```bash
# バックグラウンドのジョブを手前に持ってくる
fg %1
# → sleep 300 がフォアグラウンドに来る（ターミナルが固まったように見える）

# Ctrl + Z を押すと「一時停止」状態になる
# 出力例：
# [1]+  Stopped                 sleep 300

# 一時停止したジョブを再びバックグラウンドで動かす
bg %1
# 出力例：
# [1]+ sleep 300 &
```

**確認ポイント**：`Ctrl+Z` で Stopped、`bg` で再び Running に変わることを確認する

### 手順6：プロセスを終了させる（kill）
```bash
# PID を指定して終了（PID は jobs や ps で確認した番号）
kill 1890
# もう一度確認すると消えている
jobs
# 出力例：
# [1]+  Terminated              sleep 300

# 名前でまとめて終了することもできる
sleep 200 &
sleep 200 &
killall sleep
# 出力例：
# [1]-  Terminated              sleep 200
# [2]+  Terminated              sleep 200
```

**確認ポイント**：`kill` でPID指定、`killall` で名前指定の終了ができることを確認する

### 手順7：困る→解決する（終了しないプロセスを強制終了）
```bash
# 終了シグナルを無視するプロセスを再現（trap で SIGTERM を無視）
bash -c 'trap "" TERM; echo "PID=$$ 無敵モード"; sleep 600' &
# 出力例：
# PID=2050 無敵モード

# 普通の kill（SIGTERM）では死なない
kill 2050
jobs
# 出力例：
# [1]+  Running   bash -c ...   ← まだ生きている！

# 解決：SIGKILL（-9）で強制終了する
kill -9 2050
jobs
# 出力例：
# [1]+  Killed    bash -c ...
```

**確認ポイント**：`kill`（SIGTERM）が効かないプロセスも `kill -9`（SIGKILL）なら止められること、ただし「最終手段」であることを体験する

## ❓ 確認問題
1. （基本）いま動いているプロセスの一覧をシステム全体で詳しく表示するコマンドを書きなさい。
2. （応用）`sleep 500 &` で起動したプロセスを、PIDを調べてから終了させる手順を2コマンドで書きなさい。
3. （発展）フォアグラウンドで実行中のプログラムを「終了させずに一時停止し、バックグラウンドで再開」させるには、どのキー操作とコマンドを使うか説明しなさい。

## 🔧 トラブルシューティング
| 症状 | 原因 | 対処 |
|-----|------|------|
| `kill PID` しても終わらない | プロセスが終了シグナルを無視している | `kill -9 PID`（強制終了）を使う。ただし最終手段 |
| `htop: command not found` | htopが未インストール | `sudo apt install -y htop` |
| `jobs` に何も出ない | バックグラウンドジョブが無い／別ターミナル | ジョブはターミナルごとに管理される点に注意 |
| `top` から抜けられない | 終了キーを知らない | `q` キーを押す |

## 📝 この章のまとめ
- プロセス＝実行中のプログラム。1つ1つに **PID** が付く
- `ps aux` で全プロセス、`top`/`htop` でリアルタイム監視
- `&` でバックグラウンド起動、`jobs`/`fg`/`bg` で切り替え
- `kill PID`（SIGTERM）/ `kill -9 PID`（SIGKILL）/ `killall 名前` で終了
- **いつ使う？** →「サーバーが重い」「あのプログラムを止めたい」と思った瞬間

---

# 第2章（コマ13）：サービス管理①（start / stop / enable）

## 🎯 この章のゴール
- 「サービス（デーモン）」とは何かを説明できる
- `systemctl` でサービスを start / stop / status できる
- `systemctl enable` で自動起動を設定できる
- 実際にWebサーバー（nginx）をサービスとして起動・停止できる

## 📖 解説

### サービス（デーモン）ってなに？
前章で、プロセスを手で起動・終了しました。でも、Webサーバーやデータベースのように「常に動いていてほしいプログラム」を毎回手で起動するのは大変です。しかもターミナルを閉じると一緒に死んでしまいます。

そこで使うのが **サービス**（別名 **デーモン**：daemon）です。サービスとは「OSの裏側で常時動き続けるプログラム」のことで、Linuxの **systemd**（システムディー）という仕組みが面倒を見てくれます。

> Dockerでいう「コンテナを常に起動しておく（`restart: always`）」に近い考え方です。実は Docker デーモン自身も `dockerd` という1つのサービスです。

### systemd と systemctl
- **systemd**：サービス全体を管理する司令塔（PID 1 のプロセス）
- **systemctl**：その司令塔に命令を出すコマンド

つまり、私たちは `systemctl` を通じて systemd に「nginx を起動して」「止めて」と頼みます。第1章で見た「PID 1」の正体が、この systemd でした。

> **WSLメモ**：WSL2 では systemd が標準で使えます。もし使えない場合は `/etc/wsl.conf` に以下を書いて `wsl --shutdown` し、再起動が必要です。
> ```ini
> [boot]
> systemd=true
> ```

### サービスの状態 ── active と enabled は別物
- **active (running)**：いま動いている
- **inactive (dead)**：いま止まっている
- **enabled**：OS起動時に自動で立ち上がる設定
- **disabled**：自動起動しない設定

> 💡 **最重要ポイント**：「active かどうか（今動いているか）」と「enabled かどうか（次回自動で動くか）」は **完全に別物** です。
> - active だが disabled → 今は動いているが、再起動すると消える
> - inactive だが enabled → 今は止まっているが、再起動すると勝手に立ち上がる
>
> この2軸を混同すると「再起動したらサービスが消えた／勝手に復活した」というトラブルにハマります。

## 💻 ハンズオン

### 手順1：systemd が動いているか確認
```bash
# PID 1 が systemd であることを確認
ps -p 1 -o comm=
# 出力例：
# systemd
```

**確認ポイント**：`systemd` と表示されればOK。`init` などの場合はWSLのsystemd有効化が必要

### 手順2：nginx をインストールする
```bash
# Webサーバー nginx を入れる
sudo apt update
sudo apt install -y nginx
# 出力例（末尾）：
# Setting up nginx (1.24.0-...) ...
```

**確認ポイント**：エラーなくインストールが終わることを確認する

### 手順3：サービスの状態を確認する（status）
```bash
# nginx サービスの状態を見る（q で抜ける）
systemctl status nginx
# 出力例：
# ● nginx.service - A high performance web server and a reverse proxy server
#      Loaded: loaded (/lib/systemd/system/nginx.service; enabled; ...)
#      Active: active (running) since ...
```

**確認ポイント**：`Active:` の行に `active (running)` または `inactive (dead)` が出ることを確認する

> 💡 `Loaded:` 行の末尾に `enabled` / `disabled` が、`Active:` 行に `active` / `inactive` が出ます。**1つの画面で2軸が同時に確認できる**のが status の便利なところです。

### 手順4：サービスを停止・起動する（stop / start）
```bash
# 一度止める
sudo systemctl stop nginx
systemctl status nginx | grep Active
# 出力例：
#      Active: inactive (dead)

# 起動する
sudo systemctl start nginx
systemctl status nginx | grep Active
# 出力例：
#      Active: active (running) since ...
```

**確認ポイント**：stop で inactive、start で active に変わることを確認する

### 手順5：本当に動いているかブラウザ代わりに確認
```bash
# 自分自身のWebサーバーにアクセスしてみる
curl -I http://localhost
# 出力例：
# HTTP/1.1 200 OK
# Server: nginx/1.24.0
```

**確認ポイント**：`200 OK` と `Server: nginx` が返ればWebサーバーとして動作している

> 💡 ここで使った `curl` は次の分野（ネットワーク基礎・コマ16）で本格的に学びます。今は「動作確認の道具」として味見しておきましょう。

### 手順6：自動起動の設定（enable / disable）
```bash
# 現在の自動起動設定を確認
systemctl is-enabled nginx
# 出力例：
# enabled  または  disabled

# 自動起動を有効にする
sudo systemctl enable nginx
# 出力例：
# Synchronizing state of nginx.service ...

# 自動起動を無効にする
sudo systemctl disable nginx
# 出力例：
# Removed "/etc/systemd/system/multi-user.target.wants/nginx.service".
```

**確認ポイント**：`enable`/`disable` で `is-enabled` の表示が切り替わることを確認する

> 💡 「今すぐ起動しつつ、自動起動も同時にON」にしたいときは `sudo systemctl enable --now nginx` の一発でOKです。実務でよく使うショートカット。

### 手順7：困る→解決する（停止したまま放置するとどうなる？）
```bash
# nginx を止めて、自動起動も切る
sudo systemctl stop nginx
sudo systemctl disable nginx

# アクセスしてみる → つながらない！
curl -I http://localhost
# 出力例：
# curl: (7) Failed to connect to localhost port 80: Connection refused

# 解決：起動して、次回も自動で立ち上がるように enable
sudo systemctl start nginx
sudo systemctl enable nginx
curl -I http://localhost
# 出力例：
# HTTP/1.1 200 OK
```

**確認ポイント**：止まっていると `Connection refused`、起動すると `200 OK` になることを体験する。この `Connection refused` はネットワーク分野（コマ16-17）で正体を深掘りします。

## ❓ 確認問題
1. （基本）nginx サービスを起動するコマンドと、状態を確認するコマンドをそれぞれ書きなさい。
2. （応用）「今は止まっているが、次回のOS起動時には自動で立ち上がる」状態にするには、どのコマンドを実行すればよいか。
3. （発展）`active` と `enabled` は何が違うのか。両者が食い違う状況（例：active だが disabled）が具体的にどんな場面か説明しなさい。

## 🔧 トラブルシューティング
| 症状 | 原因 | 対処 |
|-----|------|------|
| `System has not been booted with systemd` | WSLでsystemd未有効 | `/etc/wsl.conf` に systemd=true を書き `wsl --shutdown` |
| `curl: (7) Connection refused` | サービスが停止中 | `sudo systemctl start nginx` |
| `Failed to start nginx` | 80番ポートが使用中 | `sudo ss -tuln \| grep :80` で確認し、競合を停止 |
| status から抜けられない | ページャ表示中 | `q` キーで抜ける |

## 📝 この章のまとめ
- サービス（デーモン）＝常時動かしておくプログラム
- `systemctl start/stop/status` で起動・停止・状態確認
- `systemctl enable/disable`（または `enable --now`）で自動起動の設定
- 「今動いているか（active）」と「次回自動起動するか（enabled）」は別物
- **いつ使う？** →「サーバーを立てる」「再起動後も自動で動かす」とき

---

# 第3章（コマ14）：サービス管理②（自動起動・ログ確認）

## 🎯 この章のゴール
- サービスのログを `journalctl` で確認できる
- ログを時間やサービス単位で絞り込んで読める
- ログをリアルタイムで追いかけられる（`-f`）
- 「サービスが起動に失敗した原因」をログから突き止められる

## 📖 解説

### なぜログを読むのか
前章で、nginx をサービスとして起動・停止しました。では「起動に失敗した」とき、何が悪かったのかをどう調べるでしょうか？

答えは **ログ（log）** です。ログとは「プログラムが残す動作記録」のこと。エラーの原因のほとんどはログに書いてあります。**インフラエンジニアの仕事の半分は「ログを読むこと」** と言っても過言ではありません。

> 💡 **コラム：ログを読まずに当て推量で直すのは最悪手**
> 初心者ほど「とりあえず再起動」「とりあえず権限を777に」とログを見ずに手を動かしがちです。これは運が良ければ直りますが、なぜ直ったかが分からず再発します。**まずログ、原因を見てから手を動かす**——この順番がプロの作法です。この姿勢は権限分野（コマ24）やトラブルシュート演習（コマ29）で繰り返し問われます。

### journalctl とは
systemd は、各サービスが出力したログをまとめて記録しています。それを読むためのコマンドが **journalctl**（ジャーナルコントロール）です。

> 従来は `/var/log/` 内のファイルを直接読んでいましたが、systemd環境では `journalctl` で一元的に読めます。一方、nginxのアクセスログのようにアプリが独自にファイル出力するものは `/var/log/nginx/` にも残ります（まとめ演習・コマ28-29で両方使います）。

### ログを絞り込む基本オプション
| オプション | 意味 |
|-----------|------|
| `-u サービス名` | 特定サービスのログだけ |
| `-n 件数` | 最新N件だけ |
| `-f` | リアルタイムで追従（follow） |
| `--since` / `--until` | 時間で絞り込み |
| `-p` | 優先度（err, warning など）で絞り込み |
| `-x` | 補足説明を付ける |
| `-e` | 末尾（最新）にジャンプ |

実務では `journalctl -xeu nginx`（補足付き・最新・nginx限定）のように合わせ技でよく使います。

## 💻 ハンズオン

### 手順1：システム全体のログを見る
```bash
# 最新のログを表示（q で抜ける）
journalctl -n 20
# 出力例：
# May 30 13:00:01 host systemd[1]: Started Daily apt download activities.
# May 30 13:00:05 host nginx[1234]: ...
```

**確認ポイント**：日付付きでログが時系列に並んでいることを確認する

### 手順2：特定サービスのログだけ見る
```bash
# nginx のログだけに絞る
journalctl -u nginx -n 15
# 出力例：
# May 30 12:50:11 host systemd[1]: Starting A high performance web server...
# May 30 12:50:11 host systemd[1]: Started A high performance web server.
```

**確認ポイント**：`-u nginx` で nginx 関連のログだけが出ることを確認する

### 手順3：リアルタイムでログを追う
```bash
# ログを追従モードで開く（別の操作をするまで待ち受ける、Ctrl+C で終了）
journalctl -u nginx -f
# この状態のまま、別ターミナルで以下を実行：
#   curl http://localhost
# すると追従中の画面に新しいアクセスログが流れる
```

**確認ポイント**：`curl` した瞬間に新しい行が表示されることを確認する。`Ctrl+C` で終了

> 💡 `-f`（follow）は第1章のバックグラウンド実行や、ネットワーク分野の `tcpdump`（コマ19）と同じ「リアルタイム観察」の発想です。「設定を変える→`-f` で見ながら再起動」が鉄板の使い方。

### 手順4：時間で絞り込む
```bash
# 今日のログだけ
journalctl -u nginx --since today
# 出力例：
# May 30 09:00:00 host systemd[1]: Started ...

# 直近10分のログ
journalctl --since "10 min ago"
```

**確認ポイント**：`--since` で指定期間のログだけが表示されることを確認する

### 手順5：エラーだけ抽出する
```bash
# 優先度 error 以上のログだけ
journalctl -p err -n 20
# 出力例：
# May 30 11:23:45 host nginx[999]: bind() to 0.0.0.0:80 failed (98: Address already in use)
```

**確認ポイント**：`-p err` で重大なログだけに絞れることを確認する

> 💡 上の例の `Address already in use`（ポートの取り合い）は、ネットワーク分野（コマ17）で正体を解き明かします。ログのキーワードが次の分野への伏線になっています。

### 手順6：困る→解決する（壊れた設定でnginxを起動失敗させ、ログで原因を特定）
```bash
# わざと設定ファイルを壊す（無効な行を追記する）
sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak
echo "broken_directive" | sudo tee -a /etc/nginx/nginx.conf
# 出力例：
# broken_directive

# 再起動を試みる → 失敗する
sudo systemctl restart nginx
# 出力例：
# Job for nginx.service failed because the control process exited with error code.
# See "systemctl status nginx.service" and "journalctl -xeu nginx.service" for details.

# ログで原因を確認
journalctl -xeu nginx -n 15
# 出力例：
# nginx[2345]: nginx: [emerg] unknown directive "broken_directive" in /etc/nginx/nginx.conf:N
```

```bash
# 解決：設定を元に戻して再起動
sudo cp /etc/nginx/nginx.conf.bak /etc/nginx/nginx.conf
sudo systemctl restart nginx
systemctl status nginx | grep Active
# 出力例：
#      Active: active (running) since ...
```

**確認ポイント**：ログの `[emerg] unknown directive` という行から原因（何行目の何が悪いか）を特定し、修正できることを体験する

> 💡 設定ファイルを壊す前に `.bak` を取った点に注目。**変更前にバックアップ**は、まとめ演習でも繰り返し効いてくる習慣です。

## ❓ 確認問題
1. （基本）nginx サービスの最新10件のログだけを表示するコマンドを書きなさい。
2. （応用）あるサービスを再起動したらアクセスできなくなった。原因を調べるために実行すべきコマンドを2つ挙げ、それぞれ何がわかるか説明しなさい。
3. （発展）`journalctl -f` はどんな場面で役立つか。「設定を変更してサービスを再起動する作業」を例に、どう使うと効率的か説明しなさい。

## 🔧 トラブルシューティング
| 症状 | 原因 | 対処 |
|-----|------|------|
| `No journal files were found` | journaldが無効/権限不足 | `sudo journalctl ...` で再実行 |
| ログが多すぎて読めない | 絞り込み不足 | `-u`, `-n`, `--since`, `grep` で絞る |
| `-f` が終わらない | 追従モードのまま | `Ctrl+C` で終了 |
| 日本語が文字化け | ロケール設定 | `journalctl` は基本英語ログ。気にしなくてよい |

## 📝 この章のまとめ
- ログ＝プログラムの動作記録。トラブル解決の第一歩
- `journalctl -u サービス名` で特定サービスのログを読む
- `-n`（件数）, `--since`（時間）, `-p`（優先度）で絞り込む
- `-f` でリアルタイム追従。エラーは `[emerg]` などのキーワードで探す
- **いつ使う？** →「サービスが起動しない／挙動がおかしい」とき、真っ先に

---

# 🧩 分野まとめ演習：プロセス→サービス→ログを一気通貫で

この分野の3章を1つのシナリオで通して使ってみましょう。**「困る→調べる→直す」を自力で**やり切るのが目的です。

### シナリオ：nginx が起動しない、原因を突き止めて直せ
```bash
# 【準備】わざと80番ポートを別プロセスで占有してから nginx を起動させる
# まず nginx を止める
sudo systemctl stop nginx

# Python簡易サーバーで80番を横取り（バックグラウンド）
sudo python3 -m http.server 80 &
# 出力例：
# Serving HTTP on 0.0.0.0 port 80 ...

# この状態で nginx を起動 → 失敗するはず
sudo systemctl start nginx
# 出力例：
# Job for nginx.service failed ...
```

ここから先は**自分で**進めます。下のヒントの順に手を動かしてください。

1. **プロセスの視点（第1章）**：いま何が80番を使って動いている？
   ```bash
   ps aux | grep -E 'python|nginx' | grep -v grep
   ```
2. **ログの視点（第3章）**：nginx は何と言って失敗した？
   ```bash
   journalctl -xeu nginx -n 10
   # → "Address already in use" が見えるはず
   ```
3. **サービスの視点（第2章）＋プロセス操作（第1章）**：邪魔者を片付けて起動し直す
   ```bash
   # 横取りしていた Python サーバーを止める（ジョブ番号は jobs で確認）
   sudo kill %1
   # 改めて nginx を起動し、自動起動も設定
   sudo systemctl enable --now nginx
   curl -I http://localhost   # 200 OK が返れば成功
   ```

**ゴール確認**：`curl -I http://localhost` が `200 OK` を返し、`systemctl is-enabled nginx` が `enabled` を返せばクリア。

> このシナリオは「プロセスを見る目（12）」「サービスを操る手（13）」「ログを読む頭（14）」が全部つながって初めて解けます。次の分野以降も、この“3点セット”の発想が土台になります。

---

# ✅ 分野1 総合確認問題
1. （基本）`ps aux` と `systemctl status nginx` は、それぞれ「何を見るため」のコマンドか、1行で説明しなさい。
2. （応用）「再起動したら立てたはずのサービスが消えていた」というトラブルが起きた。原因として何が考えられ、どう設定すれば防げるか説明しなさい。
3. （発展）あるサービスが `systemctl start` で失敗する。原因究明から復旧まで、この分野で学んだコマンドを使って「どんな順序で」調べるか、4ステップ以上で記述しなさい。

# 🔧 分野1 トラブルシュート早見表
| 困ったとき | まず打つコマンド | 何がわかるか |
|-----------|---------------|------------|
| 何かが動いていない/重い | `ps aux`, `top` | プロセスの生死とCPU/メモリ |
| プロセスが止まらない | `kill -9 PID` | 強制終了（最終手段） |
| サービスの状態を知りたい | `systemctl status 名前` | active/enabled の両方 |
| 再起動後も動かしたい | `systemctl enable --now 名前` | 即起動＋自動起動 |
| サービスが起動しない | `journalctl -xeu 名前` | 失敗した理由（emerg等） |

## 🔗 次の分野へ
ここまででLinuxの「プロセス」「サービス」「ログ」という運用の3本柱を押さえました。

次の **分野2：ネットワーク基礎**（コマ15〜19）では、この分野で何度も出てきた `curl`・`Connection refused`・`Address already in use` の正体に踏み込みます。まずは「自分のマシンのIPアドレスを調べる」ところからスタートです。
