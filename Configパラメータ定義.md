<br>

configパラメータ定義時はconfigパラメータ名に加えて、5つのsectionのパラメータ定義する必要がある。 <br>
5つのセクションとその概要を以下に示す。<br>

| セッション名 | 区分 | 説明 |
| ------------- | ------------- | ------------- |
| Compute  | 必須 | コンピュートノードに関する設定 |
| Head| 必須 | ヘッドノードに関する設定 |
| NFS | 任意 | NFSに関する設定 |
| Zone | *必須 | Zoneに関する設定 |
| Monitor | 任意 | 通知機能に関する設定 |

<br>

**Compute section**

| パラメータ名 | 説明 |
| ------------- | ------------- |
| The number of compute nodes | クラスタ内のコンピュートノードの数 |
| The number of cores for compute node| コンピュートノードの core 数 |
| Size of memory for compute node | コンピュートノードの memory 数 |
| Disk type for compute node | コンピュートノードのディスクの種類 |
| Disk size for compute node | コンピュートノードのディスクのサイズ |
| Connection type between server and disk for compute node | コンピュートノードのディスク接続方法 |
| OS in compute node | コンピュートノードの OS |
| Compute switch | コンピュート switch の有無 |
<br>

**Head section**

| パラメータ名 | 説明 |
| ------------- | ------------- |
| The number of cores for head node | ヘッドノードの core 数 |
| Size of memory for head node | ヘッドノードの memory 数 |
| Disk type for head node | ヘッドノードのディスクの種類 |
| Disk size for head node | ヘッドノードのディスクのサイズ |
| Connection type between server and disk for head node | ヘッドノードのディスク接続方法 |
| OS in head node | ヘッドノードの OS |
<br>

**NFS section**

| パラメータ名 | 説明 |
| ------------- | ------------- |
| NFS | nfsの有無 |
| NFS in {zone} | ゾーンごとのnfsの有無（複数ゾーン選択時） |
| NFS type | ゾーン毎のnfsのtype |
| NFS size | ゾーン毎のnfsのsize |
<br>

**ZONE section**

| パラメータ名 | 説明 |
| ------------- | ------------- |
| ZONE | ゾーンの選択（単一ゾーン） |
| Zone_{i} | i番目のゾーンの選択（複数ゾーン必要時） |
| Zone in head node | ヘッドノードのゾーンの選択（複数ゾーン必要時） |
| The number of compute node in {zone} | Zone毎のコンピュートノードの数（複数ゾーン必要時） |
<br>

**Monitor section**

| パラメータ名 | 説明 |
| ------------- | ------------- |
| Monitor | 通知機能の有無 |
|  Monitor type | 通知方法 |
| access token or Incoming-webhook URL | 通知キーまたはURL |
| Monitor level | 通知レベル |
