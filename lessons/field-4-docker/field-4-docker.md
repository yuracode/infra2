# 分野4：Docker×Linux統合 — コンテナの正体・ネットワーク・権限

> 対応コマ：25〜27（3コマ分）
> フェーズ：Docker×Linux統合

---

## 🗺️ この分野の全体像

前半11コマで Docker を「使って」きました。この分野では、**そのDockerが裏で何をやっているのか**を、ここまで学んだLinuxの知識（プロセス・ネットワーク・権限）で解剖します。Dockerは魔法ではなく、Linuxの機能の組み合わせだと腑に落とすのがゴールです。

```
[ コンテナの正体 ] → [ ネットワーク ] → [ 権限とセキュリティ ]
  namespace/cgroup    bridge/host/none    コンテナ内root問題
  ＝隔離されたプロセス   ＝名前で繋がる仕組み  ＝最小権限の実践
      (25)                (26)               (27)
```

この分野は、これまでの3分野の“合流点”です。

- **分野1（プロセス）** → コンテナは「ただのプロセス」（コマ25）
- **分野2（ネットワーク）** → コンテナの名前解決＝コマ15のDNS（コマ26）
- **分野3（権限）** → コンテナ内rootの危険＝コマ22の最小権限（コマ27）

### この分野を終えると言えるようになること
- 「コンテナとVMの違い」をカーネルという言葉で説明できる
- 「Composeでサービス名だけで繋がった理由」を説明できる
- 「コンテナをrootで動かす危険」と、その回避策（`--user`）を説明できる

---

## 📚 用語ミニ辞典（この分野で出てくる言葉）

| 用語 | ひとことで | 詳しくは |
|------|-----------|---------|
| コンテナ | 隔離されたLinuxプロセス | コマ25 |
| namespace | プロセスから見える「世界」を分離する機能 | コマ25 |
| cgroup | CPU・メモリなど資源を制限する機能 | コマ25 |
| イメージ | コンテナの素になるファイル一式 | コマ25 |
| bridge/host/none | Dockerの3つのネットワークモード | コマ26 |
| カスタムネットワーク | 名前解決が効く自作ネットワーク | コマ26 |
| 内蔵DNS | コンテナ名→IPを解決するDocker内部の仕組み | コマ26 |
| --user | コンテナの実行ユーザーを指定するオプション | コマ27 |
| 最小権限の原則 | 必要最小限の権限しか与えない考え方 | コマ27 |
| capability | rootの特権を細かく分けたもの | コマ27 |

> 💡 **この分野の合言葉**：「コンテナ＝隔離されたプロセス」。この一言に、namespace（隔離）・プロセス（分野1）・権限（分野3）が全部詰まっています。

---

# 第1章（コマ25）：DockerとLinuxの関係

## 🎯 この章のゴール
- コンテナはVMとは違う、という点を説明できる
- namespace（名前空間）が「隔離」を実現していることを理解できる
- cgroup が「資源制限」を担っていることを理解できる
- ホスト側からコンテナのプロセスが見えることを実際に確認できる

## 📖 解説

### コンテナ ≠ 仮想マシン（VM）
これまでDockerでコンテナを動かしてきました。「コンテナ＝軽い仮想マシン」と思っているかもしれませんが、実は仕組みが大きく違います。

- **仮想マシン（VM）**：OSごと丸ごと仮想化する。ゲストOSのカーネルが別に動く。重い。
- **コンテナ**：**ホストのLinuxカーネルを共有** し、プロセスを隔離するだけ。軽い。

つまりコンテナの正体は「**特別に隔離された、ただのLinuxプロセス**」です。コンテナ専用のOSが動いているわけではありません。分野1で見た「PID」「プロセス」が、ここで一気に効いてきます。

```
【仮想マシン(VM)】              【コンテナ】
┌──────────────┐              ┌──────────────┐
│ アプリ        │              │ アプリ        │
│ ゲストOS(別Kernel)│          │ （OSは無い）  │
├──────────────┤              ├──────────────┤
│ ハイパーバイザ  │              │ Docker        │
│ ホストOS       │              │ ホストOS(Kernel共有) │
│ ハードウェア   │              │ ハードウェア   │
└──────────────┘              └──────────────┘
   重い・遅い起動                 軽い・一瞬で起動
```

### 隔離を実現する：namespace（名前空間）
**namespace** は、プロセスから見える「世界」を分離するLinuxカーネルの機能です。コンテナの中からは、自分のプロセスやネットワークしか見えません。これは namespace で「見える範囲」を区切っているからです。

主な namespace：
| namespace | 隔離するもの | 関連する分野 |
|-----------|-------------|------------|
| PID | プロセス番号（コンテナ内は自分がPID 1に見える） | 分野1 |
| NET | ネットワーク（独自のIP・ポート） | 分野2 |
| MNT | ファイルシステム（独自のルート） | — |
| UTS | ホスト名 | 分野2 |
| USER | ユーザーID | 分野3 |

### 資源を制限する：cgroup
**cgroup（control group）** は、プロセスが使える資源（CPU・メモリなど）を制限・管理するカーネルの機能です。「このコンテナはメモリ512MBまで」といった制限はcgroupが実現しています。

> 💡 **コラム：cgroup が無いと何が起きる？**
> 1つのコンテナがメモリを暴走して食い尽くすと、ホストや他のコンテナまで巻き込んで落ちます。cgroupは「1部屋の住人が建物全体の電気を使い切らないようにするブレーカー」のような存在。分野1の `top` で見た %MEM の上限を決めているのがこれです。

### まとめると
コンテナ = **namespace（隔離）** + **cgroup（資源制限）** + **イメージ（ファイル一式）** を組み合わせた、ホストカーネル上のプロセス。Dockerはこれらを使いやすくまとめてくれる道具なのです。

## 💻 ハンズオン

### 手順1：Dockerが動いているか確認
```bash
# Dockerのバージョンと状態を確認
docker --version
docker ps
# 出力例：
# Docker version 27.0.3, build ...
# CONTAINER ID   IMAGE   COMMAND   ...   (空でもOK)
```

**確認ポイント**：docker コマンドが動くことを確認する（前半11コマで導入済み）

### 手順2：テスト用コンテナを起動する
```bash
# nginx コンテナをバックグラウンドで起動
docker run -d --name lab25 nginx
# 出力例：
# （長いコンテナID）

docker ps
# 出力例：
# CONTAINER ID  IMAGE  COMMAND  ... NAMES
# abc123...     nginx  ...          lab25
```

**確認ポイント**：`lab25` という名前でコンテナが起動していることを確認する

### 手順3：コンテナ内から見たプロセス
```bash
# コンテナの中でプロセス一覧を見る
docker exec lab25 ps aux
# 出力例：
# USER  PID  ...  COMMAND
# root    1  ...  nginx: master process nginx -g daemon off;
# root   29  ...  nginx: worker process
```

> コンテナ内では nginx が **PID 1** に見える。これが PID namespace の効果。分野1で「PID 1 は systemd」と学んだが、コンテナの中では別世界なので nginx が 1 番になる。

**確認ポイント**：コンテナ内では nginx が PID 1 になっていることを確認する

### 手順4：ホスト側から同じプロセスを見る（正体を暴く）
```bash
# ホスト側で nginx プロセスを探す
ps aux | grep nginx | grep -v grep
# 出力例：
# root   45678 ... nginx: master process nginx -g daemon off;
# ...    45720 ... nginx: worker process
```

> 同じ nginx が、**ホスト側では PID 45678** のような普通のプロセスとして見える！コンテナ内のPID 1と中身は同じプロセス。

**確認ポイント**：コンテナ内では PID 1 だったプロセスが、ホストでは別の大きなPIDの「ただのプロセス」として見えることを確認する＝コンテナはVMでなくプロセスだと体感する

### 手順5：namespace を直接確認する
```bash
# コンテナのメインプロセスのPIDを取得
PID=$(docker inspect -f '{{.State.Pid}}' lab25)
echo "ホスト側のPID: $PID"
# 出力例：
# ホスト側のPID: 45678

# そのプロセスが属する namespace を見る
sudo ls -l /proc/$PID/ns
# 出力例：
# lrwxrwxrwx ... net -> 'net:[4026532XXX]'
# lrwxrwxrwx ... pid -> 'pid:[4026532YYY]'
# lrwxrwxrwx ... mnt -> 'mnt:[4026532ZZZ]'
```

**確認ポイント**：`net` `pid` `mnt` などの namespace が割り当てられていることを確認する

### 手順6：自分（ホスト）の namespace と比べる
```bash
# ホスト側シェルの namespace
sudo ls -l /proc/self/ns/pid
# 出力例：
# ... pid -> 'pid:[4026531836]'

# コンテナの pid namespace（手順5の番号）と見比べる
sudo ls -l /proc/$PID/ns/pid
# 出力例：
# ... pid -> 'pid:[4026532YYY]'   ← 番号が違う＝別の名前空間
```

**確認ポイント**：ホストとコンテナで namespace の番号（[...]の中）が異なる＝別世界に隔離されていることを確認する

### 手順7：困る→解決する（メモリ制限＝cgroupを体感）
```bash
# メモリを 20MB に制限してコンテナを起動
docker run -d --name lab25-limited --memory=20m nginx
# 出力例：（コンテナID）

# 設定された制限を確認
docker inspect -f '{{.HostConfig.Memory}}' lab25-limited
# 出力例：
# 20971520   ← 20MB（バイト）= cgroupによる制限

# cgroup の実際の値も確認できる
PID2=$(docker inspect -f '{{.State.Pid}}' lab25-limited)
cat /sys/fs/cgroup/$(cat /proc/$PID2/cgroup | grep -oP '(?<=::).*')/memory.max 2>/dev/null \
  || echo "（cgroup v2のパスは環境により異なる）"
# 出力例：
# 20971520
```

**確認ポイント**：`--memory=20m` がcgroupの制限値（20971520バイト）として設定されることを確認する

### 後片付け
```bash
docker rm -f lab25 lab25-limited
# 出力例：
# lab25
# lab25-limited
```

## ❓ 確認問題
1. （基本）コンテナと仮想マシン（VM）の最大の違いを「カーネル」という言葉を使って説明しなさい。
2. （応用）コンテナ内で `ps` を打つと nginx が PID 1 に見えるのに、ホストでは別の大きなPIDで見える。なぜか、namespace の名前を挙げて説明しなさい。
3. （発展）`--memory=20m` のような資源制限は、Linuxのどの機能で実現されているか。またこの機能が無いとどんな問題が起きるか説明しなさい。

## 🔧 トラブルシューティング
| 症状 | 原因 | 対処 |
|-----|------|------|
| `docker: command not found` | Docker未導入/未起動 | 前半教材を参照、`sudo service docker start` |
| `permission denied`（docker） | dockerグループ未所属 | `sudo usermod -aG docker $USER` 後に再ログイン |
| `/proc/$PID/ns` が見られない | 権限不足 | `sudo` を付ける |
| cgroupのパスが見つからない | cgroup v1/v2の差 | 環境による。`docker inspect` の値で確認すれば十分 |

## 📝 この章のまとめ
- コンテナ＝VMではなく「隔離されたLinuxプロセス」。カーネルはホストと共有
- namespace（名前空間）が「見える範囲」を隔離する（PID/NET/MNT等）
- cgroup が CPU・メモリなどの資源を制限する
- ホストからはコンテナのプロセスが「ただのプロセス」として見える
- **いつ使う？** →「コンテナが重い/メモリを食う」「コンテナの正体を説明する」とき

---

# 第2章（コマ26）：Dockerネットワーク詳細

## 🎯 この章のゴール
- bridge / host / none の3つのネットワークモードを説明できる
- カスタムネットワークを作成し、コンテナを接続できる
- 同じネットワーク内でコンテナ名による名前解決ができることを確認できる
- なぜ Compose ではサービス名で通信できたのかを理解できる

## 📖 解説

### コンテナはどうやって通信するのか
前半のComposeで、Node.jsから `mongo` や `redis` という名前でアクセスできました。なぜIPアドレスを指定しなくても繋がったのでしょう？答えはDockerの **ネットワーク機能** にあります。分野2・コマ15で学んだ「名前→IP の変換（DNS）」が、Dockerの中でも動いているのです。

### 3つのネットワークモード
Dockerには標準で3つのネットワークがあります。

| モード | 説明 | 使いどころ |
|-------|------|----------|
| **bridge** | 仮想スイッチで隔離された専用ネットワーク（デフォルト） | 通常のコンテナ |
| **host** | ホストのネットワークをそのまま使う（隔離なし） | 高速通信が必要な時 |
| **none** | ネットワーク無し（完全に孤立） | 外部通信させたくない時 |

### bridge ネットワークの仕組み
**bridge**（ブリッジ）はコンテナ用の「仮想的なLANスイッチ」です。Dockerは `docker0` という仮想ブリッジを作り、各コンテナに専用IP（例 172.17.0.x）を割り当てます。コンテナはこのブリッジを通じて互いに、また外部と通信します。

### デフォルトbridge vs カスタムbridge（最重要）
ここが重要ポイントです。
- **デフォルトのbridge**：コンテナ名での名前解決は **できない**（IPが必要）
- **自分で作ったカスタムbridge**：コンテナ名での名前解決が **できる**

Composeが自動で専用ネットワークを作るので、サービス名で通信できたのです。

### 名前解決の正体
カスタムネットワークでは、Dockerが内蔵DNSを動かしています。`mongo` という名前を、そのコンテナのIPに自動変換してくれる——これが「名前で繋がる」仕組みです。コマ15で学んだ「名前→IP」の変換（`/etc/hosts` やDNS）が、Docker内部でも動いているわけです。

> 💡 **コラム：-p とポートの関係（分野2の復習）**
> `docker run -p 8080:80` は「ホストの8080番に来た通信を、コンテナの80番へ転送する」という意味。分野2・コマ17で学んだポートの知識そのものです。`ss -tuln` でホスト側の8080がLISTENしているのを確認できます。

## 💻 ハンズオン

### 手順1：既存のネットワークを一覧する
```bash
# Dockerのネットワーク一覧
docker network ls
# 出力例：
# NETWORK ID   NAME     DRIVER  SCOPE
# abc...       bridge   bridge  local
# def...       host     host    local
# ghi...       none     null    local
```

**確認ポイント**：`bridge` `host` `none` の3つが標準で存在することを確認する

### 手順2：コンテナのIPを確認する（デフォルトbridge）
```bash
# 2つのコンテナを起動
docker run -d --name web1 nginx
docker run -d --name web2 nginx

# web1 のIPを確認
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web1
# 出力例：
# 172.17.0.2
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web2
# 出力例：
# 172.17.0.3
```

**確認ポイント**：各コンテナに 172.17.0.x のIPが割り当てられていることを確認する（分野2のプライベートIP！）

### 手順3：困る→解決する（デフォルトbridgeでは名前解決できない）
```bash
# web1 から web2 に「名前」でpingしてみる → 失敗する
docker exec web1 sh -c "apt-get update -qq && apt-get install -y -qq iputils-ping >/dev/null 2>&1; ping -c 2 web2"
# 出力例：
# ping: web2: Name or service not known

# IPアドレスなら通じる（手順2で確認したweb2のIP）
docker exec web1 ping -c 2 172.17.0.3
# 出力例：
# 64 bytes from 172.17.0.3: icmp_seq=1 ttl=64 time=0.1 ms
```

> **問題発覚**：デフォルトbridgeでは「名前」で繋がらず、IP直指定が必要。これは不便！コマ15で見た `Name or service not known` がここでも登場。

**確認ポイント**：デフォルトbridgeではコンテナ名でのpingが `Name or service not known` で失敗することを確認する

### 手順4：解決——カスタムネットワークを作る
```bash
# 専用のカスタムネットワークを作成
docker network create mynet
# 出力例：
# （ネットワークID）

docker network ls | grep mynet
# 出力例：
# jkl...   mynet   bridge   local
```

**確認ポイント**：`mynet` という bridge ネットワークが作られたことを確認する

### 手順5：カスタムネットワークなら名前で通じる
```bash
# mynet に接続して2つのコンテナを起動
docker run -d --name app1 --network mynet nginx
docker run -d --name app2 --network mynet nginx

# app1 から app2 へ「名前」でping → 成功する！
docker exec app1 sh -c "apt-get update -qq && apt-get install -y -qq iputils-ping >/dev/null 2>&1; ping -c 2 app2"
# 出力例：
# PING app2 (172.18.0.3) 56 bytes ...
# 64 bytes from app2.mynet (172.18.0.3): icmp_seq=1 ttl=64 time=0.08 ms
```

**確認ポイント**：カスタムネットワークでは `app2` という名前でpingが通ることを確認する＝Composeでサービス名が使えた理由

### 手順6：host ネットワークを試す
```bash
# host モードで起動（ホストのネットワークを直接使う）
docker run -d --name hostweb --network host nginx

# ホスト側の80番ポートを直接見ると nginx が居る
ss -tuln | grep :80
# 出力例：
# tcp LISTEN 0 511 0.0.0.0:80 0.0.0.0:*

# host モードはポート割当(-p)無しでホストのポートに直接出る
curl -I http://localhost
# 出力例：
# HTTP/1.1 200 OK
```

> host モードは隔離が無いぶん高速だが、ポート競合に注意（分野2・コマ17の `Address already in use`）。

**確認ポイント**：host モードでは `-p` 無しでもホストの80番でアクセスできることを確認する

### 手順7：none ネットワークを試す
```bash
# none モード（完全に孤立）で起動
docker run -d --name isolated --network none nginx

# 外部にアクセスできないことを確認
docker exec isolated sh -c "apt-get update 2>&1 | head -2"
# 出力例：
# Err:1 http://deb.debian.org/debian ...  Temporary failure resolving ...
#   （ネットワークが無いので名前解決も通信もできない）

# インターフェースを見ると lo しかない
docker exec isolated ip a 2>/dev/null || echo "loのみ（ネットワーク隔離）"
```

**確認ポイント**：none モードのコンテナは外部と一切通信できないことを確認する

### 後片付け
```bash
docker rm -f web1 web2 app1 app2 hostweb isolated
docker network rm mynet
# 出力例：
# （削除されたコンテナ名・ネットワーク名）
```

## ❓ 確認問題
1. （基本）Dockerの標準ネットワーク3種類（bridge / host / none）を、それぞれ一言で説明しなさい。
2. （応用）デフォルトの bridge ネットワークと、自分で作ったカスタムネットワークの最も重要な違いは何か。Composeと絡めて説明しなさい。
3. （発展）host ネットワークは高速だがデメリットもある。コマ17で学んだポートの知識を使って、どんな問題が起きうるか説明しなさい。

## 🔧 トラブルシューティング
| 症状 | 原因 | 対処 |
|-----|------|------|
| コンテナ名でpingできない | デフォルトbridgeを使用 | カスタムネットワークを作り `--network` で接続 |
| `network ... not found` | ネットワーク未作成 | `docker network create 名前` |
| host モードで起動失敗 | ポート競合 | `ss -tuln` で競合確認、既存サービスを停止 |
| ネットワークが削除できない | コンテナが接続中 | 先にコンテナを停止/削除してから `network rm` |

## 📝 この章のまとめ
- bridge（隔離・デフォルト）/ host（ホスト直結）/ none（孤立）の3モード
- デフォルトbridgeはコンテナ名で名前解決できない（IP必要）
- カスタムネットワークなら内蔵DNSで「コンテナ名→IP」が解決される
- Composeはこのカスタムネットワークを自動作成していた
- **いつ使う？** →「コンテナ同士が名前で繋がらない」「ポートをどう公開するか」のとき

---

# 第3章（コマ27）：コンテナの権限とプロセス

## 🎯 この章のゴール
- コンテナ内の root とホストの root の関係を説明できる
- `--user` オプションで実行ユーザーを変更できる
- コンテナを root で動かす危険性を理解できる
- 最小権限の原則（least privilege）をコンテナに適用できる

## 📖 解説

### コンテナの中の root は何者か
前章まで、コンテナ内では多くのプロセスが `root` で動いていました。ここで重要な疑問が生まれます。

**「コンテナ内の root は、ホストの root と同じなのか？」**

答えは「**デフォルトでは、ほぼ同じ危険性を持つ**」です。コマ25で学んだ通り、コンテナはホストカーネルを共有する「ただのプロセス」。コンテナ内root（UID 0）は、ホストでもUID 0として動いています。分野3・コマ22で学んだ「root（UID 0）は最強」が、コンテナの中でもそのまま当てはまるのです。もしコンテナから抜け出す（脱獄する）脆弱性があれば、ホストを乗っ取られる危険があります。

### なぜ root で動かすのは危険か
1. コンテナ内のアプリに脆弱性 → 攻撃者がroot権限を得る
2. ボリュームでマウントしたホストのファイルを、root権限で破壊できる
3. コンテナ脱出の脆弱性と組み合わさると、ホスト全体が危険

そのため「コンテナは可能な限り **非root（一般ユーザー）** で動かす」のがセキュリティの鉄則です。

### --user オプション
`docker run --user UID:GID` で、コンテナ内のプロセスを指定したユーザーで動かせます。
- `--user 1000:1000`：UID 1000 のユーザーで実行
- これにより、万一侵入されても被害をrootより小さく抑えられる

### 最小権限の原則
**最小権限の原則（Principle of Least Privilege）** とは「必要最小限の権限しか与えない」という考え方。分野3・コマ22で学んだ「普段はsudoを使わない（必要なときだけ昇格）」と全く同じ思想です。コンテナでも「rootが要らないなら非rootで動かす」のが基本です。

> 💡 **コラム：3分野が1つにつながる瞬間**
> この章は、分野1（プロセス・UID）・分野2（隔離されたネットワーク）・分野3（権限・root・最小権限）がすべて合流する地点です。「コンテナのセキュリティ」とは、結局これまで学んだLinuxの権限の話に過ぎない——そう実感できれば、この分野は理解できています。

## 💻 ハンズオン

### 手順1：コンテナ内のデフォルトユーザーを確認
```bash
# nginx コンテナを起動
docker run -d --name lab27 nginx

# コンテナ内のメインプロセスのユーザーを確認
docker exec lab27 whoami
# 出力例：
# root

docker exec lab27 id
# 出力例：
# uid=0(root) gid=0(root) groups=0(root)
```

**確認ポイント**：コンテナ内のデフォルトユーザーが `root`（UID 0）であることを確認する（分野3の `id` がそのまま使える）

### 手順2：ホスト側から見たコンテナrootのUID
```bash
# コンテナのメインプロセスのホスト側PIDを取得
PID=$(docker inspect -f '{{.State.Pid}}' lab27)

# そのプロセスをホスト側で見て、所有者(UID)を確認
ps -o user,uid,pid,comm -p $PID
# 出力例：
# USER  UID  PID    COMMAND
# root    0  45678  nginx
```

> コンテナ内root が、ホスト側でも **UID 0（root）** として動いている！

**確認ポイント**：コンテナのrootがホストでもUID 0であることを確認する＝コンテナrootはホストrootと同じ危険性を持つ

### 手順3：困る→解決する（rootコンテナがホストのファイルを破壊できる）
```bash
# 一般ユーザーが所有するフォルダを作る
mkdir -p ~/hostdata
echo "大事なデータ" > ~/hostdata/important.txt
ls -l ~/hostdata/important.txt
# 出力例：
# -rw-r--r-- 1 cyber cyber ... important.txt

# このフォルダをroot動作のコンテナにマウントして、中から書き換える
docker run --rm -v ~/hostdata:/data alpine sh -c "echo '改ざんされた' > /data/important.txt; chown 0:0 /data/important.txt"

# ホスト側で確認 → 中身が書き換わり、所有者がrootになっている！
ls -l ~/hostdata/important.txt
cat ~/hostdata/important.txt
# 出力例：
# -rw-r--r-- 1 root root ... important.txt
# 改ざんされた
```

> **危険性の実感**：rootで動くコンテナは、マウントしたホストのファイルを書き換え・所有者変更（分野3の `chown`！）までできてしまう。

**確認ポイント**：rootコンテナがホストのファイルを改ざんし、所有者をrootに変えられてしまうことを体験する

### 手順4：解決——非rootユーザーでコンテナを動かす
```bash
# 所有者を自分に戻しておく
sudo chown cyber:cyber ~/hostdata/important.txt
echo "大事なデータ" > ~/hostdata/important.txt

# --user で UID 1000 として実行し、同じことを試みる
docker run --rm --user 1000:1000 -v ~/hostdata:/data alpine sh -c "echo '攻撃' > /data/important.txt"
# 出力例：
# sh: can't create /data/important.txt: Permission denied
```

> 非rootユーザーでは、ホストファイル（所有者cyber=UID1000、書込権はrwのみ）への書き込みが制御される。被害を抑えられる。分野3の「所有者でなければ書けない」がコンテナでも効いている。

**確認ポイント**：`--user` で非rootにすると、ホストファイルへの不正な書き込みが防げることを確認する

### 手順5：コンテナ内ユーザーを確認・指定する
```bash
# --user 無し → root
docker run --rm alpine id
# 出力例：
# uid=0(root) gid=0(root) ...

# --user 1000:1000 を指定 → 非root
docker run --rm --user 1000:1000 alpine id
# 出力例：
# uid=1000 gid=1000
```

**確認ポイント**：`--user` の有無でコンテナ内のUIDが切り替わることを確認する

### 手順6：イメージ側で非rootユーザーを定義する（Dockerfile）
```bash
# 非rootで動くイメージを作ってみる
mkdir -p ~/secure-image && cd ~/secure-image
cat > Dockerfile <<'EOF'
FROM alpine
# appuser というユーザーを作成
RUN adduser -D -u 1001 appuser
# 以降このユーザーで動作
USER appuser
CMD ["id"]
EOF

# ビルドして実行
docker build -t secure-app .
docker run --rm secure-app
# 出力例：
# uid=1001(appuser) gid=1001(appuser) groups=1001(appuser)
```

**確認ポイント**：Dockerfileの `USER` 命令で、最初から非rootで動くイメージを作れることを確認する

### 手順7：root権限を削る（おまけ：capability）
```bash
# 危険な権限(capability)を全部削除して起動
docker run --rm --cap-drop ALL alpine sh -c "echo 'capabilityを削っても基本動作はOK'; id"
# 出力例：
# capabilityを削っても基本動作はOK
# uid=0(root) gid=0(root)
```

> `--cap-drop ALL` で、rootでも危険な特権操作をできなくする。最小権限の実践。「rootだけど特権は削る」という細かい権限調整ができる。

**確認ポイント**：`--cap-drop ALL` で特権を削っても通常動作は可能なことを確認する

### 後片付け
```bash
docker rm -f lab27
rm -rf ~/hostdata
# 出力例：（削除完了）
```

## ❓ 確認問題
1. （基本）コンテナ内のデフォルトユーザーは何か。それはホスト側のUIDで言うといくつか。
2. （応用）コンテナを root で動かすことの危険性を、ボリュームマウントを例に説明しなさい。
3. （発展）「最小権限の原則」をDockerコンテナに適用する具体的な方法を、`--user` と Dockerfile の `USER` 命令の両面から説明しなさい。

## 🔧 トラブルシューティング
| 症状 | 原因 | 対処 |
|-----|------|------|
| `--user`指定でアプリが書込失敗 | マウント先の権限不足 | ホスト側の所有者/権限をUIDに合わせる |
| コンテナがroot前提で動かない | イメージがroot想定 | Dockerfileで `USER` を定義し直す |
| ホストのファイルがrootに改ざん | rootコンテナでマウント | `--user` 指定、`:ro`（読取専用）マウント |
| `adduser` が無い | OSによりコマンド差 | alpineは`adduser`、debian系は`useradd` |

## 📝 この章のまとめ
- コンテナ内rootはホストでもUID 0＝同等の危険性を持つ
- rootコンテナはマウントしたホストファイルを破壊・改ざんできる
- `--user` やDockerfileの `USER` で非root実行＝被害を最小化
- 最小権限の原則：rootが不要なら使わない（`--cap-drop` も有効）
- **いつ使う？** →本番でコンテナを動かす設計をするとき（セキュリティ必須）

---

# 🧩 分野まとめ演習：Dockerは「Linuxの組み合わせ」だと証明する

この分野のゴールは「Dockerは魔法ではない」と腑に落とすこと。3章の知識を1本の観察ストーリーでつなぎます。

### ストーリー：1つのnginxコンテナを、3つの分野の目で観察する
```bash
# コンテナを1つ起動
docker run -d --name proof --network bridge -p 8080:80 nginx

# 【分野1の目】プロセスとして見る
PID=$(docker inspect -f '{{.State.Pid}}' proof)
echo "ホストでのPID: $PID"
ps -o pid,user,comm -p $PID          # ホストでは普通のプロセス
docker exec proof ps aux | head -3   # 中ではPID 1

# 【分野2の目】ネットワークとして見る
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' proof  # コンテナのIP
ss -tuln | grep :8080                # -p 8080:80 がホスト側ポートに反映

# 【分野3の目】権限として見る
docker exec proof id                 # 中のユーザー（root=UID 0）
ps -o uid,comm -p $PID               # ホストでもUID 0

# 後片付け
docker rm -f proof
```

**問いかけ**：上の観察から、次を自分の言葉で説明できますか？
1. コンテナが「VMではなくプロセス」だと示す証拠はどれか（分野1）
2. `-p 8080:80` がホストのどこに現れたか（分野2）
3. コンテナrootがなぜ危険か（分野3）

3つ全部に答えられたら、この分野は完全に理解できています。

---

# ✅ 分野4 総合確認問題
1. （基本）「コンテナ＝隔離されたプロセス」を支える2つのカーネル機能の名前を挙げ、それぞれ何を担当するか答えなさい。
2. （応用）Composeでサービス名だけで通信できた仕組みを、コマ15のDNSとコマ26のカスタムネットワークを結びつけて説明しなさい。
3. （発展）「コンテナのセキュリティは、結局Linuxの権限管理に帰着する」と言える理由を、コマ22（sudo/root）とコマ27（--user）を例に説明しなさい。

# 🔧 分野4 トラブルシュート早見表
| 困ったとき | まず打つコマンド | 何がわかるか |
|-----------|---------------|------------|
| コンテナの状態を知りたい | `docker ps`, `docker inspect 名前` | 起動状態・設定値 |
| コンテナ内を覗きたい | `docker exec 名前 ps aux / id` | 中のプロセス・ユーザー |
| ホスト側の正体を見たい | `ps -p $(docker inspect -f '{{.State.Pid}}' 名前)` | ただのプロセスである証拠 |
| 名前で繋がらない | `docker network create` + `--network` | カスタムネットで名前解決 |
| 公開ポートを確認 | `ss -tuln \| grep :ポート` | -p の反映先 |
| 安全に動かしたい | `--user UID:GID`, `--cap-drop ALL` | 非root化・特権削減 |

## 🔗 次の分野へ
Dockerの正体（プロセス・ネットワーク・権限の組み合わせ）を解剖しました。

最後の **分野5：まとめ演習**（コマ28〜30）では、ここまでの全知識を総動員します。今度は **Dockerを使わずに**、WSL上に Node.js + Nginx + PostgreSQL の3層環境を手で構築（コマ28）し、それを意図的に壊して診断・修復（コマ29）、最後に19コマ全体を振り返ります（コマ30）。「Dockerが裏でやってくれていたこと」を、自分の手で再現する集大成です。
