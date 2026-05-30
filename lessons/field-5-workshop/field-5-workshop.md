# 分野5：まとめ演習 — 構築・トラブルシュート・振り返り

> 対応コマ：28〜30（3コマ分）
> フェーズ：まとめ演習

---

## 🗺️ この分野の全体像

ここまでの4分野（Linux・ネットワーク・権限・Docker）で得た知識を、**この分野で1つに統合**します。テーマは「自分の手で作り、自分の手で直す」。

```
[ 構築 ] ──→ [ トラブルシュート ] ──→ [ 振り返り ]
 3層を手動で      壊された環境を          19コマを
 組み立てる        診断・修復する          地図にまとめる
  (28)             (29)                  (30)
```

これまでの分野が「部品を1つずつ学ぶ」だったのに対し、この分野は「部品を組み合わせて動くシステムを作り、壊れたら直す」という**実戦そのもの**です。

1. **コマ28**：Dockerを使わず、WSL上に Nginx + Node.js + PostgreSQL の3層を手動構築
2. **コマ29**：その環境を複数箇所壊した状態から、症状を頼りに診断・修復
3. **コマ30**：19コマ全体を振り返り、「調べる力・直す力」を言語化する

### この分野を終えると言えるようになること
- 「Webサービスを1から手で立てる」が一通りできる
- 「サイトが見られない」という曖昧な報告から、原因を体系的に切り分けられる
- 自分が学んだことを、後輩に説明できる言葉で持っている

---

## 📚 これまでの全分野が、ここで使われる

| 使う知識 | どの分野で学んだか | この分野での出番 |
|---------|------------------|----------------|
| systemctl / journalctl | 分野1 | サービス起動・ログ調査 |
| ip / ping / ss / curl | 分野2 | 疎通・ポート・応答確認 |
| chmod / chown / 権限 | 分野3 | DB・設定ファイルの権限 |
| 3層・リバースプロキシ | 分野4の発想を非Dockerで | 構築の全体設計 |
| 観察→仮説→検証→修正 | 分野3コマ24 | トラブルシュートの型 |
| 下の層から切り分け | 分野2まとめ | 障害の切り分け順序 |

> 💡 **この分野の合言葉**：「層で考える」。作るときも壊れたときも、Web→App→DB の3層と、ホスト→サービス→ポート→権限→設定 の縦のレイヤーで整理すれば、迷いません。

---

# 第1章（コマ28）：環境構築演習（Node.js + Nginx + PostgreSQL）

## 🎯 この章のゴール
- WSL上に Node.js / Nginx / PostgreSQL を手動で構築できる
- 各サービスを systemctl で管理できる
- Nginx をリバースプロキシとして設定できる
- 3層（Web→App→DB）が連携して動く環境を完成させる

## 📖 解説

### 今日作るもの
これまで Docker で動かしてきた構成を、今日は **手動で（Dockerを使わず）** WSL上に構築します。分野4で「Dockerが裏で何をやっているか」を学びました。今度はそれを自分の手で再現し、Dockerのありがたみを体感するのが目的です。

作る構成（3層アーキテクチャ）：
```
[ブラウザ/curl]
      │  :80
      ▼
   [Nginx]  ← リバースプロキシ（窓口）
      │  :3000
      ▼
[Node.js アプリ]  ← アプリケーション
      │  :5432
      ▼
[PostgreSQL]  ← データベース
```

### 各役割のおさらい
- **Nginx**：外からのリクエストを受ける「窓口」。今回は受けた通信を裏のNode.jsへ転送する（**リバースプロキシ**）
- **Node.js**：実際の処理をするアプリ。3000番ポートで動かす
- **PostgreSQL**：データを保存するデータベース。5432番ポート

### リバースプロキシとは
**リバースプロキシ** とは、外部からのアクセスをいったん受け取り、裏側のサーバーへ取り次ぐ仕組みです。窓口（Nginx:80）と実体（Node.js:3000）を分けることで、セキュリティや負荷分散がしやすくなります。分野2のポートの知識（80と3000の使い分け）がそのまま設計に直結します。

### これまでの知識を総動員
- 分野1（コマ13-14）：systemctl / journalctl でサービス管理
- 分野2（コマ15-17）：IP・ポート・ss で疎通確認
- 分野3（コマ20-21）：権限設定（DB・設定ファイル）
- これらを全部使います。

## 💻 ハンズオン

### 手順1：PostgreSQL を構築する
```bash
# PostgreSQL をインストール
sudo apt update
sudo apt install -y postgresql

# サービスを起動して確認
sudo systemctl start postgresql
sudo systemctl enable postgresql
systemctl status postgresql | grep Active
# 出力例：
#      Active: active (running) since ...

# 5432番で待ち受けているか確認（分野2・コマ17の復習）
ss -tuln | grep 5432
# 出力例：
# tcp LISTEN 0 244 127.0.0.1:5432 0.0.0.0:*
```

**確認ポイント**：postgresql が active で、5432番でLISTENしていることを確認する

> 💡 `127.0.0.1:5432` でLISTENしている点に注目（分野2・コマ17）。DBは外部公開せず「自分からのみ受付」が安全設計の定番です。

### 手順2：データベースとテーブルを作る
```bash
# postgres ユーザーでDBを作成
sudo -u postgres psql -c "CREATE DATABASE appdb;"
sudo -u postgres psql -c "CREATE USER appuser WITH PASSWORD 'apppass';"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE appdb TO appuser;"
# 出力例：
# CREATE DATABASE
# CREATE ROLE
# GRANT

# テーブルを作ってデータを1件入れる
sudo -u postgres psql -d appdb -c "CREATE TABLE messages(id SERIAL PRIMARY KEY, body TEXT);"
sudo -u postgres psql -d appdb -c "INSERT INTO messages(body) VALUES('Hello from PostgreSQL');"
sudo -u postgres psql -d appdb -c "GRANT ALL ON ALL TABLES IN SCHEMA public TO appuser;"
sudo -u postgres psql -d appdb -c "GRANT ALL ON ALL SEQUENCES IN SCHEMA public TO appuser;"
# 出力例：
# CREATE TABLE
# INSERT 0 1
# GRANT
```

**確認ポイント**：`appdb` データベースと `messages` テーブルが作られ、データが1件入ったことを確認する

> 💡 `sudo -u postgres` は「postgresユーザーとして実行」。分野3・コマ22の sudo は「rootとして」でしたが、`-u` で別ユーザーを指定できます。これも権限の応用です。

### 手順3：Node.js を構築する
```bash
# Node.js をインストール（未導入の場合）
sudo apt install -y nodejs npm
node --version
# 出力例：
# v18.x.x  （またはそれ以降）

# アプリ用フォルダを作る
mkdir -p ~/myapp && cd ~/myapp
npm init -y >/dev/null
npm install pg >/dev/null 2>&1
# 出力例：（pg パッケージが入る）
```

**確認ポイント**：`node` が動き、`pg`（PostgreSQL接続用）がインストールされたことを確認する

### 手順4：Node.js アプリを書く
```bash
cat > ~/myapp/app.js <<'EOF'
const http = require('http');
const { Client } = require('pg');

const server = http.createServer(async (req, res) => {
  const client = new Client({
    host: '127.0.0.1', port: 5432,
    user: 'appuser', password: 'apppass', database: 'appdb'
  });
  try {
    await client.connect();
    const result = await client.query('SELECT body FROM messages LIMIT 1');
    await client.end();
    res.writeHead(200, {'Content-Type': 'text/plain'});
    res.end('App says: ' + result.rows[0].body + '\n');
  } catch (e) {
    res.writeHead(500);
    res.end('DB error: ' + e.message + '\n');
  }
});

server.listen(3000, () => console.log('App listening on :3000'));
EOF

# 起動（バックグラウンド）
node ~/myapp/app.js &
# 出力例：
# App listening on :3000

# アプリ単体で動作確認（3000番に直接アクセス）
curl http://localhost:3000
# 出力例：
# App says: Hello from PostgreSQL
```

**確認ポイント**：Node.jsアプリが3000番で動き、PostgreSQLからデータを取得して返すことを確認する

> 💡 `node ~/myapp/app.js &` の末尾 `&` は分野1・コマ12のバックグラウンド実行。`jobs` で確認、`kill %1` で停止できます。手順7でこれを使います。

### 手順5：Nginx をリバースプロキシに設定する
```bash
# nginx を導入（分野1・コマ13で導入済みなら省略可）
sudo apt install -y nginx

# リバースプロキシ設定を書く
sudo tee /etc/nginx/sites-available/myapp <<'EOF'
server {
    listen 80;
    server_name localhost;
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
    }
}
EOF

# 設定を有効化（デフォルトを外して自作を有効に）
sudo ln -sf /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/myapp
sudo rm -f /etc/nginx/sites-enabled/default

# 設定の文法チェック（重要！）
sudo nginx -t
# 出力例：
# nginx: configuration file /etc/nginx/nginx.conf test is successful

# 反映
sudo systemctl restart nginx
```

**確認ポイント**：`nginx -t` が `successful` になり、設定が反映されることを確認する

> 💡 `nginx -t`（反映前の文法チェック）は分野1・コマ14で「壊れた設定で起動失敗」を体験したからこそ大事さが分かります。**変更前にチェック・バックアップ**が事故防止の鉄則。

### 手順6：3層連携の完成を確認する
```bash
# 窓口(80) → Node.js(3000) → PostgreSQL(5432) と通って返ってくる
curl http://localhost
# 出力例：
# App says: Hello from PostgreSQL
```

```bash
# 各層がポートで待ち受けているか総点検（分野2・コマ17の集大成）
ss -tuln | grep -E ':80|:3000|:5432'
# 出力例：
# tcp LISTEN 0 511 0.0.0.0:80      0.0.0.0:*
# tcp LISTEN 0 511 *:3000          *:*
# tcp LISTEN 0 244 127.0.0.1:5432  0.0.0.0:*
```

**確認ポイント**：80番に curl しただけで、3層すべてを経由したデータが返ることを確認する。3つのポートが揃ってLISTENしていることも確認する

### 手順7：困る→解決する（よくある構築ミス）
```bash
# わざとNode.jsを止めてみる（裏のアプリが落ちた状況を再現）
kill %1 2>/dev/null || pkill -f "node.*app.js"

# 窓口(80)にアクセス → 502エラー（裏に繋がらない）
curl -I http://localhost
# 出力例：
# HTTP/1.1 502 Bad Gateway

# 原因究明：nginxのログを見る（分野1・コマ14の復習）
sudo tail -3 /var/log/nginx/error.log
# 出力例：
# connect() failed (111: Connection refused) while connecting to upstream, ... 127.0.0.1:3000

# 解決：Node.jsを再起動する
node ~/myapp/app.js &
curl http://localhost
# 出力例：
# App says: Hello from PostgreSQL
```

**確認ポイント**：裏のアプリが落ちると Nginx は `502 Bad Gateway` を返すこと、ログで `upstream` への接続失敗を特定し、復旧できることを体験する。分野2・コマ16で予告した「502＝裏のアプリに繋がらない」がここで実物に。

## ❓ 確認問題
1. （基本）今回構築した3層（Nginx / Node.js / PostgreSQL）が使うポート番号をそれぞれ答えなさい。
2. （応用）`502 Bad Gateway` が出たとき、Nginx 自体は動いているのにこのエラーが出る理由を、リバースプロキシの仕組みから説明しなさい。
3. （発展）今回は手動で構築したが、これを Docker Compose で作る場合と比べて、手動構築の利点・欠点をそれぞれ1つずつ挙げなさい。

## 🔧 トラブルシューティング
| 症状 | 原因 | 対処 |
|-----|------|------|
| `502 Bad Gateway` | 裏のNode.jsが停止 | アプリを起動、`ss`で3000番を確認 |
| `nginx -t` が fail | 設定文法ミス | エラー行番号を見て該当箇所を修正 |
| DB error: password authentication failed | DBユーザー/PW不一致 | 手順2のユーザー・パスワードを確認 |
| `psql: connection refused` | PostgreSQL停止 | `sudo systemctl start postgresql` |
| アプリでpermission denied（テーブル） | 権限付与漏れ | 手順2の GRANT を再実行 |

## 📝 この章のまとめ
- Web(Nginx)→App(Node.js)→DB(PostgreSQL)の3層を手動構築した
- Nginxはリバースプロキシとして80→3000へ取り次ぐ
- 各サービスは systemctl で管理、ss でポートを確認
- 502 は「窓口は生きているが裏が落ちている」サイン
- **いつ使う？** →自分でサーバーを1から立てるとき。Composeの裏側がこれ

---

# 第2章（コマ29）：トラブルシュート演習（壊された環境を診断・修復）

## 🎯 この章のゴール
- 症状だけを手がかりに、原因を体系的に切り分けられる
- プロセス・サービス・ポート・権限・ログを横断して調査できる
- 複数の障害が同時に起きていても1つずつ解決できる
- トラブルシュートの思考プロセスを言語化できる

## 📖 解説

### 今日は「探偵」になる日
前章で作った3層環境（Nginx + Node.js + PostgreSQL）が、何者かによって複数箇所壊されています。今日はその環境を、**症状から原因を推理して修復** します。

実際の現場では「サイトが見られません！」という曖昧な報告から調査が始まります。エラーメッセージを読み、どこで止まっているかを切り分け、原因にたどり着く——この力こそインフラエンジニアの核心です。

### 切り分けの順序（レイヤーで考える）
通信は層（レイヤー）でできています。下から順に確認すると効率的です。分野2のまとめ演習で作った「下から切り分け」フローの完成形です。

```
① ホストは生きているか？      → ping              （分野2）
② サービスは起動しているか？   → systemctl status   （分野1）
③ ポートで待ち受けているか？   → ss -tuln          （分野2）
④ 権限は正しいか？            → ls -l, journalctl  （分野3・1）
⑤ アプリの設定は正しいか？     → ログ、curl で各層を個別テスト（分野1-2）
```

### 各層を個別にテストする
3層構成では「どの層で止まっているか」を切り分けるのが鍵です。
- `psql` でDB単体を確認
- `curl localhost:3000` でアプリ単体を確認
- `curl localhost:80` で全体を確認

層ごとに切り分ければ、犯人のいる層が特定できます。

> 💡 **コラム：曖昧な報告を「事実」に翻訳する**
> 「サイトが見られない」は感想です。プロが最初にやるのは、これを `curl -I http://localhost` の出力（refused? 502? 500?）という**事実**に翻訳すること。事実が分かれば、あとは早見表どおりに層を辿るだけです。

## 💻 ハンズオン

### 準備：環境を壊す（複数の障害を仕込む）
```bash
cd ~
# 障害を仕込むスクリプト
cat > ~/break_env.sh <<'EOF'
#!/bin/bash
# 障害1：Nginxを止める
sudo systemctl stop nginx
# 障害2：PostgreSQLを止める
sudo systemctl stop postgresql
# 障害3：Nginx設定のproxy_passポートを間違ったものに書き換える
sudo sed -i 's/3000/3999/' /etc/nginx/sites-available/myapp
# 障害4：アプリのログ用ディレクトリ権限を壊す（おまけ）
echo "=== 複数の障害を仕込みました。健闘を祈る ==="
EOF
bash ~/break_env.sh
# 出力例：
# === 複数の障害を仕込みました。健闘を祈る ===

# Node.js アプリは起動しておく（これは正常稼働させる）
node ~/myapp/app.js &
# 出力例：
# App listening on :3000
```

**確認ポイント**：複数の障害が仕込まれたことを確認する（何が壊れたかは見ないで進む）

---

### STEP 1：症状を観察する
```bash
# まずアクセスしてみる（ユーザーからの報告を再現）
curl -I http://localhost
# 出力例：
# curl: (7) Failed to connect to localhost port 80: Connection refused
```
> **観察**：80番に繋がらない＝窓口(Nginx)が居ない可能性。（分野2の `Connection refused`）

### STEP 2：サービスの起動状態を確認する
```bash
# 3つのサービスの状態を一気に確認
systemctl is-active nginx postgresql
# 出力例：
# inactive
# inactive
```
> **発見1・2**：Nginx も PostgreSQL も止まっている！

```bash
# 修復：両方起動する
sudo systemctl start nginx postgresql
systemctl is-active nginx postgresql
# 出力例：
# active
# active
```

**確認ポイント**：止まっていた2サービスを起動できたことを確認する（分野1の systemctl）

### STEP 3：再アクセスして次の症状を見る
```bash
curl -I http://localhost
# 出力例：
# HTTP/1.1 502 Bad Gateway
```
> **観察**：今度は 502。窓口(Nginx)は復活したが、裏（アプリ）に繋がっていない。

### STEP 4：ログで502の原因を探す
```bash
# Nginxのエラーログを確認（分野1・コマ14の技術）
sudo tail -3 /var/log/nginx/error.log
# 出力例：
# connect() failed (111: Connection refused) while connecting to upstream, ... 127.0.0.1:3999
```
> **発見3**：Nginx は `3999` 番に繋ごうとしている！でもアプリは `3000` 番で動いている。

```bash
# アプリが本当は何番か確認（分野2・コマ17）
ss -tuln | grep -E ':3000|:3999'
# 出力例：
# tcp LISTEN 0 511 *:3000 *:*   ← アプリは3000番。3999は居ない
```

### STEP 5：設定ミスを修復する
```bash
# Nginx設定の転送先ポートを確認
grep proxy_pass /etc/nginx/sites-available/myapp
# 出力例：
# proxy_pass http://127.0.0.1:3999;   ← 間違い！

# 3999 を正しい 3000 に直す
sudo sed -i 's/3999/3000/' /etc/nginx/sites-available/myapp

# 文法チェックしてから反映（コマ28の鉄則）
sudo nginx -t && sudo systemctl reload nginx
# 出力例：
# nginx: configuration file ... test is successful
```

**確認ポイント**：ログから転送先ポートのミス(3999)を特定し、3000に修正できたことを確認する

### STEP 6：最終確認（全層が通ったか）
```bash
# 窓口から最終アクセス
curl http://localhost
# 出力例：
# App says: Hello from PostgreSQL
```

```bash
# 全層の健全性を総点検
echo "=== サービス ==="
systemctl is-active nginx postgresql
echo "=== ポート ==="
ss -tuln | grep -E ':80|:3000|:5432'
# 出力例：
# === サービス ===
# active
# active
# === ポート ===
# tcp LISTEN 0 511 0.0.0.0:80     0.0.0.0:*
# tcp LISTEN 0 511 *:3000         *:*
# tcp LISTEN 0 244 127.0.0.1:5432 0.0.0.0:*
```

**確認ポイント**：3つの障害（停止2件＋設定ミス1件）をすべて解決し、80番から正常応答が返ることを確認する

---

### 発展演習：ペアで壊し合う
```bash
# 自分で障害シナリオを作り、ペアの相手に解かせる（例のアイデア）
# - PostgreSQLのユーザーパスワードを変える → アプリで DB error
# - nginxの listen ポートを 80→8080 に変える → Connection refused
# - アプリプロセスを kill する → 502
# 相手は「症状→切り分け→原因→修復」を声に出して実演する
```

**確認ポイント**：自分が仕込んだ障害を、相手が診断する様子を見て、切り分けの順序が妥当か議論する

## ❓ 確認問題
1. （基本）「80番に Connection refused」と「80番に 502 Bad Gateway」は、それぞれどの層に問題がある可能性が高いか説明しなさい。
2. （応用）3層構成で「どの層が壊れているか」を切り分けるとき、上の層から順に curl するのと、各層を個別にテストするのとでは、どちらが効率的か。理由とともに述べなさい。
3. （発展）今回の演習で使った診断コマンド（systemctl / ss / journalctl / curl）を、それぞれ「何を確認するために使ったか」とセットで説明しなさい。

## 🔧 トラブルシューティング
| 症状 | 確認すること | 主な原因 |
|-----|------------|---------|
| Connection refused (80) | `systemctl is-active nginx`, `ss :80` | サービス停止/ポート違い |
| 502 Bad Gateway | nginx error.log, `ss :3000` | 裏のアプリ停止/転送先ポート誤り |
| DB error（アプリ応答） | `systemctl is-active postgresql`, 認証情報 | DB停止/パスワード不一致 |
| 設定変更が効かない | `nginx -t`, reload忘れ | 文法ミス/リロード未実行 |

## 📝 この章のまとめ
- トラブルは下の層（ホスト→サービス→ポート→権限→設定）から切り分ける
- `systemctl is-active` で複数サービスを一括確認できる
- 502は「窓口は生きるが裏が不通」、refusedは「窓口自体が不在」
- ログ（journalctl / error.log）が原因特定の決め手になる
- **いつ使う？** →あらゆる「動かない」報告。型に沿って淡々と切り分ける

---

# 第3章（コマ30）：振り返り・発表

## 🎯 この章のゴール
- これまで19コマで学んだ内容を体系的に整理できる
- 自分が「詰まったポイント」を言語化して共有できる
- 学んだコマンドを「いつ使うか」とセットで思い出せる
- 今後インフラを学び続けるための地図を持てる

## 📖 解説

### 19コマの旅を振り返る
コマ12から、私たちは「Linuxを深く知り、Dockerの裏側を理解する」旅をしてきました。最後に全体を1枚の地図にまとめます。

```
【分野1 Linux再入門】コマ12-14
  プロセス → サービス → ログ
  （動いているものを見る・管理する・記録を読む）
          ↓
【分野2 ネットワーク基礎】コマ15-19
  IP → 疎通 → ポート → SSH → パケット
  （住所を知る・繋がるか試す・どこで待つか・安全に入る・中身を覗く）
          ↓
【分野3 権限】コマ20-24
  rwx → chmod/chown → sudo → 特殊権限 → 演習
  （誰が何をできるか・変える・管理者・特別な権限・壊して直す）
          ↓
【分野4 Docker×Linux統合】コマ25-27
  namespace/cgroup → ネットワーク → 権限
  （コンテナの正体・繋がる仕組み・安全に動かす）
          ↓
【分野5 まとめ演習】コマ28-30
  構築 → トラブルシュート → 振り返り
  （作る・直す・まとめる）
```

### なぜこの順番だったか
- まず「動いているもの（プロセス）」を見る目を養い、
- それらが「どう繋がるか（ネットワーク）」を理解し、
- 「誰が操作してよいか（権限）」を学び、
- それら全部が詰まった「Docker」の正体を解き明かし、
- 最後に「自分で作って・直す」力に統合する。

すべての知識は繋がっています。Dockerのトラブルも、結局はプロセス・ネットワーク・権限の問題に分解できるのです。

### コマンド早見表（一生使える道具箱）
| 分野 | 主なコマンド | いつ使う |
|-----|------------|---------|
| プロセス | `ps aux`, `top`, `kill` | 何が動いているか調べる/止める |
| サービス | `systemctl`, `journalctl` | サービス管理/ログ確認 |
| ネットワーク | `ip a`, `ping`, `curl`, `ss` | IP確認/疎通/ポート確認 |
| SSH | `ssh`, `ssh-keygen` | リモート接続 |
| 権限 | `ls -l`, `chmod`, `chown`, `sudo` | 権限確認/変更/昇格 |
| Docker | `docker ps`, `docker network`, `--user` | コンテナ運用 |
| 診断 | `ss`, `journalctl`, `lsof`, `tcpdump` | トラブル切り分け |

## 💻 ハンズオン（発表ワーク）

### 手順1：自分の学習ログを振り返る
```bash
# これまでに打ったコマンドの履歴を振り返る
history | tail -50
# 出力例：
#  501  systemctl status nginx
#  502  ss -tuln | grep :80
#  ...

# よく使ったコマンドTOP10を集計してみる
history | awk '{print $2}' | sort | uniq -c | sort -rn | head -10
# 出力例：
#   45 sudo
#   38 ls
#   30 systemctl
#   25 curl
#   ...
```

**確認ポイント**：自分が実際によく使ったコマンドを振り返り、習得度を実感する

> 💡 この集計は分野2の `lsof -i :80` で見たような「集計→ランキング」の応用。`sort | uniq -c | sort -rn` はログ解析の超定番パターンです。

### 手順2：「詰まったポイント」をメモにまとめる
```bash
# 発表用のメモを作る
mkdir -p ~/lesson-review && cd ~/lesson-review
cat > my_review.md <<'EOF'
# インフラ技術 振り返りメモ

## 一番難しかったコマ
（例：コマ23の特殊権限。SUIDの「所有者の権限で動く」が最初わからなかった）

## 詰まったポイントと、どう乗り越えたか
1. 症状：
   原因：
   解決：

## 一番「なるほど！」と思った瞬間
（例：コマ25でコンテナのプロセスがホストから普通に見えたとき）

## これから自分で試したいこと
（例：クラウド(AWS等)の仮想サーバーにSSHで入ってみる）
EOF
echo "メモのテンプレートを作りました。編集してください："
cat my_review.md
```

**確認ポイント**：自分の言葉で学びと躓きを記録できることを確認する。`nano my_review.md` などで自由に編集

### 手順3：総合理解度チェック（5分野を1コマンドずつ）
```bash
# これまで学んだ各分野の「代表コマンド」を実行して総点検
echo "--- 分野1 プロセス(12) ---"; ps -p 1 -o comm=
echo "--- 分野1 サービス(13) ---"; systemctl is-active nginx 2>/dev/null || echo "stopped"
echo "--- 分野2 IP(15) ---"; hostname -I
echo "--- 分野2 疎通(16) ---"; ping -c1 127.0.0.1 >/dev/null && echo "ping OK"
echo "--- 分野2 ポート(17) ---"; ss -tuln | grep -c LISTEN | xargs echo "LISTEN数:"
echo "--- 分野3 権限(20) ---"; stat -c '%a %n' /bin/ls
echo "--- 分野3 sudo(22) ---"; sudo -n true 2>/dev/null && echo "sudo可"
echo "--- 分野4 Docker(25) ---"; docker --version 2>/dev/null || echo "docker未起動"
# 出力例：
# --- 分野1 プロセス(12) --- systemd
# --- 分野1 サービス(13) --- active
# --- 分野2 IP(15) --- 172.20.30.40
# ...
```

**確認ポイント**：各分野の代表コマンドがすべて意味を持って読めることを確認する

### 手順4：発表（3分プレゼン）
発表テンプレート（口頭・スライド不要）：
1. **一番詰まったコマと、その理由**（30秒）
2. **どう調べて・どう解決したか**（1分）— 使ったコマンドを必ず1つ挙げる
3. **学んでいちばん面白かったこと**（1分）
4. **次に挑戦したいこと**（30秒）

**確認ポイント**：他の人の「詰まりポイント」を聞き、自分と違う視点を1つ以上メモする

### 手順5：環境のお片付け（任意）
```bash
# 演習で作ったコンテナ・ファイルを掃除する
docker rm -f $(docker ps -aq) 2>/dev/null || echo "コンテナなし"
rm -rf ~/perm-test ~/chmod-test ~/special-test ~/broken-env
echo "片付け完了。お疲れさまでした！"
# 出力例：
# 片付け完了。お疲れさまでした！
```

**確認ポイント**：演習で散らかった環境を自分で片付けられることを確認する（後始末も実務スキル）

## ❓ 確認問題（総合）
1. （基本）「Webサイトに繋がらない」という報告を受けたとき、原因を切り分けるために最初に確認する3つのこと（コマンド名）を挙げなさい。
2. （応用）これまで学んだ知識を使って、「コンテナが起動しない」トラブルを切り分ける手順を、プロセス・ポート・ログの観点から説明しなさい。
3. （発展）この授業で学んだことを踏まえ、「クラウド上に自分のWebサービスを公開する」には、追加でどんな技術を学ぶ必要があるか、3つ挙げて理由を述べなさい。

## 🔧 トラブルシューティング（総まとめ表）
| 困ったとき | まず打つコマンド | 何がわかるか |
|-----------|---------------|------------|
| 何かが動いていない | `ps aux` / `systemctl status` | プロセス/サービスの生死 |
| 繋がらない | `ping` → `ss -tuln` → `curl` | 到達性/待受/応答を順に確認 |
| 権限エラー | `ls -l` / `id` | 権限と自分の所属 |
| 原因がわからない | `journalctl -xe` / ログファイル | エラーの詳細 |
| ポートが使えない | `sudo lsof -i :ポート` | 誰が使っているか |

## 📝 この章のまとめ（19コマの総括）
- インフラの基礎は **プロセス・ネットワーク・権限** の3本柱
- Dockerはそれらを組み合わせた仕組みであり、魔法ではない
- トラブルは「層で切り分け、ログで確認、最小権限で直す」
- ここで得た「調べる力・直す力」は、どんな技術にも応用できる

---

# 🧩 分野まとめ演習：48時間サバイバル（総合シナリオ）

最後に、全5分野を1つのストーリーで使い切る「卒業試験」シナリオです。声に出しながら、または手を動かしながら、各ステップで「どの分野の知識か」を意識してください。

### シナリオ：「朝、Webサイトが落ちている」
```bash
# 【0】まず事実を取る（分野5の作法）
curl -I http://localhost          # → 何が返る？ refused / 502 / 500 / 200 ?

# 【1】下の層から（分野2）
ping -c1 localhost                # ホストは生きてる？
ss -tuln | grep -E ':80|:3000|:5432'   # どのポートが死んでる？

# 【2】サービスの生死（分野1）
systemctl is-active nginx postgresql   # 止まってない？
journalctl -xeu nginx -n 10            # 何と言って失敗した？

# 【3】裏のアプリは？（分野1のプロセス）
ps aux | grep node | grep -v grep      # Node.jsは動いてる？

# 【4】権限は？（分野3）
ls -l /etc/nginx/sites-available/myapp # 設定ファイルは読める？所有者は？

# 【5】直したら最終確認（分野5）
curl http://localhost             # → App says: ... が返ればクリア
```

**卒業条件**：上のステップを「どの分野で学んだか」を全部言いながら実行し、`curl http://localhost` で正常応答を出せること。これができれば、あなたは「ターミナルの中で何が起きているか」を語れるエンジニアです。

---

# ✅ 分野5 総合確認問題
1. （基本）3層構成（Web/App/DB）のどこが落ちると `502` になり、どこが落ちると `Connection refused` になるか、それぞれ説明しなさい。
2. （応用）手動構築（コマ28）と Docker Compose を比べ、「再現性」「学習効果」「手間」の観点でそれぞれどちらが優れるか述べなさい。
3. （発展）この19コマで身につけた「調べる力・直す力」を、まだ学んでいない技術（例：Kubernetes）のトラブルに応用するとしたら、どんな順序で調査するか、これまでの「層で切り分け」の発想を使って説明しなさい。

# 🔧 全分野 横断トラブルシュート早見表
| 困ったとき | まず打つコマンド | 何がわかるか | 分野 |
|-----------|---------------|------------|------|
| 何かが動いていない | `ps aux` / `systemctl status` | プロセス/サービスの生死 | 1 |
| サービスが起動しない | `journalctl -xeu 名前` | 失敗理由 | 1 |
| 繋がらない | `ping` → `ss -tuln` → `curl` | 到達性/待受/応答 | 2 |
| ポートの犯人 | `sudo lsof -i :ポート` | プロセス名とPID | 2 |
| 別サーバーに入る | `ssh ユーザー@ホスト` | リモート操作 | 2 |
| 権限エラー | `ls -l` / `id` / `stat` | 権限と所属 | 3 |
| 権限を直す | `chmod` / `chown` / `sudo` | 権限変更・昇格 | 3 |
| コンテナの正体 | `docker inspect` / `docker exec` | 設定・中の状態 | 4 |
| コンテナを安全に | `--user` / `--cap-drop` | 非root化 | 4 |
| 3層が繋がらない | 各層を個別にcurl/psql | 犯人の層を特定 | 5 |

## 🔗 これから（次の一歩）
この授業はゴールではなくスタートです。次に進むなら：
- **クラウド**：AWS/GCPの仮想サーバーに、今日学んだSSH（分野2）で入ってみる
- **IaC**：構築作業（分野5）をコード化する（Terraform / Ansible）
- **監視**：サービスの状態（分野1）を自動で見張る（Prometheus / Grafana）
- **コンテナオーケストレーション**：大量のコンテナ（分野4）を束ねる（Kubernetes）

19コマ、おつかれさまでした。あなたはもう「ターミナルの中で何が起きているか」を語れるエンジニアです。
