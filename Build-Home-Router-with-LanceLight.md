
### LanceLightでホームルーターを作成する (Japanese)
ここでは`eno1`をWAN側、`eno2`に192.168.10.1を割り当てLAN側のインターフェースとして設定することが前提条件です。


#### Step1. Lanceの設定ファイルを作成する

##### `/etc/lance.yml`
```
default:
  allowAllIn: false
  allowAllOut: true
  allowAllFwd: false
  allowPing: true
  enableIPv6: false

ports:
  - port: 80
    proto: "tcp"
    allowInterface: "eno2"

  - port: 443
    proto: "tcp"
    allowInterface: "eno2"

  # SSH
  - port: 22
    proto: "tcp"
    # 設定時は不用意にアクセスできなくなることを防止するためコメントアウト
    # allowInterface: "eno2"

  # PostgreSQL
  - port: 5432
    proto: "tcp"
    allowInterface: "eno1"

  # AdGuard Home関係
  - port: 8080
    proto: "tcp"
    allowInterface: "eno2"

  - port: 53

  - port: 67
    allowInterface: "eno2"

router:
  configAsRouter: true
  privateNetwork: "192.168.10.0/24"
  wanInterface: "eno1"
  lanInterface: "eno2"
  forceDNS: "192.168.10.1"
```

#### Step2. 設定を適用する
`sudo llfctl apply`

#### Step3. DHCPとDNSサーバーを構築する
AdGuard Homeなどを使用しDHCPサーバーとDNSを建ててください。ここでは詳細な説明は省きますがAdGuard HomeのDHCP機能を使うと簡単です。