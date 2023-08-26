# 設定(japanese)

## `default`

#### `allowAllIn`
これは絶対にfalseに設定してください。trueにすると全ての着信接続が許可されます。

#### `allowAllOut`
trueに設定してください。falseにすると発信接続できなくなります。

#### `allowAllFwd`
フォワードをデフォルトで許可するかを定義します。Docker使用時などを除いてtrueにしないでください。

#### `allowPing`
pingを許可するかどうか

#### `enableIPv6`
 - ルーター広告など、IPv6の接続に必要な着信接続が許可されます。
 - 必要な場合にIPv6関係のルールを適用するようになります。

#### `enableLogging`
ログを有効にします。通報機能や統計機能を有効にする際に必要です。

## `ipset` (0.50以降のみ)
ipsetを定義します。

```
ipset:
  - name: "TRUSTED"
    ip:
      - 192.168.1.100
      - 10.0.0.3

# 変数としてルール内で使えます
ports:
  - port: 80
    allowIP: "$TRUSTED"
```

## `security`

#### `alwaysDenyIP` `alwaysDenyASN`
設定したIPアドレス、ASNからの全ての着信接続を破棄します
 
#### `alwaysDenyTor` (0.50以降のみ)
Torの出口ノードからの着信接続を全て破棄します

#### `cloudProtection` (0.50以降のみ)
Lance Networkを使用したアグレッシブな保護機能を有効化します。  
有効化してもサーバーからブロックされたIPなどの情報が送信されることはありませんが、正当なアクセスに影響が出る可能性も否定できません。  
以下の場合は有効にすることをおすすめします。

 - メールサーバーなど、攻撃者の標的となりやすいソフトを稼働させている場合
 - パブリックにアクセスされることの少ない個人用のサーバーをホストしている場合
 - DDoSやBotなどの標的になっているウェブサイトをホストしている場合など

```
  cloudProtection:
    # クラウドプロテクションを有効にする（自己責任で有効化してください）
    enableCloudProtection: true
    # パブリックプロキシのIPアドレスをブロックする
    blockPublicProxy: true
    # ボットネットなど攻撃に使用されたIPアドレスをブロックする
    blockAbuseIP: true
    # 防弾ホスティングのIPアドレスをブロックする
    blockBulletproofIP: true
```

## `ports`

### example
```
ipset:
  - name: "TRUSTED"
    ip:
      - 192.168.1.100
      - 10.0.0.3

ports:
  # Cloudflare経由での80ポートと443ポートへのアクセスを許可する。
  - port: 80
    allowIP: "cloudflare"

  - port: 443
    allowIP: "cloudflare"

  # 22ポートへの192.168.1.100、10.0.0.3、および日本国からのTCPでのアクセスを許可する
  - port: 22
    proto: "tcp"
    allowIP: "$TRUSTED"
    allowCountry: "jp"

  # 3000ポートへのeth0への着信かつクライアントが192.168.1.0/24なアクセスを許可する
  - port: 3000
    allowIP: "192.168.1.0/24"
    allowInterface: "eth1"
```

#### `port` `proto`
許可するポートとプロトコル

#### `allowIP`
許可するIPアドレス。`cloudflare`に設定するとCloudflareのIPのみ許可されます。

#### `allowCountry` (v0.50以降のみ)
接続を許可する国

#### `allowInterface`
接続を許可するインターフェイス

### 注意
`allow*`で複数の条件を同時に指定したときの挙動に注意してください。
 - `allowIP`と`allowCountry`を同時に定義した場合、どちらかに該当すればアクセスは許可されます。
 - `allowInterface`が設定されている場合、いかなる場合でも`allowInterface`を満たさなければアクセスは許可されません。

## `router`
Tips: 詳細な解説は[このページ](https://github.com/nexryai/lance-light/wiki/Build-Home-Router-with-LanceLight)で確認できます。

#### `configAsRouter`
ルーター機能を有効にします

#### `wanInterface`
ホストのWAN側として扱うインターフェイスを定義します

#### `privateNetworks` `lanInterfaces`
プライベートネットワークのCIDRとそのインターフェイスを設定します

#### `forceDNS`
LAN内のデバイスに指定したDNSの使用を強制します。  
Pi-HoleやAdGuard Homeの使用時に役立ちます。

#### `customRoutes`
許可するカスタムルートを定義します。  
LAN→WAN以外も許可したいとき（例えばVPNからLANへのアクセスを許可したい場合）などに使います。  
以下の例では`wg0`に接続された`10.0.10.0/24`のデバイスが`192.168.10.0/24`にアクセスすることを許可しています。

```
  customRoutes:
    - allowIP: "10.0.10.0/24"
      allowInterface: "wg1"
      allowDST: "192.168.10.0/24"
```

## `nat`
```
# wg0への10.0.0.0/24から10.0.0.1:53へのudpアクセスを192.168.1.100:53にDNATしたい場合
nat:
  - interface: "wg0"
    allowIP: "10.0.0.0/24"
    dstIP: "10.0.0.1"
    dstPort: "53"
    proto: "udp"
    natTo: "192.168.1.100:53"
```

#### `interface`
どのインターフェイスに着信したらNATするかを定義します

#### `allowIP`
許可するクライアントIPアドレス。全てのIPアドレスからのアクセスをNATしたい場合は`0.0.0.0/0`を設定します。（非推奨）

#### `dstIP`
宛先IPがどこに向いている場合にNATするかを定義します。  
通常はこのデバイスのローカルIP、VPS環境などの場合はグローバルIPになります。

#### `dstPort` `proto`
どのポートにどのプロトコルで来たらNATするかを定義します。

#### `natTo`
NAT先を`[IPアドレス]:[ポート]`の形で設定します。