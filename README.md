# 🇯🇵 インフラエンジニア完全ロードマップ — Infra_Way
## Zero to Job-Ready — Japan IT Market 2025–2026

> **対象**: IT未経験者〜インフラエンジニア転職希望者  
> **期間**: 12ヶ月（最短就職可能）  
> **目標年収**: 400万円〜1,200万円+  
> **取得推奨資格数**: 15+  
> **必須ハンズオンプロジェクト**: 11

---

# 📊 日本市場のリアル

## 年収データ (2025-2026)

| キャリア段階 | 年収レンジ | 備考 |
|---|---|---|
| 監視オペレーター / ヘルプデスク | ¥300〜400万 | 未経験スタート |
| インフラ運用保守 | ¥350〜500万 | 1-3年目 |
| インフラ構築エンジニア | ¥450〜650万 | 2-5年目 |
| クラウドエンジニア | ¥550〜800万 | 3-6年目 |
| クラウドアーキテクト / SRE | ¥700〜1,200万+ | 5年目〜 |
| フリーランス / スペシャリスト | ¥800〜1,500万+ | 専門特化 |

**年代別平均年収** (厚生労働省 job tag / 各転職サイト集計):

| 年代 | 平均年収 |
|---|---|
| 20-24歳 | ¥377万 |
| 25-29歳 | ¥514万 |
| 30-34歳 | ¥647万 |
| 35-39歳 | ¥730万 |
| 40-44歳 | ¥752万 |
| 45-49歳 | ¥759万 |

## 市場トレンド 2025-2026

- **クラウド需要**: AWS主体だがAzure需要急増中 (金融・大手企業)
- **マルチクラウド人材**: AWS + Azure 両方できる人材は単価30〜50%アップ
- **ゼロトラスト**: 2026年最重要セキュリティトレンド
- **IaC必須化**: Terraform + Ansible できないと案件選択肢激減
- **Kubernetes標準化**: EKS / AKS 運用スキルはもはやオプションではない
- **リモート案件増加**: 地方在住でも東京の高単価案件に応募可能
- **SESerから自社開発へ**: 2-3年の実務経験後にキャリアアップが王道

---

# 🗺️ 12-PHASE ROADMAP

---

## 🔰 PHASE 1 — IT & OS Foundations
**期間**: Month 1-2 | **優先度**: ENTRY GATE  
**対象資格**: ITパスポート → 基本情報技術者試験  
**市場メモ**: 非IT出身者は必ず取得。企業が「地図を持っている人」と評価する

### Computer & OS Fundamentals
- CPU / RAM / Disk の仕組み・容量計算
- Kernel vs User space の概念
- Process vs Thread の違い
- Windows Server / Linux / macOS の用途
- ファイルシステム構造 (NTFS, ext4, xfs)
- サーバーハードウェア: CPU・RAM・RAID・iDRAC / iLO

```bash
top
ps aux
free -h
df -h
lscpu
```

### Networking Core (最重要 — 面接頻出)
- OSI 7層モデル ← 必ず暗記、ホワイトボード説明できるまで
- TCP/IP プロトコルスタック
- IP Address / Subnet / CIDR 計算
- DNS / DHCP / NAT / PAT の仕組み
- ルーティング (スタティック・ダイナミック)
- スイッチング / VLAN / STP
- TCP vs UDP の使い分け

```bash
ip a
ping google.com
traceroute google.com
nslookup google.com
netstat -an
tcpdump -i eth0
```

### Web Server 基礎
- Apache / Nginx の役割と違い
- IIS (Windows環境)
- SSL / TLS の基本概念
- リバースプロキシの概念

### 資格ターゲット
- ✅ ITパスポート (随時CBT受験可)
- ✅ 基本情報技術者試験 (IPA国家資格)

---

## 🐧 PHASE 2 — Linux Server Mastery
**期間**: Month 1-3 | **優先度**: MUST HAVE  
**対象資格**: LinuC Level 1 → LPIC-1  
**市場メモ**: 2026年もクラウド上のOSはほぼLinux。ここが弱いと障害対応できない

### Linux File System & Structure
- /etc → 設定ファイル群
- /var/log → ログファイル
- /home → ユーザディレクトリ
- /proc /sys → カーネル情報
- ファイルシステム mount / umount
- LVM (Logical Volume Manager)
- fstab 自動マウント設定

```bash
mount
lsblk
fdisk -l
lvdisplay
```

### User, Permission & Security (面接頻出)
- chmod / chown / chgrp の完全理解 (rwx, 755, 644 など)
- SUID / SGID / Sticky bit
- sudo / sudoers 設定
- SSH鍵認証の設定 (面接必須 — 「やってました」と言えるまで)
- UFW / firewalld 基本設定
- SELinux / AppArmor 概念

```bash
chmod 755 script.sh
chown user:group file
ssh-keygen -t ed25519
ufw allow 22/tcp
```

### Services & Process Management
- systemd / systemctl 完全習得 (start/stop/enable/disable/status)
- journalctl でのログ分析
- cron / crontab 定期実行
- ネットワーク設定 (NetworkManager / nmcli)
- パッケージ管理 (apt / yum / dnf / zypper)

```bash
systemctl start nginx
systemctl enable nginx
systemctl status sshd
journalctl -u nginx -f
crontab -e
```

### Web Servers (実務直結)
- Nginx インストール・設定・バーチャルホスト
- Apache 設定 (.htaccess, mod_rewrite)
- SSL/TLS証明書設定 (Let's Encrypt / certbot)
- リバースプロキシ設定
- ログ解析とパフォーマンスチューニング

### 資格ターゲット
- ✅ LinuC Level 1 (日本市場特化・推奨)
- ✅ LPIC-1 (グローバル向け・併用可)

---

## 🏢 PHASE 3 — Windows Server & Active Directory
**期間**: Month 2-4 | **優先度**: ENTERPRISE必須  
**対象資格**: MCP / AZ-800  
**市場メモ**: 大手企業・金融・公共系は必ずAD環境。スキップ不可

### Windows Server Administration
- Windows Server 2019/2022 インストール・構成
- 役割と機能 (Roles & Features) 管理
- RDP管理・多重接続設定
- ファイルサーバー・DFS設定
- WMI / PowerShell 管理 (重要)
- イベントビューアーでの障害調査

```powershell
Get-Service | Where-Object {$_.Status -eq 'Running'}
Test-NetConnection -ComputerName server -Port 443
Get-EventLog -LogName System -Newest 50
```

### Active Directory (AD DS)
- ドメイン / ドメインコントローラー 構築
- OU (組織単位) 設計
- ユーザー・グループ管理
- GPO (グループポリシー) 設計・適用
- DNS / DHCP 役割 (ADと連携)
- Active Directory 複製とサイト設計
- LDAP の基本概念
- Entra ID (旧Azure AD) とのハイブリッド構成

### Group Policy 実務例
- パスワードポリシー (長さ・複雑さ・有効期限)
- USBデバイス制御
- ソフトウェア配布
- デスクトップ・スクリーンセーバー設定
- 監査ポリシー設定
- ログオンスクリプト

---

## 🌐 PHASE 4 — Networking Deep Dive
**期間**: Month 3-5 | **優先度**: HIGH DEMAND 🔥  
**対象資格**: CCNA (必須資格)  
**市場メモ**: 2026年もCCNAは面接の基準。取得済みで一歩差がつく

### Network Devices & Architecture
- Router / Switch / Firewall / L4 Load Balancer / L7 Load Balancer
- Cisco IOS 基本コマンド習得
- OSPF / EIGRP / BGP ルーティングプロトコル (シングルエリアOSPFまで必須)
- VLAN / Trunk / Inter-VLAN routing
- STP (Spanning Tree Protocol) 障害対応
- EtherChannel (LACP) 冗長化
- VRRP / HSRP / ゲートウェイ冗長化
- QoS の基本概念
- ネットワーク設計: 3層階層モデル (Core / Distribution / Access)

```bash
show ip route
show interfaces
show vlan brief
show spanning-tree
debug ip ospf events
```

### Firewall & Security
- ファイアウォールルール設計 (許可・拒否・ログ)
- NAT / PAT 設定
- ポートフォワーディング
- DMZ 設計 (3-legged firewall)
- Site-to-Site VPN (IPsec)
- SSL-VPN / リモートアクセスVPN
- ゼロトラスト概念 ← 2025-26年最重要トレンド

### 資格ターゲット
- ✅ CCNA (Cisco Certified Network Associate)
- 📌 実機 or Packet Tracer / GNS3 / EVE-NG で必ずハンズオン

---

## 🗄️ PHASE 5 — Storage, Backup & DR
**期間**: Month 3-5 | **優先度**: INTERVIEW頻出  
**市場メモ**: 障害対応・RTO/RPO設計は上流工程で必須。必ず暗記

### Storage Types
- DAS / NAS / SAN の違いと用途
- iSCSI / Fibre Channel の概念
- NFS / CIFS/SMB プロトコル
- SSD: SATA vs NVMe の性能差
- ストレージ容量計画 (Capacity Planning)
- オブジェクトストレージ (S3互換・MinIO)

### RAID (面接最頻出)
- RAID 0: ストライピング (性能↑ 冗長性✗)
- RAID 1: ミラーリング (冗長性◎)
- RAID 5: パリティ分散 (3本以上・バランス型)
- RAID 6: パリティ2重 (2本同時障害耐性)
- RAID 10: RAID1+0 (性能+冗長性・高コスト)
- ホットスペア の概念
- ソフトウェアRAID (mdadm) vs ハードウェアRAID

### Backup Strategy & DR
- フルバックアップ / 増分 / 差分の違い
- 3-2-1 バックアップルール (3重保管・2種類メディア・1つはオフサイト)
- RTO (目標復旧時間) の設計 — 例: RTO=2時間
- RPO (目標復旧時点) の設計 — 例: RPO=30分
- フェイルオーバー / フェイルバック
- DR訓練 (テスト復旧) の重要性
- クラウドバックアップ (AWS Backup, Azure Backup)

---

## ☁️ PHASE 6 — Cloud Computing (最重要)
**期間**: Month 4-7 | **優先度**: 🔥 最重要・市場需要No.1  
**対象資格**: AWS SAA → Azure AZ-104 → GCP  
**市場メモ**: AWSだけでなくAzureも需要急増。マルチクラウドは高単価案件直結

### AWS Core (最優先)
- EC2: インスタンスタイプ (t3/m5/c5/r5)・AMI・Auto Scaling・User Data
- VPC: サブネット設計・ルートテーブル・IGW・NAT GW・VPC Peering・Transit Gateway
- S3: バケットポリシー・ライフサイクル・レプリケーション・バージョニング・暗号化
- RDS: Multi-AZ・Read Replica・バックアップ・スナップショット
- IAM: ロール・ポリシー・最小権限の原則・IAM Identity Center
- CloudWatch: メトリクス・アラーム・ログ・ダッシュボード
- ALB / NLB: ターゲットグループ・ヘルスチェック・スティッキーセッション
- Route 53: DNS設定・ヘルスチェック・ルーティングポリシー
- CloudFormation / CDK (IaC基礎)
- Systems Manager: Session Manager, Parameter Store

### Azure (企業需要急増 🔥)
- Azure Virtual Machines & Scale Sets
- Azure Virtual Network (VNet / Peering / NSG)
- Azure Active Directory → Entra ID (ADと連携必須)
- Azure Storage (Blob / File / Queue / Disk)
- Azure Monitor / Log Analytics
- Azure Kubernetes Service (AKS)
- Azure DevOps 基礎 (Repos / Pipelines)
- Azure Backup / Site Recovery

### GCP (差別化スキル)
- GCE (Compute Engine)
- GKE (Google Kubernetes Engine)
- Cloud Storage
- VPC / Cloud Load Balancing

### Cloud Security (必須)
- IAM最小権限・MFA必須設定
- VPC セキュリティグループ / NACL (SGはステートフル、NACLはステートレス)
- 暗号化 (保存時・転送時) — KMS / CloudHSM
- CloudTrail / Azure Monitor 監査ログ
- コスト最適化 (RI / Savings Plans / 不要リソース削除 / Spot Instance)
- ゼロトラストアーキテクチャ設計
- Landing Zone / マルチアカウント設計 (AWS Organizations / Azure Management Groups)

### 資格ターゲット
- ✅ AWS Cloud Practitioner (入門・まず取る)
- ✅ AWS Solutions Architect – Associate (SAA-C03) ← メイン
- ✅ Azure Administrator (AZ-104) ← 差別化
- 📌 GCP Associate Cloud Engineer (任意・プラスα)

---

## 🐳 PHASE 7 — Virtualization & Containers
**期間**: Month 5-7 | **優先度**: MODERN INFRA必須  
**市場メモ**: DockerとK8s基礎はもはや標準スキル。できないと案件選択肢が狭まる

### VMware (オンプレ企業標準)
- ESXi インストール・設定
- vCenter 管理コンソール操作
- VM作成・スナップショット・クローン・テンプレート
- vMotion (無停止マイグレーション)
- 分散スイッチ (dvSwitch)
- HA / DRS / クラスタ設定
- vSphere バックアップ (Veeam / Commvault 等)
- リソースプール / リソース割り当て

### Docker (コンテナ基礎)
- Image / Container / Registry の概念
- Dockerfile 作成・最適化 (マルチステージビルド)
- docker-compose でのマルチコンテナ構成
- ネットワーク (bridge / host / overlay / macvlan)
- ボリューム管理・データ永続化 (bind mount / volume)
- Docker Hub / ECR / ACR の使い方
- Docker Compose での開発環境統一

```bash
docker build -t myapp:v1 .
docker-compose up -d
docker logs container_name -f
docker exec -it container bash
docker system prune -a
```

### Kubernetes (K8s基礎 — 最低限ここまで)
- Cluster / Node / Pod / Deployment / Service / Namespace
- kubectl 基本コマンド完全習得 (get / describe / logs / exec / apply / delete)
- ConfigMap / Secret 管理
- Ingress 設定 (NGINX Ingress Controller)
- AWS EKS / Azure AKS での運用
- Helm チャート基礎 (chart構造・values.yaml)
- Horizontal Pod Autoscaler (HPA)
- RBAC 基本

```bash
kubectl get pods -A
kubectl describe pod <name>
kubectl apply -f deployment.yaml
kubectl logs pod_name -f
kubectl exec -it pod_name -- bash
```

---

## 🔐 PHASE 8 — Security & Zero Trust
**期間**: Month 5-8 | **優先度**: 需要急拡大 🔥  
**対象資格**: 情報セキュリティマネジメント → SC-900  
**市場メモ**: 2025-26年はゼロトラスト・サイバー攻撃対応できる人材が最高評価

### Network & Infrastructure Security
- ファイアウォール設計・ルール管理
- IDS / IPS の概念と設定 (Snort / Suricata)
- WAF (Web Application Firewall) — AWS WAF / Azure WAF
- DDoS対策 (AWS Shield / Azure DDoS Protection)
- VPN設計 (Site-to-Site / SSL / WireGuard)
- DMZ設計・セキュリティゾーン分離

### Zero Trust Architecture (2026年最重要)
- ゼロトラストの原則 (Never trust, always verify)
- ID管理・MFA・条件付きアクセス
- マイクロセグメンテーション
- SIEM (Security Information and Event Management) — Splunk / Sentinel
- Azure AD Conditional Access
- AWS IAM Identity Center
- 特権アクセス管理 (PAM) — CyberArk / BeyondTrust

### Threat Awareness (面接対策)
- DDoS / Brute Force / SQL Injection / XSS
- ランサムウェア対策・バックアップ設計 (WannaCry事例等)
- フィッシング対策 (DMARC / SPF / DKIM)
- 脆弱性管理・パッチ適用プロセス (WSUS / Systems Manager Patch Manager)
- インシデントレスポンス手順 (NIST SP 800-61)
- 情報管理: 機密性・完全性・可用性 (CIA triad)

```bash
fail2ban-client status
ufw status verbose
iptables -L -n -v
auditctl -l
```

### 資格ターゲット
- ✅ 情報セキュリティマネジメント試験 (IPA国家資格)
- ✅ ITIL Foundation (ITサービス管理・上流工程必須)
- 📌 SC-900 Microsoft Security Fundamentals (任意)
- 📌 CompTIA Security+ (グローバル向け)

---

## 🤖 PHASE 9 — IaC & DevOps / Automation
**期間**: Month 6-9 | **優先度**: 高単価案件直結 💰  
**対象資格**: Terraform Associate → AWS DevOps Engineer  
**市場メモ**: Terraform+Ansibleで構成管理できる人材は単価が大幅UP

### Infrastructure as Code (IaC) — 最重要スキル
- Terraform: HCL構文・Provider・State管理・remote state
- Terraform: init / plan / apply / destroy ワークフロー
- Terraform: モジュール設計・再利用・Terraform Registry
- Terraform: Workspace / 変数管理
- AWS CloudFormation: テンプレート設計・YAML記法
- Azure ARM Templates / Bicep
- Terraform Cloud / Atlantis でのチーム運用
- Terragrunt (複数環境管理の実践的手法)

```bash
terraform init && terraform plan
terraform apply -auto-approve
terraform state list
terraform import aws_instance.web i-1234567890abcdef0
```

### Configuration Management
- Ansible: Playbook / Inventory / Role 設計
- Ansible: 冪等性 (Idempotency) の概念 — 同じPlaybookを何度実行しても同じ結果
- Ansible: 大量サーバーへの一括設定 (アドホックコマンドも含む)
- Ansible Vault: 機密情報の暗号化管理
- Ansible Tower / AWX (GUI管理)
- Chef / Puppet の概念 (知識レベルでOK)

```bash
ansible -i inventory all -m ping
ansible-playbook -i inventory site.yml
ansible-vault encrypt secrets.yml
ansible-vault decrypt secrets.yml
```

### Scripting & Automation
- **Bash**: 実務スクリプト (バックアップ・監視・レポート・ログローテーション)
- **Python**: boto3 (AWS SDK) でのインフラ自動化、Boto3 リソース/クライアント操作
- **PowerShell**: Windows / Azure 管理スクリプト
- **Git / GitHub**: バージョン管理 (ブランチ戦略: GitFlow / GitHub Flow)
- **CI/CD**: GitHub Actions / Jenkins パイプライン構築 (Build → Test → Deploy)

```bash
#!/bin/bash
df -h | mail -s 'Disk Report' admin@example.co.jp

# Python boto3
python3 -c "import boto3; ec2=boto3.client('ec2')"
```

### 資格ターゲット
- ✅ HashiCorp Terraform Associate (IaC実力証明)
- ✅ AWS DevOps Engineer – Professional (キャリアアップ向け)

---

## 📊 PHASE 10 — Monitoring, DB & Observability
**期間**: Month 6-8 | **優先度**: 運用業務の核心  
**市場メモ**: 障害検知・原因特定・報告書作成がインフラ運用の日常業務

### Monitoring Stack
- Prometheus: メトリクス収集・AlertManager・ServiceMonitor
- Grafana: ダッシュボード構築・可視化・アラート
- CloudWatch: AWS環境のメトリクス・ログ・アラーム・Synthetics
- Azure Monitor / Log Analytics / Application Insights
- Zabbix: オンプレ環境での監視 (日本企業に多い)
- Datadog / New Relic (SaaS型監視) — APM / 分散トレーシング

### Log Management
- ELK Stack (Elasticsearch + Logstash + Kibana) — 全文検索・可視化
- Fluentd / Fluent Bit でのログ集約
- CloudWatch Logs Insights でのクエリ (SQL-like)
- /var/log/* の重要ログ一覧を暗記 (messages / secure / httpd/nginx error)
- ログローテーション設定 (logrotate)
- 構造化ログの概念 (JSON logging)

```bash
tail -f /var/log/nginx/error.log
journalctl -u nginx --since '1 hour ago'
grep -i 'ERROR' /var/log/app/*.log | wc -l
```

### Database Basics (インフラ必須知識)
- MySQL / PostgreSQL インストール・基本設定 (my.cnf / postgresql.conf)
- バックアップ (mysqldump / pg_dump / XtraBackup)
- レプリケーション設定 (Master-Slave / フェイルオーバー)
- インデックス・スロークエリ・EXPLAIN の概念
- RDS / Aurora / Azure Database マネージドサービス
- インメモリDB: Redis / ElastiCache の基礎

```bash
mysqldump -u root -p db_name > backup.sql
pg_dump dbname | gzip > backup.sql.gz
mysql -u root -p -e "SHOW PROCESSLIST;"
```

### Incident Response Flow (現場で即必要)
1. アラート受信・初動確認 (5分以内) — 影響範囲の一次切り分け
2. 影響範囲の特定・エスカレーション判断 — P1/P2/P3 優先度
3. 原因調査 (ログ・メトリクス・変更履歴・担当者ヒアリング)
4. 一時対処 (切り戻し / フェイルオーバー / スケールアウト) → 恒久対処
5. 再発防止策 + 障害報告書 (5W1H / 時系列 / 再発防止策) 作成

---

## 🏗️ PHASE 11 — Hands-On Portfolio Projects
**期間**: Month 7-10 | **優先度**: 最重要 — 実務経験代替  
**市場メモ**: 資格より「構築経験」が評価される。ポートフォリオが面接の武器になる

### 必須プロジェクト (全部やること)

| # | プロジェクト | 学べるスキル |
|---|---|---|
| 1 | 🖥️ Linux サーバー構築 + SSH鍵認証 + UFWハードニング | Linux基礎・セキュリティ |
| 2 | 🌍 Nginx + SSL (Let's Encrypt) Webサーバー構築 | Webサーバー・TLS |
| 3 | ☁️ AWS: VPC + EC2 + RDS + S3 + IAM + ALB 構成 | AWSフルスタック |
| 4 | 🐳 Docker + docker-compose でのアプリデプロイ (WordPress + MySQL) | コンテナ基礎 |
| 5 | 📊 Prometheus + Grafana 監視ダッシュボード (Node Exporter) | 監視・可視化 |
| 6 | 🤖 Terraform でAWS構成をコード化 (モジュール分割) | IaC |
| 7 | 🔄 Ansible で複数サーバーへの設定自動化 | 構成管理 |
| 8 | 💾 Bash/Python バックアップ自動化スクリプト | スクリプティング |
| 9 | 🔵 Azure: VNet + VM + AD構成 (Azure移行シナリオ) | Azure・ハイブリッド |
| 10 | ⚓ EKS / AKS へのアプリデプロイ (Hello World + Ingress) | Kubernetes |
| 11 | 🔐 GitHub Actions CI/CD パイプライン構築 (Terraform plan → apply) | CI/CD・自動化 |

### 発展プロジェクト (差別化)
- Zero Trust: Azure AD Conditional Access + 多要素認証設定
- ELK Stack での集中ログ管理
- Vault (HashiCorp) でのシークレット管理
- Istio / Linkerd サービスメッシュ 基礎
- 全構成を設計書としてドキュメント化 (構成図付き)

### Portfolio 公開方法
- **GitHub**: 各プロジェクトに README (日本語+英語) / コメント付きコード
- **Zenn / Qiita**: 構築手順の技術ブログ記事を3本以上公開
- **Portfolio PDF**: 日本語でまとめた職務経歴書形式 (A4 2-3ページ)
- **構成図**: draw.io / Mermaid / Lucidchart で可視化
- **デモ動画**: 構築した環境の動作デモ (任意)

---

## 🇯🇵 PHASE 12 — Japan Job Market Strategy
**期間**: Month 10-12 | **優先度**: JOB CRACKING  
**市場メモ**: 技術力と同じくらい「働き方・文化への適応」が評価される

### 日本IT市場の現実
- **SES企業**: 未経験者の現実的な入口。2-3年で実務経験を積む
- **大手SIer / 自社開発**: SESで経験後、転職するのが王道パターン
- **リモート案件**: 地方在住でも東京の高単価案件にエントリー可能
- **オンプレ需要**: 金融・公共系は根強く残る (Windows AD / メインフレーム知識はニッチ需要)
- **年収の二極化**: 運用保守(+IaC) = ¥500万〜800万 vs SRE/クラウド設計 = ¥800万〜1,500万

### 転職活動 必須準備
- **職務経歴書**: 資格一覧 + 構築経験 + 担当業務を具体的に数字で (例: 「100台のサーバーをTerraformでコード化」)
- **GitHubリンク**: ポートフォリオのURLを履歴書冒頭に記載
- **志望動機**: 「自分が何をしたいか」ではなく「会社にどう貢献できるか」を軸に
- **技術ブログ**: Zenn / Qiita 記事が面接での技術力証明になる
- **転職サイト**:
  - [Green](https://green.jp/) — IT特化・スカウト型
  - [Findy](https://findy-code.io/) — 年収交渉に強い
  - [Wantedly](https://www.wantedly.com/) — スタートアップ・自社開発
  - [レバテックキャリア](https://career.levtech.jp/) — インフラ案件豊富
  - [マイナビIT](https://mynavi-agent.jp/it/) — SES/大手SIer
  - [ユニゾンキャリア](https://www.unisoncareer.com/) — IT特化エージェント
  - [BizReach](https://www.bizreach.jp/) — ハイクラス向け

### 面接 頻出技術質問
1. OSI7層モデルを説明してください (ホワイトボード or 画面共有)
2. RAID5とRAID10の違いと使い分けは？
3. LinuxでWebサーバーが502エラーを返す。調査手順は？
4. AWSのVPCとは何か？サブネット設計の考え方は？
5. ファイアウォールのセキュリティグループとNACLの違いは？
6. 障害対応で意識していることは何ですか？
7. RTO・RPOの設計経験を教えてください
8. ゼロトラストとは何か、なぜ重要か？
9. TerraformのState管理について説明してください
10. Dockerと仮想化の違いは？
11. KubernetesのPodとDeploymentの違いは？
12. これまでに起きた最悪のインシデントとその対処法は？

### 日本語 IT技術用語 (面接で必須)

| 日本語 | 英語 | 使用シーン |
|---|---|---|
| 障害 (しょうがい) | System failure / Incident | 障害報告・障害対応 |
| 運用保守 (うんようほしゅ) | Operations & Maintenance | 職種・業務範囲 |
| 設計構築 (せっけいこうちく) | Design & Build | 案件フェーズ |
| 要件定義 (ようけんていぎ) | Requirements definition | 上流工程 |
| 切り戻し (きりもどし) | Rollback | 障害対応手順 |
| 冗長化 (じょうちょうか) | Redundancy | 可用性設計 |
| 負荷分散 (ふかぶんさん) | Load balancing | 性能設計 |
| 縮退運転 (しゅくたいうんてん) | Degraded mode | 障害時の運用 |
| 初動対応 (しょどうたいおう) | Initial response | インシデント対応 |
| エスカレーション | Escalation | 報告・連絡・相談 |

### JLPT と業務レベル

| レベル | 業務範囲 | 評価 |
|---|---|---|
| N4以下 | チケット読解も困難 | エンジニアとしての業務はほぼ不可 |
| N3 | 障害チケット・手順書を読む | 最低ライン (SES/監視運用) |
| N2 | 会議参加・報告書作成・メール作成 | 転職市場の標準 (最も多い) |
| N1 | 設計説明・顧客折衝・上流工程 | 高評価・高単価案件に直結 |

---

# 📅 タイムライン (12ヶ月 実践スケジュール)

## Month 1-3: 基礎固め 🏗️
```
✅ ITパスポート取得
✅ Linux (Ubuntu) 環境構築・コマンド完全習得
✅ ネットワーク基礎 (OSI 7層・TCP/IP・DNS・DHCP) 完全理解
✅ LinuC Level 1 取得
✅ 基本情報技術者試験 学習開始
✅ Webサーバー (Nginx) 構築練習
```

## Month 3-5: 専門性構築 🛠️
```
✅ CCNA 学習 + Packet Tracer / GNS3 ハンズオン必須
✅ VMware ESXi / vCenter 構築練習
✅ Docker 習得 + docker-compose でWordPress環境構築
✅ 情報セキュリティマネジメント試験 取得
✅ RAID / Backup / DR 概念完全習得
✅ 基本情報技術者試験 合格
```

## Month 4-7: クラウド習得 ☁️
```
✅ AWS Cloud Practitioner 取得 (1-2週間でOK)
✅ AWS SAA-C03 本格学習 + Hands-On Lab (AWS無料枠活用)
✅ VPC / EC2 / S3 / RDS / IAM / ALB を実際に構築
✅ Terraform 基礎 → AWS構成をコード化
✅ Ansible 基礎 → 複数サーバーの一括設定自動化
✅ Azure 基礎 (AZ-900 → AZ-104)
✅ ポートフォリオ用AWS構成を構築・スクリーンショット保存
```

## Month 6-9: 差別化スキル 🚀
```
✅ Kubernetes 基礎 + minikube / EKS デプロイ
✅ GitHub Actions CI/CD パイプライン構築
✅ Prometheus + Grafana 監視ダッシュボード構築
✅ Azure AZ-104 取得 (マルチクラウド差別化)
✅ HashiCorp Terraform Associate 取得
✅ ITIL Foundation 学習・取得
✅ ポートフォリオ GitHub 公開 + 技術ブログ執筆開始
```

## Month 9-12: 就活・内定獲得 💼
```
✅ 職務経歴書 + GitHub Portfolio 完成
✅ Zenn / Qiita に技術ブログ記事 3本以上公開
✅ 転職エージェント登録 (Green / ユニゾンキャリア / レバテック)
✅ 模擬面接 (技術質問対策・日本語面接対策)
✅ SES企業 or 自社開発企業に応募開始
✅ 内定獲得 🎉
```

---

# 🏆 資格取得マップ (推奨順序)

## Entry Level (Month 1-3)
| 資格 | 難易度 | 受験料 | 優先度 |
|---|---|---|---|
| ITパスポート | ⭐ | ¥7,700 | 🔴 必須 |
| 基本情報技術者試験 | ⭐⭐ | ¥7,700 | 🔴 必須 |
| AWS Cloud Practitioner | ⭐ | $100 | 🟡 推奨 |

## Foundation Level (Month 3-6)
| 資格 | 難易度 | 受験料 | 優先度 |
|---|---|---|---|
| LinuC Level 1 | ⭐⭐ | ¥38,000 | 🔴 必須 |
| 情報セキュリティマネジメント | ⭐⭐ | ¥7,700 | 🔴 必須 |
| CCNA | ⭐⭐⭐ | $325 | 🔴 必須 (市場価値大) |
| AWS SAA-C03 | ⭐⭐⭐ | $150 | 🔴 必須 |

## Professional Level (Month 6-9)
| 資格 | 難易度 | 受験料 | 優先度 |
|---|---|---|---|
| Azure AZ-104 | ⭐⭐⭐ | $165 | 🔴 マルチクラウド差別化 |
| Terraform Associate | ⭐⭐ | $70 | 🔴 IaC実力証明 |
| ITIL Foundation | ⭐⭐ | $350~ | 🟡 上流工程向け |

## Advanced Level (Year 2+)
| 資格 | 難易度 | 受験料 | 優先度 |
|---|---|---|---|
| AWS DevOps Engineer Pro | ⭐⭐⭐⭐ | $300 | 🟡 キャリアアップ |
| CKA (Kubernetes) | ⭐⭐⭐⭐ | $395 | 🟡 コンテナ専門 |
| LinuC Level 2 | ⭐⭐⭐ | ¥45,000 | 🟡 Linux専門 |
| 応用情報技術者試験 | ⭐⭐⭐ | ¥7,700 | 🟡 IPA上位資格 |

**合計資格取得コスト**: 約¥100,000〜150,000 (全資格取得想定)

---

# 💼 キャリアパス

```
0年目                         1-3年目                      3-5年目                      5年目〜
┌─────────────┐         ┌─────────────────┐         ┌─────────────────┐         ┌──────────────────────┐
│ 監視オペレーター │ ────→ │ インフラ運用保守 │ ────→ │ インフラ構築 │ ────→ │ クラウドエンジニア │
│ ヘルプデスク   │         │ Linux/Win運用    │         │ サーバー/NW設計  │         │ AWS/Azure設計       │
│ ¥300-400万    │         │ ¥350-500万       │         │ ¥450-650万       │         │ ¥550-800万          │
└─────────────┘         └─────────────────┘         └─────────────────┘         └──────────────────────┘
                                                                                          │
                                                                                          ▼
                                                                                 ┌──────────────────────┐
                                                                                 │ クラウドアーキテクト │
                                                                                 │ SRE                  │
                                                                                 │ ¥700-1,200万+       │
                                                                                 └──────────────────────┘
```

---

# 🔧 推奨ツール・環境

## 開発/管理ツール
- **ターミナル**: Windows Terminal / iTerm2 / tmux
- **エディタ**: VSCode (Remote-SSH / Terraform / YAML 拡張) / Vim
- **バージョン管理**: Git + GitHub
- **APIテスト**: curl / Postman
- **SSHクライアント**: OpenSSH / Termius

## 検証環境
- **ローカルVM**: VirtualBox / UTM / Multipass
- **コンテナ**: Docker Desktop / OrbStack (Mac)
- **Kubernetes**: minikube / kind / k3s
- **ネットワークシミュレータ**: Packet Tracer (CCNA) / GNS3 / EVE-NG
- **クラウド無料枠**: AWS Free Tier / Azure Free Account

## 学習リソース
- **書籍**: インフラエンジニアの教科書 / Linux教科書 LPIC / CCNA教科書 / AWS認定ソリューションアーキテクト
- **オンライン講座**: Udemy (ハンズオン重視) / AWS Skill Builder / Microsoft Learn
- **模擬試験**: Whizlabs / Tutorials Dojo / Pingt (AWS SAA)
- **コミュニティ**: AWS User Group Japan / Japan Container Days / CloudNative Days

---

# ✅ チェックリスト — 就職準備完了チェック

各項目に ✓ が入ったら就職活動開始の合図

### ハードスキル
- [ ] Linux コマンド操作 (top / ps / df / grep / awk / sed / systemctl) が即答できる
- [ ] ネットワーク (OSI 7層 / TCP/IP / VLAN / ルーティング) を説明できる
- [ ] AWS VPC + EC2 + S3 + RDS + IAM を構築したことがある
- [ ] Docker でコンテナを起動・管理できる
- [ ] Terraform でAWSリソースをコード化したことがある
- [ ] Git / GitHub でバージョン管理ができる
- [ ] 基本的な Bash スクリプトが書ける
- [ ] 障害対応フローを理解している

### ソフトスキル
- [ ] 日本語で技術的な質問に答えられる (N2以上推奨)
- [ ] IT日本語用語 (障害 / 運用保守 / 冗長化 等) を使いこなせる
- [ ] 5分間の自己紹介 (技術経歴) が日本語でできる

### 資格
- [ ] ITパスポート or 基本情報技術者試験
- [ ] LinuC Level 1 or LPIC-1
- [ ] CCNA
- [ ] AWS SAA (Solutions Architect - Associate)
- [ ] 情報セキュリティマネジメント

### ポートフォリオ
- [ ] GitHub アカウント公開済み
- [ ] 11の必須プロジェクトのうち最低6つ完了
- [ ] Zenn / Qiita に 3記事以上公開
- [ ] Portfolio PDF (職務経歴書形式) 完成

---

# 📝 最後に — 成功のための10の原則

1. **資格は通過点。構築経験がすべて** — 資格 + ハンズオンが最強の組み合わせ
2. **最初のSESはキャリアへの投資** — 2-3年で実務経験 + 資格を取得してステップアップ
3. **毎日1時間は手を動かす** — 座学だけでは絶対に身につかない
4. **障害は最大の学びの機会** — 障害報告書を自分の言葉で書けるようになる
5. **Terraform + Ansible は全インフラエンジニアの必修科目** — IaCできない = 価値半減
6. **マルチクラウド (AWS+Azure) で年収が変わる** — 両方できる人材は希少
7. **英語ができると年収+100〜200万** — ドキュメント読解だけでも大きな差
8. **日本語N2は絶対条件。N1ならさらに強み** — 日本語での技術コミュニケーションが必須
9. **ポートフォリオを公開し続ける** — 転職活動は終わっても、キャリアを通じて更新
10. **諦めない。1年後、確実に違う景色が見える** — ロードマップ通りに進めば、必ず結果が出る

---

> **Infra_Way** — インフラエンジニアとしての道は長いが、一歩一歩積み上げれば必ずゴールに辿り着く。  
> このロードマップがあなたのキャリアの羅針盤となることを願っています。  
>  
> 最終更新: 2026年5月  
> 対応市場: Japan IT Job Market 2025–2026
